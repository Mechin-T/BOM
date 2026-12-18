# BOM GA & Spool 4.1.10 cho Inventor 2024

[Tải ZIP cho Windows x64](https://github.com/Mechin-T/BOM/raw/refs/heads/bom-v4.1.10/downloads/BOM-4.1.10.zip)

Giải nén gói mới vào thư mục riêng và mở CHAY_BOM.cmd hoặc CHAY_GA.cmd. Cần .NET Framework 4.8. Các tệp ở thư mục gốc của kho thuộc bản cũ. Nếu đang chỉnh bảng ở bản cũ, hãy lưu Excel trước khi chuyển phiên bản. Gói này không kèm cài đặt cá nhân.

## Tạo nháp và ghi vào Inventor

1. Chọn dòng mẫu rồi bấm Tạo part ảo. Dòng Nháp nằm ngay dưới dòng mẫu, có mã riêng và QTY ban đầu là 1. Bước này chỉ thêm dòng trên bảng. Bộ đếm Thay đổi dành cho chênh lệch với Inventor.
2. Sửa Part Number, Spec và QTY. Ctrl+Z để hoàn tác. Có thể mở menu Dãy STT trên dòng nháp và chọn Bỏ part ảo nháp. Lưu Excel nếu muốn đóng phần mềm và tiếp tục sau. Dòng nháp đã tích Chọn cũng xuất hiện trên tab Spool khi lưu Excel. Kiểm tra trước khi gửi bảng cho người khác.
3. Tích Chọn các dòng cần ghi. Bấm Xem trước BOM chính để xem danh sách part ảo sẽ tạo, bấm Duyệt tạo rồi Nhập BOM. Đóng cửa sổ xem trước sẽ không tạo part. Lệnh ghi riêng thuộc tính một dòng dành cho part đã có.
4. Lưu assembly trong Inventor sau khi ghi thành công. Phần mềm sẽ thử lưu Excel sau khi Nhập BOM. Nếu Excel báo lỗi, giữ bảng, lưu Excel lại và kiểm tra trước khi đóng. Dòng bỏ chọn vẫn là nháp. Khi mở lại, cần dùng đúng assembly và Excel tương ứng.
5. Dùng phiên bản 4.1.10 để mở Excel có dòng nháp. Bản cũ chưa hiểu dấu nháp. Dòng đã tạo thật ở phiên bản cũ vẫn là part thật trong assembly, phần mềm không tự xóa.

## Part ảo trung tính

- Part Number và mô tả đang hiển thị được lấy một lần. Toàn bộ mô tả nằm trong ô Spec (Quy cách nhập tay). Ví dụ khi đổi Pipe thành Plate, thay cả nội dung Spec bằng quy cách tấm. Nếu chỉ đổi tên, mô tả vẫn giữ nguyên để bạn sửa tiếp.
- Không sao chép trường chiều dài, vật liệu, Schedule, vị trí hay số lượng của mẫu. Những thông tin đó nếu có trong mô tả ban đầu chỉ là chữ. Dòng mới vẫn cần tên và mô tả. Không tự áp điều kiện riêng của Pipe hoặc Valve theo tên.
- Sau khi duyệt và Nhập BOM, mỗi part ảo nháp được chọn tạo một vị trí trong Inventor. Không tạo file .ipt. Các part ảo cũ giữ cấu trúc đã lưu.
- Các ca thử đổi kiểu viết hoa đường dẫn đã giữ QTY. Nếu số lượng part ảo trên Excel không khớp bản ghi liên kết, ứng dụng dừng đọc và báo vị trí. Hãy dùng bản sao lưu đúng.
- Đã qua 87 lượt kiểm tra bằng dữ liệu mô phỏng cho part ảo mới. Chưa xác minh trực tiếp việc tạo đối tượng trên Inventor 2024. Hãy thử trên bản sao.

## Sửa QTY part ảo

- Nhấp đúp ô QTY của part ảo có định danh và không bị khóa, nhập số nguyên dương rồi bấm Áp dụng. Ví dụ 12* là số nhập tay. Dùng Ctrl+Z hoặc Ctrl+Y để hoàn tác hoặc làm lại.
- Chọn Dùng QTY Inventor để bỏ số nhập tay. QTY part thật và ống thật vẫn lấy từ Inventor.
- Lưu Excel để giữ số nhập tay. Khi đọc lại đúng bảng và cùng định danh, QTY nhập tay vẫn được giữ kể cả khi số vị trí thay đổi. Nếu xóa rồi tạo lại part ảo, hãy kiểm tra định danh và QTY.
- Trên tab Spool, cột T là QTY BOM. Khi có dòng xuất dùng QTY nhập tay, cột U hiển thị QTY Inventor. Dòng nháp có U bằng 0 vì chưa có trong mô hình. Hãy sửa QTY trong phần mềm. Giá trị gõ trực tiếp vào cột T hoặc U không được nhập lại. Lưu bằng bản cũ có thể làm mất QTY nhập tay.
- Thao tác sửa QTY chỉ áp dụng cho bảng và Excel. Số vị trí trong Inventor, Parts List, balloon và chiều dài ống được giữ nguyên.
- Bản thử đã qua 127 lượt kiểm tra QTY gồm logic, giao diện và tệp Excel mẫu trên Mono. Nên thử với bản sao trước.

## Kiểm thử bản 4.1.10

Đã qua 124 lượt kiểm tra luồng nháp, gồm mô phỏng trạng thái sau ghi và khi lỗi, giao diện trên Mono và đọc tệp XLSX mẫu. Không chạy trực tiếp Autodesk Inventor hoặc Excel COM. Bộ kiểm thử tổng còn dừng khi vẽ giao diện trên Linux. Thử trên một bản sao dự án trước.

## Cách đọc màu trong bảng

- Dòng đang chọn có nền xanh dương. Ô Chọn có dấu tích cho biết dòng được đưa vào BOM.
- Mỗi dòng có nền theo màu dãy STT. Vạch bên cạnh tên dãy hiển thị màu gốc.
- Trong bảng chính, Mới và Đã đổi chỉ là nhãn. Ô Trạng thái có nền tím khi khóa, đỏ hồng khi còn xung đột. Sau khi xử lý xong, ô trở về màu dãy. Nếu dòng vẫn được bôi chọn, chuyển sang dòng khác để thấy màu dãy.
- Bấm Thay đổi để xem chi tiết. Nếu có xung đột, kiểm tra dữ liệu và chọn nguồn trước khi ghi.
- Vào Giao diện để đổi giữa Sáng và Tối.

## Khi thay đổi mô hình trong Inventor

1. Kết thúc lệnh trong Inventor. Bấm Đọc part hoặc Dùng file đang mở. Bảng dùng đường dẫn và mã nội bộ của chi tiết để nhận diện trong cùng bản lắp và chế độ BOM. STT không dùng làm khóa.
2. Xem thanh trạng thái và nút Thay đổi. Các thay đổi thông thường như số lượng không tự mở hộp thoại đối chiếu. Nếu hai bên cùng sửa một ô, dùng Chọn nguồn để kiểm tra. Khi tự đọc Excel, STT bị trùng hoặc không hợp lệ chỉ được phục hồi trong bộ nhớ khi có đủ liên kết hợp lệ.
3. Nếu Xem trước phát hiện BOM cũ, ứng dụng thử đọc lại một lần. Nếu chưa ghép đủ dòng, bảng cũ được giữ. Lưu riêng dữ liệu cần giữ rồi bấm Đọc part. Kiểm tra lại trước khi duyệt và nhập BOM. Đọc lại không tự ghi vào CAD hoặc Excel.

## Giới hạn nhận diện

Khi đường dẫn đổi, chỉ nối lại chi tiết có mã nội bộ duy nhất ở cả hai bảng, cùng loại tệp, Model State và phiên bản hình học, kèm ít nhất một dấu hiệu trùng về tên tệp, Part Number hoặc thuộc tính. Không dùng tên tệp đơn lẻ để ghép. Bản sao thay thế có thể giữ nguyên cả mã và thuộc tính của bản gốc. Kiểm tra đường dẫn trong Thay đổi trước khi ghi. Trường hợp di chuyển cả bản lắp gốc cần kiểm tra riêng.

STT trong dãy liên kết có thể được tính lại theo quy tắc dãy. Khi có nguy cơ mất chỉnh sửa hoặc xung đột với dòng chưa chọn, ứng dụng vẫn có thể yêu cầu xác nhận hoặc dừng ghi.

Đã thử trên Mono với dữ liệu mô phỏng. Bộ kiểm tra đầy đủ dừng ở DrawToBitmap. Chưa xác minh với Inventor và Excel trên Windows. Thử trước trên bản sao dự án.

SHA-256

11d2aaea09beb3f56daf221a07d1c2d81a1abcb667ef8e1babc59395cde7ce4e  downloads/BOM-4.1.10.zip
