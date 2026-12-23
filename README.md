# HUBT Quiz — bản thử nghiệm
Node.js 20+. Chạy `npm install`, đặt biến môi trường ADMIN_TOKEN bằng chuỗi ngẫu nhiên dài, rồi `npm start`. Mở http://localhost:3000. File .env.example chỉ là mẫu; ứng dụng không tự đọc .env. Có thể dùng `node --env-file=.env server.js` với Node 20.6+ nếu đã tạo .env. Không đưa .env lên GitHub.

Dữ liệu lưu trong DATA_DIR (mặc định ./data). Hosting phải có ổ đĩa bền vững và sao lưu; ổ tạm sẽ mất dữ liệu khi khởi động lại. Chạy một instance duy nhất. ADMIN_TOKEN bắt buộc để dùng trang quản trị; nhập token ở giao diện quản trị. Không chia sẻ token. Dùng HTTPS khi triển khai.

Sinh viên gửi PDF có văn bản; quản trị xem văn bản trích xuất, nhập JSON câu hỏi và đáp án (answer đánh số từ 0), rồi duyệt. PDF scan cần nhập tay. Không tự động chuyển dấu * thành đáp án. Không có gửi email, đăng nhập sinh viên hay đồng bộ Supabase trong bản này. Thông tin họ tên/lớp và kết quả lưu trong data/db.json; chỉ thu thập khi có sự đồng ý, đặt chính sách lưu giữ và sao lưu trước khi dùng thật. Chưa có cơ chế chống spam hay xác thực danh tính; chỉ dùng thử quy mô nhỏ, không triển khai công khai với dữ liệu thật trước khi hoàn thiện vận hành và bảo vệ dữ liệu.
