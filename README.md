# BlackEngine-Spine2D

独立的纯 Wang 动画库。可以在没有 BlackEngine、编辑器、GPU 和官方运行库的环境中解析骨架、控制角色、求解物理并生成网格。渲染器可以取 CPU 三角形，或把静态权重和逐帧姿态交给 GPU。文件读取、图片解码和图形上下文由宿主负责。

## 接入

在应用的 `wang.toml` 中声明依赖，使用 Wang 1.0.11，选择已审核的完整 Git 提交并执行 `wang get . --install Spine2D --commit <完整提交 SHA>`，然后提交生成的 `wang.lock`。仓库声明 BlackEngine >=0.5.0（最低版本，不代表未来版本已验收）。

```toml
[dependencies]
Spine2D = { git = "https://github.com/neko233-com/BlackEngine-Spine2D", tag = "v1.1.2" }
```

```wang
import Spine2D;
@Version("1")

pub fn Create(skeleton:bytes, sheet:string)->Spine2D.Rig{
    const actor=Spine2D.ParseSkel(skeleton,sheet);
    if(!actor.ok){Panic(actor.error);}
    Assert(actor.Play("idle",true));
    return actor;
}
```

JSON 用 `ParseJson(text, sheet)`。每个角色调用一次解析，分别持有自己的状态。一个固定步是 1/60 秒。每次调用 `Update(ticks)` 后读取 `surfaces` 的前 `count` 项。动画名、皮肤名、口型附件和约束名均来自导出文件。请先检查返回值和 `error`。

- 动画通过 `Play`、`Mix`、`Track`、`Queue`、`Seek` 控制。`Events()` 取走截至当前帧的事件。
- 换装可用 `Skin` 选择整套、`Wear` 叠加衣物与头发、`Slot` 替换附件、`Reset` 恢复控制。
- 角色可以独立使用 `Expression`、`BindJaw`、`BindMouth`、`Mouth`、`Voice` 和 `PCM16`。
- `Target` 指定目标骨的局部坐标。`Constraint(index, key, value)` 覆盖对应参数，`ReleaseConstraint` 恢复动画值。可通过 `constraints` 枚举类型和参数。
- `Physics`、`PhysicsTranslate`、`PhysicsRotate`、`ResetPhysics` 控制弹簧。跳转时间会重置惯性，回放外力需重新输入相同的固定步操作。
- `Close()` 清理角色。各实例的动画和几何缓冲相互独立。原有 `LoadAsset` 和 `Player` 接口的语义见 [1.x 接口](docs/Spine.md)。

## GPU 实时蒙皮

调用 `UpdateGpu(ticks)` 后先检查返回值，再检查 `rig.gpu.ready`。为真时宿主使用 [GPU 数据约定](docs/GPU.md) 和 `SkinningGLSL()`，为假时使用同一帧已生成的 CPU 网格，并可通过 `rig.gpu.reason` 了解原因。宿主缺少浮点纹理或顶点纹理采样能力时直接用 `Update`。需要同一时刻的 CPU 数据可调用 `CpuMesh()`，不要重复推进时钟。

可选共享姿态页 `SharedPosePageNew` 自 v1.1.1 提供；将各角色当次 `UpdateGpu` 后的姿态按调用顺序复制进共享页，静态几何精确比较而非跨角色 revision，保留 CPU 回退标记与独立纹理绑定。默认不变。详见 [GPU 数据约定](docs/GPU.md)。

可选 CPU Surface 紧凑包 `CpuSurfaceBatchNew` 自 v1.1.2 提供，复制已采样 CPU Rig 的平坦 XYUV、重定位索引和原有 slot/page/blend/双色/透明度元数据，保持绘制顺序和空角色。ready GPU 明确拒绝（需要 CPU 网格时调用现有 CpuMesh）；不改变默认或执行渲染。详见 [GPU 数据约定](docs/GPU.md)。

## 自测

v1.1.2 对应纯 CPU 紧凑包源码 a4ba9668：官方 Wang1.0.11 Apple ARM64 CWANG=0 package strict693/15 零诊断，原28加新增3分别 Source/WBC/native 通过，共93次。元数据修改不改变验收过的产品/测试字节；独立消费仍需精确 Git 提交及 v3 锁。

v1.1.1 对应纯数据共享姿态页源码 e1742fb7：官方 Wang1.0.11 Apple ARM64 CWANG=0 package strict685/15 零诊断，原有25加新增3各在 Source/WBC/native 通过，共84次，无额外设备/参考运行；本版本元数据修改不改变实际验收的产品/测试字节。独立 Git 精确完整提交和 v3 锁仍为消费要求。

