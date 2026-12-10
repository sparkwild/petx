# PetX

自定义 Agent 桌宠素材库。按角色保存可分享的制作素材、预览和可安装成品。PetX 不启动 Agent、不监听会话，也不提供独立桌宠运行时。

## 角色

| Pet | 已归档平台 | 安装 | 素材 |
| --- | --- | --- | --- |
| [Frost Dragon · 高冷龙女](pets/frost-dragon/) | Codex 桌面端 v2 格式 | [Agent 安装指引](pets/frost-dragon/README.md#安装指引供-agent-执行) | [动效](pets/frost-dragon/preview/motion.gif) · [制作记录](pets/frost-dragon/docs/production.md) |

## 交给 Agent 安装

先让 Agent 打开所选角色的安装指引。仓库可公开读取，安装只需对应成品。阅读说明不等于授权安装。

> 请按 Frost Dragon 的安装指引，把它安装到这台电脑的 Codex 桌面端。不要覆盖现有 Pet，也不要替我切换当前 Pet。

## 多 Agent 兼容

[兼容清单](docs/compatibility.md)分别记录图集格式、安装方式和会话状态是否验证。复用同一成品时，新增说明指向原文件，不复制图集。只有目标需要不同格式时，才增加独立成品。

## 目录
- `pets/<pet-id>/source/`：设计原稿、基准图和参考素材。
- `pets/<pet-id>/preview/`：动效和动作对照图。
- `pets/<pet-id>/targets/<agent>/`：目标客户端的成品。
- `pets/<pet-id>/docs/`：制作说明和提示词。
- `docs/compatibility.md`：各客户端和集成方式的验证范围。

参阅[贡献指南](CONTRIBUTING.md)、[素材来源与授权状态](ASSET_SOURCES.md)和[许可说明](LICENSING.md)。
