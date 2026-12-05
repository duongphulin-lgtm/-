# 学习汉语 — Ứng dụng tự học tiếng Trung (v6)

## Nâng cấp ở bản v6
- **Ôn tập dạng flashcard:** thẻ trung tâm, Hán tự lớn, Pinyin bật/tắt, loa, nhận diện giọng nói (nếu trình duyệt hỗ trợ), nút Viết, tiến độ, trộn và chuyển thẻ. Hỗ trợ phím ←/→, Space/Enter, S và 1–4.
- **Kiểm tra tập trung:** giao diện toàn màn hình, ẩn thống kê và điều hướng trong lúc làm bài; ẩn/hiện Pinyin; phím 1–4 chọn đáp án, Enter/→ sang câu, Esc thoát. Sau mỗi câu có phản hồi, đáp án và ví dụ (nếu có), có thể gắn cờ từ cần ôn; cuối bài có danh sách từ sai và nút ôn lại.
- **Phân loại từ mới:** gợi ý nhóm theo một bộ từ HSK tích hợp và từ khóa nghĩa tiếng Việt; áp dụng khi thêm từng từ hoặc nhập hàng loạt. Với từ chưa có trong bộ nhận diện, ứng dụng giữ nhóm đã chọn thay vì đoán cấp HSK. Đây là phân loại heuristic ngoại tuyến, không phải từ điển HSK đầy đủ.
- **Thống kê thu gọn:** 4 thẻ thống kê được ẩn mặc định và mở bằng một lần bấm.
- **Giữ nguyên dữ liệu:** tiếp tục sử dụng khóa localStorage `study-ai-v1` của bản trước, không cần xóa dữ liệu.

## Cài đặt như ứng dụng trên màn hình chính (PWA)
- Bản này có `manifest.webmanifest`, biểu tượng ứng dụng và `service-worker.js` để hỗ trợ cài đặt và mở lại khi ngoại tuyến sau lần tải đầu.
- **Quan trọng:** PWA cần được đưa lên một địa chỉ HTTPS (ví dụ GitHub Pages, Netlify hoặc hosting riêng). Mở trực tiếp `index.html` bằng `file://` chỉ dùng được website, không thể cài PWA.
- Android/Chrome: mở URL HTTPS → menu ⋮ → “Cài đặt ứng dụng” hoặc nút “Cài đặt 学习汉语” trong mục Cài đặt.
- iPhone/iPad: mở URL HTTPS bằng Safari → Chia sẻ → “Thêm vào MH chính”.
- Máy tính: mở URL HTTPS bằng Chrome/Edge → chọn biểu tượng cài đặt trên thanh địa chỉ hoặc menu trình duyệt.
- Lần đầu cần có kết nối mạng để tải ứng dụng; sau đó service worker lưu bộ khung ứng dụng để hỗ trợ mở ngoại tuyến. Một số tính năng như nhận diện giọng nói vẫn tùy trình duyệt và kết nối mạng.

## Chạy bản web thông thường
Giải nén ZIP và mở `Study-AI/index.html` bằng Chrome hoặc Edge. Một số tính năng nhận diện giọng nói cần trình duyệt hỗ trợ và có thể yêu cầu quyền micro.
