# BOM Spool Editor 2024 — v1.9.1

Mỗi assembly Spool có một Excel BOM riêng do chương trình tạo. Không cần chuẩn bị bảng BOM hay ghép STT Excel. Danh mục lựa chọn là nguồn dùng chung, có thể tạo sau.

## Thu gọn thông tin gốc và trạng thái — bản v1.9.1

- **Thông tin part gốc** mặc định thu gọn, chỉ giữ một dòng tóm tắt. Với Pipe, dòng này hiển thị Unit QTY và chiều dài L; với part khác, hiển thị Part Number gốc.
- Bấm **▸** để mở vùng xem nhanh có chiều cao cố định; bấm **▾** để thu lại. Vùng này không kéo dài theo chiều cao cửa sổ.
- Bấm **Chi tiết…** để xem và sao chép toàn bộ đường dẫn part, Part Number, Description gốc và thông tin nhận diện trong cửa sổ riêng. Đây là thông tin chỉ đọc.
- Thanh trạng thái phía dưới chỉ còn một dòng; **Xem thay đổi…** có kích thước như nút thông thường. Rê chuột lên thông báo, bấm **…** cạnh nó, hoặc bấm đúp lên thông báo để đọc toàn bộ nội dung dài.
- Các thao tác xem / thu gọn này không sửa thông số BOM và không làm mất trạng thái đã duyệt.
- Đóng công cụ cũ, xử lý phần chưa lưu nếu có, giải nén toàn bộ gói **v1.9.1** vào thư mục riêng rồi chạy **SpoolBomEditor.exe** khi Inventor đang mở. Kiểm tra tiêu đề ghi **v1.9.1**.

## Không gian làm việc và chống đổi nhầm khi cuộn — bản v1.9

- Chương trình mở toàn màn hình. Phần chọn assembly và Excel Spool được thu gọn; **Danh mục chung ▾** trên thanh công cụ dùng để mở / thu gọn dòng file danh mục. Danh sách đã đọc vẫn được giữ khi thu gọn.
- Vùng thông số có đủ 14 ô trong hai cột, không có thanh cuộn. Tên chi tiết, Part Number, Quy cách và Ghi chú dùng hàng rộng. Các cặp Size/Outlet, Schedule/Connection, Class/Type, Tiêu chuẩn/Vật liệu, SMLS/L nằm cạnh nhau. Mỗi ô giữ nút **...** để bổ sung lựa chọn.
- **↻** cạnh L là nút Refresh chiều dài từ Unit QTY. Trỏ chuột vào nút để xem giải thích; ô L của Pipe vẫn chỉ đọc.
- Con lăn chuột không đổi giá trị ở ô lựa chọn, dãy STT, số bắt đầu, đơn vị và số lẻ. Nhập bằng bàn phím hoặc mở danh sách rồi bấm chọn. Với danh sách dài, kéo thanh cuộn của danh sách hoặc dùng phím mũi tên.
- **Tùy chọn BOM** chứa: cho phép cập nhật part dùng chung, gỡ ghi đè PN/Description, cập nhật Item/balloon theo STT. Tùy chọn Item/balloon tiếp tục bật mặc định. Đổi các tùy chọn vẫn yêu cầu xem trước lại.
- **Dãy…** cạnh số bắt đầu chứa **Thêm dãy…** và **Xóa dãy trống**. Chọn dãy rồi **Gán dòng** để đưa các dòng bôi xanh vào dãy đó. Các nút ↑/↓ và kéo ≡ tiếp tục sử dụng như trước.
- Các cột BOM tự co giãn theo cửa sổ. Có thể kéo thanh chia giữa bảng BOM và thông số để điều chỉnh bề rộng. Rê chuột vào dòng để xem thông tin đầy đủ khi nội dung dài.
- Excel Spool và danh mục đã lưu được đọc lại như trước.

## Sửa lỗi không đọc được Spool — bản v1.8.1

