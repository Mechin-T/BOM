# BOM GA & Spool 4.1.5 cho Inventor 2024

**[Tải ZIP cho Windows x64](https://github.com/Mechin-T/BOM/raw/refs/heads/bom-v4.1.5/downloads/BOM-4.1.5.zip)**

Giải nén gói mới vào thư mục riêng và mở CHAY_BOM.cmd hoặc CHAY_GA.cmd. Cần .NET Framework 4.8. Các tệp ở thư mục gốc của kho thuộc bản cũ. Nếu đang chỉnh bảng ở bản cũ, hãy lưu Excel trước khi chuyển phiên bản. Gói này không kèm cài đặt cá nhân.

## Khi thay đổi mô hình trong Inventor

1. Kết thúc lệnh trong Inventor. Bấm **Đọc part** hoặc **Dùng file đang mở**. Bảng dùng đường dẫn và mã nội bộ của chi tiết để nhận diện trong cùng bản lắp và chế độ BOM. STT không dùng làm khóa.
2. Xem thanh trạng thái và nút **Thay đổi**. Các thay đổi thông thường như số lượng không tự mở hộp thoại đối chiếu. Nếu hai bên cùng sửa một ô, dùng **Chọn nguồn** để kiểm tra. Khi tự đọc Excel, STT bị trùng hoặc không hợp lệ chỉ được phục hồi trong bộ nhớ khi có đủ liên kết hợp lệ.
3. Nếu **Xem trước** phát hiện BOM cũ, ứng dụng thử đọc lại một lần. Nếu chưa ghép đủ dòng, bảng cũ được giữ. Lưu riêng dữ liệu cần giữ rồi bấm **Đọc part**. Kiểm tra lại trước khi duyệt và nhập BOM. Đọc lại không tự ghi vào CAD hoặc Excel.

## Giới hạn nhận diện

Khi đường dẫn đổi, chỉ nối lại chi tiết có mã nội bộ duy nhất ở cả hai bảng, cùng loại tệp, Model State và phiên bản hình học, kèm ít nhất một dấu hiệu trùng về tên tệp, Part Number hoặc thuộc tính. Không dùng tên tệp đơn lẻ để ghép. Bản sao thay thế có thể giữ nguyên cả mã và thuộc tính của bản gốc. Kiểm tra đường dẫn trong **Thay đổi** trước khi ghi. Trường hợp di chuyển cả bản lắp gốc cần kiểm tra riêng.

STT trong dãy liên kết có thể được tính lại theo quy tắc dãy. Khi có nguy cơ mất chỉnh sửa hoặc xung đột với dòng chưa chọn, ứng dụng vẫn có thể yêu cầu xác nhận hoặc dừng ghi.

Đã thử trên Mono với dữ liệu mô phỏng. Bộ kiểm tra đầy đủ dừng ở DrawToBitmap. Chưa xác minh với Inventor và Excel trên Windows. Thử trước trên bản sao dự án.

SHA-256

6df7be0de633f52481c599bd4e1260e46b33b1cd5e8a30880c104bfaa972bca5  downloads/BOM-4.1.5.zip
