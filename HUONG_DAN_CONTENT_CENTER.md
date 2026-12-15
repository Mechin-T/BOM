# Content Center → Part chỉnh sửa được — v1.1

Phần mềm dùng lại trên Autodesk Inventor 2024. Chỉ xử lý bản assembly đang mở khi người dùng bấm **Tạo bản sao và thay thế**. Không gắn cứng vào Spool 16, Spool 08 hay một dự án cụ thể.

## Cách dùng

1. Mở và lưu bản `.iam` cần xử lý. Kết thúc lệnh chỉnh sửa đang chạy trong Inventor.
2. Vào **BOM Excel → Part tiêu chuẩn → Tạo part chỉnh sửa**. Có thể chạy trực tiếp `ContentCenterToEditable.exe` khi Inventor đang mở.
3. Bấm **Quét bản lắp đang mở**. Có thể bật/tắt **Quét cả subassembly**. Bảng chỉ liệt kê part còn trạng thái Content Center; lần sau các bản sao đã chuyển không bị chuyển lại.
4. Chọn thư mục lưu ngoài thư viện. Mặc định là `BOM_EditableParts\<tên assembly>` cạnh file assembly. Chọn các dòng muốn chuyển; mặc định chỉ chọn các dòng hợp lệ ở cấp đầu.
5. Nếu chọn part trong subassembly, đánh dấu **Cho phép thay các subassembly đã chọn**. Chương trình sẽ sửa tham chiếu trong chính file subassembly đó: những assembly khác dùng chung file này cũng thấy thay đổi sau khi lưu. Không tự nhân bản toàn bộ cây assembly.
6. Có thể xuất CSV xem trước. Bấm **Tạo bản sao và thay thế**. Lưu các assembly thay đổi trong Inventor sau khi kiểm tra kết quả.
7. Các part mới cho phép sửa **Part Number** và **Description** bằng iProperties hoặc công cụ **BOM từ Excel** đã cài. Chương trình giữ các giá trị ban đầu; không tự lấy mã từ một file Excel cố định.

Mỗi lần chạy tạo một thư mục `run-<thời gian>-<mã>` gồm:

- `parts`: các file `.ipt` riêng có thể chỉnh sửa; không ghi đè file có sẵn.
- `backups`: bản Save Copy As của root assembly và các subassembly thực sự bị xử lý, chứa trạng thái trước bước thay.
- `replacement-log.xml`: ghi assembly, tên vị trí, file nguồn, bản sao, mã kiểm tra SHA-256 và trạng thái lần chạy.

Một file nguồn được sao một lần cho các dòng đã chọn trong cùng lần chạy; các vị trí cùng nguồn dùng lại bản sao đó. Hình học, vật liệu, BOM Quantity và BOM Structure có sẵn được giữ trong bản sao. Công cụ kiểm tra số vị trí, ma trận đặt chi tiết, trạng thái Grounded/Adaptive và trạng thái các constraint/joint; có thay đổi ngoài dự kiến thì hủy bước thay bằng giao dịch Inventor. Liên kết `ExcelBOMLinks` được chuyển sang đường dẫn part mới nếu đã có.

## Part thuộc pattern

Bản v1.1 cho phép chọn dòng **Pattern — thay cả nhóm nguồn**. Chương trình thay tham chiếu file nguồn trong assembly cha bằng bản sao có cùng InternalName, rồi cập nhật pattern. Không xóa pattern, không biến các vị trí lặp thành part độc lập và không thay riêng từng phần tử được điều khiển bởi pattern.

Tất cả các vị trí cùng tham chiếu nguồn trong file cha dùng cùng bản sao mới. Chương trình kiểm tra số phần tử, thông số pattern chữ nhật/tròn, trạng thái pattern, trạng thái suppressed/independent và vị trí các occurrence. Nếu không giữ được các điều kiện này, bước thay sẽ được hoàn tác. Dòng không xác định được tham chiếu nguồn duy nhất vẫn bị chặn.

Để cập nhật từ bản cũ: đóng cửa sổ phần mềm cũ, giải nén toàn bộ ZIP v1.1 vào một thư mục mới, chạy `ContentCenterToEditable.exe`, rồi quét lại. Tiêu đề cửa sổ mới có **v1.1 (Pattern)**. Nếu đã cài dạng Add-In thì đóng Inventor trước khi cài bản cập nhật.

## Khôi phục

Mở đúng assembly, bấm **Khôi phục theo nhật ký** và chọn `replacement-log.xml` của lần chạy. Phần mềm kiểm tra vị trí vẫn dùng đúng bản sao và file nguồn vẫn có SHA-256 như cũ, rồi thay tham chiếu về file nguồn. Sau đó lưu các assembly trong Inventor. Các part mới và backup vẫn được giữ; không tự xóa hoặc ghi đè chúng.

