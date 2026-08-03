# Phase 1 & 2 Deep Dive: From a Physical Object to Browser-Ready Bytes

> A first-principles, beginner-friendly walkthrough of the entire journey from "I want to show a mechanical watch in a browser" to "the browser has the data it needs to draw one."

---

## Before We Start: What Problem Are We Solving?

Imagine you're holding a mechanical watch. It has hundreds of tiny parts — gears, springs, jewels, plates, screws. You want a person visiting your website to be able to **rotate**, **zoom into**, and **interact** with a perfect 3D replica of this watch.

The browser doesn't know what a "gear" is. The GPU (your graphics card) only understands one thing: **triangles**. Thousands of tiny triangles arranged in 3D space that, when put together, *look* like a gear or a spring or a jewel.

So our entire job in Phase 1 and Phase 2 is:

> **Turn a real-world object into a list of triangles, then package those triangles in the most efficient format possible for the browser.**

Let's go step by step.

---

## Phase 1 — Design & 3D Modeling

### 1.1 What Is a 3D Model, Really?

At the most fundamental level, a 3D model is just **three lists of numbers**.

#### List 1: Vertices (Points in Space)

A vertex is a point in 3D space, defined by three numbers: `(x, y, z)`.

```
Vertex 0: (0.0, 0.0, 0.0)    ← the origin
Vertex 1: (1.0, 0.0, 0.0)    ← one unit to the right
Vertex 2: (0.5, 1.0, 0.0)    ← halfway right, one unit up
```

If you plot these three points, they form a triangle. That's the simplest possible 3D model.

#### List 2: Indices (Which Points Form Triangles)

Indices tell the GPU: "connect vertex 0, vertex 1, and vertex 2 to make a triangle."

```
Triangle 0: [0, 1, 2]
```

Why use indices? Consider a cube. It has 8 corners but 12 triangles (2 per face × 6 faces). Without indices, you'd need to list 12 × 3 = 36 vertices, even though many are shared between faces. With indices, you list 8 vertices and 36 indices — the indices just *point* to existing vertices.

> [!NOTE]
> This is like the difference between copying a paragraph 10 times vs. writing it once and saying "repeat paragraph 1" 10 times. Indices are references, not copies.

#### List 3: Normals (Which Direction Each Surface Faces)

A normal is a vector that points *away* from a surface, perpendicular to it. Think of it as a tiny arrow sticking straight out of each point on the surface.

```
Vertex 0: position (0, 0, 0), normal (0, 0, 1)  ← surface faces toward the viewer
Vertex 1: position (1, 0, 0), normal (0, 0, 1)  ← same direction
```

Why do we need normals? **Lighting.** When light hits a surface head-on (light direction aligns with the normal), the surface looks bright. When light hits at a steep angle, it looks dim. Without normals, every surface would be the same shade — flat and lifeless.

```
Brightness = dot(light_direction, surface_normal)
           = how much the light "agrees" with the surface direction
```

Bartosz uses this exact formula in his fragment shader:
```glsl
c.rgb *= (0.75 + 0.25 * max(0.0, n_dir.z));
//        ^^^^   ^^^^
//       ambient  directional (z = toward camera)
```

This gives 75% base brightness plus up to 25% extra when the surface faces the camera. Simple, but effective.

### 1.2 How the Watch Parts Are Modeled

#### Step 1: Parametric CAD — Getting the Dimensions Right

A mechanical watch is an engineering instrument. Every dimension matters:

- If a gear has the wrong number of teeth, it won't mesh with its partner
- If a pivot hole is 0.1mm off, the wheel won't rotate freely
- If the mainspring length is wrong, the watch runs too fast or too slow

This is why the process starts in a **CAD (Computer-Aided Design)** program like Fusion 360 or SolidWorks. CAD tools let you define shapes using **constraints and parameters**:

