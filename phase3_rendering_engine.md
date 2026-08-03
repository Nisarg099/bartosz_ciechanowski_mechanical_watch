# Phase 3 Deep Dive: The Browser Rendering Engine

> A first-principles walkthrough of how raw bytes on the GPU become an interactive 3D mechanical watch in your browser.

---

## 3.1 What Is WebGL? (From Scratch)

Your computer has two processors:

| Processor | Good At | Bad At |
|---|---|---|
| **CPU** (Central Processing Unit) | Complex decisions, branching logic, one thing at a time very fast | Doing the same thing to millions of items |
| **GPU** (Graphics Processing Unit) | Doing the same simple math to millions of items simultaneously | Complex branching, sequential logic |

Drawing a 3D scene means: "take 189,558 vertices, multiply each by a matrix, figure out which pixel each triangle covers, and color those pixels." That's the **same operation** repeated hundreds of thousands of times — perfect for a GPU.

**WebGL** is the browser's API that lets JavaScript talk to the GPU. It's a thin wrapper around OpenGL ES 2.0. When you write `gl.drawElements(...)`, the browser sends a command to the GPU saying "process these triangles now."

> [!NOTE]
> WebGL is NOT a 3D engine. It doesn't know what a "camera," "mesh," or "light" is. It only knows: vertices in → pixels out. Everything else (cameras, transformations, lighting) is YOUR responsibility — built with math.

### The WebGL Context in the Watch Code

```javascript
// Line 793 of watch.js
let gl = canvas.getContext('experimental-webgl', { antialias: true });
gl.getExtension('OES_element_index_uint');     // Allow 32-bit indices (>65K vertices)
let ext = gl.getExtension('ANGLE_instanced_arrays'); // Hardware instancing
```

Three lines. That's the entire "engine initialization." Compare this to Three.js which creates a `WebGLRenderer` with hundreds of internal state objects.

---

## 3.2 The GPU Pipeline — What Happens to a Vertex

When you call `gl.drawElements()`, every vertex goes through a fixed pipeline. Understanding this pipeline is essential:

```
YOUR DATA                    GPU PIPELINE                         SCREEN
━━━━━━━━━                    ━━━━━━━━━━━━                         ━━━━━━

Vertex Buffer ──→ ┌──────────────────┐
(positions,       │  VERTEX SHADER   │  ← You write this (GLSL)
 normals)         │                  │
                  │  For EACH vertex:│
                  │  • Transform pos │
                  │  • Pass normals  │
                  └────────┬─────────┘
                           │
                  ┌────────▼─────────┐
                  │  RASTERIZATION   │  ← GPU does this automatically
                  │                  │
                  │  Figures out     │
                  │  which pixels    │
                  │  each triangle   │
                  │  covers          │
                  └────────┬─────────┘
                           │
                  ┌────────▼─────────┐
                  │ FRAGMENT SHADER  │  ← You write this (GLSL)
                  │                  │
                  │  For EACH pixel: │
                  │  • Calculate     │
                  │    color         │  ──→  Pixel on screen
                  └──────────────────┘
```

You write **two programs** that run on the GPU:
1. **Vertex shader** — runs once per vertex. Decides WHERE each point ends up on screen.
2. **Fragment shader** — runs once per pixel. Decides WHAT COLOR each pixel is.

These programs are written in **GLSL** (OpenGL Shading Language), a C-like language that runs directly on the GPU's thousands of cores in parallel.

---

## 3.3 The Vertex Shader — Positioning Everything

### What Is a Matrix? (Intuitive Version)

A **matrix** is a compact way to represent a 3D transformation. Think of it as a recipe card:

```
"Rotate 30° around Z, then move 5 units right, then scale to half size"
```

Instead of applying three separate operations, you combine them into a single 4×4 grid of numbers (a matrix). Then to transform a vertex, you multiply:

```
new_position = matrix × old_position
```

