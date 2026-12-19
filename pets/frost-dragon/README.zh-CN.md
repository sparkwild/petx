# 高冷龙女

[英文版](README.md) · **简体中文**

<a href="source/canonical-base.png"><img src="source/canonical-base.png" alt="高冷龙女角色插画" width="300"></a>
<a href="preview/codex/v2/motion.gif"><img src="preview/codex/v2/motion.gif" alt="高冷龙女：实际三态动效" width="380"></a>

左至右：待机、工作中、等待输入。

[看三态动效](preview/codex/v2/motion.gif) · [看全动作](preview/codex/v2/contact-sheet.png)

角色版本 1.0.0 · [成品索引](metadata.json) · [更新记录](CHANGELOG.md)

- [Codex v2 成品](targets/codex/v2/)：`pet.json` 与 `spritesheet.webp` 配套使用，图集为 v2 透明 WebP，1536 × 2288。没有验证其他 Agent 或网页版的兼容性。
- [角色设计](docs/design.md)与[共享基准图](source/canonical-base.png)。不收录原始手机截图或参考裁片。
- [展示](preview/codex/v2/)：动效 GIF、静态总览、三个核心状态以及 16 向对照图。
- [制作与验证记录](docs/codex/v2/production.md)和[制作提示词](docs/codex/v2/prompts/)。

跨 Agent 候选和验证边界见 [PetX 兼容清单](../../docs/compatibility.md)。海报和裁片的来源说明见[素材来源](../../ASSET_SOURCES.md)。

## 安装指引（供智能体执行）

仅在用户明确要求安装时执行。本说明适用于支持 v2 自定义桌宠的 Codex 桌面端，不适用于网页端上传或其他智能体客户端。

1. **确认是在用户运行 Codex 的电脑上操作。** 从本仓库的 [Codex 成品目录](targets/codex/v2/) 读取 [`pet.json`](targets/codex/v2/pet.json) 和 [`spritesheet.webp`](targets/codex/v2/spritesheet.webp)。下载原始文件，不要复制 GitHub 网页内容，不要用预览图替代图集。
2. **核对成品。** 清单的 `id` 必须为 `frost-dragon`，`spriteVersionNumber` 为数字 `2`，`spritesheetPath` 为 `spritesheet.webp`。图集应是 1536 × 2288 的透明 WebP。不要修改清单或重新编码图集。
3. **定位安装目录。** 优先使用该桌面应用实际配置的 `CODEX_HOME`，没有自定义配置时才用下表的默认目录。如果无法确认目标电脑或应用实际使用的目录，先询问用户。

   | 系统 | 默认安装目录 |
   | --- | --- |
   | macOS | `~/.codex/pets/frost-dragon/` |
   | Windows | `%USERPROFILE%\.codex\pets\frost-dragon\` |

4. **安全复制。** 若目标目录已存在，比较里面两个文件与仓库版本。两份都一致则报告“已安装”，无需重装。有差异、缺文件或存在额外文件时，说明情况，等用户明确同意再处理。目录不存在时，只把这两个成品文件复制到新目录，确保它们直接位于 `frost-dragon/` 下，不要复制 `codex/v2/` 目录层级或仓库索引 `metadata.json`。
5. **验证并报告。** 核对目标目录中的两个文件与仓库版本逐字节一致。有桌面控制权限时，可在 **设置 → 桌宠 → 刷新** 后确认列表出现 **高冷龙女**，但不要替用户选中或切换当前 Pet。若只能验证文件，就明确说“文件已安装，尚未核对客户端列表”。

参考：[OpenAI Pet 使用指南](https://learn.chatgpt.com/docs/pets)。
