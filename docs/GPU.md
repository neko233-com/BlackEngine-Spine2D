# GPU 实时蒙皮数据约定

骨骼动画、约束、物理、口型和当前插槽的选择在 Wang 中按固定步求解。稳定布局的渲染顶点在顶点着色器中变换。用于路径约束的控制点仍由 CPU 求解。库不创建窗口、GPU 上下文或文件。宿主可以在 UI 和世界空间使用相同的局部骨架数据。

## 宿主提交

1. 调用 `rig.UpdateGpu(ticks)` 一次。失败时读取 `rig.error`。若 `gpu.ready` 为假，则提交当前 CPU 网格，不沿用上一帧的 GPU 数据。
2. 每个实例独立维护一份静态缓冲缓存。首次提交或 `revision` 改变时上传顶点、权重和索引。实例切换时重建绑定，不能仅比较两个实例的 revision 数值。换装、序列区域变化、隐藏附件或绘制顺序变化会使布局失效。
3. 每次提交只需更新 `palette`。插槽透明度和双色着色无需重新生成几何。贴图单元按 `runs` 切换。只合并绘制顺序中相邻且同页同混合模式的三角形。
4. `SkinningGLSL()` 提供 GLSL 1.20 顶点函数和属性声明。宿主将 `skin()` 返回的 XY 乘以场景或 UI 的矩阵。局部坐标 Y 向上，纹理 V 向下。宿主负责深度、遮挡、预乘透明度和混合状态。
5. 设备资源由宿主释放。每次帧更新会复用数组，异步提交必须在下一次更新前复制或上传。

| 数据 | 布局 |
|---|---|
| `vertices` | 每顶点 8 个 float。第一个 vec4 是权重起点、个数、U、V。第二个是着色纹素起点、变形纹素起点（无变形时为 -1）、顶点序号和保留字段。 |
| `weights` | 静态 RGBA32F，宽 256，高 `weight_rows`，最近邻。每个影响保存局部 X、Y、骨骼序号和权重。 |
| `palette` | 动态 RGBA32F，宽 256，高 `palette_rows`，最近邻。每骨两纹素分别为 (a,b,tx,0) 与 (c,d,ty,0)。每插槽两纹素为浅色 RGBA 和深色 RGB。变形区逐影响保存 XY 偏移。 |
| `texel` | uniform vec4，前两项是权重纹理和姿态纹理高度的倒数。第三项是实例在共享姿态页上的起始纹素；第四项留给宿主。独立纹理时第三项为 0。 |
| `indices` | 从零开始的三角形索引。每个 run 的 first 与 count 都以索引个数计。 |
| `runs` | page 是图集页号，blend 取 0、1、2、3，分别为普通、加法、正片叠底和滤色。 |

每个顶点最多保留 16 个影响。超过上限、出现裁剪附件、空布局或超出几何预算时，执行 CPU 处理，不丢弃影响。下一帧会重新评估。几何范围按骨骼局部包围盒估算，仅用于相机取景，不作为精确碰撞或裁剪边界。

[独立读回用例](../tests/reference/GpuReadback.wang) 展示贴图创建、绑定、着色器编译和浮点读回。[数据用例](../tests/Gpu.test.wang) 覆盖权重、变形、零透明度、换装、绘制顺序、实例隔离及回退。

## 可选共享姿态页（v1.1.1）

`SharedPosePageNew(maxActors,maxRows,maxStaticScalars,maxCompareScalars)` 创建一次性、纯数据宿主页计划：显式最多128个提交角色、1024个256纹素宽的RGBA姿态行、262144个静态标量及4194304个保守的静态验证/比较标量，最多16种静态布局。不改变默认 `Rig.Update` / `Rig.UpdateGpu`、着色器或实例各自加载的约定。每次 `Append(rig,tx,ty)` 应在该实例本次成功 UpdateGpu 后同步调用；若调用方改变未重新采样的实例，不能通过旧 ready 或 revision 推断新鲜度。计划不拥有或保存 Rig；不识别文件、图集纹理或 GPU 资源。

