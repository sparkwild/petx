# 客户端兼容清单

同一角色可复用精灵图，但图集可解析、Pet 可在 UI 里选中、能跟随真实会话是三件事。记录验证的客户端与版本，不用其中一项代替其他两项。

| 角色 | 目标 | 成品 | 验证范围 |
| --- | --- | --- | --- |
| Frost Dragon | Codex 桌面端 | [v3 成品](../pets/frost-dragon/targets/codex/v3/) · [离线预览](../pets/frost-dragon/preview/codex/v3/preview.html) | 26.1215.41732 已完成独立安装、配置读回、图集解析及离线冷读。浏览器核对 77 个有效格、八向拖动和 16 向注视。原生浮窗实播、会话联动和真实冷启动未验证。见[验证记录](../pets/frost-dragon/docs/codex/v3/validation.md)。 |
| Frost Dragon | ChatGPT Pets | [v2 兼容图集](../pets/frost-dragon/targets/chatgpt/v2/spritesheet.webp) · [动作预览](../pets/frost-dragon/preview/chatgpt/v2/motion.gif) | 1.1.0 兼容版通过官方预检和就地更新，下载核对像素一致。在网页智能伙伴选择器看到选中和换帧。未验证每种会话状态。见[制作与验证记录](../pets/frost-dragon/docs/chatgpt/v2/production.md)。 |
| Frost Dragon | Codex 桌面端 | [v2 成品](../pets/frost-dragon/targets/codex/v2/) · [安装指引](../pets/frost-dragon/README.zh-CN.md#安装指引供智能体执行) | [制作记录](../pets/frost-dragon/docs/codex/v2/production.md)中，1536 × 2288 图集通过了 Codex 26.1201.41126 随附的离线解析器验证。创作记录未覆盖原生浮窗实播。 |
| Frost Dragon | Petdex 桌面端 | 候选复用同一 v2 图集 | 上游声明支持 8×11 布局，未导入本角色，未验证状态或注视方向。参见 [Petdex](https://github.com/crafter-station/petdex)。 |
| Frost Dragon | DeepSeek Harness | 候选复用同一 v2 图集 | [dsh-pet](https://github.com/ysyyhhh/dsh-pet) 声明支持 Codex v2，原生窗口限 Windows／Linux，未实装。[DSH 网页插件](https://github.com/zenglihunter/dsh-petdex-pet) 是另一条路径，也未实装。 |

## 记录新适配

1. 先核对目标加载器支持的尺寸、格数、清单字段和文件类型。能复用就链接现有包。
2. 格式确实不同才在 `pets/<pet-id>/targets/<target>/<format>/` 添加独立成品，按[版本管理规范](versioning.md)说明与源版本的差异。
3. 记录目标客户端版本及实际通过的环节：文件解析、可见播放、等待确认、完成、失败。未测试的留为未验证。
4. 第三方插件和状态适配器不随本仓库分发。安装插件、授权读取会话或替换已有 Pet 需要另行获得用户授权。