1. Đóng cửa sổ BOM Spool phiên bản cũ, xử lý Lưu / Bỏ thay đổi / Hủy nếu có phần chưa lưu. Giải nén toàn bộ gói mới vào thư mục riêng, rồi chạy **SpoolBomEditor.exe** trong thư mục đó khi Inventor đang mở. Kiểm tra tiêu đề ghi **v1.8.1 hoặc mới hơn**.
2. Chọn đúng assembly và bấm **Đọc part của Spool**. Khi Excel đã lưu có hai dòng cùng định danh và nội dung A:N / R giống hệt nhau, chương trình tự gộp trong bộ nhớ thành một part và báo rõ số dòng. STT, vật liệu và thông số đã nhập được giữ. File Excel gốc chưa bị sửa.
3. Kiểm tra bảng, rồi **Lưu Excel Spool…**. Có thể chọn tên mới để giữ riêng file cũ. Nếu ghi đè cùng file, chương trình giữ bản **.backup-...xlsx** của file trước khi gộp. Tiêu đề vẫn báo chưa lưu cho tới khi lưu thành công.
4. Nếu cùng định danh nhưng thông số khác nhau, thiếu định danh hoặc Excel không hợp lệ, **Đọc part của Spool vẫn đọc assembly** và báo nguyên nhân. Thông số nhập tay trong Excel lỗi chưa được nạp; không tự đoán ghép các dòng. Mở một bản Excel hợp lệ / bản sao lưu, hoặc kiểm tra và nhập lại thông số rồi lưu với tên mới.
5. Muốn đọc trực tiếp mô hình và bỏ qua mọi Excel đang liên kết, dùng **Tệp → Chỉ đọc assembly, bỏ qua Excel…**. Phần đang chỉnh chưa lưu vẫn có cảnh báo Lưu / Bỏ thay đổi / Hủy trước khi thay bảng.
6. **Đọc lại Excel Spool** khi chưa đọc assembly sẽ bắt đầu đọc Spool, thay vì báo nhầm rằng assembly đã đổi. Sau khi đã đọc mô hình mà Excel lỗi chưa nạp, dùng **Mở Excel Spool…** để chọn bản hợp lệ.

Khi sửa Excel, chỉ sửa các trường B:N và R. Không chèn dòng bằng cách sao chép cả dòng BOM: thao tác đó sao chép cả định danh ẩn, không tạo part mới trong Inventor. Thêm part trong assembly rồi đọc lại Spool. Không cần mở cột S để sửa lỗi dòng sao chép giống hệt nhau.

Nếu dùng nút BOM Excel bên trong Inventor, chạy **CAI_NUT_INVENTOR.cmd** của gói mới để cập nhật add-in. Nếu add-in cũ đang được nạp, trình cài yêu cầu đóng Inventor trước khi cập nhật; lưu công việc trong Inventor rồi đóng và cài lại. Chạy EXE riêng không cần cập nhật add-in.

## Đọc lại Excel sau khi sửa assembly — bản v1.8

1. Sửa đúng assembly Spool cũ trong Inventor. Giữ đường dẫn và định danh assembly; không dùng Excel của Spool khác.
2. Nếu đã sửa Excel, lưu và đóng workbook trước khi ghi đè từ phần mềm. Trong BOM Spool, chọn đúng assembly rồi bấm **Mở Excel Spool…** hoặc **Đọc lại Excel Spool**. **Đọc part của Spool** đọc lại mô hình và giữ các thông số đang chỉnh trong cửa sổ.
3. Phần mềm đối chiếu bằng đường dẫn + định danh nội bộ part. Khi có khác biệt, bảng đối chiếu tự mở và báo số part mới, đã thay đổi, không còn và giữ lại. Các số đếm tính theo part riêng, không phải tổng số vị trí lắp.
4. **Xanh nhạt**: part mới. **Vàng**: part đổi thông số nguồn, chiều dài, số vị trí hoặc phiên bản mô hình. Part không đổi giữ thông tin đã nhập, dấu chọn và STT. Part còn bị khóa tiếp tục dùng màu cảnh báo khóa; xem phần Cần kiểm tra để biết thay đổi.
5. Part đã bỏ / bị thay / suppress / chuyển thành Reference chỉ nằm trong bảng đối chiếu, không nằm trong BOM hiện tại. Bấm **Xem thay đổi…** để mở lại bảng, xem STT cũ / mới và lý do cụ thể. Một part bị thay bằng part khác được báo thành một part không còn và một part mới; không tự ghép theo Part Number.
6. STT của part còn khớp được giữ, có thể để lại khoảng trống. Part mới được cấp STT tiếp theo sau dãy cũ, tránh dùng lại số vừa bị bỏ. Nếu muốn đánh số liền lại, dùng Đặt số / kéo thả sau khi đối chiếu.
7. Thông số nguồn đã đổi được cập nhật; vật liệu BOM, Part Number, quy cách và ghi chú nhập tay được giữ trên part khớp. Riêng L của Pipe luôn đọc lại từ Unit QTY. Kiểm tra các dòng được tô màu trước khi nhập BOM.
8. **Lưu Excel Spool** ghi mốc so sánh mới và xóa các đánh dấu đã được lưu. Ghi đè cùng file giữ một bản .backup-...xlsx của Excel cũ. Việc nhập BOM / Parts List vẫn cần Xem trước rồi bấm Nhập BOM.

Excel từ v1.7 trở về trước chưa lưu đầy đủ số lượng / phiên bản mô hình. Với các file đó, phần mềm so sánh định danh và thông số nguồn có sẵn, đồng thời thông báo phần chưa thể đối chiếu. Lưu bằng v1.8 tạo mốc đầy đủ hơn cho lần sau; không suy đoán rằng mọi thay đổi hình học của bản cũ đều đã được phát hiện.

Nếu đổi sang một assembly khác hoặc Save As làm thay đổi đường dẫn / định danh assembly, file Excel cũ chưa được tự chuyển liên kết. Tạo Excel riêng cho assembly mới. Bản sao Content Center tạo bởi công cụ tích hợp được nhận qua thông tin part nguồn và giữ thông số tương ứng.