准备好的 GPU 角色必须有完整、有限且合法的布局、权重、索引、连续混合 run 和姿态范围。静态布局比较包含全部顶点标量、填充后的权重标量、索引、每个 run 的 page/blend/first/count 以及纹理高；浮点按有限数值精确比较（正零/负零相等），不使用 revision 作为跨角色身份。相同布局仅共享脱离原实例的几何数据，不代表纹理绑定相同。同一实例换装/绘制顺序变化后可获得不同的布局记录。姿态页按调用顺序复制每个角色的完整 palette（含填充行），`PoseTexel = precedingRows*256` 直接作为原有 texel.z 偏移，平移独立保存在 Actor 记录。调用方按 Actors 顺序、各自 Layout 的 Runs 原序提交，不跨角色合并材质/绘制，也不改变透明画家顺序。非 ready 的有效 CPU 实例得到保留顺序的 `Fallback` 标记（Layout/PoseTexel=-1，Rows=0），不沿用旧 palette，计划本身不会渲染或自动执行 CPU 回退；调用方仍需保存自身当前 CPU 采样及纹理绑定。

`Append=false`（形状、工作预算、角色/行/布局容量或非法平移）保留既有计划逻辑记录。所有可检查范围均先确认；无并发调用/修改或 OOM 恢复保证。静态比较预算是每次成功提交按潜在全部布局比较保守计费，并不代表全部实际运算；动态姿态行另受行数限制。`Finish` 成功一次后密封计划，返回独立布局、run、Actor、Palette 列表；无需借用原 Rig。即便原实例继续采样或关闭，既有输出仍不变。不承诺零分配、RSS 或内存回收。

官方 Wang1.0.11 Apple ARM64、CWANG=0 实际 package strict685函数/15模块、零诊断；新3用例和原始 Spine14/Runtime7/Gpu4（原样）均在 Source/WBC/native 通过，共84次、无失败/跳过/不支持。新测试通过独立展开共享页地址与原 CPU surface XY/UV 比较（包含权重及 deform），验证0/256/512纹素偏移、不同角色平移、相同 revision 的不同附件、重新排序、显式 clipping 回退顺序、无效/容量拒绝以及脱离原实例的结果。见 [SharedPose.test.wang](../tests/SharedPose.test.wang)。精确原始测试回执 SHA256 `adbd0d69951e3a955f3b22885f39f155ba26250182b812198c55014d0a4b2d5c`。这是纯 CPU 数据布局与语义验证，不是 WebGL2/微信运行、实际 GPU、画面、DrawCall、帧率或吞吐量测试。

## 可选 CPU Surface 紧凑包（v1.1.2）

`CpuSurfaceBatchNew(maxActors,maxSurfaces,maxVertices,maxIndices)` 创建一次性纯数据 CPU 提交计划，逻辑上限依次为128、4096、65536、196608（顶点和索引可设为0，保留空角色）。只接受调用方当次成功的 CPU `Rig.Update` / `Rig.CpuMesh` 或已产生 CPU Surface 的非 ready `UpdateGpu`；ready GPU 角色明确拒绝，不能把旧 CPU 数据当成新数据。调用方在任何修改后负责重新采样；不以历史 revision 或状态猜测新鲜度。

`Append(rig,tx,ty,sx,sy)` 仅复制当前 `surfaces[0..count)`，原有 Rig Surface 是蒙皮（含权重、deform）、裁剪、色调、透明度及画家顺序的唯一来源。先完整验证所有有效 Surface 的尺寸、有限 XY/UV 和变换结果（±1,000,000 范围）、非零有限正负缩放、slot/page/blend、24位 RGB/dark、实际 Surface 不含零透明度（0 < opacity ≤ 1）、索引及合计三角形数、累计逻辑容量；任何拒绝均保留既有逻辑结果。然后按提交角色顺序和 Surface 原序复制平坦 XYUV 流（XY 施加独立的有符号缩放及平移，UV 原样）、重定位至全局顶点的索引、每 Surface 的 Actor/Slot/Page/Blend/Rgb/Dark/Opacity 和首/数量范围，以及每角色首/数量范围（包含空角色）。负缩放不重排索引，宿主自行处理背面/绕序政策。UV 只检查有限边界，不重新采样或截断；图集页号属于原角色，纹理绑定由调用方明确拥有，未跨角色合并页或 draw。

