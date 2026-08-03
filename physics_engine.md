# The Physics Engine Deep Dive: How Every Part Reacts With Every Other

> A first-principles walkthrough of how Bartosz simulates the mechanical relationships inside a watch — from springs oscillating to gears transmitting torque to the escapement ticking.

---

## Before We Start: What Kind of Physics Is This?

This is NOT a general-purpose physics engine like Box2D or Bullet. There are no collision meshes, no rigid body solvers, no broadphase detection. Instead, Bartosz implements **analytical mechanics** — every interaction is described by a mathematical equation derived from the real physics of the mechanism.

This is possible because a watch is a **constrained system**: every part can only move in ONE specific way (rotate around a fixed axis, flex along a curve, etc.). There are no free-flying objects.

> [!NOTE]
> Think of it like this: a general physics engine simulates the RULES of physics and lets objects interact freely. Bartosz's approach simulates the RESULTS of physics — he already knows how a gear meshes, how a spring oscillates, and he encodes those specific outcomes as equations.

---

## 1. The Harmonic Oscillator — The Heart of Everything

### First Principles: What Is a Spring?

A spring is anything that resists being deformed and tries to return to its resting state. The further you stretch or twist it, the harder it pulls back. This is **Hooke's Law**:

```
Force = -k × displacement
         │        │
    stiffness   how far from rest position
```

The negative sign means the force always points BACK toward rest. Push right → force pushes left. Push left → force pushes right.

### What Happens When You Release a Spring?

If you pull a spring and let go, it oscillates — back and forth, back and forth, gradually slowing down. This is a **damped harmonic oscillator**, and it governs:

- The balance wheel (torsion spring / hairspring)
- The coil spring demo
- The torsion spring demos
- The mainspring unwinding

### The Simulation Code

The balance wheel simulation (line 4392 of watch.js) is the clearest example:

```javascript
// sim[0] = displacement (how far from rest)
// sim[1] = velocity (how fast it's moving)

sim[1] += -631.6546816697 * sim[0] * dt - sim[1] * 0.42 * dt;
sim[0] += sim[1] * dt;
```

This looks cryptic, but it's just two physics equations. Let me decode it:

**Line 1 — Update velocity:**
```
new_velocity = old_velocity + acceleration × dt

acceleration = -stiffness × displacement  -  damping × velocity
               ─────────────────────────     ─────────────────
               "spring pulls back"           "friction slows it down"
```

- `631.6546816697` = spring stiffness (k/m). This specific number gives the balance wheel its 4 Hz beat (4 oscillations per second = 28,800 vibrations per hour, the standard for a mechanical watch).
- `0.42` = damping coefficient. Makes the oscillation gradually die out, like friction.
- `dt` = time since last frame (typically ~16ms at 60fps).

**Line 2 — Update position:**
```
new_position = old_position + velocity × dt
```

This is the simplest possible integration: **Euler's method**. For each frame:
1. Use the current position to calculate the force (spring pull-back)
2. Use the force to update the velocity
3. Use the velocity to update the position
4. Repeat

> [!TIP]
> **Intuitive picture:** Imagine a pendulum. At the far right, velocity is zero but the spring force is maximum (pulling left). The force accelerates it left. It passes through center at maximum speed. Now it's moving left past center, and the spring force reverses (pulling right). It decelerates, stops at the far left, then accelerates right again.
>
> ```
>  ←── force    no force    force ──→
>     ●                         ●
>      \         ● ──→         /
>       \       center        /
>        \_________________/
>     far left          far right
> ```

### The Coil Spring and Torsion Spring — Same Equation, Different Numbers

The coil spring (line 4440):
```javascript
sim[1] += -100 * sim[0] * dt - sim[1] * 2 * dt;
sim[0] += sim[1] * dt;
```

Same structure. Different stiffness (`100`) and damping (`2`). A softer, more damped spring.

The torsion spring (line 4507):
```javascript
let stiff = (1 + arg1 * 30) * 10 * (1.11 * 1.11);
let mass = len * len * 0.2;

sim[1] += -stiff / mass * sim[0] * dt - sim[1] * 0.5 * dt;
sim[0] += sim[1] * dt;
```

Here stiffness and mass are **parameterized** — the user can adjust them with sliders (`arg1` = stiffness, `arg2` = length). The heavier or stiffer the spring, the faster it oscillates.

### When Does the Simulation Stop?

```javascript
if (Math.abs(sim[1]) > 0.001 || Math.abs(sim[0]) > 0.001) {
    // Keep simulating
} else {
    self.set_paused(true);  // Stop — close enough to rest
}
```

