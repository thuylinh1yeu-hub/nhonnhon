# SHORT-001 — Image-to-Video v1.0
Ngày 2026-12-13. 6/6 keyframe đã được chủ dự án duyệt trong chat, gồm S06. Chưa render clip. Các file dưới đây là tên quy ước để lưu cục bộ; ảnh gốc vẫn nằm trong cuộc trò chuyện, chưa upload repo công khai.

## Thiết lập chung
- Input: keyframe đã duyệt đúng phiên bản, dùng làm start frame. Nếu model hỗ trợ reference bổ sung, dùng R01-FRONT/34 và E01-WIDE v002; không lấy bản bị loại.
- Mỗi clip 5 giây, 9:16, motion thấp, camera nhẹ; model chưa chọn. Nếu chỉ có độ dài khác, tạo take đủ dài và trim sạch về 5 giây. Không kéo tốc độ làm méo chuyển động.
- Master hậu kỳ 1080×1920, 30fps CFR, 150 frame/shot, 900 frame tổng; MP4 H.264 + AAC 48kHz. Đây là target export, không khẳng định model render native thông số này.
- Tắt audio AI nếu tùy chọn có sẵn; dựng SFX/nhạc riêng. Lưu model/version, seed nếu có, reference, take, ngày, QA và quyền thương mại.
- Mỗi shot thử 1–2 take trước khi mở rộng. Không dùng frame bị lỗi làm đầu vào cho shot kế tiếp.

## Prompt khóa chung (append to each prompt)
```text
Preserve the exact input image identity and composition, original stylized cinematic 3D animation, one R01 robot with one circular cyan eye in a black visor, worn ivory shell and left-shoulder orange marker whenever visible, consistent E01 geometry, fixed sunrise from screen right, stable exposure and color. No morphing, extra limbs, duplicated characters, new eyes, mirrored markings, warping, flicker, jitter, random objects, new vegetation, text, logos, watermark, cuts or transitions inside shot.
```
Nếu hỗ trợ negative prompt riêng, chuyển các ràng buộc phủ định vào đó. Không đảm bảo model tuân thủ tuyệt đối; QA từng take.

## S01 | 00–05s
Input: `SHORT-001_S01_composite_v004.png` (tên lưu cục bộ đề xuất).
Output: `SHORT-001_S01_take01.mp4`.

```text
Use the supplied image as the exact opening frame. A very slow, straight camera push-in toward the two-leaf seedling in the foreground. The small ivory robot in the middle distance stays planted, pauses, and makes only a slight downward head/body inclination as it notices the plant. Sparse dust drifts gently. Preserve the original robot silhouette, one circular cyan eye, left shoulder marking, buildings, bench, crack and golden dawn from the right. No walking cycle, no new objects. Settle for the last half second.
```

- Nhịp: 0–1s giữ khung; 1–4.5s tiến máy chậm, robot chú ý; 4.5–5s giữ.
- Audio: Gió nhẹ xuyên suốt; một tiếng servo nhỏ khoảng 3s.
- QA: Robot không trượt chân hay lớn lên; nếu model làm méo composite, dùng pan/zoom 2D trên ảnh gốc.

## S02 | 05–10s
Input: `SHORT-001_S02_composite_v004.png` (tên lưu cục bộ đề xuất).
Output: `SHORT-001_S02_take01.mp4`.

```text
Animate the exact supplied kneeling robot and seedling composition. Locked low camera. The robot makes a tiny, mechanically plausible forward inclination of the head and upper body toward the two leaves, hands stay near its knees. Both feet and knees maintain contact with the pavement. The two leaves tremble very slightly in a dry breeze. Preserve all source character features, no new joints, no eye changes, no reaching or touching the plant, no water yet. End in a stable pose.
```

- Nhịp: 0–1s tĩnh; 1–3.5s nghiêng nhẹ; 3.5–5s giữ.
- Audio: Servo mềm, tiếng lá rất khẽ.
- QA: Kiểm tra vết cam/cổ của tư thế đã chấp nhận; không để phát sinh thêm sai lệch. Nếu cần chỉ dùng chuyển động thân trên hoặc 2D.