同步调用期间 Rig 不可被并发修改。没有逐顶点对象、重复蒙皮、重复光栅化或默认调用/分配，但不会承诺零列表分配、OOM 回滚、堆、RSS 或性能。`Finish` 仅成功一次并密封，复制所有列表和元数据；结果脱离原 Rig，继续采样/关闭不会改动。仅新的 CPU 数据接口，不替换或扩展原有 GPU 路径、Canvas 或旧 Player Scene 绘制。

官方 Wang1.0.11 Apple ARM64 CWANG=0 实际 package strict693函数/15模块、新测试 strict700/16，零诊断。新3 + 原 SharedPose3/Gpu4/Runtime7/Spine14（既有测试字节不变）各通过 Source/WBC/native，共93次、无失败/跳过/不支持。新 [CpuSurfacePacket.test.wang](../tests/CpuSurfacePacket.test.wang) 对全部 CPU Surface XYUV、重定位索引和元数据独立逐元素核对，真实权重/deform、裁剪回退、双色 RGB/dark/opacity、正负比例/平移、空角色/画家顺序、ready GPU 拒绝和显式 CpuMesh、晚段错误/容量原子拒绝、脱离原 Rig 输出。精确测试回执 SHA256 `ae2150c64eb222114eb3281ebe9cb16620327a6e920e01a52c9c3b3e3a58ea23`。没有实际渲染/画面、设备、WebGL2、DrawCall 或 FPS/吞吐量验证。

## 可选 CPU 相邻提交段（定向已验收）

`CpuSurfaceBatch.FinishDrawRuns(bindings,maxRuns)` 只在未密封的有效 CPU Batch 上运行。`maxRuns` 为 0..4096；`bindings` 必须与当前全部 Surface 数量、顺序、Actor/Slot/Page 精确对应，每项给正 `TextureId` 与 `RenderStateId`。这些是不透明、单个提交计划内宿主认证的身份，不是文件/GPU 句柄；相同纹理身份必须代表同一实际纹理资源及适用绑定。`RenderStateId` 必须覆盖宿主的所有剩余绘制条件：目标/渲染 pass、变换/投影、viewport、UI 裁剪/scissor、shader、材质、uniform、sampler、PMA、深度/正反面绕序等（包括负缩放引起的策略）。任何外部绘制或画家顺序屏障必须分开提交或给予不同状态身份，即使其它状态相等。库不检查、拥有或推断这些宿主资源；页号不证明跨角色纹理一致性。

只对原始连续 Surface 顺序做一趟元数据扫描；仅当相邻 Surface 的 TextureId、RenderStateId、Blend、Rgb、Dark、Opacity 精确相同且顶点/索引范围连续时合并。所有边界和原始全局索引均保留，绝不重排序、跨不相同的 Surface 合并、重算蒙皮或逐顶点重新验证。返回 `CpuSurfaceDrawPacket`：既有规则的 detached `Packet`（原始 XYUV/索引/Actor/Surface 元数据，含空角色）及 `Runs`（逻辑首/数量、纹理/状态/色调；不执行绘制）。成功调用一次既有 Finish 复制几何并密封，不额外复制几何；任何失配/容量/身份拒绝返回中性空结果且原 Batch 仍可修正、重试或普通 Finish。空角色和空包可用 maxRuns=0；不承诺 OOM 恢复或并发修改安全。

三个小型合成用例实际验证 CPU Rig 输出与原 Finish 逐元素一致、跨角色的显式同纹理/状态连续范围、间隔与不同 tint/blend/opacity 拒绝合并、晚绑定/容量拒绝及空角色。官方 Wang 1.1.0 原生 Linux x64 云环境（非 Kiri），编译器 SHA256 `63412b8b59ceaf38681620231b38f37ca93f5346ed38fa10aa49f06042dce6fc`，CWANG=0、空 PATH、单 worker。strict 705 函数/16 模块/0 诊断；仅 3 个新增测试 Source/WBC/native 各通过 3 个（9 次，无失败、跳过或不支持），四条 stderr 全为空；13 个精确文件（372,994 字节）及自有临时目录清理。首次 strict 仅新增测试辅助函数出现 E_BORROW_WRITE（借用 List 参数不可写），改为返回独立拥有的 binding 后由调用者自己的列表追加；产品源码与断言不变，首次没有执行任何测试。历史 1.0.11 侧车和旧版本不变，旧测试未重复；未独立安装消费者或验收其它平台，不代表实际 GPU、Canvas、WebGL2/微信、DrawCall 或性能测量。