## Lỗi Trùng STT khi sửa Excel

STT là số ở cột A; ví dụ 107 xuất hiện hai lần sẽ bị chặn. Bản v1.8 báo rõ hai ô bị trùng, ví dụ Spool!A9 và A10. Khi dữ liệu liên kết ẩn còn hợp lệ, chương trình hỏi có **khôi phục STT cũ theo định danh part** để nạp tiếp các thông số đã sửa hay không:

- Chọn **Có**: lấy STT từ bản liên kết và giữ các trường vật tư đã sửa ở đúng dòng part. Excel chưa được ghi lại ở bước này; tiêu đề vẫn báo chưa lưu. Kiểm tra rồi **Lưu Excel Spool** để ghi file đã sửa.
- Chọn **Không**: giữ nguyên bảng đang chỉnh. Sửa các ô STT được báo trong Excel, lưu rồi đọc lại.
- Với v1.8.1, hai dòng trùng cột S có nội dung giống hệt nhau được gộp trong bộ nhớ. Nếu nội dung khác nhau / thiếu S, hoặc thông tin STT ẩn không hợp lệ, dùng bản sao lưu để khôi phục thông số; vẫn có thể đọc assembly. Muốn thêm part mới, thêm trong assembly rồi Đọc part, không chèn dòng BOM bằng sao chép cả dòng trong Excel.

Khi chỉnh Excel, sửa B:N và R. Cột Q chỉ là Description theo công thức. Đặt STT / dãy 101, 301 / kéo thả trong phần mềm; không sửa cột A, cột S ẩn hoặc các tab SpoolEditor / SpoolOrder ẩn.

## Cảnh báo chưa lưu — bản v1.7

Tiêu đề có **\* — Excel Spool chưa lưu** khi bảng mới chưa có file Excel hoặc khi thông số, dấu chọn, thứ tự, dãy STT hay cài đặt đơn vị của bảng đã thay đổi so với lần lưu. Chỉ bôi chọn dòng để xem thông tin không làm phát sinh thay đổi.

Khi chọn assembly Spool khác, mở / đọc lại Excel Spool hoặc đóng cửa sổ, phần mềm hỏi:

- **Lưu**: lưu Excel của Spool đang chỉnh, rồi mới chuyển / đọc lại / đóng. Nếu hủy hộp chọn nơi lưu hoặc lưu thất bại (ví dụ Excel đang mở hoặc bị khóa), phần mềm giữ nguyên bảng hiện tại.
- **Bỏ thay đổi**: cho phép chuyển / nạp lại / đóng và bỏ phần chưa lưu. Khi quay lại Spool cũ, dữ liệu được đọc từ lần lưu trước.
- **Hủy** hoặc đóng hộp hỏi: ở lại Spool hiện tại và giữ dữ liệu đang chỉnh.

Chọn assembly khác trong danh sách sẽ nạp bảng Spool đó sau khi xử lý cảnh báo. Đọc part của chính Spool hiện tại tiếp tục giữ thông số đang chỉnh. Đọc lại Excel thay phần đang chỉnh bằng dữ liệu trong file và có cảnh báo trước khi thay.

Thông số của các dòng **bỏ chọn** được giữ dưới dạng bản nháp trong SpoolOrder ẩn khi lưu Excel; những dòng này không xuất vào bảng BOM đang chọn và không nhập vào Inventor. Có thể lưu bản nháp khi đã bỏ chọn toàn bộ các dòng. Dùng v1.7 hoặc mới hơn để đọc lại các bản nháp; dùng v1.8 để giữ STT khi mô hình có part bị bỏ.

Danh mục chỉnh bằng nút **...** cũng được báo chưa lưu. Khi đóng cửa sổ hoặc thay / đọc lại nguồn danh mục, phần mềm hỏi riêng để lưu danh mục vào Excel dùng chung. Lưu Excel Spool không thay cho Lưu danh mục chung.

Các cảnh báo này bảo vệ dữ liệu trong cửa sổ BOM Spool. Sau khi Nhập BOM, lưu các part, assembly và bản vẽ trong Inventor như trước.

## Thông tin part gốc — sửa hiển thị ở v1.6.1

Mục Nguồn dữ liệu được đổi tên thành **Thông tin part gốc**. Ô này có vùng hiển thị riêng ở cuối bên phải, để không bị co mất khi cửa sổ thấp. Chọn một dòng trong bảng để xem đường dẫn file, Part Number / Description gốc và thông tin đọc tự động; với Pipe có thêm Unit QTY và L quy đổi. Khi chưa chọn part, ô hiển thị hướng dẫn thay vì để trống.

Đây là ô chỉ xem, có thanh cuộn ngang / dọc để đọc nội dung dài. Khi không đủ chiều cao cho toàn bộ các trường phía trên, cuộn khu vực nhập thông số bên phải; ô thông tin part gốc vẫn hiển thị bên dưới.

