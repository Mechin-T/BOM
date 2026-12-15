# BOM GA & Spool v35.27

Lưu bảng ở BOM cũ, đóng riêng BOM cũ rồi mở BOM-Spool-GA-v35.27.exe. Giữ Inventor mở. Bản cũ và các file mô hình được giữ nguyên.

## Kiểm tra Content Center thực sự truy cập được

Giữ FamilyId/MemberId trong .ipt không bảo đảm Change Size hoạt động. Khi tạo Custom giữ liên kết, bản này kiểm tra cả family và đúng member trong Content Center hiện tại, trước Update assembly, backup CAD, tạo part hoặc thay tham chiếu. Nếu thiếu, dừng và báo đúng nguyên nhân; không tự tách liên kết, không đánh dấu đã thay part khi chưa tạo gì.

Khi kiểm tra thành công, bản Custom tiếp tục giữ liên kết để Inventor có thể truy cập bảng size; Part Number/Description vẫn chỉnh được. Điều kiện hình học, ràng buộc, quyền ghi và model state khi đổi size/thay thật vẫn do Inventor kiểm tra. Không bảo đảm mọi lần đổi size đều thành công chỉ vì family tồn tại.

Tùy chọn BOM → Kiểm tra liên kết Content Center…: kiểm tra riêng dòng đang chọn, cả dòng bị khóa. Thông báo gồm FamilyId, MemberId và thư viện nếu tìm thấy. Chi tiết không còn metadata liên kết được báo rõ; không mở hay sửa mô hình để cố khôi phục. Các phần Description/Quy cách, dấu nhập riêng và nhận diện của v35.26 tiếp tục giữ nguyên.

Kiểm tra chạy khi bấm chức năng hoặc khi tạo Custom, chỉ trên các part được chọn. Không thêm quét thư viện, polling, đọc lại toàn bộ BOM hay tạo ảnh 3D khi chọn dòng.

## Cấu hình project đã khôi phục trên máy hiện tại

Project D:\PRU 2000\PRU2000.ipj trước đó không có danh sách thư viện Content Center. Đã sao lưu nguyên file tại D:\PRU 2000\PRU2000-before-content-center-20261019-153356.ipj.bak, rồi ghi cấu hình từ 14 thư viện .idcl hiện có trong d:\inventor\inventor 2024\Content Center\Libraries\. Dùng đúng provider DesktopContent và tên gắn AI2024.

Đã đọc bảng mục lục thực qua Inventor: 14 thư viện, 480 category và 7.098 family. Tra được Flange Welding Neck Class 150 có 21 dòng size và Straight Tee có 634 dòng. Đã kiểm tra family/member thực của Flange còn liên kết. Không có thao tác Change Size/Replace thật lên mô hình sản xuất, số tài liệu và tài liệu đang hoạt động giữ nguyên.

Nếu đang giữ hộp thoại Replace từ trước khi sửa cấu hình, đóng và mở lại để nạp danh mục. Trong giao diện Search results cần nhập từ khóa/tìm kiếm; danh sách tìm kiếm rỗng tự nó không chứng minh thư viện không có. Chưa xác minh lại giao diện hộp thoại bằng ảnh do công cụ chụp cửa sổ Inventor timeout; kết quả xác minh ở đây là từ API và dữ liệu project đã lưu.

## Riêng valve còn thiếu family gốc

Val​​ve JPS-PRU-FBV-1-102_1 INCH #300.ipt giữ family 2 Piece Ball valves - DIN flanges, ID 9ba43712-791a-4765-af59-4456c2a8db93, member 2. Family này không có trong 14 .idcl hoặc bảng mục lục hiện tại. Người dùng cho biết chỉ còn file .ipt, chưa có thư viện gốc.

Chưa khôi phục được Change Size theo family cũ của valve. Chỉ từ một member .ipt không thể xác định đầy đủ bảng size và quy tắc family gốc. Không tự gán ID của family khác hoặc tạo bảng kích thước suy đoán. Nếu có .idcl gốc về sau, cần nạp đúng thư viện để kiểm tra lại.

Để đổi sang một mô hình .ipt khác đã có, có thể dùng Replace Component trong Inventor, chọn đúng file và kiểm tra lại ràng buộc/bản vẽ. Lệnh này không phụ thuộc việc khôi phục bảng size Content Center cũ. Chưa thực hiện thay file valve, vì chưa có file đích được chọn. Tách liên kết vẫn là lựa chọn riêng của người dùng, không phải cách sửa Change Size.

## Kiểm tra bản phát hành

539 kiểm tra tự động qua. Kiểm tra native: Flange được nhận đúng family/member; valve thiếu family bị từ chối; gọi tạo Custom cho valve bị dừng trước SaveAs/tạo file; không ghi CAD và giữ nguyên số tài liệu/tài liệu đang hoạt động.

Nhật ký tests/last-result.txt, tests/content-availability-live-v35.27.txt, tests/content-families-v35.27.txt. Cấu hình khôi phục mẫu diagnostics/restored-content-config.xml chỉ dành đối chiếu trên máy hiện tại; không tự áp dụng vào máy khác. Nên dùng Export/Import cài đặt BOM như trước, cấu hình Content Center riêng theo thư viện thực của máy.
