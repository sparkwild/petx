# PetX 版本管理

以[高冷龙女](../pets/frost-dragon/README.zh-CN.md)为例，`frost-dragon` 标识角色，`1.1.0` 标识角色成品版本，`codex/v2` 标识客户端和文件格式。调整仓库目录不会改变已安装的成品或角色版本。

## 如何找到成品

从角色目录下的 [metadata.json](../pets/frost-dragon/metadata.json) 读取客户端和格式。用户指定格式时选对应版本。未指定时，先确认客户端支持 `targets.<target>.recommended` 指向的格式。找不到兼容版本时，报告缺少的格式。

`targets.<target>.versions.<format>.path` 相对于角色目录。不同客户端能直接使用相同文件时，共用一个路径。兼容性尚未确认的候选客户端只写入[兼容清单](compatibility.md)。

| 角色目录下的路径 | 用途 |
| --- | --- |
| `source/`、`docs/design.md` | 共享角色基准图和设计要点 |
| `targets/<target>/<format>/` | 客户端可以直接读取的成品文件 |
| `preview/<target>/<format>/` | 对应成品的静态和动效预览 |
| `docs/<target>/<format>/` | 对应格式的制作记录、验证结果和提示词 |
| `metadata.json`、`CHANGELOG.md` | 成品索引和角色更新记录，留在仓库中 |

安装 Codex 包时，从同一成品目录取出 `pet.json` 和 `spritesheet.webp`。核对清单中的角色 ID、图集路径及 `spriteVersionNumber`，确认其与索引、图集规格一致。按角色 README 中的安装步骤处理已有目录。

[ChatGPT 兼容版](../pets/frost-dragon/docs/chatgpt/v2/production.md)只需图集。1.1.0 的 `chatgpt/v2` 和 `codex/v2` 使用相同网格，但前者沿用本次升级的姿势，后者保留旧版像素。选取成品时应同时匹配客户端与格式。

## 如何升级

- 保持角色 ID 稳定。修复现有动作递增补丁号，新增兼容格式或动作递增次版本号，发生不兼容的角色变更时递增主版本号。
- 同一格式的修订沿用原目录。新增格式时独立存放成品、预览和制作记录，保留仍受支持的旧格式。只登记确实存在的包。
- 更新角色索引、更新记录、中英文安装指引和兼容清单。分别记录文件校验、客户端可见性、实播和状态联动。新增格式通过目标客户端实播验证后，再考虑改为推荐版本。
- 按 `<pet-id>@<角色版本>` 标记版本快照。标签指向的提交保留当时的目录布局和成品，查阅历史时使用同一提交的安装说明。

## 旧路径迁移

下表均相对于 `pets/frost-dragon/`。旧版快照为 `frost-dragon@1.0.0`（提交 `ac5de48`）。依赖旧目录的脚本应更新路径，或固定使用旧提交。角色 README 仍在原位。

| 原路径 | 现路径 |
| --- | --- |
| `targets/codex/` 中的两个成品文件 | [targets/codex/v2/](../pets/frost-dragon/targets/codex/v2/) |
| `preview/` 中的四份预览 | [preview/codex/v2/](../pets/frost-dragon/preview/codex/v2/) |
| `docs/production.md` | [docs/codex/v2/production.md](../pets/frost-dragon/docs/codex/v2/production.md) |
| `docs/prompts/` | [docs/codex/v2/prompts/](../pets/frost-dragon/docs/codex/v2/prompts/) |