## Kéo thả và các dãy STT 101, 301…

1. Đọc part của Spool. Cột STT ban đầu từ 101. Nắm biểu tượng **≡** ở mé trái dòng, kéo tới vị trí mong muốn và thả tại vạch xanh. Part, thông số đã nhập và dấu chọn đi cùng dòng đó; STT của dãy tự cập nhật.
2. Để đổi số đầu, chọn **Dãy STT**, nhập **Bắt đầu** rồi bấm **Đặt số**. Có thể dùng 1, 101, 301 hoặc số nguyên dương khác.
3. Để kết hợp nhiều dãy, bấm **Thêm dãy…**, đặt tên, ví dụ Pipe, và số đầu 301. Bôi xanh các dòng cần đưa vào dãy bằng Ctrl / Shift; chọn dãy Pipe rồi bấm **Gán dòng bôi chọn**. Các dòng còn lại tiếp tục dùng dãy 101. Dấu tích Chọn dùng cho lưu / nhập BOM; việc gán dãy dùng các dòng bôi xanh.
4. Kéo trong cùng dãy để đổi thứ tự; kéo tới dòng thuộc dãy khác để chuyển nhóm. Có thể kéo nhiều dòng bôi xanh cùng lúc. Nút **↑ / ↓** đổi vị trí trong cùng dãy. Các dòng của mỗi dãy nằm cùng nhóm trong bảng.
5. Đổi số đầu của từng dãy bất kỳ lúc nào. Phần mềm chặn dãy chồng số hoặc vượt giới hạn. Muốn xóa một dãy, chuyển hết các dòng sang dãy khác rồi bấm **Xóa dãy trống**.
6. Bấm **Lưu Excel Spool…** để giữ thứ tự và cấu hình các dãy cho lần sau. Chỉ dòng có dấu chọn được xuất ra tab Spool; thông tin thứ tự của toàn bộ các dòng được giữ trong tab SpoolOrder ẩn. Vì vậy bỏ chọn một dòng có thể để lại khoảng trống STT, giúp dòng khác giữ đúng số đang thấy trong cửa sổ.

Đặt STT và kéo thả trong cửa sổ phần mềm. Cột A của Excel là STT xuất ra; không sửa trực tiếp cột này hoặc tab SpoolOrder ẩn. Các trường vật tư trong Excel tiếp tục được nhập tay như bên dưới. File Excel riêng từ bản cũ vẫn đọc được; chương trình nhận các đoạn STT liên tục thành từng dãy.

## Đưa STT vào Item và balloon của Inventor

Giữ dấu chọn **Cập nhật Item / balloon theo STT** (mặc định bật). Mở bản vẽ Spool muốn cập nhật, bấm **Xem trước nhập BOM**, kiểm tra danh sách số cũ → số mới, rồi duyệt và bấm **Nhập vào BOM / Parts List**.

- Item của BOM nhận STT của đúng part và được khóa số để Inventor giữ số đã đặt. Parts List tham chiếu đúng assembly Spool được xếp theo thứ tự trong phần mềm.
- Balloon đang mở và tham chiếu đúng Spool nhận Item mới. Chương trình gỡ ghi đè Item / balloon của part được chọn để chúng tiếp tục theo BOM. Nội dung cũ được liệt kê trong bản xem trước.
- Cập nhật tất cả các Parts List và balloon phù hợp trong các bản vẽ đang mở, kể cả balloon trên sheet khác. Bản vẽ chưa mở được cập nhật theo BOM khi mở lại, nhưng các ghi đè thủ công trong bản vẽ chưa mở cần xử lý khi đã mở bản vẽ đó.
- Nếu STT trùng Item của dòng chưa chọn hoặc dòng nhập tay trong Parts List, chương trình chặn trước khi nhập. Chọn thêm dòng liên quan hoặc đổi dãy STT để tránh trùng.
- Thay thứ tự, STT, tùy chọn hoặc dữ liệu sau khi đã duyệt đều cần xem trước lại. Nếu Item trong Inventor đổi sau lúc duyệt, chương trình cũng yêu cầu xem trước lại.

Kéo thả và đặt số chỉ cập nhật bảng trong phần mềm. **Nhập BOM** mới ghi vào Inventor. Sau khi nhập, lưu assembly, part và bản vẽ đã thay đổi bằng Inventor. Quy trình chỉ xét các bản vẽ tham chiếu đúng Spool đã chọn; các Parts List của assembly GA nằm ngoài phạm vi xử lý.

## L theo Unit QTY và nút Refresh

Đối với Pipe, L lấy từ **Unit QTY của chính file part** trong Inventor. Đây là chiều dài của một đoạn ống; không lấy Total QTY vì tổng số lượng có thể cộng nhiều vị trí dùng cùng file. Ví dụ Unit QTY 5.200 in là L=132.08 mm; 8.200 in là L=208.28 mm.

