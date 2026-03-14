# WebGL 渲染系统技术列表

## 1. Scene / 数据结构层
- Scene Graph
- Entity / Component System
- Transform Tree
- Layer System
- Bounding Volume (AABB / OBB)
- Object Pool

作用：
管理对象、维护层级、传播 transform

---

## 2. 空间索引（Spatial Index）
- Quadtree
- R-tree
- KD-tree
- BVH (Bounding Volume Hierarchy)
- Uniform Grid
- Spatial Hash

用途：
- visible objects query
- hit testing
- collision detection

---

## 3. 可见性裁剪（Culling）
- Viewport Culling
- Frustum Culling
- Hierarchical Culling
- Occlusion Culling
- Back-face Culling

---

## 4. 几何处理（Geometry Processing）
- Path Tessellation
- Polygon Triangulation
- Stroke Expansion
- Bezier Flattening
- Geometry Simplification

说明：
vector graphics → triangles

---

## 5. GPU Draw 优化
- Draw Call Reduction
- Batching
- Instancing
- State Sorting
- Command Buffer

核心目标：
减少 draw calls

---

## 6. Buffer 管理
- Vertex Buffer (VBO)
- Index Buffer (IBO / EBO)
- Dynamic Buffer
- Buffer Pool
- Interleaved Buffer

优化：
减少 buffer upload

---

## 7. Texture 系统
- Texture Atlas
- Texture Array
- Mipmap
- Texture Cache
- Compressed Texture

用途：
减少 texture bind

---

## 8. 文字渲染系统
- Glyph Cache
- Glyph Atlas
- Text Layout Cache
- SDF Text
- MSDF Text

常见方案：
glyph → texture atlas

---

## 9. Tile / Chunk 系统
- Tile Rendering
- Chunk System
- Virtual Canvas
- Tile Cache

用途：
无限画布、大场景渲染

---

## 10. 局部更新（Incremental Rendering）
- Dirty Rectangle
- Damage Tracking
- Partial Redraw
- Region Merge

避免：
full redraw

---

## 11. LOD（Level of Detail）
- Vector Simplification
- Bounding Box Rendering
- Proxy Geometry
- Impostor Rendering

示例：
zoom out → simpler render

---

## 12. GPU Pipeline 优化
- Depth Test
- Early-Z
- Scissor Test
- Stencil Buffer
- Overdraw Reduction

---

## 13. Shader 优化
- Shader Reuse
- Uniform Buffer
- Shader Variant Cache
- Branch Reduction

---

## 14. GPU Memory 管理
- Texture Pool
- Buffer Pool
- Resource Lifetime Tracking
- Garbage Collection

避免：
GPU memory thrashing

---

## 15. GPU 高级技术
- GPU Instancing
- Multi Draw
- Transform Feedback
- Compute-like Processing (WebGL2)

---

# WebGL 渲染 Pipeline

scene graph  
↓  
spatial index  
↓  
viewport culling  
↓  
LOD simplification  
↓  
geometry tessellation  
↓  
batching / instancing  
↓  
texture atlas  
↓  
GPU draw  

---

# 无限画布（10万对象级）核心技术

scene graph  
spatial index  
viewport culling  
geometry batching  
texture atlas  
glyph cache  
tile rendering  
LOD