```
Gear A:
  - pitch_diameter = 7.0313mm
  - teeth = 101
  - tooth_profile = cycloidal

Gear B (meshes with A):
  - pitch_diameter = 7.0313mm × (17/101) ≈ 1.183mm
  - teeth = 17
```

> [!IMPORTANT]
> In the actual watch.js code, these exact numbers appear:
> ```javascript
> gen_gear_teeth("w11", 7.0313, w11_n, w20_n, ...);  // w11_n = 101
> gen_gear_teeth("w20", 7.0313, w20_n, w11_n, ...);  // w20_n = 17
> ```
> The `7.0313` is the combined pitch diameter, and the function calculates each gear's radius as `d × n0 / (n0 + n1)`.

The CAD tool ensures that when Gear A rotates, its 101 teeth perfectly interlock with Gear B's 17 teeth. This mathematical precision is impossible to achieve by "eyeballing" in a sculpting tool.

#### Step 2: Blender — Making It Web-Ready

CAD models are designed for engineering precision, not for real-time rendering. They typically have problems:

**Problem 1: Too many polygons**

A CAD tool might represent a circular hole with 500 tiny straight edges to make it look perfectly round. On a 26mm watch movement, that level of detail is invisible in a browser. Blender's **decimation** tools can reduce this to 20-30 edges with no visible difference.

**Problem 2: Wrong face types**

CAD tools produce **quads** (4-sided faces) and **n-gons** (5+ sided faces). GPUs can only draw **triangles**. Blender's triangulation converts every face:

```
BEFORE (1 quad):          AFTER (2 triangles):
    A ——— B                  A ——— B
    |     |                  | \   |
    |     |       →          |  \  |
    |     |                  |   \ |
    D ——— C                  D ——— C

                          Triangle 1: A, B, C
                          Triangle 2: A, C, D
```

**Problem 3: No normals**

CAD models store mathematical surfaces (NURBS), not polygon normals. Blender must compute a normal for every vertex. For a smooth surface, normals are *averaged* across adjacent faces so lighting transitions smoothly. For a sharp edge (like the edge of a gear tooth), normals are *split* so each face has its own direction, creating a visible crease.

### 1.3 The Strategic Split: What to Model vs. What to Compute

This is one of the most clever decisions in Bartosz's pipeline. He asks for every part:

> "Is this shape **irregular** (hard to describe with math) or **regular** (easy to describe with math)?"

#### Irregular shapes → Model in Blender, export to .dat

These are parts whose shape is complex, organic, or asymmetric:

| Part | Why It's Modeled | Index Count |
|---|---|---|
| `Mainplate` | Complex shape with dozens of holes, bevels, and unique features | 28,308 |
| `Barrel_main` | Custom shape with internal teeth and hook | 7,020 |
| `Pallet_fork` | Asymmetric Y-shape with precise angles | 1,848 |
| `Balance_wheel` | Specific mass distribution pattern | 3,006 |
| `Crown` | Decorative knurling pattern | 1,200 |
| `Setting_lever_jumper` | Complex spring with multiple bends | 4,728 |

There are 70+ such parts in the `models` dictionary (lines 126-637 of watch.js).

#### Regular shapes → Generate mathematically in JavaScript

These are parts that follow mathematical rules:

| Part | Why It's Computed | Math Used |
|---|---|---|
| All gear teeth | Teeth are identical, evenly spaced around a circle | Cycloidal curves + trigonometric instancing |
| Balance spring (hairspring) | A precise spiral | Archimedean spiral equation |
| Coil springs | Helix wrapped around a cylinder | `sin(θ)`, `cos(θ)` |
| Mainspring ribbon | S-curve that changes shape every frame | Physics simulation + on-the-fly mesh generation |

**Why this matters for performance:**

Consider the barrel gear with 101 teeth. If modeled:
- 101 teeth × ~50 vertices/tooth × 6 floats × 4 bytes = **~120 KB** just for teeth
- Plus it's static — can't animate tooth engagement properly

