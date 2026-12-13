# SHORT-001 — Chú robot và mầm xanh
Trạng thái: GENERATING — 9/9 ảnh tham chiếu và 6/6 keyframe đã được chủ dự án duyệt trong chat; giai đoạn D Image-to-Video, 6/6 prompt chuyển động đã soạn; 0/6 clip đã render. Định dạng: truyện gốc không lời, 30 giây, 9:16. Mục tiêu: thử cảm xúc thị giác và khả năng nhất quán nhân vật.
## Câu chuyện
Giữa đô thị bỏ hoang, robot nhỏ tìm thấy mầm cây đang héo. Nó che nắng và trao giọt nước cuối cùng. Mầm hồi phục; robot nhìn về phía bình minh.
## Hồ sơ thiết kế
- [Character Reference Sheet R01](CHARACTER_REFERENCE.md)
- [Environment Reference Sheet E01](ENVIRONMENT_REFERENCE.md)
- [9 prompt reference](REFERENCE_PROMPTS.md)
- [Giai đoạn D: Image-to-Video](IMAGE_TO_VIDEO.md)

## Reference lock (tạo và duyệt trước các shot)
R01: small rounded ivory service robot, single cyan circular eye centered on black visor, two short arms, two stubby legs, one orange scratch on left shoulder, no text, no logo.
E01: abandoned futuristic city, cracked concrete, muted teal-gray palette, sparse dust, small green seedling rooted in crack, warm dawn sunlight from screen right.
Phong cách: original stylized 3D animated short, soft cinematic lighting, tactile matte surfaces, vertical 9:16. R01 reference prompt: "Full-body front and separate three-quarter reference of a small rounded ivory service robot, single cyan circular eye centered on black visor, two short arms, two stubby legs, orange scratch on left shoulder, neutral background, original stylized 3D animation, no text, no logo." Tạo reference riêng cho từng góc nếu công cụ gặp lỗi.
## Shot list và prompt (tiếng Anh để tái sử dụng)
Dùng ảnh R01 và E01 đã duyệt làm reference ở mọi shot. Gắn mô tả R01/E01 ở trên vào từng prompt ảnh nếu công cụ không hỗ trợ reference. Negative chung: duplicate robot, extra limbs, changing eye, missing shoulder scratch, warped geometry, flicker, unwanted text, watermark.
### S01 | 00–05s | Hook
- Image: "Wide vertical establishing shot, R01 small in abandoned city E01, vivid green seedling visible in foreground crack, warm dawn from right, stylized 3D cinematic animation, 9:16."
- Video: "Slow push-in toward the vivid green seedling, robot notices and stops in background, drifting dust only, preserve robot and seedling identity."
- Audio: wind, one soft mechanical footstep; hard cut.
### S02 | 05–10s | Phát hiện
- Image: "Medium close shot, R01 kneeling beside the wilted seedling in E01, cyan eye reflecting green leaves, orange scratch visible, shallow depth of field, 9:16."
- Video: "Robot gently tilts head and leans closer, locked camera, leaves tremble slightly, keep eye and limbs stable."
- Audio: subtle servo, soft leaf rustle.
### S03 | 10–15s | Lựa chọn
- Image: "Close-up of R01 holding a tiny clear water vial above the cracked ground, one drop inside, wilted seedling below, warm side lighting, 9:16."
- Video: "Robot carefully tips the vial, one water droplet gathers at the lip, slow macro camera, keep hand and vial geometry stable."
- Audio: quiet glass movement; music builds.
### S04 | 15–20s | Cao trào
- Image: "Macro of a single droplet at the vial lip directly above dark soil and roots of E01 seedling, robot arm partially visible, golden rim light, 9:16."
- Video: "Single droplet falls into soil and is absorbed, camera remains still, realistic water motion, no sudden growth or morphing."
- Audio: distinct water drop, gentle musical accent.
### S05 | 20–25s | Hồi phục
- Image: "Close-up of the same seedling, two small green leaves slightly drooping, damp soil, R01 softly blurred behind, dawn glow, 9:16."
- Video: "Leaves gradually lift a little in a stylized fictional recovery, subtle focus shift to R01, no new leaves or change in plant identity."
- Audio: soft breeze, rising warm chord.
### S06 | 25–30s | Kết
- Image: "Medium wide vertical shot, R01 seated next to the same upright seedling in E01, golden dawn on the right, peaceful composition, 9:16."
- Video: "Slow pull-back as robot looks toward sunrise, seedling gently sways, stable identity, end on a calm held frame."
- Audio: wind fades and music resolves.
## Dựng
6 clip × 5 giây = 30 giây; cắt tại 05/10/15/20/25. Không thoại, không chữ bắt buộc; thêm fade âm thanh cuối. Xuất 1080x1920 MP4, 30fps.
## Metadata nháp
Title EN: The Last Drop | AI Animated Short
Title VI: Giọt nước cuối cùng | Phim ngắn AI
Description: An original fictional AI-assisted animated short about a tiny robot and a seedling. / Một câu chuyện hư cấu ngắn về robot nhỏ và mầm xanh.
Thumbnail: robot nhìn mầm xanh, tương phản xanh lá và nền xám, không cần chữ.
## Quyền sử dụng và QA
Kịch bản/prompt gốc được soạn cho dự án; ảnh tham chiếu và ảnh thử được render trong chat, chưa commit file ảnh; chưa có nhạc được cấp phép. Ghi từng nguồn/model và điều khoản thương mại trước khi dùng. Đây là hư cấu, không phải mô phỏng sinh học. Chưa duyệt/đăng; dùng checklist của dự án.