One multiplication = all three transformations applied. This is MUCH faster than doing them separately, especially on a GPU.

### The MVP Matrix Chain

To get a 3D vertex onto your 2D screen, it passes through three transformations, each represented by a matrix:

```
3D MODEL SPACE          WORLD/VIEW SPACE          2D SCREEN SPACE
━━━━━━━━━━━━━━          ━━━━━━━━━━━━━━━━          ━━━━━━━━━━━━━━━

The gear tooth       The gear positioned        The pixel position
at position          in the watch,              on your monitor
(0.3, 0.1, 0)        rotated by the user

      ──── Model ────→ ──── View ────→ ──── Projection ────→
         Matrix           Matrix             Matrix
```

**Model matrix** — Places the part in the world. "The pallet fork is at position (6.54, -0.3751, -1) and rotated 15°."

**View matrix** — The camera. When you drag to rotate the watch, this matrix changes. Bartosz uses an `ArcBall` controller that converts mouse drag into a rotation matrix.

**Projection matrix** — Converts 3D depth into 2D perspective. Things farther away appear smaller.

In the code, these are combined:

```javascript
// Line 3243 — combines projection and view (rotation) into one matrix
vp = mat4_mul(proj, mat3_to_mat4(rot));

// Then for each part, the model transform is multiplied in:
let mvp = mat4_mul(vp, translation_mat4([6.54, -0.3751, -1]));
mvp = mat4_mul(mvp, rot_z_mat4(angle));
```

The final `mvp` is sent to the GPU as a **uniform** (a value that stays constant for all vertices of one draw call).

### The Actual Vertex Shader

```glsl
// Line 1556 of watch.js — base_vert_src
attribute vec3 v_position;    // ← Per-vertex input: position from buffer
attribute vec3 v_normal;      // ← Per-vertex input: normal from buffer

uniform mat4 m_mvp;           // ← Same for all vertices: the MVP matrix
uniform mat3 m_rot;           // ← Same for all vertices: rotation for normals

varying vec3 n_dir;           // ← Output: passed to fragment shader

void main(void) {
    // Step 1: Apply deformation, then instancing
    vec3 model_pos = transform_position(instance_transform(v_position));

    // Step 2: Rotate the normal to match the view
    n_dir = m_rot * instance_transform(v_normal);

    // Step 3: Project to screen space
    gl_Position = m_mvp * vec4(model_pos, 1.0);
}
```

Let's decode each line:

**`attribute`** = data that's different for every vertex (comes from the buffer)

**`uniform`** = data that's the same for every vertex in one draw call (set by JavaScript)

**`varying`** = data passed from vertex shader to fragment shader (interpolated across the triangle)

**`gl_Position`** = the magic output variable. Whatever you assign here becomes the vertex's screen position.

**`transform_position()`** and **`instance_transform()`** — these are NOT built-in. They're injected via string concatenation (covered in §3.5).

---

## 3.4 The Fragment Shader — Coloring Pixels

After the GPU figures out which pixels each triangle covers, it runs the fragment shader for each one:

```glsl
// Line 1678 — flat_frag_src
precision mediump float;

varying vec3 n_dir;     // ← Interpolated normal from vertex shader
uniform vec4 color;     // ← Part color, set by JavaScript

void main(void) {
    vec4 c = color;
    c.rgb *= (0.75 + 0.25 * max(0.0, n_dir.z));
    gl_FragColor = c;
}
```

This is the lighting model. Let's build the intuition:

**`n_dir.z`** — the Z component of the surface normal in screen space. If a surface faces directly at you, `n_dir.z = 1.0`. If it faces sideways, `n_dir.z = 0.0`. If it faces away, `n_dir.z` is negative.

**`max(0.0, n_dir.z)`** — clamp negatives to zero (surfaces facing away get no directional light).

**`0.75 + 0.25 * ...`** — the final brightness ranges from 75% (surface facing sideways) to 100% (surface facing you). This simulates a soft light coming from the camera direction.

