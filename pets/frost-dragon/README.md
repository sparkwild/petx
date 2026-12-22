# Frost Dragon

**English** · [Simplified Chinese](README.zh-CN.md)

<a href="source/canonical-base.png"><img src="source/canonical-base.png" alt="Frost Dragon character illustration" width="300"></a>
<a href="preview/codex/v2/motion.gif"><img src="preview/codex/v2/motion.gif" alt="Frost Dragon: three animated states from the actual Codex package" width="380"></a>

Left to right: idle, working, and waiting for input.

A quiet, silver-haired dragon who gets to work at her laptop.

[Watch the animation](preview/codex/v2/motion.gif) · [See all poses](preview/codex/v2/contact-sheet.png) · [See all 16 look directions](preview/codex/v2/look-directions.png)

[Download Frost Dragon 1.1.0](https://github.com/sparkwild/petx/releases/tag/frost-dragon%401.1.0) · [Package index](metadata.json) · [Changelog (Chinese)](CHANGELOG.md)

The [ChatGPT sheet](targets/chatgpt/v2/spritesheet.webp) brings the 1.1.0 artwork to the v2 layout with nine actions and 16 gaze directions. See the [motion preview](preview/chatgpt/v2/motion.gif) and [cloud validation record (Chinese)](docs/chatgpt/v2/production.md).

The [Codex v3 candidate](targets/codex/v3/) adds eight movement directions. See the [three states](preview/codex/v3/motion.gif), [movement loops](preview/codex/v3/movement.gif), [full overview](preview/codex/v3/contact-sheet.png) and [validation notes (Chinese)](docs/codex/v3/validation.md). Download the [standalone HTML preview](preview/codex/v3/preview.html) to try it offline.

The [Codex v2 package](targets/codex/v2/) contains a manifest and a transparent 1536 × 2288 WebP atlas in v2 format. The artwork above is for reference and is not an installation file. See the [character design (Chinese)](docs/design.md), [production notes (Chinese)](docs/codex/v2/production.md) and [compatibility notes (Chinese)](../../docs/compatibility.md) for the verification scope.

## Updating a ChatGPT pet

Only update a ChatGPT pet when the user requests it. Identify the existing custom pet by its stable ID and back up its current artwork. Validate the [ChatGPT WebP](targets/chatgpt/v2/spritesheet.webp) with Pets. After validation, update only the sheet on that ID. Preserve the name, description and selection. Verify the ID and decoded pixels after the update. The desktop manifest stays local.

## Installation for agents

Install only when the user explicitly asks. These steps apply to Codex Desktop. Use v2 by default and v3 when explicitly requested.

| Format | Matching files | `spriteVersionNumber` | Atlas size | Display name |
|---|---|---|---|---|
| v2 (recommended) | [Manifest](targets/codex/v2/pet.json) · [Atlas](targets/codex/v2/spritesheet.webp) | 2 | 1536 × 2288 | 高冷龙女 |
| v3 (candidate) | [Manifest](targets/codex/v3/pet.json) · [Atlas](targets/codex/v3/spritesheet.webp) | 3 | 1536 × 3536 | Frost Dragon |

1. Confirm that the user's Codex Desktop supports the selected format on the target computer. Download both raw files from the same row above. Skip GitHub HTML and preview images.
2. Check that `pet.json` has `id` set to `frost-dragon` and `spritesheetPath` set to `spritesheet.webp`. Check the numeric version, transparent WebP dimensions and display name against that row. Do not edit the manifest or re-encode the atlas.
3. Use `<CODEX_HOME>/pets/frost-dragon/` if Codex Desktop is configured with a custom home. Otherwise use the default for the target computer. If either the target or Codex home is uncertain, ask before writing.

   | OS | Default destination |
   | --- | --- |
   | macOS | `~/.codex/pets/frost-dragon/` |
   | Windows | `%USERPROFILE%\.codex\pets\frost-dragon\` |

4. If the destination is absent, create it and copy only those two files, directly under `frost-dragon/`. Leave the client and format directories and the package index `metadata.json` out of the installation. If the directory already contains exactly the two matching files, report that the pet is already installed. Otherwise stop and ask before changing anything.
5. Verify the installed files match the originals byte for byte. If you can access the desktop UI, refresh **Settings → Pets** and look for the matching display name in the table. Do not select it unless asked. If you verified only the files, say that the desktop list has not been checked.

For an explicitly requested side-by-side setup, use a fresh `frost-dragon-v3/` directory for the two v3 files and leave the original untouched. The desktop loader keys local entries by folder name. Keep the manifest ID unchanged. If two entries share a display name, verify the intended target and authorization before switching.

See the [official OpenAI Pets guide](https://learn.chatgpt.com/docs/pets).
