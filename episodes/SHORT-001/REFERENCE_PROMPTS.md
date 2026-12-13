# SHORT-001 — Reference generation prompts v1.0

9 prompt độc lập bằng tiếng Anh; copy nguyên khối từng prompt. Đây là bản thiết kế chờ duyệt, chưa render. Công cụ chưa được chọn; dùng image reference nếu hỗ trợ, lưu model/version/seed nếu có. Seed không bảo đảm nhất quán.

## R01-FRONT
- File: `R01_front_v001.png`
- Reference input: Không có; đây là ảnh gốc.

```text
A single small rounded ivory service robot R01, original stylized cinematic 3D animation, compact child-sized silhouette, rounded head integrated into torso, glossy near-black front visor with exactly one centered circular cyan eye, two short articulated arms with simple rounded grippers, two stubby legs with rounded feet, exactly one diagonal orange scratch on the robot's anatomical left shoulder, matte warm ivory shell, subtle edge wear. No mouth, eyebrows, text, logos or accessories. Straight-on orthographic front view, neutral standing pose with both feet on the same baseline, arms slightly away from torso, eye facing camera. The robot's anatomical left shoulder appears on the viewer's right; show the orange scratch there only. Neutral light gray seamless studio background, diffuse neutral lighting, soft contact shadow, no dramatic perspective, full body centered with ample margin, square 1:1 reference image.
```

## R01-34
- File: `R01_34_v001.png`
- Reference input: R01-FRONT đã duyệt.

```text
A single small rounded ivory service robot R01, original stylized cinematic 3D animation, compact child-sized silhouette, rounded head integrated into torso, glossy near-black front visor with exactly one centered circular cyan eye, two short articulated arms with simple rounded grippers, two stubby legs with rounded feet, exactly one diagonal orange scratch on the robot's anatomical left shoulder, matte warm ivory shell, subtle edge wear. No mouth, eyebrows, text, logos or accessories. Three-quarter front view, camera rotated approximately 45 degrees toward the robot's left side so the scratched shoulder is visible. Same neutral pose, no mirroring. Neutral light gray seamless studio background, diffuse neutral lighting, soft contact shadow, no dramatic perspective, full body centered with ample margin, square 1:1 reference image. Preserve the exact silhouette, seams, proportions and materials of the approved front image.
```

## R01-SIDE
- File: `R01_left_v001.png`
- Reference input: R01-FRONT + R01-34.

```text
A single small rounded ivory service robot R01, original stylized cinematic 3D animation, compact child-sized silhouette, rounded head integrated into torso, glossy near-black front visor with exactly one centered circular cyan eye, two short articulated arms with simple rounded grippers, two stubby legs with rounded feet, exactly one diagonal orange scratch on the robot's anatomical left shoulder, matte warm ivory shell, subtle edge wear. No mouth, eyebrows, text, logos or accessories. True orthographic left-side profile, camera on the robot's anatomical left, show the one orange shoulder scratch and the visor's side contour; the cyan eye may be partly hidden by perspective, never add an eye to the side. Same standing pose. Neutral light gray seamless studio background, diffuse neutral lighting, soft contact shadow, no dramatic perspective, full body centered with ample margin, square 1:1 reference image. Preserve the exact silhouette, seams, proportions and materials of the approved front image.
```

## R01-BACK
- File: `R01_back_v001.png`
- Reference input: R01-FRONT + R01-34 + R01-SIDE.

```text
A single small rounded ivory service robot R01, original stylized cinematic 3D animation, compact child-sized silhouette, rounded head integrated into torso, glossy near-black front visor with exactly one centered circular cyan eye, two short articulated arms with simple rounded grippers, two stubby legs with rounded feet, exactly one diagonal orange scratch on the robot's anatomical left shoulder, matte warm ivory shell, subtle edge wear. No mouth, eyebrows, text, logos or accessories. True orthographic rear view of exactly the same robot, neutral standing pose, plain rear ivory shell with restrained seam details consistent with the side view. The front visor and cyan eye are fully hidden from behind. The robot's left shoulder is on viewer's left; scratch visible only if its original placement wraps into view. No invented rear lights or extra panels. Neutral light gray seamless studio background, diffuse neutral lighting, soft contact shadow, no dramatic perspective, full body centered with ample margin, square 1:1 reference image. Preserve the exact silhouette, seams, proportions and materials of the approved front image.
```

