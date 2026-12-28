# BlackEngine-Spine2D 1.x 游戏层接口

这里记录 [src/Spine.wang](../src/Spine.wang) 中现有的 `Player` 接口。需要 JSON / SKEL、受约束的物理动画、多页纹理和 GPU 蒙皮时请用 [Rig 接口](../README.md)。

```toml
[dependencies]
Spine = { path = "../BlackEngine-Spine2D" }
```

```wang
import Spine;

let asset = Spine.LoadAsset(json_text, atlas_text);
let player = Spine.NewPlayer(asset.skel);
Spine.Play(player, "walk", true);
Spine.Tick(player, 0.016);
Spine.Collect(player, asset.sheet);
let batch = Spine.Batch(player);
```

## 功能

- **资源与校验**：`LoadAsset` / `LoadSkeleton` / `Validate` / `ReportText` / `InspectAtlas` / `AtlasReportText`，检查版本、缺失图集区域、越界、重叠、空皮肤、无动画等。
- **多轨播放**：8 轨，`Play*` / `PlayOnce*` / `PlayIfChanged*` / `TryPlay*`，`Queue*` 每轨最多 8 个待播队列，空闲时入队立即播放。
- **事件**：START / COMPLETE / LOOP / INTERRUPT，容量 64，`ReadEvent` 逐个读取，`DropCount` 统计溢出；`PlayOn` 替换不同动画、`StopTrack` 停止活动轨都会推 INTERRUPT。
- **换装**：`SetAttachment` / `HideSlot` / `SlotAttachment` / `SlotColor` / `SetSlotColor` / `ResetSlotColor`；`SetSkins` / `ClearSkins` / `ActiveSkins` 通过重排 `skel.skins` 让活动皮肤优先；`SetSprite` / `SetSprites` / `ClearAttachmentOverride` / `ClearAllOverrides` 生成合成附件（`@sdk_sprite_N`）与覆盖皮肤（`@sdk_override`）。
- **挂点**：`CreateSocket` / `SocketPoint` / `SocketDirection`，跟随骨骼世界变换。
- **批次**：`CollectInto` / `Collect` / `Batch` / `NewBatch`，`SceneNew` / `SceneClear` / `SceneAppend` / `CollectIntoScene` 深拷贝四边形并做平移缩放合成，零缩放报错。
- **烘焙**：`Bake`（1..240 fps、最多 2048 帧、每骨 7 通道）/ `BakeFrameAt` / `BakeSample` / `NewBakedPlayer` / `SetBakedPlayerSpeed` / `SetBakedPlayerLoop` / `SetBakedPlayerPaused` / `BakedPlayerSeek` / `BakedPlayerTick`。
- **软件预览**：`RenderPreview` / `RenderPreviewBaked`，1..512 尺寸，基于 `Spine43` 调色板图集与三角形哈希，用作像素回归。

## 播放语义

- `Tick` 推进时间并采样；`Playback` 返回当前轨状态（`active/name/loop/time/duration/progress/complete/queued`）。
- `SetTrackTime` 直接设置瞬时时间，不触发事件；`SetTrackLoop` 可在播放中切换循环；`SetTrackAlpha` 立即写回活动轨。
- 隐藏（`SetVisible(false)`）或暂停（`SetPaused(true)`）时 `Tick` 不推进。
- 单事件队列满 64 后丢弃新事件并累加 `DropCount`；一次循环跨越多个周期最多推 8 条 LOOP。
- 换装/精灵覆盖修改骨架实例；每个角色各自加载，不共享 Asset。

## 范围

`LoadAsset` 面向单页 4.3 JSON 子集，使用固定调色板做软件预览。复杂约束、变形和多页图集由 `ParseJson` 和 `ParseSkel` 创建的 `Rig` 处理。应用应为每个角色各自创建实例。

```sh
../wang/target/release/wang test tests/Spine.test.wang -j 1
../wang/target/release/wang test tests/Spine.test.wang -j 1 --native
```
