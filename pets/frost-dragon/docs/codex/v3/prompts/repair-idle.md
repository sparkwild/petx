# repair-idle

内置 ImageGen · `transparent_background=true`

## 输入顺序

1. 原稿裁片及基准图组合参考
2. 分格排版参考
3. 待机原始姿势

## 生成提示

```text
Create a 1536×1024 canvas with 1 horizontal animation strip(s) for Frost Dragon, ordered top to bottom. Read each row left to right. Follow the guide for spacing only. Keep the background and gutters transparent and omit the guide lines. Keep complete figures separated, with the same camera, identity and apparent body size. Retain intentional jump height. Ground the style, anatomy, markings and attachments in the canonical base.

Frost Dragon, as in the transparent reference. Keep the same large head, silver-white flowing hair with one upcurl, two ridged white horns, pointed ears, cool half-lidded pale violet eyes and dark upper lashes, small mouth, knotted rosette and pendant at her anatomical LEFT ear only (viewer right at rest), lilac bat wings, curled white scaled tail, white dress and white shoes. One small two-eyed blue cloud always nestled against the wing or hair. Rest with knees together slightly to viewer left, tail curling viewer right. The poster crops supply appearance and action references only. Ignore backgrounds and extra clouds. No props, no laptop. Match the last strip reference for seated pose and size exactly.

Pet-safe sprite: compact full-body mascot, readable in a 192x208 cell, clear silhouette, simple face, stable palette/materials, and crisp edges for alpha-preserving sprite extraction. Style `auto`: Infer the most appropriate pet-safe style from the user request and reference images, then keep that exact style consistent across every row. User style notes: Match the approved chibi illustration exactly. Airy silver-white and cool lilac cel shading, fine dark violet linework, crisp compact shapes, no UI, text, detached effects, base, ground or shadows.

Row 1: idle, exactly 4 poses. Calm low-distraction resting loop: subtle breathing, slight open-eyed lid dip, slight head/body bob, and only quiet persona-preserving motion. CRITICAL: idle is the low-distraction baseline state and the first frame is also used as the reduced-motion static pet. Use only subtle idle motion: gentle breathing, a slight open-eyed lid dip, a slight head or body bob, a very small material sway, or another quiet motion that fits the pet persona. Keep the pet essentially in the same pose, facing direction, silhouette, markings, palette, and prop state across all 4 frames. Idle variation must stay calm but still read as animation; do not repeat effectively identical copies across the loop. Do not show waving, walking, running, jumping, talking, working, reviewing, emotional reactions, large gestures, item interactions, or new props. Feet, base, body, or object anchor should remain planted or nearly planted. The first and last frames should be very close visually so the loop feels calm and does not pop.

Repair this observed defect: The last sheet kept her eyes completely closed for over one second, reading like sleep. Give FOUR subtly different natural breaths and slightly lowering lids. Keep both violet irises visible in EVERY pose. Hands rest on knees both elbows lowered. Keep her seated silhouette, feet position, wings, rosette and single cloud identical to the seated strip reference. Four equally spaced full bodies in one horizontal line.
```
