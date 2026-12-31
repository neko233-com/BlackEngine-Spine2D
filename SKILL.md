---
name: blackengine-spine2d
description: Work on the independent Wang Spine2D runtime, pure pose, animation, CPU surfaces, and GPU data protocol.
---

Use the official Wang 1.0.11 compiler, CWANG=0. Package entry is `src/Spine.wang`; use the adjacent Wang and BlackEngine >=0.5.0 declarations. Consumer aliases are PascalCase and installed Git source must use an exact checked commit and generated lock. Never substitute an old compiler.

- Prefer one independent `Rig` per character; parse with ParseJson/ParseSkel, advance integer fixed steps, read only current valid surface range. Use UpdateGpu only with its explicit readiness and host capability checks; CPU fallback remains separate.
- The runtime does not own host texture/graphics context, files, or clocks. Do not claim actual GPU/device or reference parity from pure data tests.
- Preserve the signed four-channel tint packing and golden pixel tests in the private software rasterizer. Limit the scalar-call arity; do not add hidden allocations.
- Verify changed scope with strict ownership and actual Source, WBC, native test modes; the independent synthetic inventory is Spine14, Runtime7, Gpu4, SharedPose3, CpuSurfacePacket3. Optional third-party fixtures and physical devices require explicit approval.

- Optional v1.1.1 shared pose page: use `SharedPosePageNew` then synchronous `Append` immediately after each actor's successful current `UpdateGpu`, then one `Finish`. Exact complete finite static numerical layout comparison (not cross-actor revision); detached poses at row-aligned texel offsets, explicit actor-order fallback markers. Geometry sharing never implies atlas/material binding or draw merging. No default integration/device/WebGL2/FPS claim. New actual3 each Source/WBC/native plus exact unchanged25 each; see docs/GPU.md.

- Optional v1.1.2 CPU Surface packet: `CpuSurfaceBatchNew`, then `Append` current successful CPU-sampled Rig (ready GPU refused), then one sealed `Finish`. Exact existing weighted/deformed/clipped surfaces in actor/order, flat detached XYUV and global indices, full slot/page/blend/RGB/dark/opacity metadata and empty actor ranges. Validate capacities/extent before writes; signed transforms, UV retained. No rendering/GPU/texture merge/default allocation or FPS claim. New actual3 + prior28 each three modes; docs/GPU.md.
