# animation-3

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

Frost Dragon, as in the transparent reference. Keep the same large head, silver-white flowing hair with one upcurl, two ridged white horns, pointed ears, cool half-lidded pale violet eyes and dark upper lashes, small mouth, knotted rosette and pendant at her anatomical LEFT ear only (viewer right at rest), lilac bat wings, curled white scaled tail, white dress and white shoes. One small two-eyed blue cloud always nestled against the wing or hair. Rest with knees together slightly to viewer left, tail curling viewer right. The poster crops supply appearance and action references only. Ignore backgrounds and extra clouds.

Pet-safe sprite: compact full-body mascot, readable in a 192x208 cell, clear silhouette, simple face, stable palette/materials, and crisp edges for alpha-preserving sprite extraction. Style `auto`: Infer the most appropriate pet-safe style from the user request and reference images, then keep that exact style consistent across every row. User style notes: Match the approved chibi illustration exactly. Airy silver-white and cool lilac cel shading, fine dark violet linework, crisp compact shapes, no UI, text, detached effects, base, ground or shadows.

Row 1: waving, exactly 4 poses. Greeting loop: paw or limb down, raised, tilted, and returning in a friendly attention gesture. Show the greeting through paw, hand, wing, or limb pose only. Do not draw wave marks, motion arcs, lines, sparkles, symbols, or floating effects around the gesture.

Row 2: running-right, exactly 4 poses. Travel toward screen-right in side profile. Keep the ear rosette occluded on the far side. Alternate the two feet in a clear run, hair and tail streaming left. Show contact, push-off, flight and landing, or four equivalent phases of the character's own locomotion. Keep its heading steady. We may flip these frames horizontally for the matching left-facing run. Use even lighting and avoid introducing new one-sided details. Preserve any asymmetry already present in the reference.

Row 3: jumping, exactly 4 poses. Leave sufficient headroom over the seated poses. Show a smaller tucked body in the air so that the soles of the third pose are clearly higher than the other poses. Hover jump loop: anticipation, takeoff, airborne peak, and landing/settle through body height. Show the jump through pose and vertical body position only: anticipation, takeoff, airborne peak, and landing/settle. Do not draw ground shadows, contact shadows, drop shadows, oval shadows, landing marks, dust, smears, bounce pads, or motion marks under the pet. Keep the background outside the pet fully transparent, with alpha 0 and no opaque patches.

Row 4: failed, exactly 4 poses. Blocked/failed loop: slumped or deflated reaction with sad or closed eyes. Show failure through slumped pose, drooping ears/limbs, closed or sad eyes, and lower body position. Tears, small smoke puffs, or tiny stars are allowed only if attached to or overlapping the pet silhouette and kept inside the same frame slot. Do not draw red X marks, floating symbols, detached stars, separated smoke clouds, falling tear drops, dust, or other loose effects.
```
