# BlackEngine-Spine2D

独立的纯 Wang 动画库。可以在没有 BlackEngine、编辑器、GPU 和官方运行库的环境中解析骨架、控制角色、求解物理并生成网格。渲染器可以取 CPU 三角形，或把静态权重和逐帧姿态交给 GPU。文件读取、图片解码和图形上下文由宿主负责。

## 接入

在应用的 `wang.toml` 中声明依赖，执行 `wang get .` 后将应用的 `wang.lock` 提交到版本控制。引擎和其他应用可以各自锁定特定提交。

```toml
[dependencies]
spine2d = { git = "https://github.com/neko233-com/BlackEngine-Spine2D", branch = "main" }
```

```wang
import spine2d;
@Version("1")

pub fn Create(skeleton:bytes, sheet:string)->spine2d.Rig{
    let actor=spine2d.ParseSkel(skeleton,sheet);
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

## 自测

开发使用 Wang Release。默认使用同级 `../wang/target/release/wang`，也可用 `WANG_EXE` 明确指定绝对路径。运行以下命令时工作目录为本仓库。默认套件不下载任何内容。

```sh
../wang/target/release/wang run tests/Verify.wang
../wang/target/release/wang run examples/Live.wang
```

在 Apple Silicon Mac 上可选做 GPU 和官方逐帧对照。首次添加 `--fetch` 下载固定摘要的测试样本和参考库。后续可去掉该参数，使用本地缓存。仅运行 `--gpu` 不需要 JavaScriptCore 或参考库。

```sh
../wang/target/release/wang run tests/Verify.wang -- --fetch --gpu --reference
```

- 默认检查所有权、14 个游戏层、7 个运行时和 4 个 GPU 数据测试，在 VM 和原生后端分别执行。
- `--gpu` 使用独立的 Mac CGL 上下文，实际执行顶点着色器并从 RGBA32F 帧缓冲读回结果。四个模型各用 JSON 和 SKEL 运行 60 帧，与 CPU 对照 967,824 个索引顶点。
- `--reference` 使用隔离的测试程序和 4.1.56、4.2.121、4.3.17 参考库。30 组模型与版本组合、334 个动作和过渡用例，共 40,955 帧。位置容差 0.005，矩阵线性项容差 0.0001。另对比 2,289,126 个索引顶点的位置、UV、图集页和混合模式。
- 测试清单在 [models.lock](tests/reference/models.lock) 和 [runtimes.lock](tests/reference/runtimes.lock)。下载输入、原生程序和日志只写入 `build/`。第三方示例和官方运行库不随源码提交，使用前请查看 [Spine 许可](https://esotericsoftware.com/spine-runtimes-license)。

已验证 Spine 4.1.17、4.2.22、4.3.75-beta 导出。其他版本、反向凹裁剪和任意混合组合不在验证范围内。图集使用 PNG 页。不是官方 Runtime。
