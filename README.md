# 学习汉语 V6 – GitHub Pages + PWA

## Cập nhật phiên bản
1. Giải nén toàn bộ ZIP này.
2. Mở repository GitHub Pages hiện tại.
3. Chọn **Add file → Upload files**.
4. Kéo toàn bộ nội dung trong thư mục đã giải nén (bao gồm `index.html`, `service-worker.js`, `manifest.webmanifest`, `icons/`) vào repository.
5. Chọn **Commit changes**. Giữ đúng thư mục gốc của website, không tạo thêm thư mục lồng bên ngoài.

## Điểm mới
- Giao diện tối có màu chữ tương phản tốt hơn: chữ trắng trên nút chính, chữ sáng trên nền tối, màu nhấn dễ nhìn.
- Phần **Luyện nói & Đánh giá phát âm** có giao diện đánh giá riêng.
- Nhận diện phần đọc tiếng Trung, đối chiếu từng ký tự với câu mẫu.
- Đánh dấu ký tự khớp, đọc khác, bị thiếu và đọc thừa; có phần gợi ý luyện lại.
- Lưu ý: đây là đối chiếu văn bản từ Speech Recognition, chưa phải hệ thống chấm chính xác thanh điệu/âm vị.
- Đổi mã cache Service Worker để trình duyệt nhận bản mới.

## Cài trên điện thoại
- Android: mở URL HTTPS bằng Chrome → menu trình duyệt → **Cài đặt ứng dụng**.
- iPhone: mở URL HTTPS bằng Safari → **Chia sẻ** → **Thêm vào màn hình chính**.

## Sau khi cập nhật
GitHub Pages có thể mất một chút thời gian để triển khai. Nếu vẫn thấy bản cũ:
- Đóng hẳn ứng dụng/trình duyệt rồi mở lại.
- Nếu đã cài PWA, mở lại sau khi có mạng để Service Worker tải bản mới.
- Có thể thử tải lại trang hoặc xóa dữ liệu website nếu cache cũ vẫn còn.


## Learning areas update
- Added Chinese character writing practice with a 米字格 grid, tracing guide, clear and next-character controls.
- Stroke-order animation uses HanziWriter from a CDN when online; the writing board still works offline.
- Grouped Review and Quiz into one navigation area, and Reading and Speaking into another.
