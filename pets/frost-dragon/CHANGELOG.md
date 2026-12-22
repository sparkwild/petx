# 高冷龙女 · 更新记录

## [1.1.0](https://github.com/sparkwild/petx/releases/tag/frost-dragon%401.1.0)

- 新增 [Codex v3 成品](targets/codex/v3/)，英文显示名为 Frost Dragon。支持八向移动、四帧动作和 16 向注视。提供[离线预览](preview/codex/v3/preview.html)、[八向动效](preview/codex/v3/movement.gif)和[验证记录](docs/codex/v3/validation.md)。
- 桌面 V3 已独立安装并通过配置读回和离线加载检查。原生浮窗实播与会话联动尚未验证，仓库推荐格式保持 v2。Codex V2 成品、预览、基准图和制作素材均未改动。
- 新增 [ChatGPT 兼容图集](targets/chatgpt/v2/spritesheet.webp)，使用同一角色的 1.1.0 姿势和 V2 行表。云端原角色已更新，服务端像素与上传版一致，网页端确认选中和动画换帧。详见[适配与验证](docs/chatgpt/v2/production.md)。

### 目录调整

- 仓库按客户端和格式归档[成品](targets/codex/v2/)、[预览](preview/codex/v2/)和[制作记录](docs/codex/v2/production.md)。已有安装无需重新复制。旧链接和脚本请参阅[路径迁移表](../../docs/versioning.md#旧路径迁移)。
- 增加[成品索引](metadata.json)和[角色设计说明](docs/design.md)。目录调整时角色版本保持 1.0.0。

## 1.0.0

以 `frost-dragon@1.0.0` 作为首次版本管理的基准快照。Codex v2 包含九组动作、16 个注视方向和一个中性参考格。图集为 1536 × 2288 的透明 WebP。验证范围见[兼容清单](../../docs/compatibility.md)。