## Keyframe production log
| Shot | Status | Version |
|---|---|---|
| S01 | Approved by owner in chat | v004 (composite) |
| S02 | Approved by owner in chat | v004 (composite) |
| S03 | Approved by owner in chat with QA caveats | v001 |
| S04 | Approved by owner in chat with QA caveats | v001 |
| S05 | Approved by owner in chat with QA caveats | v001 |
| S06 | Approved by owner in chat | v001 |

S01 QA 2026-12-13: all three generated drafts fail the approved R01 identity and wide establishing composition. Robot appears oversized and cropped in foreground; incorrect side lighting rings/visor, panel design and accessories in drafts. Do not use any as official keyframe. Next attempt must use actual approved R01-FRONT/34 and E01-WIDE v002 inputs, keep full-body robot small in middle distance, two dry leaves in foreground, no extra shoots, no text; do not use rejected drafts as visual reference. Consider separate character/environment compositing or a controlled 3D workflow if identity continues to drift. No image files uploaded to repository.

- S01 composite v004 (2026-12-13): owner agreed to direct compositing. Extracted silhouette from approved R01-FRONT v001, resized and composited on approved E01-WIDE v002; adjusted lighting tint and added contact/cast shadow. Export 1080x1920 PNG, SHORT-001_S01_composite_v004.png. Robot retains source design, full body in middle distance; foreground seedling and background preserved. Robot pose is front-facing; eye direction and shadow are approximations, not a 3D render. Pending owner approval. Image available in conversation only, not committed. Do not proceed as approved until owner confirms.

- S01 composite v004: approved by owner in chat. Locked for production.
- S02 (05–10s), 2026-12-13: two vertical drafts rendered in chat. v001 is the closer candidate (compact robot and single circular cyan eye); orange scratch appears on the wrong shoulder for the shown angle, and extra shoots at the plant base violate the continuity lock. v002 rejected: robot redesigned with two cyan eyes, side ring and different limbs. Neither draft approved. Next: correct v001 with the approved R01 character design and E01-WIDE v002 as master, or generate a separate kneeling pose before compositing. Do not use v002 as reference. All images remain in chat; no image files committed.

- R01-KNEELING pose study (2026-12-13): two standalone studio renders generated in chat for S02 compositing. v002 is a candidate only; shoulder-side continuity still appears reversed relative to approved R01-34, and torso/neck details differ. Requires correction or explicit owner acceptance before compositing. S02 remains unapproved; no image files committed.