## E01-WIDE
- File: `E01_wide_v001.png`
- Reference input: Không có; đây là ảnh gốc của địa điểm.

```text
E01, an abandoned futuristic pedestrian plaza, original stylized cinematic 3D animation, matte weathered concrete, muted teal-gray buildings, sparse airborne dust, no humans or animals, no signage. One small seedling with exactly two slightly wilted green leaves rooted in a Y-shaped crack in the dry concrete; a low rectangular concrete bench behind and to the left of the seedling, a tall rounded-corner building to the rear left, a narrow gap between two buildings at the rear right. Warm golden dawn from the physical east, camera-right in the master view. Quiet, hopeful melancholy, tactile matte materials, soft cinematic lighting. Wide vertical 9:16 establishing view, camera facing into the plaza, foreground seedling clearly readable near lower center, bench on mid-left, tall rounded building behind left, sunrise through gap at rear right. Open ground for R01, no robot yet. Deep perspective, moderately wide lens, readable silhouettes, soft dust, no extra vegetation.
```

## E01-MEDIUM
- File: `E01_medium_v001.png`
- Reference input: E01-WIDE đã duyệt.

```text
E01, an abandoned futuristic pedestrian plaza, original stylized cinematic 3D animation, matte weathered concrete, muted teal-gray buildings, sparse airborne dust, no humans or animals, no signage. One small seedling with exactly two slightly wilted green leaves rooted in a Y-shaped crack in the dry concrete; a low rectangular concrete bench behind and to the left of the seedling, a tall rounded-corner building to the rear left, a narrow gap between two buildings at the rear right. Warm golden dawn from the physical east, camera-right in the master view. Quiet, hopeful melancholy, tactile matte materials, soft cinematic lighting. Low ground-level medium shot of the exact same Y-shaped crack and two-leaf seedling, camera on the same side of the action axis as the master, leave open space to the left for a kneeling robot, bench and buildings softly recognizable behind, warm light from frame right. Vertical 9:16, moderate depth of field, no robot.
```

## E01-MACRO
- File: `E01_macro_v001.png`
- Reference input: E01-WIDE + E01-MEDIUM.

```text
E01, an abandoned futuristic pedestrian plaza, original stylized cinematic 3D animation, matte weathered concrete, muted teal-gray buildings, sparse airborne dust, no humans or animals, no signage. One small seedling with exactly two slightly wilted green leaves rooted in a Y-shaped crack in the dry concrete; a low rectangular concrete bench behind and to the left of the seedling, a tall rounded-corner building to the rear left, a narrow gap between two buildings at the rear right. Warm golden dawn from the physical east, camera-right in the master view. Quiet, hopeful melancholy, tactile matte materials, soft cinematic lighting. Extreme close-up of the same Y-shaped concrete crack, dark dry soil at the stem base, two slightly wilted leaves at upper frame if visible, exact crack geometry, subtle concrete grains, shallow depth of field, golden rim light from camera-right. Do not expose buried roots, add water, or add new plants. Vertical 9:16.
```

## E01-ALT
- File: `E01_alt_v001.png`
- Reference input: E01-WIDE + E01-MEDIUM.

```text
E01, an abandoned futuristic pedestrian plaza, original stylized cinematic 3D animation, matte weathered concrete, muted teal-gray buildings, sparse airborne dust, no humans or animals, no signage. One small seedling with exactly two slightly wilted green leaves rooted in a Y-shaped crack in the dry concrete; a low rectangular concrete bench behind and to the left of the seedling, a tall rounded-corner building to the rear left, a narrow gap between two buildings at the rear right. Warm golden dawn from the physical east, camera-right in the master view. Quiet, hopeful melancholy, tactile matte materials, soft cinematic lighting. Alternate view from a camera offset approximately 30 degrees to the left of the master, on the same side of the action axis, showing the identical plaza layout, bench, rounded building, gap and Y-shaped crack in geometrically plausible perspective. Keep sun fixed in world space and on the right side of frame for this camera, do not mirror or relocate landmarks. Vertical 9:16.
```

