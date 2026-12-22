# look-grid

内置 ImageGen · `transparent_background=true`

## 输入顺序

1. 16 向方位图
2. 本轮基准图
3. 已核对的标准动作总览
4. 原稿 Q 版裁片
5. V3 待机四帧

## 生成提示

```text
Create one square, four-column by four-row look-direction sprite sheet for Codex pet Frost Dragon. Synthesize all sixteen cells together as a single clockwise gaze sweep on a truly transparent background. Each equal cell contains one full-body view of Frost Dragon with generous transparent gutters on every side. Keep the camera, lighting, palette and materials consistent.

Attachment 1 is the geometric guide. Its arrow directions and degree labels specify the direction of Frost Dragon's gaze in screen coordinates. Omit all lines, labels, arrows, text and backgrounds from the output. Attachment 2 is Frost Dragon's canonical identity. Attachment 3 shows Frost Dragon's approved standard animations. Start from the approved idle posture and keep the same scale and vertical position. Use the pet-specific gaze mechanics below to show the target direction.

Read each row from left to right, then continue on the next row:
Row 1: 0° straight up; 22.5° mostly up with a little screen-right; 45° up and screen-right; 67.5° mostly screen-right with a little up.
Row 2: 90° straight screen-right; 112.5° mostly screen-right with a little down; 135° down and screen-right; 157.5° mostly down with a little screen-right.
Row 3: 180° straight down; 202.5° mostly down with a little screen-left; 225° down and screen-left; 247.5° mostly screen-left with a little down.
Row 4: 270° straight screen-left; 292.5° mostly screen-left with a little up; 315° up and screen-left; 337.5° mostly up with a little screen-left.

The two straight vertical poses have centered horizontal gaze. Opposite horizontal directions must be distinguishable at desktop pet size. Keep every pose fully visible and preserve the pet's distinctive markings. Omit copies, guide artifacts, cast shadows, borders and scenery.

Use attachment 4, the original poster crop, only for identity, omitting background, stone ledge and extra cloud. Match the seated body with hands down and just one blue cloud in attachment 5, the approved idle strip. The result MUST contain exactly 16 figures, four in each of four horizontal rows.

Frost Dragon is seated with knees together angled slightly toward screen-left, shoes, skirt, wing roots, tail coil and one small blue companion anchored in the same place. Keep hands resting on knees in every pose. Only the head turns gently and the eyes track. The long fringe, horns, visible ear, anatomical left rosette and earring follow the skull. Keep the eyes open and show pale violet irises under a dark upper lash. Use the offset of both irises, chin and nose direction together for a clear gaze. For screen-up, lift the chin and eyes centrally, with both eyes level. For screen-down, tuck the chin, show a little more crown and aim the open eyes down centrally. For straight screen-right and screen-left keep the chin level, turn the face clearly sideways. For all diagonals combine lift or dip with the lateral turn. At 22.5 and 157.5 keep a discernible viewer-right offset. At 202.5 and 337.5 keep a discernible viewer-left offset. Preserve the same body, linework, hair, dress and color in all sixteen cells. Keep all tips inside their cells, leave at least a slim transparent gap between neighboring silhouettes, and never draw the guide marks.
```