When both displacement AND velocity are near zero, the spring has come to rest. The simulation pauses itself to save CPU — no point computing frames for a stationary object.

---

## 2. Gear Ratios — How Rotation Propagates

### First Principles: What Is a Gear Ratio?

When two gears mesh, they're locked together. If Gear A has 20 teeth and Gear B has 10 teeth, then when A rotates once, B rotates **twice** (because B needs to move through all 20 of A's teeth, but it only has 10 teeth worth of circumference).

```
ratio = teeth_A / teeth_B = 20 / 10 = 2

angle_B = -angle_A × ratio = -angle_A × 2
           │
           negative because meshing gears rotate in OPPOSITE directions
```

### The Gear Train Chain

A mechanical watch has a chain of gears that convert the mainspring's slow, powerful rotation into the fast, gentle rotation of the second hand:

```
Barrel (101 teeth)
    ↓ meshes with
Second wheel pinion (17 teeth) ←── ratio: 101/17 = 5.94×
    ↓ same axle as
Second wheel (77 teeth)
    ↓ meshes with
Third wheel pinion (13 teeth) ←── ratio: 77/13 = 5.92×
    ↓ same axle as
Third wheel (90 teeth)
    ↓ meshes with
Fourth wheel pinion (9 teeth) ←── ratio: 90/9 = 10×
    ↓ same axle as
Fourth wheel (108 teeth)
    ↓ meshes with
Escape pinion (9 teeth) ←── ratio: 108/9 = 12×

Total multiplication: 5.94 × 5.92 × 10 × 12 = 4,224×
```

One barrel rotation = 4,224 escape wheel rotations. This is how a slowly unwinding mainspring drives a fast-spinning escape wheel.

### In the Code

The gear train rendering (line 3813-3816) shows this chain explicitly:

```javascript
// Start with escape wheel angle
let escape_angle = params[0];

// First wheel (barrel): multiply all ratios together
draw_first_wheel(..., 
    escape_angle * w50_n/w41_n * w40_n/w31_n * w30_n/w21_n * w20_n/w11_n, ...);
//                 12    ×    10     ×   5.92   ×   5.94  = 4,224×

// Second wheel: multiply fewer ratios
draw_second_wheel(..., 
    -escape_angle * w50_n/w41_n * w40_n/w31_n * w30_n/w21_n, ...);
//                  12     ×    10     ×   5.92  = 711×

// Third wheel
draw_third_wheel(..., 
    escape_angle * w50_n/w41_n * w40_n/w31_n, ...);
//                 12     ×    10  = 120×

// Fourth wheel
draw_fourth_wheel(..., 
    -escape_angle * w50_n/w41_n, ...);
//                  12×
```

**Notice the pattern:** Each wheel's angle is the escape angle multiplied by ALL the gear ratios between it and the escape wheel. The signs alternate (negative = opposite rotation direction) because meshing gears reverse direction.

> [!IMPORTANT]
> There's no simulation here — no forces, no torques. Bartosz just computes the exact angle of each wheel as a direct mathematical function of the escape wheel's angle. This is called **kinematic** simulation (positions only), not **dynamic** simulation (forces). It's appropriate because in a running watch, the gears are locked — knowing one angle tells you ALL angles.

---

## 3. The Escapement — The Tick-Tock

### First Principles: What Does the Escapement Do?