- Chọn đúng dòng Pipe trong bảng, rồi bấm **Refresh** cạnh ô L để đọc lại chiều dài sau khi đã sửa và kết thúc lệnh trong Inventor. Các thông số bạn nhập như Part Number, vật liệu và quy cách được giữ lại. Refresh dành cho Pipe; L của chi tiết nhập tay tiếp tục dùng ô nhập và danh sách riêng.
- Phần Nguồn dữ liệu hiển thị đường dẫn part và Unit QTY gốc để đối chiếu đúng dòng. L vẫn hiển thị và ghép Description theo đơn vị / số lẻ trong Cài đặt.
- Khi đọc Spool, lưu Excel Spool hoặc xem trước nhập BOM, chương trình đọc chiều dài Pipe từ mô hình. Chiều dài Pipe cũ trong Excel không ghi đè chiều dài của mô hình; ô L của Pipe chỉ đọc. Chi tiết tự chế vẫn nhập L bằng tay và dùng danh sách lựa chọn như trước.
- Refresh làm mất hiệu lực bản xem trước cũ; cần xem trước lại. Nếu chiều dài thay đổi sau khi đã xem trước, phần mềm yêu cầu Refresh và duyệt lại trước khi nhập BOM.
- Nếu Unit QTY là Each, trống, khối lượng hoặc diện tích, chương trình không suy L từ một tham số tên L/PL khác. Kiểm tra BOM Quantity trong Document Settings của part, chọn tham số chiều dài và đơn vị chiều dài.

## Part Content Center và nút Tạo part chỉnh sửa

Lỗi trỏ tới **Libraries\Content Center Files** nghĩa là Spool vẫn dùng part tiêu chuẩn gốc. Công cụ ContentCenterToEditable cho phép chỉnh bằng cách tạo file riêng và thay tham chiếu của assembly; việc đã cài công cụ không tự chuyển mọi Spool.

1. Chọn assembly Spool trong chương trình, bấm **Tạo part chỉnh sửa…** trên thanh lệnh hoặc trong menu Tệp.
2. Cửa sổ ContentCenterToEditable v1.1 (Pattern) mở cho assembly đã chọn. Chọn thư mục ngoài thư viện và các part cần chuyển. Với part trong subassembly, bật cho phép thay subassembly theo phạm vi cần xử lý.
3. Bấm **Tạo bản sao và thay thế**. Công cụ tạo backup, part mới và nhật ký khôi phục như bản độc lập. Với fitting Tube & Pipe mà Inventor từ chối thay, xử lý theo thông báo trong cửa sổ chuyển.
4. Đóng cửa sổ chuyển. BOM Spool tự đọc lại mô hình; nhận bản sao bằng dấu EditablePartsOriginal và Internal ID được giữ từ nguồn. Những thông số đã nhập và trạng thái chọn của dòng tương ứng được giữ lại. Nếu chuyển bằng công cụ độc lập, bấm Đọc part của Spool sau khi chuyển.
5. Kiểm tra đường dẫn part đã nằm trong thư mục bản sao và không còn báo Content Center gốc. Lưu Excel Spool, xem trước rồi nhập BOM. Lưu assembly và các file đã thay đổi trong Inventor.

Chương trình chỉ mở cửa sổ chuyển; bạn bấm Tạo bản sao và thay thế để thực hiện. File thư viện gốc được giữ nguyên. Nếu bản sao nằm trong thư viện, chỉ đọc hoặc vẫn không cho phép chỉnh, kiểm tra vị trí lưu và trạng thái trong Inventor.

Chi tiết về pattern, backup và khôi phục nằm trong **HUONG_DAN_CONTENT_CENTER.md**, đi kèm bộ chương trình. Bộ v1.8 dùng lại EditableParts.dll của công cụ v1.1 đã có; không cần cài add-in ContentCenterToEditable riêng để mở từ cửa sổ BOM.

## Menu Cài đặt

Thanh đầu cửa sổ có Tệp, Cài đặt và Trợ giúp, theo kiểu menu của phần mềm Windows.

Cài đặt → Cài đặt chung mở cửa sổ gồm ba tab:

- Chung: chọn thư mục mặc định để tạo Excel Spool mới. Bấm Dùng thư mục của assembly Spool hoặc để trống nếu muốn lưu cạnh .iam. Mỗi Spool vẫn tạo một file riêng; file đã lưu tiếp tục dùng đường dẫn đã có.
- Danh mục: chọn Excel có tab Data và bật/tắt Tự đọc danh mục khi mở chương trình. Có thể để trống nếu chưa có danh mục.
- Đơn vị / Số lẻ: chọn đơn vị chiều dài m, mm, in và 0–6 chữ số sau dấu thập phân.

Bấm Lưu cài đặt để nhớ thiết lập cho lần mở sau. Việc chọn một Excel danh mục khác sẽ đọc nguồn mới vào cửa sổ; không thay thông số đã nhập của các part. Thư mục được chọn cần tồn tại.

