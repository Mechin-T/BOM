# BOM GA & Spool 4.1.6 cho Inventor 2024

**[Tải ZIP cho Windows x64](https://github.com/Mechin-T/BOM/raw/refs/heads/bom-v4.1.6/downloads/BOM-4.1.6.zip)**

Giải nén gói mới vào thư mục riêng và mở CHAY_BOM.cmd hoặc CHAY_GA.cmd. Cần .NET Framework 4.8. Các tệp ở thư mục gốc của kho thuộc bản cũ. Nếu đang chỉnh bảng ở bản cũ, hãy lưu Excel trước khi chuyển phiên bản. Gói này không kèm cài đặt cá nhân.

## Cách đọc màu trong bảng

- Dòng đang chọn có nền xanh dương. Ô Chọn có dấu tích cho biết dòng được đưa vào BOM.
- Vạch màu ở cột Dãy STT dùng để phân biệt các dãy. Tên dãy vẫn hiển thị bên cạnh.
- Cột Trạng thái dùng xanh lá cho Mới, vàng cho Đã đổi, tím cho Khóa và đỏ hồng cho Xung đột. Dấu gạch ngang nghĩa là chưa có trạng thái nổi bật.
- Bấm Thay đổi để xem chi tiết. Nếu có xung đột, kiểm tra dữ liệu và chọn nguồn trước khi ghi.
- Vào Giao diện để đổi giữa Sáng và Tối.

### Bảng mẫu trên Mono

![Bảng BOM tối](previews/4.1.6/dark.png)

![Bảng BOM sáng](previews/4.1.6/light.png)

## Khi thay đổi mô hình trong Inventor

1. Kết thúc lệnh trong Inventor. Bấm **Đọc part** hoặc **Dùng file đang mở**. Bảng dùng đường dẫn và mã nội bộ của chi tiết để nhận diện trong cùng bản lắp và chế độ BOM. STT không dùng làm khóa.
2. Xem thanh trạng thái và nút **Thay đổi**. Các thay đổi thông thường như số lượng không tự mở hộp thoại đối chiếu. Nếu hai bên cùng sửa một ô, dùng **Chọn nguồn** để kiểm tra. Khi tự đọc Excel, STT bị trùng hoặc không hợp lệ chỉ được phục hồi trong bộ nhớ khi có đủ liên kết hợp lệ.
3. Nếu **Xem trước** phát hiện BOM cũ, ứng dụng thử đọc lại một lần. Nếu chưa ghép đủ dòng, bảng cũ được giữ. Lưu riêng dữ liệu cần giữ rồi bấm **Đọc part**. Kiểm tra lại trước khi duyệt và nhập BOM. Đọc lại không tự ghi vào CAD hoặc Excel.

## Giới hạn nhận diện

Khi đường dẫn đổi, chỉ nối lại chi tiết có mã nội bộ duy nhất ở cả hai bảng, cùng loại tệp, Model State và phiên bản hình học, kèm ít nhất một dấu hiệu trùng về tên tệp, Part Number hoặc thuộc tính. Không dùng tên tệp đơn lẻ để ghép. Bản sao thay thế có thể giữ nguyên cả mã và thuộc tính của bản gốc. Kiểm tra đường dẫn trong **Thay đổi** trước khi ghi. Trường hợp di chuyển cả bản lắp gốc cần kiểm tra riêng.

STT trong dãy liên kết có thể được tính lại theo quy tắc dãy. Khi có nguy cơ mất chỉnh sửa hoặc xung đột với dòng chưa chọn, ứng dụng vẫn có thể yêu cầu xác nhận hoặc dừng ghi.

Đã thử trên Mono với dữ liệu mô phỏng. Bộ kiểm tra đầy đủ dừng ở DrawToBitmap. Chưa xác minh với Inventor và Excel trên Windows. Thử trước trên bản sao dự án.

SHA-256

853d9e23ee5eef95c4224261fd55987f70d9c29e8b969075eb9ae59136ad3ba7  downloads/BOM-4.1.6.zip