```
Surface facing you:    0.75 + 0.25 × 1.0 = 1.00 (100% bright)
Surface at 45°:        0.75 + 0.25 × 0.7 = 0.93 (93% bright)
Surface perpendicular: 0.75 + 0.25 × 0.0 = 0.75 (75% bright)
```

No textures, no normal maps, no PBR, no environment maps. Just one line of math. Yet it looks great because Bartosz chose colors carefully and the outline rendering adds the visual definition that would normally come from complex shading.

### The Jewel Shader — Faking Refraction

The ruby jewels use a slightly fancier shader:

```glsl
float t = max(0.0, normalize(n_dir).z);
float a = 0.6;
vec4 c = color * a * t;

float ff = 0.9 * pow(t, 10.0);   // Sharp specular highlight
c += vec4(ff);

gl_FragColor = c;
```

**`pow(t, 10.0)`** — raising a value between 0–1 to the 10th power makes it drop off sharply. Only surfaces facing *almost directly* at you get a bright specular highlight. This mimics how a polished gemstone has tiny, intense reflections.

```
t = 1.0 → pow(1.0, 10) = 1.000  ← Bright flash
t = 0.9 → pow(0.9, 10) = 0.349  ← Moderate
t = 0.7 → pow(0.7, 10) = 0.028  ← Almost nothing
t = 0.5 → pow(0.5, 10) = 0.001  ← Invisible
```

---

## 3.5 The Composable Shader System — Bartosz's Cleverest Trick

Writing a separate shader for every combination of (deformation × instancing × lighting) would mean dozens of GLSL programs. Instead, Bartosz writes GLSL code as **JavaScript template strings** and concatenates them like LEGO blocks.

### The Building Blocks

**Instance transforms** (how to handle repeated geometry):

```javascript
// Block A: "Don't instance — just pass through"
let no_op_instance_transform = `
    vec3 instance_transform(vec3 p) { return p; }
`;

// Block B: "Rotate using cos/sin from instance buffer"
let instance_transform = `
    attribute vec2 v_cs;
    vec3 instance_transform(vec3 p) {
        p.xy = vec2(p.x * v_cs.x + p.y * v_cs.y,
                    -p.x * v_cs.y + p.y * v_cs.x);
        return p;
    }
`;
```

**Vertex transforms** (how to deform the mesh):

```javascript
// Block C: "No deformation"
let no_op_vert_transform = `
    vec3 transform_position(vec3 p) { return p; }
`;

// Block D: "Bend like a click spring"
let click_spring_vert_transform = `
    uniform vec4 params;
    vec3 transform_position(vec3 p) {
        vec2 cc = vec2(0.4, 0);
        vec2 d = p.xy - cc;
        float l = length(d);
        float a = l * params.x * (p.y > 0.0 ? -1.0 : 1.0);
        mat2 r = mat2(cos(a),-sin(a), sin(a),cos(a));
        p.xy = cc + d * r;
        return p;
    }
`;
```

### Assembly via Concatenation

The vertex shader calls `instance_transform()` then `transform_position()`. These functions are defined in the blocks prepended before it:

```javascript
// Static part, no instancing: A + C + base
let simple_shader = new Shader(gl,
    no_op_instance_transform + no_op_vert_transform + base_vert_src,
    flat_frag_src, ...);

// Instanced gear teeth, no deformation: B + C + base
let simple_instance_shader = new Shader(gl,
    instance_transform + no_op_vert_transform + base_vert_src,
    flat_frag_src, ...);

// Static part, spring bending: A + D + base
let click_spring_shader = new Shader(gl,
    no_op_instance_transform + click_spring_vert_transform + base_vert_src,
    flat_frag_src, ...);
```

The GPU receives one concatenated string. It doesn't know the code was assembled from pieces. The result is **exactly as fast** as a monolithic shader — zero overhead from the pattern.