Trong menu Cài đặt còn có Chọn Excel danh mục, Đọc lại danh mục, Sửa danh mục lựa chọn và Lưu danh mục Excel. Sau khi thêm lựa chọn, dùng Lưu danh mục Excel để ghi vào nguồn dùng chung. Nút Lưu cài đặt lưu đường dẫn và tùy chọn mở chương trình.

Menu Tệp chứa các lệnh chọn assembly, đọc part, mở và lưu Excel riêng. Trợ giúp → Hướng dẫn sử dụng mở tài liệu này trong chương trình.

## Nút ... cạnh từng trường

Cả 14 ô bên phải đều có nút **...**, gồm cả Part Number và chiều dài L.

1. Bấm **...** cạnh trường cần bổ sung. Cửa sổ mở đúng danh mục của trường đó.
2. Mỗi dòng là một lựa chọn. Thêm, sửa hoặc xóa dòng trong bảng; bấm **Dùng danh sách** để cập nhật ô xổ xuống. Bấm **Hủy** để bỏ các sửa đổi trong cửa sổ này.
3. Mở ô xổ xuống của trường đó và chọn giá trị cần dùng cho part đang chỉnh.
4. Bấm **Lưu danh mục** ở cửa sổ chính để lưu vào Excel danh mục dùng chung cho các lần sau. Nếu chưa có file, chọn tên mới để tạo. Nếu file đang mở trong Excel, đóng file trước khi ghi đè hoặc lưu sang tên khác.

Các nút **...** dùng được cả trước khi đọc part. Việc sửa danh mục cập nhật các lựa chọn; thông số đã điền trên các part được giữ nguyên.

Danh mục L nhập số lớn hơn 0 theo đơn vị hiện tại, dùng dấu chấm thập phân, không gõ thêm mm/m/in. Ví dụ đang chọn in thì nhập 1.5 để lưu lựa chọn dài 1.5 in. Đổi đơn vị trong Cài đặt sẽ chuyển danh sách L sang đơn vị mới.

Trong tab Data, Part Number nằm ở cột O, chiều dài nằm ở cột P. Danh mục chung lưu chiều dài theo mm và ghi **L (mm)** ở P1. Tab Data của Excel Spool lưu theo đơn vị của Spool và ghi đơn vị ở P1; chương trình đọc theo tiêu đề này. Các cột O/P của tab Spool vẫn là công thức liên kết ẩn.


## Đơn vị và làm tròn chiều dài

Mở Cài đặt → Đơn vị và làm tròn, hoặc tab Đơn vị / Số lẻ trong Cài đặt chung.

- Đơn vị chiều dài L: mm, m hoặc in.
- Chữ số sau dấu thập phân: 0–6. Ví dụ với 100.123456 mm: 0 → L=100mm; 1 → L=100.1mm; 2 → L=100.12mm.
- Có ví dụ xem trước ngay khi đổi lựa chọn. Bấm Lưu cài đặt để áp dụng và nhớ cho lần mở sau.

Đổi đơn vị chuyển giá trị nhập L và kết quả Description sang đơn vị mới. Trường nhập giữ số lẻ của chiều dài nguồn; Description và Excel hiển thị theo mức làm tròn. Ví dụ 25.4 mm, chọn in và 2 số lẻ, kết quả là L=1.00in.

Chiều dài nguồn được giữ để đổi đơn vị hoặc đổi mức làm tròn mà không cộng dồn sai số. Excel lưu giá trị L đủ số lẻ và chỉ định dạng cách hiển thị. File ghi kèm đơn vị để chương trình đọc đúng khi mở lại. Với chi tiết nhập L bằng tay, nếu sửa L trực tiếp trong Excel thì nhập theo đơn vị ghi ở tiêu đề cột L. L của Pipe được cập nhật từ Unit QTY khi đọc mô hình.

Cài đặt áp dụng cho chiều dài L. Size danh nghĩa, Schedule, Class và quy cách nhập tay tiếp tục theo thông số của chi tiết. Thay cài đặt không đổi kích thước hình học hay số lượng trong Inventor.

Nếu một chiều dài nhỏ bị làm tròn thành 0, chương trình yêu cầu tăng số lẻ hoặc chọn đơn vị nhỏ hơn trước khi nhập BOM. Mỗi lần thay cài đặt phải xem trước lại nội dung nhập.

Bản v1.3 đọc được Excel riêng của v1.1/v1.2 với đơn vị mm. File tạo từ v1.3 cần dùng v1.3 hoặc mới hơn để đọc cài đặt đơn vị.


## Bắt đầu

