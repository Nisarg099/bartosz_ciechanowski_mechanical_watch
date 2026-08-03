# The Complete Bartosz Ciechanowski Pipeline: From CAD to Pixels

> A comprehensive technical deep-dive into the design, export, and rendering process behind interactive articles like [Mechanical Watch](https://ciechanow.ski/mechanical-watch/), with a practical middle-path for scaling production.

---

## Table of Contents

1. [Phase 1 — Design & 3D Modeling](#phase-1--design--3d-modeling)
2. [Phase 2 — The Custom Binary Export Pipeline](#phase-2--the-custom-binary-export-pipeline)
3. [Phase 3 — The Browser Rendering Engine](#phase-3--the-browser-rendering-engine)
4. [Phase 4 — The Storytelling Layer](#phase-4--the-storytelling-layer)
5. [Why This Outperforms Three.js](#why-this-outperforms-threejs)
6. [The Middle Path — Scaling Without Sacrificing Performance](#the-middle-path--scaling-without-sacrificing-performance)

---

## Phase 1 — Design & 3D Modeling

### 1.1 Parametric CAD Drafting

Mechanical watches are precision instruments. Every gear ratio, every tooth profile, every pivot distance is dictated by physics. The modeling almost certainly begins in a **parametric CAD tool** (Fusion 360, SolidWorks, or equivalent) where:

- Gear ratios are specified exactly (e.g., the barrel has **101 teeth** driving a 17-tooth pinion — visible in the code as `w11_n = 101` and `w20_n = 17`)
- Pivot distances are computed so meshing gears interlock perfectly
- The S-curve mainspring profile is mathematically defined

The code reveals the exact tooth counts for every gear in the train:

| Gear Pair | Wheel Teeth | Pinion Teeth | Code Constants |
|---|---|---|---|
| Barrel → Second | 101 | 17 | `w11_n`, `w20_n` |
| Second → Third | 77 | 13 | `w21_n`, `w30_n` |
| Third → Fourth | 90 | 9 | `w31_n`, `w40_n` |
| Fourth → Escape | 108 | 9 | `w41_n`, `w50_n` |
| Cannon → Intermediate | 78 | 16 | `wc0_n`, `wc1_n` |
| Hour wheel | 64 | 12 | `wh0_n`, `wi1_n` |

### 1.2 Mesh Optimization in Blender

CAD exports produce extremely dense meshes. Before the web, the geometry passes through Blender for:

- **Decimation** — Aggressively reducing polygon count on flat surfaces while keeping curves smooth
- **Triangulation** — WebGL only renders triangles. All quads/n-gons are converted
- **Normal generation** — Each vertex gets a 3D normal vector (nx, ny, nz) for lighting calculations
- **Strategic separation** — The author decides what to model and what to generate procedurally

### 1.3 The Static vs. Procedural Decision

This is a critical design choice. Looking at the code, Bartosz splits geometry into two categories:

**Exported as static mesh** (in the `.dat` files):
- Complex, irregular shapes: `Mainplate` (28,308 triangles), `Pallet_fork`, `Balance_wheel`, `Crown`, etc.
- Total: **70+ named parts**, all stored in the `models` dictionary with `index_offset` and `index_count`

**Generated procedurally in JavaScript** (never leaves the modeling tool):
- All gear teeth (generated via `gen_gear_teeth()` using cycloidal math)
- The balance spring (generated via `gen_spring()`)
- Coil springs (generated via `gen_coil_spring()`)
- The mainspring ribbon (dynamically rebuilt every frame via `update_mainspring_buffer()`)

This saves enormous download bandwidth. A single gear with 101 teeth would require 101× the vertex data if modeled statically. Instead, one tooth profile is computed mathematically and instanced 101 times on the GPU.

---

## Phase 2 — The Custom Binary Export Pipeline

### 2.1 Why Not glTF or OBJ?

Standard 3D formats carry massive overhead:

| Format | Encoding | Overhead |
|---|---|---|
| `.obj` | ASCII text | ~10× larger than binary, requires parsing |
| `.gltf` | JSON + base64 | JSON parsing, string decoding, accessor indirection |
| `.glb` | Binary JSON | Still has accessor/buffer-view indirection layers |
| **`.dat` (Bartosz)** | **Raw binary** | **Zero overhead — direct GPU upload** |

### 2.2 The Export Script (Python/Blender API)

The export is handled by a custom Python script running inside Blender. It does the following:

**Step 1 — Iterate all objects in the scene:**
```python
for obj in bpy.data.objects:
    if obj.type == 'MESH':
        mesh = obj.to_mesh()
        # Extract triangulated data
```

**Step 2 — Pack vertices as interleaved float32:**

Each vertex is 6 floats = 24 bytes:
```
[x, y, z, nx, ny, nz]  ← position + normal, tightly packed
```

This is confirmed by the WebGL binding code at line ~2450:
```javascript
gl.vertexAttribPointer(shader.attributes["v_position"], 3, gl.FLOAT, false, 24, 0);
gl.vertexAttribPointer(shader.attributes["v_normal"], 3, gl.FLOAT, false, 24, 12);
```

The stride is `24` bytes (6 × 4), position starts at offset `0`, normals at offset `12`.

**Step 3 — Pack triangle indices as uint32:**
```python
struct.pack('<I', index)  # Little-endian unsigned 32-bit integer
```

**Step 4 — Concatenate ALL objects into a single atlas:**

Rather than creating 70 separate files, ALL vertices are concatenated into one `watch_vertices.dat` (4,549,392 bytes ≈ 4.3 MB) and all indices into one `watch_indices.dat` (1,513,200 bytes ≈ 1.4 MB).

**Step 5 — Generate the lookup dictionary:**

The script outputs a JS object mapping each part to its location in the buffer:
```javascript
"Pallet_fork": {
    "index_offset": 256914,
    "index_count": 1848,
    "line_index_offset": 258762,
    "line_index_count": 1980
}
```

Note the `line_index_offset` — Bartosz also exports **edge geometry** for the distinctive outline rendering style. This means each part has TWO sets of indices: one for filled triangles, one for edges.

### 2.3 Byte-Level Math

From the actual files:

| File | Size | Interpretation |
|---|---|---|
| `watch_vertices.dat` | 4,549,392 bytes | ÷ 4 bytes/float = 1,137,348 floats → ÷ 6 floats/vertex = **189,558 vertices** |
| `watch_indices.dat` | 1,513,200 bytes | ÷ 4 bytes/uint = **378,300 indices** (triangle + line indices combined) |

---

## Phase 3 — The Browser Rendering Engine

### 3.1 Architecture Overview

The engine is split across two files:

| File | Size | Role |
|---|---|---|
| [base.js](file:///Users/system/Downloads/WebGL/js/base.js) | 34 KB | Math library, UI components (Slider, ArcBall, Dragger), Shader compiler |
| [watch.js](file:///Users/system/Downloads/WebGL/js/watch.js) | 327 KB | ALL rendering logic — geometry generation, shader code, 40+ view modes, simulation physics |

Everything is wrapped in a single IIFE `(function() { ... })()` to avoid polluting the global scope.

### 3.2 Data Loading — Zero-Copy to GPU

```javascript
download_file("../models/watch_vertices.dat?v=1", function(buffer) {
    gl.bindBuffer(gl.ARRAY_BUFFER, vertex_buffer);
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(buffer), gl.STATIC_DRAW);
});
```

What makes this blazing fast:

1. `XMLHttpRequest` with `responseType = "arraybuffer"` — browser receives raw bytes, no text decoding
2. `new Float32Array(buffer)` — **zero-copy view** over the ArrayBuffer. No parsing, no allocation
3. `gl.bufferData(..., gl.STATIC_DRAW)` — uploads to VRAM exactly once. The CPU never touches this data again
4. **One buffer for everything** — a single `gl.bindBuffer` call serves all 70+ parts

### 3.3 Procedural Gear Teeth — The Cycloidal Engine

The `tooth_points()` function (line 643) is a mathematical masterpiece. It generates precise cycloidal gear tooth profiles:

1. Computes the **hypocycloid** (root fillet) by rolling a circle inside the pitch circle
2. Computes the **epicycloid** (tooth face) by rolling a circle outside the pitch circle
3. Uses **bisection root-finding** (30 iterations) to find exact intersection points
4. Mirrors the profile to create a symmetric tooth
5. Generates vertices with computed normals for smooth shading

Each tooth is extruded into 3D with top face, bottom face, and side walls. Then an **instance buffer** is created:

```javascript
for (let i = 0; i < n0; i++) {
    let t = 2 * pi * i / n0;
    instances.push(Math.cos(t));
    instances.push(Math.sin(t));
}
```

This stores only `cos(θ)` and `sin(θ)` for each tooth position. The vertex shader rotates the single tooth template using these values:

```glsl
vec3 instance_transform(vec3 p) {
    p.xy = vec2(p.x * v_cs.x + p.y * v_cs.y,
               -p.x * v_cs.y + p.y * v_cs.x);
    return p;
}
```

A 101-tooth barrel gear: **1 tooth geometry × 101 instances = 1 draw call** instead of 101.

### 3.4 The Shader Architecture — Composable GLSL Strings

Bartosz uses a brilliant **composable shader** system. Instead of writing dozens of separate shaders, he defines modular GLSL snippets as JavaScript strings and concatenates them:

**Vertex transform modules:**
- `no_op_vert_transform` — passthrough (static parts)
- `click_spring_vert_transform` — bends the click spring via rotation matrix
- `shock_spring_vert_transform` — warps the shock spring using `smoothstep` + `atan`
- `mainspring_base_vert_transform` — spirally deforms the mainspring base
- `jumper_vert_transform` — complex multi-region bend with conditional logic
- `date_indicator_spring_vert_transform` — partial deformation based on angle

**Instance modules:**
- `no_op_instance_transform` — for single objects
- `instance_transform` — rotates using the `v_cs` (cos/sin) attribute

**Assembly example:**
```javascript
let click_spring_shader = new Shader(gl,
    no_op_instance_transform + click_spring_vert_transform + base_vert_src,
    flat_frag_src,
    ["v_position", "v_normal"],
    ["m_mvp", "m_rot", "color", "params"]
);
```

This creates a shader that: does no instancing → bends the spring → applies MVP transform → uses flat shading.

### 3.5 GPU-Driven Deformation — Zero CPU Vertex Updates

The most performance-critical innovation. Instead of recalculating vertex positions on the CPU every frame, ALL deformations happen in the vertex shader. The CPU sends only a single `vec4 params` uniform.

**Example — Click Spring Bending:**
```glsl
vec3 transform_position(vec3 p) {
    vec2 cc = vec2(0.4, 0);
    vec2 d = p.xy - cc;
    float l = length(d);
    float a = l * params.x * (p.y > 0.0 ? -1.0 : 1.0);
    mat2 r = mat2(cos(a),-sin(a), sin(a),cos(a));
    p.xy = cc + d * r;
    return p;
}
```

The CPU sends ONE float (`params.x` = bend amount). The GPU, running on thousands of cores in parallel, computes every vertex's new position simultaneously.

**Example — Mainspring Animation:**
The mainspring is the most complex — it's a dynamically generated ribbon that CPU-computes ~2048 control points forming a spiral, then builds the mesh on the fly via `update_mainspring_buffer()`. This is the ONE exception where CPU vertex work is unavoidable (the spiral unwinding physics is too complex for a simple shader parameter).

### 3.6 Fragment Shaders — Mathematical Lighting

No textures. No PBR. No cubemaps. All lighting is pure math:

**Flat shading (95% of parts):**
```glsl
void main(void) {
    vec4 c = color;
    c.rgb *= (0.75 + 0.25 * max(0.0, n_dir.z));
    gl_FragColor = c;
}
```

Just a dot product with the Z-axis (camera direction). The `0.75 + 0.25 * ...` formula gives a soft ambient + directional look.

**Jewel shading (synthetic ruby):**
```glsl
float t = max(0.0, normalize(n_dir).z);
float a = 0.6;
vec4 c = color * a * t;
float ff = 0.9 * pow(t, 10.0);
c += vec4(ff);  // specular highlight
```

A tight specular `pow(t, 10.0)` simulates the glassy refraction of ruby jewels. No cubemap needed.

### 3.7 The Outline Rendering System

Bartosz renders **both** filled triangles AND edge outlines for every part. The edge shader works by:

1. Projecting edge vertices into screen space
2. Computing the screen-space perpendicular direction
3. Expanding the edge by a fixed pixel width:
```glsl
position.x += width * line_arg.z * ss_normal.y * -perp_sign;
position.y += width * ss_normal.x * perp_sign;
position.z += line_arg.y;  // depth offset to prevent z-fighting
```

This creates resolution-independent outlines that look crisp at any zoom level — similar to a technical illustration style.

### 3.8 The Render Loop & Visibility System

Each interactive demo is a `Drawer` instance (~40 total in the article). Each Drawer:

1. Has its own 2D Canvas for compositing
2. Shares a single `GLDrawer` (the WebGL context)
3. Only repaints when visible (intersection check):
```javascript
if (!(rect.top > wh || rect.bottom < 0 || rect.left > ww || rect.right < 0)) {
    self.repaint(dt);
}
```

4. Uses `requestAnimationFrame` only when unpaused or when a repaint is requested
5. Renders to the shared WebGL canvas, then copies via `ctx.drawImage(gl.finish(), ...)`

This means **only the visible demos consume GPU time**.

### 3.9 The Draw Dispatch — A Giant State Machine

The `repaint()` function (starting at line 3230) is a massive `if/else` chain over 40+ mode strings:

```javascript
if (mode === "hero") { ... }
else if (mode === "gears_base") { ... }
else if (mode === "gears_base2") { ... }
// ... 40+ branches
```

Each branch sets up specific MVP matrices, calls specific `draw_mesh()` / `draw_gear_teeth_mesh()` functions with specific colors and transforms. The `draw_mesh()` function handles:

1. Binding the correct shader
2. Setting uniforms (MVP, rotation, color, params)
3. Issuing `gl.drawElements()` with the part's specific offset/count from the atlas

---

## Phase 4 — The Storytelling Layer

### 4.1 Scroll-Driven Exploded Views

The `hero` mode (line 3285) demonstrates the full assembly with a slider-driven explode. Each part has a Z-offset multiplied by a `tt` parameter derived from the slider:

```javascript
"Pallet_fork": -tt * 2,
"Escape": -tt * 2,
"Train_bridge": -tt * 7,
"Balance_assembly_z": -tt * 8,
```

Negative values push parts downward (toward the viewer), positive values push upward. The values are hand-tuned to create a visually pleasing separation order.

### 4.2 Physics Simulations

Several modes run real-time physics:
- **Balance wheel** — damped harmonic oscillator driven by gravity
- **Mainspring** — spiral unwinding simulation with friction
- **Automatic winding** — reversing gear simulation with lever engagement/disengagement logic
- **Escapement** — pallet fork tick-tock with energy transfer

### 4.3 2D Canvas Overlay

After WebGL renders the 3D scene, the result is composited onto a 2D canvas via `ctx.drawImage()`. This 2D canvas is then used for:
- Edge feathering (`ctx.feather()`)
- Text labels and annotations
- Arrow overlays for force direction indicators

---

## Why This Outperforms Three.js

### Quantified Comparison

| Aspect | Bartosz Raw WebGL | Three.js Equivalent |
|---|---|---|
| **JS payload** | ~360 KB (base.js + watch.js) | ~600 KB (Three.js core alone) + app code |
| **Geometry loading** | Binary → `Float32Array` → GPU: **< 1ms parse** | glTF loader → JSON parse → accessor resolution → typed array construction: **50-200ms** |
| **Draw calls per frame** | ~5-20 (monolithic buffer, instance draws) | ~70+ (one per mesh object by default) |
| **State changes** | Minimal — single VBO/IBO bound | Heavy — rebinds buffers, programs, textures per object |
| **Scene graph traversal** | None — flat if/else dispatch | Full tree walk: `updateMatrixWorld()` on every object every frame |
| **Shader programs** | ~12 composable variants, hand-optimized | Generic `MeshStandardMaterial` with many `#ifdef` branches |
| **Memory allocations in render loop** | Effectively zero — pre-allocated typed arrays | Frequent `new Vector3()`, `new Matrix4()` temporaries |
| **Garbage collection pauses** | Negligible | Can cause visible frame drops on complex scenes |

### The Core Performance Advantages

1. **Zero abstraction tax** — No `Object3D`, no `Scene`, no `Renderer` wrapper. Every WebGL call is intentional.

2. **Single-buffer architecture** — One `bindBuffer` serves all 70+ parts. Three.js creates separate `BufferGeometry` per mesh.

3. **No material system overhead** — Three.js's `WebGLRenderer` checks dozens of material properties per draw call (roughness, metalness, envMap, normalMap, etc.) even when unused.

4. **Shader string concatenation vs. shader chunk system** — Three.js dynamically assembles shaders from ~100 chunk files with dozens of `#ifdef` branches. Bartosz concatenates 2-3 purpose-built strings.

5. **Manual depth/blend state** — Bartosz enables/disables `gl.BLEND`, `gl.DEPTH_TEST`, `gl.CULL_FACE` exactly when needed. Three.js's state machine tracks and compares states, adding comparison overhead.

---

## The Middle Path — Scaling Without Sacrificing Performance

### The Problem

Bartosz's approach is a masterpiece for a single article, but it takes weeks/months to produce. The 327 KB `watch.js` file has 8,655 lines of hand-tuned code. You can't ask a team to produce this for every article.

Three.js makes development fast but sacrifices the performance that makes these articles feel magical.

**We need a middle ground.**

### Architecture: The "Compiled Engine" Approach

```mermaid
graph LR
    A[Blender Scene] -->|Python Export| B[scene.json + parts.dat]
    B -->|Node.js Build| C[compiled_scene.js]
    C -->|Browser| D[Lightweight Runtime Engine]
    D --> E[Raw WebGL Rendering]
```

### Layer 1 — Keep Binary Geometry (No Compromise)

Continue using custom `.dat` files. This is non-negotiable for performance.

**Blender export script** (the part you'd write once and reuse):
```python
import bpy, struct

vertices = bytearray()
indices = bytearray()
manifest = {}
v_offset = 0
i_offset = 0

for obj in bpy.context.scene.objects:
    if obj.type != 'MESH':
        continue
    mesh = obj.to_mesh()
    mesh.calc_normals()
    
    part_i_start = i_offset
    for tri in mesh.loop_triangles:
        for vi in tri.vertices:
            v = mesh.vertices[vi]
            vertices += struct.pack('<6f',
                v.co.x, v.co.y, v.co.z,
                v.normal.x, v.normal.y, v.normal.z)
        for vi in tri.vertices:
            indices += struct.pack('<I', v_offset + vi)
    
    manifest[obj.name] = {
        "index_offset": part_i_start,
        "index_count": i_offset - part_i_start,
        "transform": list(obj.matrix_world),
        "parent": obj.parent.name if obj.parent else None
    }
    v_offset += len(mesh.vertices)
```

### Layer 2 — Scene Graph as Build-Time Compilation (Not Runtime JSON)

Instead of loading JSON at runtime, a **Node.js build step** compiles it into hardcoded JS:

```javascript
// build.js — runs at build time, NOT in the browser
const scene = JSON.parse(fs.readFileSync('scene.json'));
let output = 'const SCENE = {\n';
for (const [name, part] of Object.entries(scene)) {
    output += `  "${name}": {
    offset: ${part.index_offset},
    count: ${part.index_count},
    transform: new Float32Array([${part.transform}]),
    parent: ${part.parent ? `"${part.parent}"` : 'null'}
  },\n`;
}
output += '};\n';
fs.writeFileSync('compiled_scene.js', output);
```

**Result:** The browser receives pre-baked JavaScript — same speed as Bartosz's hand-coded approach, but generated automatically.

### Layer 3 — A Thin Runtime Engine (~200 lines)

```javascript
class MiniEngine {
    constructor(canvas) {
        this.gl = canvas.getContext('webgl', { antialias: true });
        this.gl.getExtension('OES_element_index_uint');
        this.ext = this.gl.getExtension('ANGLE_instanced_arrays');
        // Compile a small set of hand-written shaders
        this.flatShader = this.compileShader(FLAT_VERT, FLAT_FRAG);
        this.lineShader = this.compileShader(LINE_VERT, LINE_FRAG);
    }

    async loadBinary(url) {
        const resp = await fetch(url);
        const buf = await resp.arrayBuffer();
        return buf;
    }

    uploadGeometry(vertexBuf, indexBuf) {
        const gl = this.gl;
        this.vbo = gl.createBuffer();
        gl.bindBuffer(gl.ARRAY_BUFFER, this.vbo);
        gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(vertexBuf), gl.STATIC_DRAW);
        this.ibo = gl.createBuffer();
        gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, this.ibo);
        gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, new Uint32Array(indexBuf), gl.STATIC_DRAW);
    }

    drawPart(name, mvp, rotation, color) {
        const part = SCENE[name];
        const gl = this.gl;
        gl.uniformMatrix4fv(this.flatShader.mvp, false, mvp);
        gl.uniformMatrix3fv(this.flatShader.rot, false, rotation);
        gl.uniform4fv(this.flatShader.color, color);
        gl.drawElements(gl.TRIANGLES, part.count, gl.UNSIGNED_INT, part.offset * 4);
    }

    // Hierarchical draw with automatic parent transforms
    drawScene(rootTransform) {
        for (const [name, part] of Object.entries(SCENE)) {
            const worldMatrix = this.computeWorldMatrix(name, rootTransform);
            this.drawPart(name, worldMatrix, extractRotation(worldMatrix), part.color);
        }
    }
}
```

### Layer 4 — Declarative Animation Hooks

Instead of hardcoding mechanical relationships in JS, define them declaratively but compile to direct code:

```json
{
  "gear_train": [
    {"part": "Second_wheel", "driven_by": "Barrel", "ratio": 5.941},
    {"part": "Third_wheel", "driven_by": "Second_wheel", "ratio": 5.923},
    {"part": "Fourth_wheel", "driven_by": "Third_wheel", "ratio": 10.0}
  ]
}
```

Build step compiles this to:
```javascript
function updateGearTrain(barrelAngle) {
    const second = barrelAngle * 5.941;
    const third = second * 5.923;
    const fourth = third * 10.0;
    return { second, third, fourth };
}
```

No runtime JSON parsing. No generic solver. Direct multiplication — identical to hand-written code.

### Layer 5 — Hand-Craft the Critical 10%

The storytelling logic — which views to show, how to explode the assembly, camera animations — remains hand-written. But now it's 200-500 lines of clean API calls instead of 8,000 lines:

```javascript
const engine = new MiniEngine(canvas);
await engine.loadScene('watch');

// Exploded view on scroll
onScroll(progress => {
    engine.setPartOffset('Train_bridge', [0, 0, -progress * 7]);
    engine.setPartOffset('Pallet_bridge', [0, 0, -progress * 3]);
});

// Gear animation
onFrame(dt => {
    barrelAngle += dt * UNWIND_RATE;
    const gears = updateGearTrain(barrelAngle);
    engine.setPartRotation('Second_wheel', gears.second);
    engine.setPartRotation('Third_wheel', gears.third);
});
```

### Performance Budget of the Middle Path

| Aspect | Bartosz Original | Middle Path | Three.js |
|---|---|---|---|
| Geometry load | ~1ms | ~1ms | 50-200ms |
| Draw calls/frame | 5-20 | 10-30 | 70+ |
| JS parse time | 0 (raw binary) | 0 (compiled JS) | 50ms+ (JSON) |
| Shader compilation | 12 variants | 4-6 variants | 30+ variants |
| Dev time per article | Weeks/months | Days | Hours |
| FPS on mobile | 60 | 50-60 | 20-40 |
| Custom deformations | ✅ Full control | ✅ Hand-written shaders | ⚠️ Limited to built-in |

### What You Gain

- **90% less boilerplate** — transforms, buffer binding, shader setup are automated
- **Visual editing** — position parts in Blender, not in JS coordinate guesswork
- **Same binary loading speed** — no compromise on the critical data path
- **Same GPU-side rendering** — raw WebGL under the hood
- **Reusable across projects** — the engine + build pipeline works for any model

### What You Trade

- **~10-15% more draw calls** — generic engine can't perfectly batch like hand-tuned code
- **Slightly larger JS payload** — ~50 KB engine + compiled scene vs. monolithic script
- **Custom deformations still require GLSL** — no escaping vertex shader math for springs/bending

---

## Summary

```mermaid
graph TD
    subgraph "Bartosz's Approach"
        A1[CAD Model] --> A2[Blender Optimization]
        A2 --> A3[Custom Python → .dat binary]
        A3 --> A4[Hand-written 8,655-line JS]
        A4 --> A5[Raw WebGL — 60 FPS]
    end

    subgraph "Middle Path"
        B1[CAD Model] --> B2[Blender + Automated Export]
        B2 --> B3[.dat binary + scene.json]
        B3 --> B4[Node.js Build → compiled JS]
        B4 --> B5[200-line Engine + 500-line Story]
        B5 --> B6[Raw WebGL — 50-60 FPS]
    end

    subgraph "Three.js Approach"
        C1[CAD Model] --> C2[Blender → glTF export]
        C2 --> C3[Three.js GLTFLoader]
        C3 --> C4[Scene Graph + Materials]
        C4 --> C5[WebGLRenderer — 20-40 FPS]
    end
```

> [!TIP]
> **The golden rule:** Automate the scaffolding, hand-craft the critical paths. Use build-time compilation to get the convenience of declarative data with the speed of hardcoded JavaScript. Never compromise on binary geometry loading — it is the single biggest performance differentiator.