- R01-KNEELING v002: owner accepted in chat after QA caveats were disclosed. Approved as a pose/compositing candidate for S02 only, not a replacement for the canonical R01 turnaround. Correct shoulder marking and neck/torso continuity as feasible in S02; remove extra shoots and dew before watering. S02 itself remains unapproved. Image remains in chat, not committed.

- S02 v003: AI scene draft rendered in chat, not selected because of extra shoots and identity drift.
- S02 composite v004 (2026-12-13): direct pixel compositing of accepted R01-KNEELING v002 onto approved E01-WIDE v002, cropped to a medium framing, with warm color adjustment and approximate contact/cast shadow. File SHORT-001_S02_composite_v004.png, 1080x1920 PNG. No added plants or water droplets; the clean master is used. Retains accepted pose's shoulder-side/neck caveat rather than redesigning character; shadow and perspective are approximate 2D. Awaiting owner approval. 2/6 keyframes have review candidates, 1/6 approved. No image files committed.

- S02 composite v004: owner approved in chat; locked for production.
- S03 v001 (10–15s), 2026-12-13: generated vertical keyframe in chat, using the accepted kneeling pose and E01 visual references. Robot holds a small clear vial and opens its brass-colored cap. QA: water volume is visibly greater than one drop; small additional shoots at plant base recur, and the shoulder/neck design retains accepted pose differences. Candidate requires owner review or correction; not approved. Vial and cap are proposed new prop design; keep consistent with S04 if accepted. No image files committed. 2/6 keyframes approved; 3/6 have candidates or approval.

- S03 v001: owner accepted in chat after QA caveats disclosed. Lock the clear glass vial and brass-colored cap as prop reference for S04; show exactly one falling drop and omit extra shoots in S04. Existing S03 water volume and shoulder/neck differences remain noted. Next: S04 keyframe. Images remain in chat, not committed.

- S04 v001 (15–20s), 2026-12-13: generated vertical macro keyframe in chat using the accepted R01 pose, S03 clear vial with brass-colored rim, and E01 dawn visual references. One visible drop hangs from the vial lip; it has not fallen yet. QA caveats: some residual water remains inside the vial, small additional shoots are visible at the seedling base, and droplet trajectory may intersect a leaf instead of the exposed soil. R01 retains previously accepted pose differences. Before animation, ensure only one falling drop reaches soil, preserve the vial and two principal leaves, and remove extra shoots if feasible. Candidate awaiting owner approval. 4/6 keyframes have review candidates or approval; 3/6 approved. Image remains in chat; no image file committed.

- S04 v001: owner accepted in chat after QA caveats disclosed. Next S05: same seedling, exactly two main leaves, damp soil only around stem after the drop lands, no extra shoots or sudden new growth, R01 softly blurred behind; maintain dawn light from right. S04 animation must direct one drop onto soil. Images remain in chat, not committed.

- S05 v001 (20–25s), 2026-12-13: generated vertical 9:16 close-up in chat. Two main leaves in focus, wet soil around stem, R01 softly blurred behind, warm dawn from right. QA caveats: extra thin green shoots at the base and multiple droplets on leaves / excess wetness are visible, inconsistent with the single-drop action and clean E01 master. Candidate awaiting owner review; avoid new growth and keep moisture localized during animation. 5/6 keyframes have candidates or approval, 4/6 approved. Image remains in chat; no image files committed.

- S05 v001: owner approved in chat after QA caveats disclosed. Next S06: medium-wide shot of R01 seated beside the same two-leaf seedling, looking toward dawn; preserve E01-WIDE v002 geometry, warm light from right, no new growth or extra shoots. S05 excess moisture and extra shoots remain documented. Images remain in chat, not committed.

- S06 v001: generated seated robot beside seedling in chat; owner approved before starting phase D. Some minor design/pose differences and small plant details may remain; use approved frame and keep motion subtle. Image not committed.
- Phase D started: 6/6 keyframes approved, 6/6 motion prompts prepared in IMAGE_TO_VIDEO.md with shot beats, audio cues, and QA/fallbacks. No video clips rendered, no provider selected or paid API configured. Next: render and review S01 take01 using approved S01 composite v004. Image and video assets remain local/chat, not uploaded to public repository.
