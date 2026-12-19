Create one horizontal animation strip for Codex pet `frost-dragon`, state `jumping`.

Use the attached canonical base for identity. Use the attached layout guide only for slot count, spacing, centering, and padding; do not draw the guide.

Output exactly 5 full-body frames in one left-to-right row on a transparent background with real alpha transparency. Treat the row as 5 invisible equal-width slots: one centered complete pose per slot, evenly spaced, with no overlap, clipping, empty slots, labels, or borders.

Identity: same pet in every frame: Use only the supplied Q-version dragon girl identity. Seated with both knees drawn close slightly to viewer left, a wide draping silver-white mane, one curved forelock, two ridged ivory horns, pointed ears, calm half-lidded narrow lilac anime eyes, a single dark outlined silver interlaced rosette and tassel on HER left temple (viewer right in front), fitted white high-neck dress, two pale lavender bat wings, plump white scaled tail curled forward on viewer right, white slim shoes. One small existing round white-to-periwinkle cloud with two navy oval eyes nestled against the same near wing or hair, touching the silhouette; only one cloud. Expressions remain cool and reserved.. Preserve silhouette, face, proportions, markings, palette, material, style, and props.
Style: Pet-safe sprite: compact full-body mascot, readable in a 192x208 cell, clear silhouette, simple face, stable palette/materials, and crisp edges for alpha-preserving sprite extraction. Style `auto`: Infer the most appropriate pet-safe style from the user request and reference images, then keep that exact style consistent across every row. User style notes: Reproduce the reference Q-version hand-drawn Japanese anime cel look: fine desaturated plum-gray linework, pearl-white hair with lavender shadow shapes, purple eyes with a small highlight, ivory horns, faint cheek warmth. Preserve face, outfit and original seated silhouette closely. Simplify only tiny embroidery, jewelry strands and individual scales. No thick sticker contour, no pixelation, no black backdrop, no stone plinth, no text or new decorations. The small plain charcoal laptop from the original work panel belongs only to the running WORK row. Transparent background..
Animation continuity: keep apparent pet scale and baseline stable within the row unless the state itself intentionally changes vertical position, such as `jumping`. Move the pose within the slot instead of redrawing the pet larger or smaller frame to frame.

State action: Hover jump loop: anticipation, lift, airborne peak, descent, and settle through body height.

State requirements:
- Show the jump through pose and vertical body position only: anticipation, lift, airborne peak, descent, settle.
- Do not draw ground shadows, contact shadows, drop shadows, oval shadows, landing marks, dust, smears, bounce pads, or motion marks under the pet.
- Keep the background outside the pet fully transparent, with alpha 0 and no opaque patches.

Clean extraction: clean alpha-preserving edges, safe padding, no scenery, text, guide marks, checkerboard, shadows, glows, motion blur, speed lines, dust, detached effects, stray pixels, or painted background pixels. Keep every pixel outside the pet at alpha 0; preserve all foreground colors and genuine translucent sprite edges without a painted backdrop.

Character-specific action: Five distinct full-body phases: crouch from the familiar seat, push off with wings opening, airborne highest with tucked feet and curved tail, descend and extend legs, soft landing close to the opening seat. Make the pose/feet lift unambiguous even at small size.
