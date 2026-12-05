# Người Gieo Ấm – Gửi chiếc áo ấm 2026

Trang HTML tĩnh, không cần npm, database hoặc API. Canvas xuất PNG 1080 × 1920.

## Deploy
1. Tạo repository GitHub mới (ví dụ `nguoi-gieo-am`), upload các file trong thư mục này vào thư mục gốc repository.
2. Vercel → Add New → Project → Import repository. Framework Preset: Other. Không nhập Build Command hay Output Directory tùy chỉnh. Deploy.
3. Mở domain được cấp, nhập tên có dấu và số áo, sao chép link.

Ví dụ: `/certificate.html?name=Nguy%E1%BB%85n%20V%C4%83n%20A&qty=10` hoặc `/certificate/Nguy%E1%BB%85n-V%C4%83n-A/10`.
Slug không dấu sẽ hiển thị không dấu; dùng form để giữ tên có dấu. Không cần tạo file riêng cho từng người.

Nút chia sẻ ảnh dùng Web Share API nếu được hỗ trợ, nếu không sẽ lưu PNG. Instagram/Facebook Story có thể cần chọn ảnh thủ công.

Đây là lời cảm ơn cá nhân hóa, không phải chứng nhận xác thực giao dịch. Tên và số áo nằm trong URL, có thể tự sửa; không đưa thông tin nhạy cảm vào link.
