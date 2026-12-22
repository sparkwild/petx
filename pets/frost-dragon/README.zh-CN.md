# 高冷龙女

[英文版](README.md) · **简体中文**

<a href="source/canonical-base.png"><img src="source/canonical-base.png" alt="高冷龙女角色插画" width="300"></a>
<a href="preview/codex/v2/motion.gif"><img src="preview/codex/v2/motion.gif" alt="高冷龙女：实际三态动效" width="380"></a>

左至右：待机、工作中、等待输入。

[看三态动效](preview/codex/v2/motion.gif) · [看全动作](preview/codex/v2/contact-sheet.png)

[下载高冷龙女 1.1.0](https://github.com/sparkwild/petx/releases/tag/frost-dragon%401.1.0) · [成品索引](metadata.json) · [更新记录](CHANGELOG.md)

- [ChatGPT 兼容图集](targets/chatgpt/v2/spritesheet.webp)使用 V2 布局，包含本次升级的九组动作和 16 向注视。参阅[动画](preview/chatgpt/v2/motion.gif)和[云端验证](docs/chatgpt/v2/production.md)。
- [Codex v3 候选成品](targets/codex/v3/)使用英文显示名 Frost Dragon。可查看[三态动效](preview/codex/v3/motion.gif)、[八向移动](preview/codex/v3/movement.gif)、[完整总览](preview/codex/v3/contact-sheet.png)和[验证记录](docs/codex/v3/validation.md)。下载[单文件预览](preview/codex/v3/preview.html)后在浏览器中打开，即可离线体验。
- [Codex v2 成品](targets/codex/v2/)：`pet.json` 与 `spritesheet.webp` 配套使用，图集为 v2 透明 WebP，1536 × 2288。保留 1.0.0 的原版动作。
- [角色设计](docs/design.md)与[共享基准图](source/canonical-base.png)。不收录原始手机截图或参考裁片。
- [展示](preview/codex/v2/)：动效 GIF、静态总览、三个核心状态以及 16 向对照图。
- [制作与验证记录](docs/codex/v2/production.md)和[制作提示词](docs/codex/v2/prompts/)。

跨 Agent 候选和验证边界见 [PetX 兼容清单](../../docs/compatibility.md)。海报和裁片的来源说明见[素材来源](../../ASSET_SOURCES.md)。

## ChatGPT 账户更新

仅在用户指定更新 ChatGPT 中的角色时执行。先按稳定 ID 确定已有自定义 Pet，备份当前图集。通过 Pets 校验器核对 [ChatGPT 专用 WebP](targets/chatgpt/v2/spritesheet.webp)，确认通过后仅更新该角色的图集，保留名称、描述及原选中状态。回读同一 ID 和像素。此操作不使用桌面端的清单。

## 安装指引（供智能体执行）

仅在用户明确要求安装时执行。本说明仅适用于 Codex 桌面端。默认选推荐格式 v2，明确指定 v3 时选 v3。

| 格式 | 同一目录内的成品 | `spriteVersionNumber` | 图集尺寸 | 显示名 |
|---|---|---|---|---|
| v2（推荐） | [清单](targets/codex/v2/pet.json) · [图集](targets/codex/v2/spritesheet.webp) | 2 | 1536 × 2288 | 高冷龙女 |
| v3（候选） | [清单](targets/codex/v3/pet.json) · [图集](targets/codex/v3/spritesheet.webp) | 3 | 1536 × 3536 | Frost Dragon |

1. **确认目标。** 在用户运行 Codex 的电脑上确认客户端支持所选格式。从表中同一行下载两个原始文件，避免复制 GitHub 网页或预览图。
2. **核对成品。** 清单 `pet.json` 中的 `id` 为 `frost-dragon`，`spritesheetPath` 为 `spritesheet.webp`。核对表中的数字版本、透明 WebP 尺寸和显示名。不要修改清单或重新编码图集。
3. **定位安装目录。** 优先使用该桌面应用实际配置的 `CODEX_HOME`，没有自定义配置时才用下表的默认目录。如果无法确认目标电脑或应用实际使用的目录，先询问用户。

   | 系统 | 默认安装目录 |
   | --- | --- |
   | macOS | `~/.codex/pets/frost-dragon/` |
   | Windows | `%USERPROFILE%\.codex\pets\frost-dragon\` |

4. **安全复制。** 若目标目录已存在，比较里面两个文件与仓库版本。两份都一致则报告“已安装”，无需重装。有差异、缺文件或存在额外文件时，说明情况，等用户明确同意再处理。目录不存在时，只把这两个成品文件复制到新目录，确保它们直接位于 `frost-dragon/` 下，不要复制客户端及格式目录层级或仓库索引 `metadata.json`。
5. **验证并报告。** 核对目标目录中的两个文件与仓库版本逐字节一致。有桌面控制权限时，可在 **设置 → 桌宠 → 刷新** 后确认列表出现表中对应的显示名，但不要替用户选中或切换当前 Pet。若只能验证文件，就明确说“文件已安装，尚未核对客户端列表”。

若用户要求与旧版并存，可在新的 `frost-dragon-v3/` 目录放置 V3 两份成品，原目录保留。桌面加载器使用目录名区分本地选项，清单 ID 保持不变。原选项和新选项可能同名，切换前须核实目标和授权。

参考：[OpenAI Pet 使用指南](https://learn.chatgpt.com/docs/pets)。
