# base

内置 ImageGen · `transparent_background=true`

## 输入顺序

1. V2 透明基准图
2. 原稿 Q 版裁片
3. 原稿动作裁片

## 生成提示

```text
Create one clean full-body reference sprite for Codex pet Frost Dragon.

Pet identity: Frost Dragon, as in the transparent reference. Keep the same large head, silver-white flowing hair with one upcurl, two ridged white horns, pointed ears, cool half-lidded pale violet eyes and dark upper lashes, small mouth, knotted rosette and pendant at her anatomical LEFT ear only (viewer right at rest), lilac bat wings, curled white scaled tail, white dress and white shoes. One small two-eyed blue cloud always nestled against the wing or hair. Rest with knees together slightly to viewer left, tail curling viewer right. The poster crops supply appearance and action references only. Ignore backgrounds and extra clouds. Only for the working state named running, include the pictured plain dark laptop on her knees, head down with alternating keystrokes. Waiting looks up with an open palm. No laptop in other actions.
Style: Pet-safe sprite: compact full-body mascot, readable in a 192x208 cell, clear silhouette, simple face, stable palette/materials, and crisp edges for alpha-preserving sprite extraction. Style `auto`: Infer the most appropriate pet-safe style from the user request and reference images, then keep that exact style consistent across every row. User style notes: Match the approved chibi illustration exactly. Airy silver-white and cool lilac cel shading, fine dark violet linework, crisp compact shapes, no UI, text, detached effects, base, ground or shadows..


Place a single centered pose on a transparent background with real alpha transparency. Keep the full pet visible, compact, readable at 192x208, and easy to animate. Preserve approved reference identity cues. No scenery, text, borders, checkerboard transparency, shadows, glows, detached effects, or extra props. Keep every pixel outside the pet at alpha 0; preserve all foreground colors and genuine translucent sprite edges without a painted backdrop.


Reference images in attachment order:
1. pet reference
2. pet reference
3. pet reference
```