## S03 | 10–15s
Input: `SHORT-001_S03_v001.png` (tên lưu cục bộ đề xuất).
Output: `SHORT-001_S03_take01.mp4`.

```text
Start exactly from the supplied image. Keep the kneeling robot steady. With tiny controlled wrist movements, the robot moves the detached brass-colored cap slightly away from the clear glass vial, then tilts the vial gently toward the exposed soil next to the seedling. The cap remains in its other hand. Preserve the vial shape, threaded rim, gripper geometry and single cyan eye. No water exits during this shot; no stream, no extra droplets. A gentle short push-in emphasizes the vial. End with the vial prepared to pour.
```

- Nhịp: 0–2s tách nắp nhẹ; 2–4.5s nghiêng lọ; 4.5–5s giữ.
- Audio: Tiếng kim loại/thủy tinh nhỏ; nhạc nâng nhẹ.
- QA: Ảnh đầu đã có nước dư; không biến lượng nước đột ngột. Chốt một giọt rơi ở S04; nếu cap/hand biến dạng, giảm motion và cắt sớm.

## S04 | 15–20s
Input: `SHORT-001_S04_v001.png` (tên lưu cục bộ đề xuất).
Output: `SHORT-001_S04_take01.mp4`.

```text
Use the supplied macro image as the exact first frame. Keep the camera locked and the robot hand and clear brass-rimmed vial steady. The existing single hanging droplet elongates slightly, separates once, and falls naturally under gravity onto the exposed soil beside the stem. Do not force a curved trajectory: if the source alignment is obstructed by a leaf, use a corrected starting frame or a separate macro insert of the impact. Only one drop, no stream, no second drop, no oversized splash. A small localized patch of soil darkens on contact. The plant and both leaves remain unchanged until the next shot. Hold briefly after impact.
```

- Nhịp: 0–1.5s giọt căng; 1.5–3s tách/rơi; 3–5s đất thấm và giữ. Thời điểm rơi phụ thuộc kết quả render; slow motion nhẹ nếu cần.
- Audio: Giảm nhạc trước lúc rơi; đồng bộ tiếng giọt tại điểm chạm thực tế.
- QA: Bắt buộc giọt tới đất; kiểm tra không xuyên lá. Nếu không render được, dùng insert đất hoặc compositing giọt riêng. Không tăng lượng nước.

## S05 | 20–25s
Input: `SHORT-001_S05_v001.png` (tên lưu cục bộ đề xuất).
Output: `SHORT-001_S05_take01.mp4`.

```text
Start from the supplied shallow-focus close-up. The same two main leaves slowly lift a few degrees and become slightly more taut in a subtle fictional recovery. Keep the stem rooted, leaf count and shape constant, no growth, no new shoots, no magical particles. Existing soil moisture stays localized and does not spread; no extra droplets appear. R01 stays softly blurred and makes at most a small attentive inclination. The camera is nearly locked, with a tiny focus adjustment only if needed. Maintain golden dawn direction.
```

- Nhịp: 0–1s giữ; 1–4s hai lá nâng nhẹ; 4–5s giữ.
- Audio: Gió mềm, hợp âm ấm tăng dần.
- QA: Ảnh có chồi phụ và nước dư đã được chấp nhận; không phát sinh thêm. Nếu sửa bản đầu, dùng cùng nhận diện cây; hồi phục là hư cấu.

## S06 | 25–30s
Input: `SHORT-001_S06_v001.png` (tên lưu cục bộ đề xuất).
Output: `SHORT-001_S06_take01.mp4`.

```text
Begin with the exact approved seated robot and recovered two-leaf seedling. Very slow smooth camera pull-back, no orbit. The robot remains seated with hands on its lap and subtly looks toward the warm sunrise on screen right through a small plausible head/body inclination, without changing its face or joints. The two leaves sway gently once in a light breeze. Keep the bench, architecture, Y-shaped crack, sunrise position and shadows stable. No additional characters, objects or vegetation. Settle into a calm final composition and hold the last second.
```

- Nhịp: 0–1s giữ; 1–4s lùi máy chậm; 4–5s giữ kết.
- Audio: Hợp âm kết, gió giảm; fade âm thanh 28.5–30s.
- QA: Không biến mắt thành hai mắt, không đứng dậy, không mọc thêm lá; nếu máy lùi gây dựng lại hình học, dùng 2D zoom-out nhẹ trên ảnh gốc.

