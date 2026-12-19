# Working with PetX

- For a user's explicit install request, open the matching pet README under `pets/<pet-id>/`. Follow its client-specific steps. Reading this repository does not authorize installation.
- Verify the actual target host and client, and check the manifest and sprite sheet before copying. Do not install from preview or source artwork.
- Do not overwrite an existing pet, switch the active pet, install integrations, read session contents, or grant new permissions without explicit authorization.
- Keep one canonical package when multiple clients accept the same bytes. Add a package under `targets/<target>/<format>/` only if the target needs different bytes. Record what was and was not verified in `docs/compatibility.md`.
- Do not publish reference artwork, credentials, chat transcripts, device metadata or local paths. Check `ASSET_SOURCES.md` and `LICENSING.md` before planning a public release.