## E01-LIGHT
- File: `E01_light_v001.png`
- Reference input: E01-WIDE đã duyệt.

```text
E01, an abandoned futuristic pedestrian plaza, original stylized cinematic 3D animation, matte weathered concrete, muted teal-gray buildings, sparse airborne dust, no humans or animals, no signage. One small seedling with exactly two slightly wilted green leaves rooted in a Y-shaped crack in the dry concrete; a low rectangular concrete bench behind and to the left of the seedling, a tall rounded-corner building to the rear left, a narrow gap between two buildings at the rear right. Warm golden dawn from the physical east, camera-right in the master view. Quiet, hopeful melancholy, tactile matte materials, soft cinematic lighting. Lighting key of the identical master composition, emphasizing cool ambient fill, warm golden east sunlight entering from camera-right and long soft shadows extending toward camera-left. Preserve all architecture, seedling position and materials; no change of time of day, no split-screen, no labels. Vertical 9:16.
```

## Negative / constraint chung
Robot: extra eyes, mouth, extra limbs, missing limbs, mirrored scratch, duplicated scratch, color shift, changed proportions, text, watermark, logos. Bối cảnh: extra plants, duplicated seedling, altered landmarks, mirrored layout, heavy rubble, neon, people, animals, text, watermark. Nếu công cụ không hỗ trợ negative prompt, ghi thành câu yêu cầu tránh trong prompt chính. Không ép nhìn thấy chi tiết bị khuất.

## Trình tự
1. Tạo và duyệt R01-FRONT; dùng chính ảnh này làm reference cho 3 góc còn lại. Duyệt cả 4 trước khi dùng.
2. Tạo và duyệt E01-WIDE; dùng ảnh master và ảnh medium đã duyệt cho các góc phụ. Không dùng lật ngang để thay góc máy.
3. Kiểm tra hình học, màu, dấu xước theo bên cơ thể, vị trí cây/bench/toà nhà, ánh sáng cố định trong không gian. Chỉ sau khi duyệt mới tạo keyframe S01–S06. Ảnh vuông cho robot; 9:16 cho bối cảnh; ảnh shot luôn 9:16. Giữ asset cục bộ theo .gitignore, ghi đường dẫn và quyền sử dụng; repo public.

## Nhật ký duyệt
| ID | Model/version | Seed (nếu có) | File / version | Duyệt |
|---|---|---|---|---|
| R01-FRONT | ChatGPT Image Generation | — | R01_front_v001.png | Approved by owner in chat |
| R01-34 | ChatGPT Image Generation | — | R01_34_v001.png | Approved by owner in chat |
| R01-SIDE | ChatGPT Image Generation | — | R01_left_v001.png | Approved by owner in chat |
| R01-BACK | ChatGPT Image Generation | — | R01_back_v001.png | Approved by owner in chat |
| E01-WIDE | ChatGPT Image Generation | — | E01_wide_v002.png | Approved by owner in chat |
| E01-MEDIUM | ChatGPT Image Generation | — | E01_medium_v001.png | Approved by owner in chat |
| E01-MACRO | ChatGPT Image Generation | — | E01_macro_v001.png | Approved by owner in chat |
| E01-ALT | ChatGPT Image Generation | — | E01_alt_v001.png | Approved by owner in chat |
| E01-LIGHT | ChatGPT Image Generation | — | E01_light_v001.png | Approved by owner in chat |

- R01-FRONT v001: rendered 2026-12-13 in ChatGPT. Image remains in the conversation, not committed to the public repository. Awaiting owner approval before creating other views.

- R01-FRONT v001: owner approved in chat.
- R01-34 v001: rendered 2026-12-13 using R01-FRONT as visual reference; pending owner approval. Image remains in chat, not committed to public repo. Next: R01-SIDE after approval.

- R01-34 v001: owner approved in chat.
- R01-SIDE v001: rendered 2026-12-13 from approved character references; pending owner approval. Image remains in chat, not committed to public repo. Next: R01-BACK after approval.

- R01-SIDE v001: owner approved in chat. Next: R01-BACK.