1.1.0 是独立纯运行时源包版本；不代表 BlackEngine 引擎整体发布或物理 GPU 验收。发布前已用官方 1.0.11 从独立 Git 消费项目安装精确 338f2d4 源码阶段，生成 v3 锁，严格所有权无诊断，现有公开 API 14 项在 Source/WBC/native 各通过。安装标签版本同样要求精确完整提交，不使用浮动依赖。

使用经过官方发行校验的 Wang 1.0.11，CWANG=0。先核对 `wang version` 输出 `wang 1.0.11`。在仓库根目录，仅运行自包含测试，不下载第三方素材：

```sh
wang check . --ownership
wang test tests/Spine.test.wang --strict -j1
wang test tests/Runtime.test.wang --strict -j1
wang test tests/Gpu.test.wang --strict -j1
```

对同样三个文件分别增加 `--wbc` 和 `--native` 复验（不回退到其它后端）。官方 Mac ARM64 1.0.11 实际：严格所有权 0 诊断，15 模块、670 函数；纯合成测试 Source/WBC/native 各 25/25（14 游戏层、7 运行时、4 GPU 数据），无失败、无不支持。软件预览重构前后原生输出完全相同：两个帧哈希 -7271577037284972、4167415020081043，着色像素 512、511，烘焙帧与第二帧一致。测试已冻结这些值。颜色四元组以无分配的偏置 9 位通道压入一个 scalar，使光栅函数符合 16 参数限制，保留原有有符号整数行为。

以下旧版可选对照记录是历史能力说明，当前 1.0.11 检查点未重新运行，不能代表当前设备 GPU/第三方参考验收。

在 Apple Silicon Mac 上可选做 GPU 和官方逐帧对照。首次添加 `--fetch` 下载固定摘要的测试样本和参考库。后续可去掉该参数，使用本地缓存。仅运行 `--gpu` 不需要 JavaScriptCore 或参考库。

```sh
wang run tests/Verify.wang -- --fetch --gpu --reference
```

- `--gpu` 使用独立的 Mac CGL 上下文，实际执行顶点着色器并从 RGBA32F 帧缓冲读回结果。四个模型各用 JSON 和 SKEL 运行 60 帧，与 CPU 对照 967,824 个索引顶点。
- `--reference` 使用隔离的测试程序和 4.1.56、4.2.121、4.3.17 参考库。30 组模型与版本组合、334 个动作和过渡用例，共 40,955 帧。位置容差 0.005，矩阵线性项容差 0.0001。另对比 2,289,126 个索引顶点的位置、UV、图集页和混合模式。
- 测试清单在 [models.lock](tests/reference/models.lock) 和 [runtimes.lock](tests/reference/runtimes.lock)。下载输入、原生程序和日志只写入 `build/`。第三方示例和官方运行库不随源码提交，使用前请查看 [Spine 许可](https://esotericsoftware.com/spine-runtimes-license)。

历史参考验证覆盖 Spine 4.1.17、4.2.22、4.3.75-beta 导出。其他版本、反向凹裁剪和任意混合组合不在验证范围内。图集使用 PNG 页。不是官方 Runtime。

## 可选 CPU 相邻绘制段（定向已验收）

`CpuSurfaceBatch.FinishDrawRuns(bindings,maxRuns)` 在已验证的 CPU 紧凑包上一次性生成提交段。每个 Surface 由宿主按原顺序明确声明 Actor/Slot/Page、正整数 TextureId 与完整 RenderStateId；只有相邻且顶点/索引连续、同纹理/完整状态、blend/RGB/dark/opacity 精确相同的 Surface 可以合并。保留原始画家顺序与空角色、全部原始 Surface 元数据和索引，不根据图集页号推断纹理身份。不跨宿主插入的绘制、不同 UI 裁剪/渲染状态或透明顺序屏障；宿主负责完整状态身份和资源。拒绝不密封原计划，普通 Finish 不变。官方 Wang 1.1.0 原生 Linux x64 云环境（非 Kiri）CWANG=0、空 PATH、单 worker 定向验收：strict 705 函数/16 模块/0 诊断，新增 3 项 Source/WBC/native 各 3/3（9 次），旧测试未重复，临时目录已清理。仅逻辑数据，不承诺实际 DrawCall、帧率或 GPU。详见 [GPU 数据约定](docs/GPU.md)。