## Timeline và âm thanh
Hard cut tại 5, 10, 15, 20, 25 giây; không chồng hình làm giảm thời lượng. Gió nền liên tục, nhạc không lời nhẹ bằng piano/pad, không dùng bài có bản quyền chưa cấp phép; âm lượng hiệu ứng đủ rõ và tránh clipping. Không thoại. Nhạc và SFX chưa tạo/chưa chọn giấy phép. Điều chỉnh cue theo frame thực tế sau render. Không coi âm thanh được mô tả là asset hoàn chỉnh.

## Checklist duyệt clip
- [ ] Đúng phiên bản keyframe đầu, 9:16, 5s, không viền đen.
- [ ] So sánh đầu/giữa/cuối shot với reference; giữ số mắt, vai, tỷ lệ, tay, vật thể, vết nứt và hướng sáng.
- [ ] Không rung/méo/chuyển cảnh ngoài ý muốn, không watermark.
- [ ] S04 giọt rơi đúng đất; S05 nâng đúng hai lá, không tăng sinh thực vật; S06 kết ổn định.
- [ ] Duyệt take trước khi chuyển sang shot sau; ghi nguồn và giấy phép.

## Nhật ký render
| Shot | Keyframe | Prompt | Video | QA |
|---|---|---|---|---|
| S01 | Approved | Ready | Not rendered | Pending |
| S02 | Approved | Ready | Not rendered | Pending |
| S03 | Approved | Ready | Not rendered | Pending |
| S04 | Approved | Ready | Not rendered | Pending |
| S05 | Approved | Ready | Not rendered | Pending |
| S06 | Approved | Ready | Not rendered | Pending |

## Google Flow / Veo — S01 provider-specific render plan (2026-12-14)
Owner selected Google Veo. Use Flow, Frames to Video: First, Veo 3.1 Lite if available on the account, portrait 9:16, 6 seconds, one output. Trim to 5 seconds in post; Lite standard generation is 720p, master target remains 1080x1920. Google Help lists 4/6/8 seconds for Lite and retirement of Fast/Quality on Flow from December 5, 2026. Check UI/credits before generating. Start frame: approved SHORT-001_S01_composite_v004.png; no end frame. The source is in chat, not the public repo. Keep generated audio separate/mute in editing if needed.

### S01 Veo prompt v002
```text
One continuous shot. Animate the supplied start frame without redesigning it. A very slow, smooth camera push-in toward the foreground seedling, with minimal perspective change. R01 remains standing in the same place in the middle distance, almost motionless, making only a subtle forward inclination near the middle of the shot. A faint breeze gently moves the two existing leaves. Keep the robot's exact silhouette, single round cyan eye, ivory shell and existing orange shoulder mark unchanged. Preserve the concrete bench, buildings, Y-shaped crack and warm sunrise from screen right. Stable exposure and shadows. Settle into a quiet held composition at the end. Natural faint wind only, no dialogue or music. No cuts, walking, new objects, additional vegetation, character morphing or camera shake.
```

### S01 fallback prompt — camera only plus leaf motion
```text
A single continuous shot with a very subtle straight camera push-in toward the seedling. The robot remains completely still in its original pose. Only the two existing leaves move slightly in a faint breeze. Preserve all geometry, colors, lighting and character details from the supplied first frame. Stable composition, no scene changes, no dialogue or music.
```

QA: compare start/middle/end to approved image, inspect eye count, silhouette, shoulder mark, plant leaf count, bench and crack, shadows, camera stability; reject identity drift. If generation fails twice, use 2D push-in on approved composite rather than more credits. Save raw clip as SHORT-001_S01_veo_take01.mp4; trim to five seconds and store approved take separately. Check platform watermark policy before publishing; do not remove required marks. No generation or credit spend performed by ChatGPT. Render pending.

Official sources: https://support.google.com/flow/answer/16352836 ; https://support.google.com/flow/answer/16353334 ; https://docs.cloud.google.com/gemini/platform/models/video/best-practice ; https://support.google.com/flow/answer/16353333 .