> [!TIP]
> Think of it like writing a book from chapters. The reader sees one continuous text. The author manages it in separate files. The "compilation" (concatenation) happens once at startup, not every frame.

---

## 3.6 Hardware Instancing — Drawing 101 Teeth in 1 Call

### The Problem

A barrel gear has 101 teeth. Each tooth has ~50 vertices. Without instancing:
- Option A: Model all teeth → 5,050 vertices. Wastes memory.
- Option B: Draw one tooth 101 times → 101 draw calls. Wastes CPU time.

### The Solution: Instanced Drawing

1. Generate ONE tooth's geometry and upload it
2. Create a tiny buffer with 101 entries, each containing `[cos(θ), sin(θ)]`:

```javascript
for (let i = 0; i < n0; i++) {
    let t = 2 * pi * i / n0;
    instances.push(Math.cos(t));
    instances.push(Math.sin(t));
}
```

3. Tell the GPU: "draw that tooth geometry 101 times, reading the next cos/sin pair each time":

```javascript
ext.drawElementsInstancedANGLE(
    gl.TRIANGLE_STRIP,
    mesh.index_count,        // Indices in ONE tooth
    gl.UNSIGNED_INT,
    mesh.index_offset * 4,
    mesh.instance_count       // 101 instances
);
```

The vertex shader rotates each instance:

```glsl
vec3 instance_transform(vec3 p) {
    p.xy = vec2(p.x * v_cs.x + p.y * v_cs.y,
               -p.x * v_cs.y + p.y * v_cs.x);
    return p;
}
```

**Result:** 1 draw call. 50 vertices stored. 101 teeth rendered. The GPU cores each handle a different instance simultaneously.

---

## 3.7 GPU-Driven Deformations

### The Old Way (CPU-side, slow)

To animate a bending spring:
1. For 1,000 vertices, calculate new positions on the CPU
2. Re-upload all positions to the GPU
3. Repeat 60 times/second = 60,000 vertex updates/second

### Bartosz's Way (GPU-side, fast)

1. Upload the UNBENT geometry ONCE
2. Each frame, send ONE number: the bend amount
3. The vertex shader bends every vertex

**Example — the click spring:**

```glsl
uniform vec4 params;   // params.x = bend amount (ONE number from CPU)

vec3 transform_position(vec3 p) {
    vec2 cc = vec2(0.4, 0);        // Pivot point
    vec2 d = p.xy - cc;            // Vector from pivot
    float l = length(d);           // Distance from pivot

    // Bend angle increases with distance
    float a = l * params.x * (p.y > 0.0 ? -1.0 : 1.0);

    // 2D rotation matrix
    mat2 r = mat2(cos(a), -sin(a), sin(a), cos(a));

    p.xy = cc + d * r;   // Rotate around pivot
    return p;
}
```

**Intuition:** Vertices close to the pivot barely move. Far vertices rotate a lot. Like bending a ruler held at one end.

The CPU does ONE call:
```javascript
gl.uniform4fv(shader.uniforms["params"], [bendAmount, 0, 0, 0]);
```

---

## 3.8 The Outline Rendering System

Bartosz's articles have a distinctive **technical illustration** look. Each part has TWO sets of indices:
- Triangle indices — filled surface
- Line indices — edge geometry

Each edge is a thin quad expanded in **screen space** to a fixed pixel width:

```glsl
vec4 position = m_mvp * vec4(pos, 1.0);
position /= position.w;    // Perspective divide → screen coordinates

vec2 ss_normal = normalize(normal.xy);   // Screen-space perpendicular

// Expand by fixed pixel width
float width = line_arg.x;
position.x += width * line_arg.z * ss_normal.y * -perp_sign;
position.y += width * ss_normal.x * perp_sign;
position.z += line_arg.y;   // Depth offset (prevents z-fighting)
```

The draw order for every part:
1. **Outlines first** (darker color, `line_dim = 0.5`)
2. **Filled surface second** (on top)

