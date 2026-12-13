# nhonnhon — AI Short Video Studio

Dự án sản xuất video ngắn bằng AI cho YouTube Shorts, TikTok và Reels. Đây là kho quản lý nội dung và quy trình, không phải phần mềm tạo video tự động.

## Thiết lập mặc định (có thể thay đổi)
- Video dọc 9:16, 1080 × 1920, 30 fps, MP4/H.264; thời lượng mục tiêu 20–45 giây.
- Thử nghiệm ban đầu: kể chuyện bằng hình ảnh, không phụ thuộc lời thoại; không chốt thị trường, ngách hay công cụ trả phí.
- Mỗi video có một ID, kịch bản, shot list, prompt, hồ sơ quyền sử dụng và bản xuất đã kiểm tra.

## Bắt đầu
1. Đọc [quy trình](docs/WORKFLOW.md) và [quy chuẩn](docs/STYLE_GUIDE.md).
2. Chọn ý tưởng trong [backlog](research/IDEAS.md).
3. Sao chép [mẫu gói sản xuất](templates/EPISODE.md) vào episodes/<ID>/production.md.
4. Thực hành với [SHORT-001](episodes/SHORT-001/production.md) — Chú robot và mầm xanh.
5. Cập nhật [bảng tiến độ](production/tracker.csv) và [chỉ số](production/metrics.csv).
6. Chỉ đăng sau khi hoàn thành [checklist](docs/QA_PUBLISH.md).

## Cấu trúc
- docs/: quy trình, hình ảnh và kiểm duyệt.
- research/: giả thuyết nội dung và ý tưởng.
- templates/: mẫu tái sử dụng.
- episodes/: gói sản xuất từng video.
- production/: theo dõi tiến độ và kết quả.
- assets/ và exports/: dữ liệu media lưu cục bộ, không commit mặc định.

## Lưu ý
Repo công khai: không đưa API key, thông tin cá nhân, tài sản chưa được phép công bố hoặc video thô lên GitHub. Không đăng lại nội dung người khác trái phép. Công cụ AI, chi phí, thị trường và lịch đăng sẽ được chọn sau khi thử nghiệm. Chưa có ảnh/video render hoặc tài khoản nền tảng được kết nối.