If computed:
- 1 tooth profile × ~50 vertices = **~1.2 KB** stored once
- 101 instances = 101 × 2 floats (cos, sin) = **~800 bytes**
- Total: **~2 KB** — a 60× saving
- PLUS: The gear meshes perfectly because it's generated from the same math

> [!TIP]
> **A good rule of thumb:** If you can describe a shape with a formula, compute it. If you can only describe it with "it looks like this," model it.

---

## Phase 2 — The Custom Binary Export Pipeline

### 2.1 The Fundamental Problem: How Do You Send 3D Data to a Browser?

You have ~190,000 vertices and ~380,000 indices sitting in Blender. You need to get this data into a browser and onto the GPU. How?

Let's understand why the choice of file format is so critical by working through the numbers.

#### What the data looks like in memory

Each vertex has 6 numbers (3 position + 3 normal), each stored as a 32-bit float (4 bytes):

```
One vertex = 6 numbers × 4 bytes = 24 bytes

Example vertex for a corner of the mainplate:
  Position: x=12.34, y=-5.67, z=0.50
  Normal:   nx=0.00, ny=0.00, nz=1.00

In memory (hex): 
  42 45 70 A4  C0 B5 70 A4  3F 00 00 00  00 00 00 00  00 00 00 00  3F 80 00 00
  |-- x ---|  |-- y ---|  |-- z ---|  |-- nx --|  |-- ny --|  |-- nz --|
```

Each index is 1 number stored as a 32-bit unsigned integer (4 bytes):

```
One index = 4 bytes

Example: index 256914 → hex: 00 03 EB 92
```

#### Option A: Text format (.obj)

An OBJ file stores numbers as human-readable ASCII text:

```
v 12.340000 -5.670000 0.500000
vn 0.000000 0.000000 1.000000
f 1//1 2//2 3//3
```

**Problems:**
- The number `12.340000` is 9 characters = 9 bytes in text, but only 4 bytes as a float. Text is **~2-3× larger**.
- Add spaces, newlines, prefixes (`v`, `vn`, `f`), and format overhead: total file is **~5-10× larger** than binary.
- The browser must **parse** every character: `"12.340000"` → `parseFloat("12.340000")` → `12.34`. For 190,000 vertices × 6 numbers = 1.1 million `parseFloat` calls. This can take **hundreds of milliseconds**.

#### Option B: JSON-based format (.gltf)

glTF is the "JPEG of 3D" — widely used, well-supported. But it has overhead:

```json
{
  "accessors": [{
    "bufferView": 0,
    "componentType": 5126,
    "count": 189558,
    "type": "VEC3",
    "max": [15.2, 14.1, 3.8],
    "min": [-15.2, -14.1, -3.8]
  }],
  "bufferViews": [{
    "buffer": 0,
    "byteOffset": 0,
    "byteLength": 2274696,
    "target": 34962
  }]
}
```

Even in the binary `.glb` variant, the browser must:
1. Parse the JSON header
2. Resolve accessor → bufferView → buffer chain (indirection)
3. Construct typed arrays from byte offsets
4. Handle various component types, normalization flags, etc.

This adds **50-200ms** of processing on a mobile device.

#### Option C: Raw binary (.dat) — Bartosz's approach

The `.dat` file is **literally a memory dump**. No headers. No metadata. No format. Just bytes.

```
Byte 0-3:    First vertex's X coordinate (float32)
Byte 4-7:    First vertex's Y coordinate (float32)
Byte 8-11:   First vertex's Z coordinate (float32)
Byte 12-15:  First vertex's NX (float32)
Byte 16-19:  First vertex's NY (float32)
Byte 20-23:  First vertex's NZ (float32)
Byte 24-27:  Second vertex's X coordinate
...and so on for 189,558 vertices
```

No wasted bytes. No parsing. The browser does this:

```javascript
let vertexArray = new Float32Array(downloadedBuffer);
```

This single line creates a **view** over the downloaded bytes — it doesn't copy or parse anything. The `Float32Array` simply says: "interpret these bytes as 32-bit floats." It's essentially instant (< 1ms).

> [!NOTE]
> Think of it this way: a `.obj` file is like receiving a recipe written in English that you have to read and cook. A `.glb` file is like receiving a recipe with instructions for how to unpack the ingredients. A `.dat` file is like receiving the **finished dish** — you just serve it directly.

### 2.2 What the Export Script Actually Does

The export script runs inside Blender as a Python plugin. Here's the process broken down into intuitive steps.

#### Step 1: Initialize Two Empty Byte Streams

```python
all_vertices = bytearray()  # Will become watch_vertices.dat
all_indices = bytearray()   # Will become watch_indices.dat
manifest = {}               # Will become the JS lookup dictionary
```

Think of `all_vertices` as an empty conveyor belt where we'll place vertex data for every single part, one after another.

#### Step 2: Loop Through Every Object in the Scene

```python
vertex_cursor = 0   # Tracks our position in the vertex stream
index_cursor = 0    # Tracks our position in the index stream

for obj in bpy.context.scene.objects:
    if obj.type != 'MESH':
        continue
    
    mesh = obj.to_mesh()             # Get the triangulated mesh data
    mesh.calc_normals_split()        # Compute per-vertex normals
```

#### Step 3: Pack Each Part's Vertices

For each mesh, iterate every vertex and write 6 floats:

```python
    part_vertex_start = vertex_cursor
    
    for vertex in mesh.vertices:
        # Position
        all_vertices += struct.pack('<f', vertex.co.x)    # '<f' = little-endian float32
        all_vertices += struct.pack('<f', vertex.co.y)
        all_vertices += struct.pack('<f', vertex.co.z)
        # Normal
        all_vertices += struct.pack('<f', vertex.normal.x)
        all_vertices += struct.pack('<f', vertex.normal.y)
        all_vertices += struct.pack('<f', vertex.normal.z)
        
        vertex_cursor += 1
```

> [!IMPORTANT]
> **What is `struct.pack('<f', value)`?**
> 
> `struct.pack` converts a Python number into raw bytes.
> - `<` means little-endian (least significant byte first — how most CPUs store numbers)
> - `f` means 32-bit floating point (4 bytes)
> 
> So `struct.pack('<f', 12.34)` produces the 4 bytes `[0xA4, 0x70, 0x45, 0x41]`.
> 
> When the browser later wraps these bytes in `new Float32Array(buffer)`, JavaScript reads those exact 4 bytes and gets back `12.34`. No parsing needed — it's the same bytes, just interpreted.

#### Step 4: Pack Each Part's Indices (Adjusted for Atlas Position)

```python
    part_index_start = index_cursor
    
    for triangle in mesh.loop_triangles:
        for vertex_index in triangle.vertices:
            # CRITICAL: offset by part_vertex_start so indices are global
            global_index = part_vertex_start + vertex_index
            all_indices += struct.pack('<I', global_index)  # '<I' = uint32
            index_cursor += 1
```

> [!WARNING]
> **Why the offset matters:**
>
> In Blender, each mesh has local indices starting at 0. But since we're concatenating ALL meshes into one giant buffer, the indices need to be **global**.
>
> Example:
> - Part A has vertices 0-99. Its local index 5 stays as 5.
> - Part B has vertices 0-149. But in the atlas, Part B starts at vertex 100. So its local index 5 becomes **105**.
>
> Without this offset, Part B's triangles would accidentally reference Part A's vertices.

#### Step 5: Record the Part's Location in the Atlas

```python
    manifest[obj.name] = {
        "index_offset": part_index_start,
        "index_count": index_cursor - part_index_start,
    }
```

