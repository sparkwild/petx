# animation-1

内置 ImageGen · `transparent_background=true`

## 输入顺序

1. 本轮基准图
2. 分格排版参考
3. V2 透明基准图
4. 原稿 Q 版裁片
5. 原稿动作裁片

## 生成提示

```text
Create a 1024×1024 canvas with 4 horizontal animation strip(s) for Frost Dragon, ordered top to bottom. Read each row left to right. Follow the guide for spacing only. Keep the background and gutters transparent and omit the guide lines. Keep complete figures separated, with the same camera, identity and apparent body size. Each row has exactly FOUR complete bodies, one centered inside each guide cell, transparent space above the horns, below the shoes and between all wings. Do not draw the guides. Ground the style, anatomy, markings and attachments in the canonical base.

Frost Dragon, as in the transparent reference. Keep the same large head, silver-white flowing hair with one upcurl, two ridged white horns, pointed ears, cool half-lidded pale violet eyes and dark upper lashes, small mouth, knotted rosette and pendant at her anatomical LEFT ear only (viewer right at rest), lilac bat wings, curled white scaled tail, white dress and white shoes. One small two-eyed blue cloud always nestled against the wing or hair. These are travel poses with her back visible, NOT seated. Hair trails behind the horns with visible stepping feet. The poster crops supply appearance and action references only. Ignore backgrounds and extra clouds.

Pet-safe sprite: compact full-body mascot, readable in a 192x208 cell, clear silhouette, simple face, stable palette/materials, and crisp edges for alpha-preserving sprite extraction. Style `auto`: Infer the most appropriate pet-safe style from the user request and reference images, then keep that exact style consistent across every row. User style notes: Match the approved chibi illustration exactly. Airy silver-white and cool lilac cel shading, fine dark violet linework, crisp compact shapes, no UI, text, detached effects, base, ground or shadows.

Row 1: up, exactly 4 poses. Look down from steeply overhead. Aim the nose, beak or other leading end toward the top edge of the frame, with the back visible and the body trailing behind. Four successive clearly different footfalls, one stride cycle, wings flexing subtly, do not rotate within this row. Show contact, push-off, flight and landing, or four equivalent phases of the character's own locomotion. Keep its heading steady.

Row 2: down, exactly 4 poses. Look down from steeply overhead. Aim the nose, beak or other leading end toward the bottom edge of the frame, with the back visible and the body trailing behind. Four successive clearly different footfalls, one stride cycle, wings flexing subtly, do not rotate within this row. Show contact, push-off, flight and landing, or four equivalent phases of the character's own locomotion. Keep its heading steady.

Row 3: up-right, exactly 4 poses. Look down from steeply overhead. Aim the nose, beak or other leading end toward the top-right corner of the frame, with the back visible and the body trailing behind. Four successive clearly different footfalls, one stride cycle, wings flexing subtly, do not rotate within this row. Show contact, push-off, flight and landing, or four equivalent phases of the character's own locomotion. Keep its heading steady. We may flip these frames horizontally for the matching left-facing run. Use even lighting and avoid introducing new one-sided details. Preserve any asymmetry already present in the reference.

Row 4: down-right, exactly 4 poses. Look down from steeply overhead. Aim the nose, beak or other leading end toward the bottom-right corner of the frame, with the back visible and the body trailing behind. Four successive clearly different footfalls, one stride cycle, wings flexing subtly, do not rotate within this row. Show contact, push-off, flight and landing, or four equivalent phases of the character's own locomotion. Keep its heading steady. We may flip these frames horizontally for the matching left-facing run. Use even lighting and avoid introducing new one-sided details. Preserve any asymmetry already present in the reference.
```
