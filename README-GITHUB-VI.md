# 学习汉语 — GitHub Pages upload package

## Cập nhật vào repository hiện tại
Repository Pages của bạn đang dùng đường dẫn dạng project site `https://duongphulin-lgtm.github.io/-/`. Hãy giữ nguyên cấu trúc thư mục gốc:

1. Giải nén ZIP này trên máy tính.
2. Mở repository GitHub đang xuất bản website.
3. Chọn **Add file → Upload files**.
4. Kéo TẤT CẢ nội dung bên trong thư mục này (đặc biệt `index.html`, `manifest.webmanifest`, `service-worker.js` và thư mục `icons`) vào khu vực upload của repository. Không upload nguyên thư mục `github-ready-v6` lồng vào trong.
5. Chọn **Commit changes** để ghi đè các file cũ.
6. Chờ GitHub Pages triển khai xong, sau đó mở lại `https://duongphulin-lgtm.github.io/-/`.

## Menu cài đặt gọn
- Nút ba chấm `⋮` nằm ở góc trên bên phải thanh tiêu đề.
- Chọn **Cài đặt ứng dụng** để gọi hộp thoại cài đặt gốc của trình duyệt khi trình duyệt hỗ trợ.
- Nếu thiết bị không hỗ trợ lời nhắc cài đặt tự động, trang sẽ hiện hướng dẫn phù hợp.
- Không có khung cài đặt lớn chiếm chỗ trong tab Cài đặt.

## Cài lên điện thoại
- Android: mở trang bằng Chrome; dùng nút `⋮` trong website → **Cài đặt ứng dụng**. Nếu trình duyệt chưa đưa ra hộp thoại, dùng menu Chrome → **Cài đặt ứng dụng / Thêm vào màn hình chính**.
- iPhone: mở bằng Safari → **Chia sẻ** → **Thêm vào màn hình chính**. iOS không cho website tự bật hộp thoại cài đặt như Android.

## Lưu ý quan trọng
Website PWA phải được phục vụ qua HTTPS (GitHub Pages đáp ứng điều kiện này). Một website không thể tự tải/cài ứng dụng mà bỏ qua xác nhận của hệ điều hành; nút cài đặt sẽ gọi hộp thoại chuẩn của trình duyệt khi có thể.