1. Giải nén toàn bộ ZIP vào một thư mục. Mở Inventor 2024 và Spool cần làm.
2. Chạy SpoolBomEditor.exe. Chọn đúng assembly .iam ở mục Assembly Spool; có thể chọn assembly đang được bản vẽ .idw tham chiếu.
3. Bấm Đọc part của Spool. Chương trình lấy các part, gộp các vị trí dùng cùng file và suy ra thông số có thể đọc được.
4. Bôi chọn một dòng, sửa các trường bên phải. Bạn có thể chọn trong danh sách hoặc gõ giá trị mới.
5. Bấm Lưu Excel Spool. Mặc định là BOM_<tên assembly>.xlsx, ví dụ BOM_Spool 01.xlsx. File chỉ chứa các dòng có dấu chọn của Spool này. Nếu tên mặc định đã thuộc một bảng cũ, chương trình đề xuất tên có hậu tố _2, _3... để tạo mới.
6. Khi đã chỉnh đủ, bấm Xem trước nhập BOM, duyệt nội dung rồi bấm Nhập vào BOM / Parts List.
7. Lưu các part, assembly và bản vẽ đã thay đổi bằng Inventor.

Bạn có thể chỉnh và nhập BOM ngay trong cửa sổ mà chưa lưu Excel. Việc lưu Excel là để lưu bảng đang chỉnh và dùng lại.

## Hai loại Excel

- Excel Spool riêng: mỗi Spool một file; có tab Spool, Data và tab thông tin liên kết ẩn. Tab Spool chứa thông số của các part thuộc assembly đó. Tab Data chứa các lựa chọn được đưa vào file này.
- Danh mục chung: một file riêng có tab Data, ví dụ Danh_muc_BOM.xlsx. Bạn bổ sung lựa chọn cho cả 14 trường để nhiều Spool cùng sử dụng.

Bạn chưa có danh mục thì vẫn làm được. Chương trình có một số tên chi tiết ban đầu; các trường còn thiếu có thể gõ trực tiếp. Bấm Sửa lựa chọn, chọn nhóm cần bổ sung, mỗi dòng là một lựa chọn, rồi bấm Lưu danh mục để tạo file chung.

Có thể dùng tab Data trong BOM_Spool_excel1.xlsx làm danh mục chung hiện tại. Phần mềm chỉ đọc danh mục khi bạn chọn Đọc danh mục; không lấy các dòng Spool cũ làm BOM của assembly mới. Nút Lưu Excel Spool không sửa file danh mục chung. Dùng Lưu danh mục khi muốn ghi các lựa chọn đã bổ sung vào nguồn chung.

## Làm lại lần sau

- Chọn assembly rồi Đọc part của Spool. Chương trình nhớ file riêng bạn đã lưu cho assembly này; nếu chưa có, tạo bảng mới từ mô hình.
- Mở Excel Spool dùng để chọn một file riêng đã được chương trình tạo cho đúng assembly.
- Nếu sửa file bằng Excel, lưu rồi bấm Đọc lại Excel Spool. Lệnh này hỏi khi còn phần sửa chưa lưu trước khi nạp lại thông số từ file.
- Trong cùng một lần mở phần mềm, khi chuyển sang Spool khác, phần mềm yêu cầu lưu hoặc cho phép bỏ thay đổi; Hủy giữ nguyên bảng. Khi đóng cửa sổ cũng có cảnh báo.
- Nếu đọc lại part sau khi chiều dài hoặc thông số nguồn của mô hình thay đổi, những thông số nguồn thay đổi được cập nhật. Các trường nhập tay được giữ lại khi định danh part vẫn khớp.

File riêng nhận part bằng đường dẫn và định danh nội bộ của part, không bằng STT. Sắp xếp cả bảng trong Excel vẫn đọc lại đúng. Không sửa cột S ẩn hoặc các tab SpoolEditor, SpoolOrder ẩn. Khi đổi đường dẫn / định danh assembly hoặc chuyển cả dự án sang vị trí khác, cần tạo Excel mới. Bản sao Content Center do công cụ tích hợp tạo được nhận từ EditablePartsOriginal và định danh part nguồn.

STT được đặt bằng các dãy trong cửa sổ phần mềm, được giữ khi lưu Excel và đọc lại. Mặc định Cập nhật Item / balloon theo STT được bật: STT đã duyệt sẽ dùng cho Item BOM, Parts List và balloon khi bấm Nhập BOM. Nếu tắt tùy chọn này, STT chỉ dùng cho bảng và Excel.

## Chỉnh trực tiếp trong Excel riêng

Tab Spool có hai dòng tiêu đề, dữ liệu bắt đầu ở dòng 3:

- B: tên chi tiết; C: SMLS; D/E: size đầu vào/đầu ra.
- F: Schedule; G: Connection; H: Class; I: Type/Facing.
- J: Tiêu chuẩn; K: vật liệu BOM; L: chiều dài theo đơn vị ghi ở tiêu đề cột.
- M: quy cách nhập tay; N: ghi chú.
- Q: Description được ghép bằng công thức; R: Part Number có thể sửa.
- S là cột định danh ẩn. O/P là cột công thức phụ ẩn.

Đọc lại Excel lấy các trường B:N và R rồi ghép Description trong chương trình. Nếu muốn mô tả tự do cho part chế tạo, nhập Quy cách nhập tay (M). Không sửa Q để thay thông số BOM: Q chỉ là kết quả công thức.