The escapement is the brain of the watch. It does two things:
1. **Releases** the gear train one tooth at a time (so it doesn't spin freely)
2. **Kicks** the balance wheel to keep it oscillating (replaces energy lost to friction)

It creates the "tick-tock" sound and the sweeping second hand motion.

### The balance_params() Function — A Choreographed Dance

This is the most complex physics function in the entire codebase (line 8252). Rather than simulating forces, Bartosz **choreographs** the interaction as a carefully parameterized animation:

```javascript
function balance_params(t) {
    t += 99.87;                           // Phase offset
    let period = 0.25;                    // 0.25 seconds per tick (4 Hz)
    let argument = t * 2 * pi / period;   // Convert to radians
    let amplitude = 2.26;                 // Maximum swing angle
    
    // Balance wheel swings as a sine wave
    let balance_angle = amplitude * Math.sin(argument);
```

**Step 1:** The balance wheel's angle is a sine wave with period 0.25 seconds and amplitude 2.26 radians (~130°). This is the ideal harmonic oscillation.

```javascript
    let incoming = ((t + 0.125/2) % 0.25) >= 0.125;
```

**Step 2:** Determine if the balance wheel is on its "incoming" half-swing (moving toward the pallet fork) or its "outgoing" half-swing (moving away). This flips every 0.125 seconds (half the period).

```javascript
    // Pallet fork angle — derived from balance wheel position
    let fork_angle = -0.125;
    fork_angle += sharp_step(0.475, 0.374, balance_angle) * (0.023);
    fork_angle += sharp_step(0.374, -0.2, balance_angle) * 0.12;
    fork_angle += Math.pow(sharp_step(0.374, -0.05, balance_angle), 2) * 0.063;
    fork_angle += sharp_step(0.17, 0.02, balance_angle) * 0.024;
    fork_angle += sharp_step(-0.05, -0.2, balance_angle) * 0.02;
```

**Step 3:** The pallet fork's angle is a chain of `sharp_step` transitions driven by the balance wheel's angle. Each `sharp_step(a, b, x)` creates a smooth 0→1 transition as `x` goes from `a` to `b`. Together they create the fork's complex rocking motion:

```
Balance swings right →→→→→→→→→→→→→→→→→→→→→→→→→→ left
                    ↓
Fork:    locked → snaps right → locked → snaps left
                    ↓
Escape:  held → releases one tooth → held → releases one tooth
```

```javascript
    // Escape wheel angle
    let escape_angle = 0.302;
    escape_angle += sharp_step(0.374, 0.2, balance_angle) * (0.09) * (0.167);
    escape_angle += Math.pow(sharp_step(0.374, -0.18, balance_angle), 2) * (0.91) * (0.167);
    
    escape_angle += escape_i * pi * 2 / 20;  // Advance by one tooth
```

**Step 4:** The escape wheel advances by exactly `2π/20` radians (one tooth = 1/20th of a revolution, since the escape wheel has 20 teeth) per tick. The exact angle is smoothly interpolated to show the tooth slipping past the pallet jewel.

```javascript
    return [escape_angle, fork_angle, corrected_balance_angle];
```

**Step 5:** Return all three angles. The rendering code uses these to rotate each part.

### Why Choreography, Not Simulation?

A true dynamic simulation of the escapement would require:
- Impulse forces between the escape wheel teeth and pallet jewels
- Angular momentum transfer
- Collision detection at jewel contact points
- Solving differential equations at sub-millisecond timesteps

All of this for an interaction that looks the SAME every tick. Bartosz's insight: since the escapement performs an identical cycle every 0.25 seconds, he can manually craft the motion profile once and replay it. The `sharp_step` functions are curve-shaping tools that let him sculpt exactly how the fork snaps and the escape wheel advances.

> [!TIP]
> Think of it like animation in a movie vs. a video game. A movie animator hand-crafts every frame of a character walking. A game uses physics to simulate walking. Both look the same, but the movie approach is predictable and lightweight — perfect for a mechanism that repeats the same motion forever.

---

## 4. The Mainspring — Energy Storage

### First Principles: What Is a Mainspring?

A mainspring is a long, thin metal ribbon coiled into a tight spiral inside a barrel. When you wind the watch, you're tightening this spiral (storing energy). As it unwinds, it drives the gear train.

### The Mainspring Winding Simulation

The gear_train2 mode (line 3661) simulates mainspring unwinding:

```javascript
if (sim_slider.dragged) {
    // User is dragging — directly set wind level
    sim[4] += arg0 - sim[0];
    sim[0] = arg0;
    sim[1] = 0;
} else if (sim[0] != 0) {
    // Released — spring unwinds with deceleration
    sim[1] += -0.1 * dt;           // Constant deceleration (friction)
    sim[0] += sim[1] * dt;         // Update wind level
    sim[0] = Math.max(0, sim[0]);  // Can't unwind past zero
}
```

The `sim[0]` value represents how wound the mainspring is (0 = fully unwound, 1 = fully wound). When released, it decelerates linearly (constant friction), simulating the mainspring releasing stored energy.

The unwinding mainspring drives the entire gear train:

```javascript
// Convert mainspring wind to escape wheel angle
let ra = -sim[0] * 42.86;

escape_angle = -(sim[3]) * (42.86) / (
    w50_n/w41_n * w40_n/w31_n * w30_n/w21_n * w20_n/w11_n
);
```

The `42.86` converts the normalized 0–1 wind range into radians of barrel rotation. This is then divided by the total gear ratio to get the escape wheel's angle.

### Visual Mainspring Deformation

The mainspring's visual shape is rebuilt every frame via `mainspring_values()` (line 8322). It uses a differential equation to compute the spiral curve:

```javascript
function mainspring_values_s(arg) {
    function dfi(t) {
        // Curvature changes based on wind level and position along ribbon
        let f0 = -0.23;
        f0 += Math.pow(sharp_step(0, 0.4, t), 0.1) * 0.23;
        // ...
    }
    
    let values = new Array(mainspring_n + 1);  // ~2048 control points
    for (let i = 2; i <= mainspring_n; i++) {
        let t = i / mainspring_n;
        fi += dfi(t);
        // Each point steps forward using current curvature
        values[i] = [prev[0] + step * Math.sin(fi),
                     prev[1] + step * Math.cos(fi)];
    }
}
```

This is an **Euler integration of a curve** — starting from the center of the barrel and stepping outward, where each step's direction changes based on the curvature function `dfi(t)`. When the mainspring is wound tight, `dfi` produces a tight spiral. When unwound, a loose one.

This is the ONE case where Bartosz rebuilds mesh data on the CPU every frame — because the spiral shape changes continuously and can't be parameterized by a single shader uniform.

---

## 5. Automatic Winding — Gravity Drives the Rotor

### First Principles: How Does Automatic Winding Work?

An automatic watch has a heavy semicircular weight (rotor) that spins freely. When you move your wrist, gravity pulls the weight, making it rotate. This rotation is converted into mainspring winding through a system of **reversing gears** — gears that transmit rotation in ONE direction and disengage in the other.

### The Gravity Simulation

The automatic_gravity mode (line 6093) simulates the rotor responding to the watch's orientation:

```javascript
// Get the "up" direction in the watch's local coordinate system
let dd = [0, 1, 0];                      // World "up"
dd = mat3_mul_vec(mat3_invert(rot), dd);  // Transform to watch space

let a = sim[2];   // Current rotor angle
let w = sim[3];   // Current angular velocity

// Calculate gravitational torque on the rotor
let dir = [Math.cos(a), Math.sin(a)];  // Direction the rotor's heavy side faces
let f = dir[0] * dd[1] - dir[1] * dd[0];  // Cross product = torque

// Update velocity: gravity accelerates, friction decelerates
w += f * dt * 200 - w * 6 * dt;
//   ─────────────   ──────────
//   gravity torque   damping (friction in the bearings)

// Update angle
a += w * dt;
```

**How the gravity torque works:**

The cross product `dir × up` gives you how much the gravity "wants" to rotate the rotor. When the heavy side is at the top, the torque is maximum (gravity pulls it down). When the heavy side is already at the bottom, torque is zero (it's in equilibrium).

When the user drags to rotate the entire watch, the `rot` matrix changes, which changes `dd` (the direction of "up" in watch space), which changes the gravitational torque on the rotor. The rotor swings to a new equilibrium position.

### The Reversing Gear Mechanism

The rotor drives TWO reversing gears (line 6132):

```javascript
let t0 = -weight_angle * wweight_n / wrev_t_n + 0.13;
let t1 = -weight_angle * wweight_n / wrev_t_n + 0.16;

sim_reverse_gear(sim[0], t0, false);  // Counter-clockwise reversing gear
sim_reverse_gear(sim[1], t1, true);   // Clockwise reversing gear
```

The `sim_reverse_gear` function (line 3049) simulates a clever mechanical device: a gear that transmits rotation in ONE direction and slips (freewheels) in the other. The function uses engagement/disengagement thresholds based on lever positions:

```javascript
function sim_reverse_gear(sim, top_angle, cw) {
    let da = top_angle - prev_top_angle;  // How much the input rotated
    
    // Calculate engagement position (0-1 cycle)
    let l0_tt = ((top_angle - bottom_angle) * 7 / (2 * pi)) % 1;
    
    // Lever angles are clamped between engagement limits
    let lever0_angle = clamp(prev_lever, lever_min(l0_tt), lever_max(l0_tt));
    
    // Detect direction reversal — disengage if rotating the wrong way
    if (da < 0 && cw) {
        // Clockwise gear receiving counter-clockwise input → disengage
        sim[5] = 1;  // Freewheeling flag
        bottom_angle += da;  // Output doesn't move
    }
}
```

Two reversing gears, one for each direction, ensure the output barrel ALWAYS receives rotation in the same winding direction, regardless of which way the rotor swings.

---

## 6. The Motion Works — Time Display

### How Seconds Become Minutes and Hours

The cannon pinion sits friction-fit on the center wheel axle. As the gear train drives the center wheel, the cannon pinion picks up the rotation and drives the minute hand. Then:

```javascript
// Second hand: directly from escape wheel
let second_angle = -escape_angle * w50_n / w41_n;

// Minute hand: through the cannon pinion to intermediate wheel to hour wheel
// The intermediate wheel reduces 1 hour rotation to 1/12
let hour_angle = second_angle / 60 / 12;  // 720× slower than second hand
```

In the hero mode (line 3285), the simulation initializes from the actual system clock:

```javascript
let date = new Date;
let seconds = date.getSeconds();
let minutes = date.getMinutes();
let hour = date.getHours();
let day = date.getDate();

sim[0] = seconds + minutes * 60 + hour * 60 * 60 + (day - 1) * 24 * 60 * 60;
```

Every `dt` is added to this value, making the virtual watch tick in real time from the moment you load the page.

---

## 7. How the Parts Interconnect — The Complete Picture

Here's how everything chains together in the fully assembled hero mode:

```
User rotates watch (drag)
    │
    ▼
Rotation matrix changes
    │
    ├──→ Gravity direction changes in watch space
    │         │
    │         ▼
    │    Rotor swings (damped pendulum)
    │         │
    │         ▼
    │    Reversing gears engage/disengage
    │         │
    │         ▼
    │    Mainspring winds tighter
    │
    ▼
Mainspring unwinds (stored energy)
    │
    ▼
Barrel rotates (101 teeth) ×5.94 → Second wheel ×5.92 → Third ×10 → Fourth ×12
    │
    ▼
Escape wheel tries to spin
    │
    ▼
Pallet fork blocks escape wheel ← balance_params() choreography
    │
    ▼
Balance wheel oscillates (hairspring, 4 Hz)
    │
    ├──→ Swings right: fork snaps, releases one tooth
    │         Escape wheel advances 18° (one tooth)
    │         Fork gives balance wheel a "kick" (energy input)
    │
    └──→ Swings left: fork snaps other direction
              Same process on the other pallet jewel
    │
    ▼
Each tick advances the gear train by one tooth
    │
    ├──→ Fourth wheel → second hand (via w50_n/w41_n ratio)
    ├──→ Center wheel → minute hand (via cannon pinion)
    └──→ Hour wheel → hour hand (via intermediate wheel, 12:1 reduction)
    │
    ▼
Date wheel advances once per day (via date indicator gear)
```

### The `sim` Array — State Machine

Each `Drawer` instance uses a `sim` array to store ALL its physics state:

```javascript
sim = [0, 0, 0, 0, 0, 0];
//     │  │  │  │  │  │
//     │  │  │  │  │  └── [5]: flags/secondary state
//     │  │  │  │  └───── [4]: accumulated value / sub-state
//     │  │  │  └──────── [3]: secondary velocity or angle
//     │  │  └─────────── [2]: secondary displacement or angle
//     │  └────────────── [1]: velocity (angular or linear)
//     └───────────────── [0]: primary displacement or time
```

Different modes reuse these slots for different purposes. This is memory-efficient but makes the code harder to read — there are no named variables like `balance_angle` or `rotor_velocity`, just `sim[0]`, `sim[1]`, etc.

---

## Summary: The Physics Hierarchy

```
┌─────────────────────────────────────────────────┐
│           ENERGY SOURCE                          │
│  Mainspring (stored potential energy)             │
│  OR User drag (kinetic energy → mainspring)       │
│  OR Gravity on rotor (automatic winding)          │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│           REGULATION                             │
│  Balance wheel + hairspring (harmonic oscillator) │
│  Escapement (releases one tooth per oscillation)  │
│  Result: constant tick rate regardless of         │
│          mainspring tension                       │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│           TRANSMISSION                           │
│  Gear train (pure kinematic ratio multiplication) │
│  Barrel → Second → Third → Fourth → Escape       │
│  Total ratio: 4,224:1                             │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│           DISPLAY                                │
│  Motion works (cannon pinion + intermediate gear) │
│  Second hand ← Fourth wheel                      │
│  Minute hand ← Cannon pinion                     │
│  Hour hand ← Hour wheel (12:1 reduction)          │
│  Date ← Date indicator gear (daily advance)       │
└─────────────────────────────────────────────────┘
```

> [!TIP]
> **The key insight:** Bartosz uses the **lightest possible physics for each subsystem**. Springs get dynamic simulation (forces → acceleration → velocity → position). Gears get kinematic ratios (angle_B = angle_A × ratio). The escapement gets choreographed animation (hand-crafted motion curves). This mix of techniques keeps the CPU cost near zero while producing physically convincing results.