This creates crisp, resolution-independent outlines.

---

## 3.9 The Dual-Canvas Compositing Trick

Bartosz uses **two separate canvases** per demo.

**Canvas 1: WebGL (shared, hidden)** — One `GLDrawer` for the entire page. Created but never added to the DOM.

**Canvas 2: 2D Canvas (one per demo, visible)** — Each `Drawer` has its own.

```javascript
this.repaint = function(dt) {
    let ctx = canvas.getContext("2d");          // Visible 2D canvas
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    gl.begin(width, height);                    // Set up shared WebGL canvas
    // ... draw all 3D parts ...
    let webglCanvas = gl.finish();              // Get the WebGL canvas element

    ctx.drawImage(webglCanvas, 0, 0, width, height); // Copy to 2D canvas

    // Now draw 2D overlays
    ctx.fillText("Barrel", x, y);               // Text labels
    ctx.feather(width, height, ...);             // Edge fade effect
};
```

> [!IMPORTANT]
> **Why two canvases?**
>
> 1. **One WebGL context** — WebGL contexts are expensive. 40 would be wasteful.
> 2. **2D overlays** — Text and arrows are trivial in Canvas 2D but complex in WebGL.
> 3. **Independent sizing** — The shared WebGL canvas resizes per-demo; results are copied.

---

## 3.10 The Visibility System

~40 demos on one page. Only visible ones render:

```javascript
function tick(timestamp) {
    let rect = canvas.getBoundingClientRect();
    let wh = window.innerHeight;

    // Is this demo visible in the viewport?
    if (!(rect.top > wh || rect.bottom < 0 ||
          rect.left > ww || rect.right < 0)) {
        self.repaint(dt);   // YES — render
    }
    // NO — skip entirely

    if (self.paused)
        prev_timestamp = undefined;    // Stop the loop
    else
        window.requestAnimationFrame(tick);  // Continue
}
```

Paused demos don't request frames at all. They only repaint on interaction via `request_repaint()`.

---

## 3.11 The Render Loop — Full Frame Lifecycle

```
1. requestAnimationFrame fires
           │
           ▼
2. tick() — is canvas visible?  ──[NO]──→ Skip. Done.
           │
          [YES]
           │
           ▼
3. Calculate dt (capped at 50ms)
           │
           ▼
4. repaint(dt)
   │
   ├── Update physics (sim[0] += dt, gear angles, etc.)
   │
   ├── Compute MVP: vp = projection × user_rotation
   │
   ├── gl.begin() — clear, enable depth test
   │
   ├── For EACH part:
   │   ├── part_mvp = vp × part_translation × part_rotation
   │   ├── Draw outlines (line shader, dark color)
   │   └── Draw surface (fill shader, part color)
   │
   ├── webglCanvas = gl.finish()
   │
   ├── ctx.drawImage(webglCanvas)  ← Copy 3D to 2D canvas
   │
   └── Draw 2D overlays (text, arrows, feather)
           │
           ▼
5. if (!paused) requestAnimationFrame(tick)  ← loop at 60fps
```

### Why It's Fast

The CPU per frame: compute a few matrices, set a few uniforms, issue draw commands. **< 1ms total.**

The GPU per frame: transform 189K vertices in parallel, rasterize, shade pixels. **< 5ms.**

No abstractions between JS and the GPU. Every `gl.*` call serves a direct, visible purpose.

```
┌─────────────────────────────────────────────┐
│  CPU: Orchestration (< 1ms)                 │
│  • Matrix math, uniform setting, draw calls │
└────────────────────┬────────────────────────┘
                     │ gl.drawElements()
┌────────────────────▼────────────────────────┐
│  GPU: Computation (< 5ms)                   │
│  • 189K vertex transforms (parallel)        │
│  • Deformations via shader math (parallel)  │
│  • Rasterization + pixel shading (parallel) │
└─────────────────────────────────────────────┘
```