- R01-BACK v001: rear 180-degree view rendered 2026-12-13 in chat, based on the three approved R01 views. Pending owner approval. Rear seam and panel details are inferred, not independently verified against a 3D model. Image remains in chat, not committed to public repo. Character reference progress: 4/4 rendered, 3/4 approved; next E01-WIDE after approval.

- R01-BACK v001: owner approved in chat. All four core R01 views approved (4/4). Next: E01-WIDE. Image files remain in chat; only the production log is committed.

- E01-WIDE v001: vertical 9:16 master environment rendered in chat on 2026-12-13, pending owner approval. QA exception: extra moss and vines appeared on architecture and pavement despite the no-extra-vegetation guideline; owner should review before locking the master. Image remains in chat, not committed to public repo. Next: E01-MEDIUM after master approval or correction.

- E01-WIDE revision attempts after owner's 'ok' (interpreted as consent to remove vegetation): two outputs failed QA (extra vegetation and unwanted text/layout). Neither is accepted as a production reference. Keep E01-WIDE v001 as candidate only, pending explicit decision to accept original with vegetation or approve a clean revision. Environment approval remains 0/5; 1/5 master candidates rendered. No image files committed.

- E01-WIDE v002: clean revision of original v001, rendered in chat on 2026-12-13; replaces failed revision attempts as current candidate. Pending owner approval. Image file remains in conversation, not committed to public repo. Environment approval 0/5; next E01-MEDIUM after approval.

- E01-WIDE v002: owner approved in chat. Master environment locked; v001 and failed revisions are superseded. Environment approval 1/5; next E01-MEDIUM using v002. Image remains in chat, not committed to the repository.

- E01-MEDIUM v001: rendered 2026-12-13 in chat based on approved E01-WIDE v002. Pending owner approval. QA notes: leaf surface shows small dew-like highlights and tiny shoots at the stem base; these differ from the dry single-seedling guideline and should be reviewed before locking. Environment progress 2/5 rendered, 1/5 approved. Image remains in chat, not committed to public repo. Next E01-MACRO after approval or correction.

- E01-MEDIUM v001: owner approved in chat.
- E01-MACRO v001: rendered in chat on 2026-12-13 using approved environment views. Pending owner approval. QA: visible dew droplets and small green shoots at the base persist from medium reference; for pre-watering S04, prefer a dry variant without droplets or extra shoots. Environment progress 3/5 rendered, 2/5 approved. Images remain in chat, not committed. Next E01-ALT after approval or correction.

- E01-MACRO v001: owner approved in chat. Environment reference progress 3/5 approved. Pre-watering shots should use dry leaves and soil, without extra shoots, as noted in QA. Next: E01-ALT using approved E01-WIDE v002 and E01-MEDIUM v001. Images remain in chat, not committed to repo.

- E01-ALT v001: rendered in chat on 2026-12-13 using E01-WIDE v002 and E01-MEDIUM v001 as visual references. Pending owner approval. QA: approximate alternate leftward camera framing; exact 30-degree camera geometry cannot be verified from generated images. Minor green shoots at plant base remain; omit these in shot production for continuity with the master. Environment progress 4/5 rendered, 3/5 approved. Image remains in chat, not committed to repo. Next: E01-LIGHT after approval.

- E01-ALT v001: owner approved in chat.
- E01-LIGHT v001: rendered in chat as a lighting study. Pending owner approval. Warm key from screen right, cool ambient fill, elongated shadows toward left. QA: framing resembles E01-ALT rather than exact master framing; small shoots remain at stem base, omit in final keyframes. Use as lighting reference only; E01-WIDE v002 remains master geometry. Environment 5/5 rendered, 4/5 approved. Image files remain in chat, not committed to repository.

- E01-LIGHT v001: owner approved in chat. All nine core reference views approved (R01 4/4, E01 5/5). E01-WIDE v002 remains master geometry; E01-LIGHT is lighting-only. In S01–S04 use dry leaves and soil before the drop lands, no extra shoots, moss or vines; keep two leaves and fixed dawn direction. Next: S01 keyframe, then S02–S06. Image files remain in chat; only the production log is committed.
