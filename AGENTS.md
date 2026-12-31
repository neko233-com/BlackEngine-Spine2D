# AGENTS

- macOS 永久只支持 Apple Silicon arm64。禁止新增 Intel Mac 构建、测试或分发目标。Windows 和 Linux x64 不受影响。

- 库名 `BlackEngine-Spine2D` 1.1.2，单入口 `src/Spine.wang`；公共类型保留在入口，解析与求解的内部实现放在 `src/spine2d/`。
- 公开类型/API、导入别名统一 PascalCase；不要批量改写现有业务字段或隐藏兼容路径。
- 本仓库自包含：`src/vendor/` 固定 `Spine43.wang`、`Bmath.wang`、`Image.wang`、`Png.wang`、`Deflate.wang` 快照；`src/Spine.wang` 用 `import "vendor/Spine43.wang" as Spine43;` 与 `import "vendor/Image.wang" as Image;`。本仓库独立维护，消费方由锁文件选择提交。
- 规则：无墙钟、无随机、无全局可变状态、无文件/GPU 访问；时间只来自 `Tick(dt)` 或 `Rig.Update(ticks)` / `Rig.UpdateGpu(ticks)`。设备调用和官方参考库限于测试程序。
- 遵循 Wang 1.0.11 所有权约束；`const` 绑定，重新赋值用 `var`。只使用相邻的 `wang-toolchain.toml` 与 `blackengine-module.toml` 声明，消费方必须有真实锁定提交。
- 字符串字面量里不要出现裸 `{`（会被当插值），JSON fixture 用 `r##"..."##`。
- 改动后先核对官方编译器版本与发行摘要，执行 `wang check . --ownership`；针对三个原有测试文件与 SharedPose.test.wang、CpuSurfacePacket.test.wang 运行 `wang test FILE --strict -j1`、`--wbc`、`--native`，默认合计原有25+SharedPose3+CpuSurfacePacket3=31 个每后端。不要运行可选 GPU/第三方下载，除非用户明确要求。
- 换装/精灵覆盖修改骨架实例；文档与测试必须保持"每实例各自加载"的约束。
- 不支持的 Spine 特性（事件时间线、slot 时间线、IK、deform、outline、PMA 等）不要假装支持，写进 docs/Spine.md 的限制段。

- CPU 相邻绘制段只允许经过既有 CpuSurfaceBatch 验证的元数据；宿主明确认证纹理与完整渲染状态（含 UI clipping/scissor、PMA、shader/材质、目标、屏障等）；只合并原始严格相邻、连续且完整状态/颜色相同的 Surface，不重排或推断设备。候选用官方 Wang 1.1.0 CWANG=0 仅新增小测试定向验收；历史 1.0.11 侧车不偷偷改，旧测试不重复。所有文本/fixture 保留 LF/CRLF 和末尾换行语义、二进制原样。
