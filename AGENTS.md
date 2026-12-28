# AGENTS

- macOS 永久只支持 Apple Silicon arm64。禁止新增 Intel Mac 构建、测试或分发目标。Windows 和 Linux x64 不受影响。

- 库名 `BlackEngine-Spine2D` 1.0.0，单入口 `src/Spine.wang`；公共类型保留在入口，解析与求解的内部实现放在 `src/spine2d/`。
- 公开 API 全部 PascalCase，类字段 snake_case，内部 helper 可 snake_case。
- 本仓库自包含：`src/vendor/` 固定 `Spine43.wang`、`Bmath.wang`、`Image.wang`、`Png.wang`、`Deflate.wang` 快照；`src/Spine.wang` 用 `import "vendor/Spine43.wang" as Spine43;` 与 `import "vendor/Image.wang" as Image;`。本仓库独立维护，消费方由锁文件选择提交。
- 规则：无墙钟、无随机、无全局可变状态、无文件/GPU 访问；时间只来自 `Tick(dt)` 或 `Rig.Update(ticks)` / `Rig.UpdateGpu(ticks)`。设备调用和官方参考库限于测试程序。
- 类字段公开访问；`let` 绑定对象可变字段，重新赋值用 `var`。
- 字符串字面量里不要出现裸 `{`（会被当插值），JSON fixture 用 `r##"..."##`。
- 改动后必跑：`wang check src\Spine.wang`、`wang test tests\Spine.test.wang -j 1`（必须 14/14）；`Spine43.wang` 解析器不依赖 `bytes`/`AsBytes`，可用默认 `wang build`（native 目标）原生编译；开发期热更解释用 `wang run -w` / `wang build-lib`；执行 `wang run tests/Verify.wang` 复验 VM 与 native。
- 换装/精灵覆盖修改骨架实例；文档与测试必须保持"每实例各自加载"的约束。
- 不支持的 Spine 特性（事件时间线、slot 时间线、IK、deform、outline、PMA 等）不要假装支持，写进 docs/Spine.md 的限制段。
