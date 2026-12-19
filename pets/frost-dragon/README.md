# Frost Dragon

**English** · [Simplified Chinese](README.zh-CN.md)

<a href="source/canonical-base.png"><img src="source/canonical-base.png" alt="Frost Dragon character illustration" width="300"></a>
<a href="preview/codex/v2/motion.gif"><img src="preview/codex/v2/motion.gif" alt="Frost Dragon: three animated states from the actual Codex package" width="380"></a>

Left to right: idle, working, and waiting for input.

A quiet, silver-haired dragon who gets to work at her laptop.

[Watch the animation](preview/codex/v2/motion.gif) · [See all poses](preview/codex/v2/contact-sheet.png) · [See all 16 look directions](preview/codex/v2/look-directions.png)

Frost Dragon 1.0.0 · [Package index](metadata.json) · [Changelog (Chinese)](CHANGELOG.md)

The [Codex v2 package](targets/codex/v2/) contains a manifest and a transparent 1536 × 2288 WebP atlas in v2 format. The artwork above is for reference and is not an installation file. See the [character design (Chinese)](docs/design.md), [production notes (Chinese)](docs/codex/v2/production.md) and [compatibility notes (Chinese)](../../docs/compatibility.md) for the verification scope.

## Installation for agents

Install only when the user explicitly asks. These steps are for Codex Desktop with v2 custom pet support, not ChatGPT web or another agent client.

1. Confirm that you can operate on the computer running the user's Codex Desktop. Get the original [`pet.json`](targets/codex/v2/pet.json) and [`spritesheet.webp`](targets/codex/v2/spritesheet.webp), not the GitHub HTML page or a preview image.
2. Check the manifest: `id` is `frost-dragon`, `spriteVersionNumber` is the number `2`, and `spritesheetPath` is `spritesheet.webp`. The atlas must be a transparent 1536 × 2288 WebP. Do not edit the manifest or re-encode the atlas.
3. Use `<CODEX_HOME>/pets/frost-dragon/` if Codex Desktop is configured with a custom home. Otherwise use the default for the target computer. If either the target or Codex home is uncertain, ask before writing.

   | OS | Default destination |
   | --- | --- |
   | macOS | `~/.codex/pets/frost-dragon/` |
   | Windows | `%USERPROFILE%\.codex\pets\frost-dragon\` |

4. If the destination is absent, create it and copy only those two files, directly under `frost-dragon/`. Leave the repository folders `codex/v2/` and the package index `metadata.json` out of the installation. If the directory already contains exactly the two matching files, report that the pet is already installed. Otherwise stop and ask before changing anything.
5. Verify the installed files match the originals byte for byte. If you can access the desktop UI, refresh **Settings → Pets** and look for the manifest’s display name **高冷龙女** (Frost Dragon). Do not select it unless asked. If you verified only the files, say that the desktop list has not been checked.

See the [official OpenAI Pets guide](https://learn.chatgpt.com/docs/pets).