V1.1 ghi nhật ký phiên bản 2 cho nhóm pattern và vẫn đọc nhật ký phiên bản 1 của bản cũ. Với pattern, khôi phục theo tham chiếu nhóm; nếu số vị trí tham chiếu đã thay đổi, chương trình dừng để tránh sửa nhầm cấu trúc đã chỉnh tiếp.

Khôi phục theo nhật ký phục hồi tham chiếu part và liên kết BOM; không hoàn tác những chỉnh sửa hình học khác bạn đã làm sau đó. Nếu đã đổi vị trí, xóa part hoặc file nguồn bị thay đổi, chương trình dừng để tránh ghi đè công việc mới. Các file backup dành cho khôi phục thủ công khi cần; không tự chép backup đè lên file dự án.

## Giới hạn

- Không sửa, lưu hay mở khóa file trong thư viện Content Center gốc.
- Bản sao không còn thuộc Content Center, vì vậy không được Refresh Standard Components cập nhật từ thư viện.
- Không chuyển component có nhiều Model State trong bản này. File cha chưa lưu, chỉ đọc hoặc thuộc Libraries cũng bị chặn.
- Giữ thông tin authoring Tube & Pipe có sẵn; không tự tháo run hay đổi quy tắc tuyến ống. Fitting do Tube & Pipe quản lý độc quyền có thể không cho phép Replace; khi Inventor từ chối hoặc ràng buộc thay đổi, bước thay được hoàn tác. Bỏ chọn các fitting đó để xử lý các part còn lại.
- Quét từng file subassembly một lần. Cột “Vị trí” là số occurrence trong file cha, không nhân theo số lần subassembly được lắp ở cấp trên.
- Dùng thư mục lưu có đường dẫn ngắn nếu Inventor báo lỗi đường dẫn. Giữ cả thư mục `parts` khi chuyển dự án sang máy khác.
- Chỉ kiểm tra trên Inventor 2024; các phiên bản khác chưa được xác nhận.

## Bộ chạy và cài đặt

Giữ ba file `ContentCenterToEditable.exe`, `EditableParts.dll`, `Autodesk.Inventor.Interop.dll` cùng thư mục để chạy trực tiếp. `install.ps1` thêm nút vào Inventor 2024 theo tài khoản Windows đang dùng, không đăng ký COM vào Registry. Bộ chạy nằm trong `%APPDATA%\Autodesk\Inventor 2024\Addins\EditableParts`. Đóng Inventor trước khi cập nhật DLL đã nạp. Tắt Add-In trong Inventor Add-In Manager nếu không muốn nạp lúc khởi động.

`build.ps1` biên dịch bằng .NET Framework 4 với Inventor Interop. `SelfTest.exe` chỉ dùng trong phát triển: tạo các bản sao thử nghiệm và assembly tạm, kiểm tra thay/khôi phục và giữ nguyên file thư viện nguồn. Không dùng SelfTest để chuyển bản lắp dự án.

## Kết quả kiểm tra

Đã kiểm tra bản sao flange/elbow mở lại ở trạng thái không thuộc Content Center và ghi được Part Number/Description. Kiểm tra trong assembly tạm đạt với 2 part nguồn, 3 vị trí, một subassembly, Flush Constraint, sao lưu/nhật ký, liên kết BOM và khôi phục tham chiếu. SHA-256 file thư viện nguồn giữ nguyên. Chưa áp dụng chuyển part vào assembly dự án của người dùng.

V1.1 đã qua kiểm tra chuyển/khôi phục bằng luồng chương trình thực tế trên assembly tạm ẩn: pattern chữ nhật 2×2 với 4 vị trí; lặp lại sau khi suppressed một phần tử. Pattern, vị trí, trạng thái suppressed, liên kết BOM và nhật ký phiên bản 2 đều giữ đúng. Thư viện và assembly đang mở của người dùng không thay đổi trong phép thử. Pattern tròn và pattern theo feature có cùng cơ chế thay tham chiếu; chưa có phép thử riêng trên các loại này.

Các API thay thế và giữ nguồn gốc bản sao được mô tả trong tài liệu chính thức Autodesk: [Replace2](https://help.autodesk.com/cloudhelp/2024/ENU/Inventor-API/files/ComponentOccurrence_Replace2.htm), [SaveAs](https://help.autodesk.com/cloudhelp/2024/ENU/Inventor-API/files/Document_SaveAs.htm), [nguồn gốc file sao chép](https://help.autodesk.com/cloudhelp/2024/ENU/Inventor-API/files/FileDescriptor_ReplaceReference.htm). Việc gỡ trạng thái Content Center trên bản sao đã được kiểm tra trực tiếp với Inventor 2024; không dùng thao tác này trên file nguồn.