This records: "To draw the Pallet_fork, start reading from index #256,914 and draw 1,848 indices (= 616 triangles)."

#### Step 6: Also Export Edge Geometry (For Outlines)

Bartosz's articles have a distinctive **outlined illustration** style. This requires separate edge data. For each mesh, the script also identifies *hard edges* (edges between faces that face different directions) and exports them as additional indices:

```python
    line_index_start = index_cursor
    
    for edge in mesh.edges:
        if is_hard_edge(edge):
            # Export edge vertices with special normals encoding
            # (normal magnitude > 1.0 signals "this is an edge vertex")
            ...
            index_cursor += edge_indices_count
    
    manifest[obj.name]["line_index_offset"] = line_index_start
    manifest[obj.name]["line_index_count"] = index_cursor - line_index_start
```

This is why every entry in the `models` dictionary has FOUR numbers:

```javascript
"Pallet_fork": {
    "index_offset": 256914,     // Where triangle indices start
    "index_count": 1848,        // How many triangle indices
    "line_index_offset": 258762, // Where edge indices start
    "line_index_count": 1980    // How many edge indices
}
```

#### Step 7: Write to Disk

```python
with open('watch_vertices.dat', 'wb') as f:
    f.write(all_vertices)

with open('watch_indices.dat', 'wb') as f:
    f.write(all_indices)

# The manifest is pasted directly into watch.js
print(json.dumps(manifest, indent=4))
```

### 2.3 The Atlas Concept — Visualized

Imagine the vertex buffer as a long tape:

```
watch_vertices.dat:
┌─────────────┬────────────────┬──────────┬─────────────┬──────────────┬───
│ Arrow_curve │ Arrow          │ Auto_    │ Balance_    │ Balance_     │...
│ vertices    │ vertices       │ bridge   │ bridge      │ jewel        │
│ (600 tri-   │ (72 indices)   │ vertices │ vertices    │ vertices     │
│  angle idx) │                │          │             │              │
└─────────────┴────────────────┴──────────┴─────────────┴──────────────┴───
              ↑                           ↑
          index_offset               index_offset
          = 1254                     = 23352
```

And the index buffer similarly:

```
watch_indices.dat:
┌──────────────────┬────────────────┬──────────────────────┬───
│ Arrow_curve      │ Arrow_curve    │ Arrow                │...
│ triangle indices │ line indices   │ triangle indices     │
│ (count: 600)     │ (count: 654)  │ (count: 72)          │
└──────────────────┴────────────────┴──────────────────────┴───
```

To draw the Pallet_fork, the engine does:

```javascript
let part = models["Pallet_fork"];
gl.drawElements(
    gl.TRIANGLES,
    part.index_count,          // 1848 indices = 616 triangles
    gl.UNSIGNED_INT,
    part.index_offset * 4      // byte offset = 256914 × 4 = 1,027,656
);
```

That's ONE function call to draw an entire part. The GPU reads 1,848 indices from the buffer, looks up 616 × 3 vertices, and draws 616 triangles. The CPU does almost nothing.

### 2.4 What the Browser Receives — Summary

After the export pipeline runs, these files are placed on the web server:

| File | Size | Contains |
|---|---|---|
| `watch_vertices.dat` | 4,549,392 bytes (4.3 MB) | 189,558 vertices × 24 bytes each |
| `watch_indices.dat` | 1,513,200 bytes (1.4 MB) | 378,300 indices × 4 bytes each |
| `watch.js` (partial) | ~5 KB of the file | The `models = { ... }` dictionary with offsets |

**Total geometry payload: ~5.8 MB** — for an entire mechanical watch with 70+ individually addressable parts, complete with outline edge data.

For comparison, a single glTF export of equivalent complexity would typically be 8-15 MB and require significant parse time.

### 2.5 How the Browser Loads This Data

The loading code in watch.js (lines 826-840) is deceptively simple:

```javascript
// Step 1: Download the raw bytes
download_file("../models/watch_vertices.dat?v=1", function(buffer) {
    // Step 2: Tell WebGL "here's a vertex buffer"
    gl.bindBuffer(gl.ARRAY_BUFFER, vertex_buffer);
    
    // Step 3: Upload the entire file to the GPU, as-is
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(buffer), gl.STATIC_DRAW);
    
    // Step 4: Unbind (cleanup)
    gl.bindBuffer(gl.ARRAY_BUFFER, null);
    
    has_vertices = true;
    mark_ready();  // Check if both files are loaded
});
```

Let's unpack each line:

**`download_file(url, callback)`** — Uses `XMLHttpRequest` with `responseType = "arraybuffer"`. This tells the browser: "Don't try to decode this as text or JSON. Give me the raw bytes."

**`new Float32Array(buffer)`** — This does NOT copy the data. It creates a *typed array view* — a lens that says "read these bytes as 32-bit floats." The underlying memory is shared.

**`gl.bufferData(..., gl.STATIC_DRAW)`** — This is the critical call. It copies the data from JavaScript's memory (RAM) to the GPU's memory (VRAM). After this, the data lives on the graphics card and the CPU never needs to touch it again.

**`gl.STATIC_DRAW`** — A hint to the GPU driver: "this data will be written once and read many times." The driver can place it in the fastest memory available.

> [!TIP]
> **The entire pipeline in one sentence:**
>
> Blender dumps raw floats → the browser downloads raw bytes → `Float32Array` interprets them without parsing → `gl.bufferData` ships them to the GPU → done.
>
> Zero conversions. Zero parsing. Zero allocations. That's why it's fast.

### 2.6 The `mark_ready()` Synchronization Pattern

Notice that the vertex file and index file are downloaded in parallel, and there's also procedural geometry being generated (`gen_basic_geometry()`). The engine needs ALL three to be ready before rendering:

```javascript
let has_vertices = false;
let has_indicies = false;
let has_basic = false;

function mark_ready() {
    if (has_vertices && has_indicies && has_basic) {
        ready_callback();   // Tell all Drawer instances: "you can paint now"
    }
}
```

This is a simple **barrier pattern** — all three tasks run independently, and rendering starts only when the last one completes. The `ready_callback` then triggers the first repaint of every interactive demo on the page.

---

## Putting It All Together: The Mental Model

```
REAL WORLD                    DIGITAL WORLD                 BROWSER
━━━━━━━━━━                    ━━━━━━━━━━━━━                 ━━━━━━━
                              
Physical       ──CAD──→    Parametric        ──Export──→   Dense mesh
watch parts               model with                      (.step/.iges)
                          exact dimensions                 
                                                              │
                                                         Blender
                                                              │
                                                              ▼
                                                        Optimized mesh
                                                        (triangulated,
                                                         decimated,
                                                         normals computed)
                                                              │
                                                    Python export script
                                                              │
                                              ┌───────────────┼───────────────┐
                                              ▼               ▼               ▼
                                        vertices.dat    indices.dat     JS manifest
                                        (raw float32)   (raw uint32)    (offsets)
                                              │               │               │
                                              └───────┬───────┘               │
                                                      ▼                       ▼
                                              XMLHttpRequest            watch.js
                                              (arraybuffer)             models = {...}
                                                      │
                                                      ▼
                                              new Float32Array()
                                              new Uint32Array()
                                                      │
                                                      ▼
                                              gl.bufferData()
                                              ─── to GPU VRAM ───
                                                      │
                                                      ▼
                                              gl.drawElements()
                                              ─── pixels on screen ───
```

Every arrow represents a step where data could be slowed down, bloated, or lost. Bartosz's genius is in making every arrow as thin and direct as possible — no unnecessary transformations, no intermediate representations, no runtime parsing. The data flows from Blender's memory to the GPU's memory with the minimum possible number of operations.
