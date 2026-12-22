# animation-2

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

Row 1: waiting, exactly 4 poses. Needs-input loop: expectant asking pose for approval, help, or user input. Show that Codex needs approval, help, or user input through an expectant asking pose. Lift the chin and eyes up at the viewer, extend one hand well forward with the palm open, then hold it out. Keep the motion patient and readable, without turning it into ordinary idle or review.

Row 2: running, exactly 4 poses. All four poses have a clearly visible dark slate laptop on the thighs, as in the action crop. Her gaze is down on the screen while left and right hands alternate key presses. Working loop: focused active-task processing, thinking, typing, scanning, or effortful concentration; not literal foot-running, jogging, sprinting, treadmill motion, raised knees, long steps, pumping arms, or directional travel. Show the pet actively working or processing, as if running a task: focused posture, busy hands or paws, purposeful bobbing, thinking motion, tool or prop motion only if already part of the pet identity, or other non-locomotion activity. Do not show literal foot-running, jogging, sprinting, treadmill motion, raised knees, long steps, pumping arms, directional travel, speed lines, dust clouds, floor shadows, motion trails, or detached motion effects.

Row 3: review, exactly 4 poses. A finger resting at the chin, eyes scanning side to side. Ready-review loop: focused inspection of completed output with lean, blink, narrowed eyes, head tilt, or paw pose. Show review through lean, blink, narrowed eyes, head tilt, or paw/hand position. Do not add magnifying glasses, papers, code, UI, punctuation, symbols, or other new props unless they already exist in the base pet identity.

Row 4: idle, exactly 4 poses. Keep BOTH hands down on the lap, no asking palm. Open violet eyes, slight eyelid dip in pose 2, tiny breath, breathe out. Calm low-distraction resting loop: subtle breathing, tiny blink, slight head/body bob, and only quiet persona-preserving motion. CRITICAL: idle is the low-distraction baseline state and the first frame is also used as the reduced-motion static pet. Use only subtle idle motion: gentle breathing, a tiny blink, a slight head or body bob, a very small material sway, or another quiet motion that fits the pet persona. Keep the pet essentially in the same pose, facing direction, silhouette, markings, palette, and prop state across all 4 frames. Idle variation must stay calm but still read as animation; do not repeat effectively identical copies across the loop. Do not show waving, walking, running, jumping, talking, working, reviewing, emotional reactions, large gestures, item interactions, or new props. Feet, base, body, or object anchor should remain planted or nearly planted. The first and last frames should be very close visually so the loop feels calm and does not pop.
```