Lưu lại cùng file sẽ tạo bản sao có đuôi .backup-<thời gian>...xlsx và dựng lại bảng từ những dòng đang chọn, nên dòng bị bỏ chọn không còn trong bảng mới. Đóng Excel trước khi ghi đè file đó. Nếu cần giữ file đang mở, lưu sang tên khác.

## Pipe mặc định không có tiêu chuẩn

Khi đọc Pipe mới, trường Tiêu chuẩn để trống và không tự đưa ASTM/ASME vào Description. Nếu muốn dùng tiêu chuẩn, chọn hoặc nhập trong trường Tiêu chuẩn như các chi tiết khác.

Excel đã lưu trước đó giữ giá trị Tiêu chuẩn trên dòng. Muốn bỏ tiêu chuẩn của những dòng cũ, xóa trường này trong cửa sổ hoặc cột J trong Excel, rồi lưu và đọc lại.

## Các thông số tự động

Chương trình ưu tiên dữ liệu của part: tên/Part Number gốc, Size Designation, Standard và các thuộc tính Content Center. Các trường không đủ căn cứ được để trống để bạn chọn.

Ống mặc định được ghép SMLS, size, schedule, vật liệu và L=<số><đơn vị>. Tiêu chuẩn mặc định để trống; bạn có thể chọn hoặc nhập khi cần. Chiều dài lấy từ Unit QTY của part và hiển thị theo cài đặt m, mm hoặc in. Vật liệu có 304 thì giữ số schedule và thêm S, ví dụ SCH 40 → SCH 40S; không suy chiều dày từ việc đổi vật liệu.

Vật liệu BOM là nội dung mô tả, không đổi vật liệu vật lý hay hình học trong Inventor. Part Number có gợi ý ban đầu từ chi tiết và bạn có thể sửa. Part chế tạo có các danh sách tên, quy cách và ghi chú để chọn nhanh.

Gán vật liệu cho dòng bôi chọn áp dụng cho các dòng tô xanh trong bảng. Dấu chọn ở cột Chọn quyết định dòng nào được lưu Excel hoặc đưa vào BOM. Chọn hết chọn toàn bộ dòng, kể cả part đang bị khóa để bạn lưu bản nháp Excel.

## Nhập BOM và Parts List

Chỉ nút Nhập vào BOM / Parts List mới ghi vào Inventor. Chương trình cập nhật Part Number và Description của các part được chọn, cập nhật assembly Spool và Parts List tham chiếu đúng Spool trong các bản vẽ đang mở. Mở bản vẽ Spool cần cập nhật trước khi xem trước. GA chưa được xử lý trong quy trình này.

Part Content Center còn bị khóa cần chuyển sang bản sao chỉnh sửa trước khi nhập. Bấm Tạo part chỉnh sửa để mở công cụ ContentCenterToEditable ngay từ cửa sổ BOM. Có thể đọc và lưu Excel của chúng trước, nhưng nhập BOM sẽ yêu cầu xử lý khóa.

Nếu part đang dùng chung ngoài Spool, kiểm tra file và phạm vi ở cửa sổ xem trước trước khi bật Cho phép cập nhật part dùng chung ngoài Spool. Những assembly chưa mở cũng có thể tham chiếu cùng part.

Nếu Parts List đang ghi đè tĩnh Part Number hoặc Description, chọn Gỡ ghi đè... khi cần lấy thuộc tính từ part. Chương trình kiểm tra các dòng bị gộp và chỉ cho gỡ khi toàn bộ part của dòng liên quan đã được chọn.

Không đổi số lượng. Tắt gộp các file khác nhau chỉ vì cùng Part Number để giữ các chiều dài ống riêng. Các file ban đầu bị gộp theo Part Number được tách để nhận STT riêng. Nếu Parts List vẫn gộp bằng thiết lập riêng hoặc dòng chứa part chưa được chọn, chương trình yêu cầu tách nhóm / chọn đủ trước khi nhập.

Các file Inventor không được tự lưu. Nhật ký thay đổi ở %LOCALAPPDATA%\SpoolBom\logs; không phải công cụ tự khôi phục dự án. Lưu bản sao dự án theo cách làm việc thông thường trước khi nhập hàng loạt.

## Nút tích hợp vào Inventor (tùy chọn)

Chạy CAI_NUT_INVENTOR.cmd để cài nút BOM Excel → Spool → Chỉnh BOM Spool. Nếu bản add-in cũ đang được nạp, đóng Inventor sau khi lưu công việc rồi cài bản mới. Có thể chạy EXE riêng ngay khi chưa cài nút.

Không cần cài lại công cụ chuyển Content Center. Bản này thêm kéo thả, các dãy STT và cập nhật Item / balloon; giữ nút ... từng trường, Refresh L, cài đặt đơn vị / số lẻ và mỗi Spool một Excel riêng.








