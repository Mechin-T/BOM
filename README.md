# BOM GA & Spool 4.1.4 cho Inventor 2024

**[Tải bản thử Windows x64](https://github.com/Mechin-T/BOM/raw/refs/heads/bom-v4.1.4/downloads/BOM-4.1.4.zip)**

Các tệp ở thư mục gốc thuộc bản cũ. Dùng gói trong `downloads` để chạy 4.1.4.

1. Giải nén vào thư mục mới có quyền ghi. Giữ riêng bản cũ.
2. Mở Inventor 2024 và bản sao dự án thử. Kết thúc lệnh đang chạy.
3. Chạy `CHAY_BOM.cmd` hoặc `CHAY_GA.cmd`. Cần .NET Framework 4.8.
4. Bấm **Đọc part** rồi **Xem trước**. Kiểm tra kết quả trước khi ghi.

Bản 4.1.4 sửa lỗi khởi tạo UiTheme và đường dẫn nhật ký bằng cách biên dịch với thư viện tham chiếu .NET Framework 4.8 của Microsoft. Khi thư mục mặc định không cho ghi, ứng dụng thử lưu nhật ký vào thư mục tạm. Hãy dùng trọn gói mới, tránh trộn DLL với 4.1.3.

Bản thử chặn việc cập nhật dòng khi đóng cửa sổ và báo khác biệt đầu tiên khi có thể đối chiếu BOM Spool. Phần mềm vẫn yêu cầu đọc lại khi dữ liệu thay đổi. Lưu riêng nội dung đang sửa trước khi đọc lại.

42 kiểm tra mục tiêu đã đạt trên Mono. Bộ kiểm tra đầy đủ dừng ở DrawToBitmap. Chưa xác minh với Inventor hoặc Excel thật trên Windows.

SHA-256 của gói ZIP

`8f53e1189eb08279959d456519c3c818bc4cb6da6bceb6171af8b39f187dd8f7`
