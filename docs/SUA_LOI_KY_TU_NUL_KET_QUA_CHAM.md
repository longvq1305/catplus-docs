# Báo cáo kỹ thuật: Xử lý ký tự rỗng (NUL byte) trong kết quả đầu ra khi chấm bài (30/11/2026)

## 1. Vấn đề phát sinh và nguyên nhân gốc rễ
Trong quá trình vận hành hệ thống CatPlus Online Judge, khi máy chấm DMOJ hoàn tất chạy từng bộ kiểm thử của một bài nộp, hệ thống nhận về tối đa `64 byte` đầu tiên của dữ liệu đầu ra (`stdout`) từ chương trình học viên để lưu trữ phục vụ đối chiếu và hiển thị kết quả chi tiết.

Khi học viên viết mã C/C++ gặp lỗi thao tác mảng ký tự (chẳng hạn quên xử lý điểm kết thúc chuỗi hoặc đọc ghi nhầm vùng nhớ chưa khởi tạo), chương trình có thể vô tình xuất ra ký tự rỗng (NUL byte — mã `0x00` hay `\x00`). Khi phần đầu ra chứa ký tự này được cầu nối chấm bài chuyển về dịch vụ quản lý chấm bài để lưu vào danh sách kết quả từng bộ kiểm thử (kiểu dữ liệu `JSONB` trên cơ sở dữ liệu PostgreSQL), hệ thống phát sinh rủi ro tắc nghẽn:

- **Giới hạn lưu trữ của PostgreSQL:** Khác với cơ sở dữ liệu nhẹ SQLite dùng trong thử nghiệm cô lập, PostgreSQL từ chối lưu mọi chuỗi có chứa ký tự NUL (`\x00` hoặc `\u0000`) bên trong cột văn bản và `JSONB`.
- **Ảnh hưởng đến tiến trình chấm:** Chỉ cần một bộ kiểm thử xuất hiện ký tự rỗng trong `64 byte` đầu tiên của đầu ra, thao tác lưu kết quả lượt chấm có thể thất bại, làm gián đoạn quá trình hoàn tất bài nộp dù máy chấm DMOJ đã thực thi xong toàn bộ bài thi.

Báo cáo này trình bày giải pháp đã triển khai để làm sạch ký tự rỗng trước khi lưu dữ liệu chấm bài (Mục 2–3), đánh giá các vùng dữ liệu liên quan cần lưu ý thêm (Mục 4), kết quả kiểm chứng (Mục 5) và các khuyến nghị mở rộng tiếp theo (Mục 6).

## 2. Giải pháp xử lý đã thực hiện
Để giải quyết triệt để lỗi ghi dữ liệu mà vẫn giữ nguyên cấu trúc và logic chấm thi hiện hành, công việc xử lý được thực hiện theo hai phần:

- **Loại bỏ ký tự rỗng trước khi cắt giới hạn đầu ra:**
  - *Trước khi sửa:* Cơ chế xử lý đầu ra từng bộ kiểm thử chuyển giá trị nhận được thành chuỗi ký tự, mã hóa UTF-8, cắt lấy tối đa `64 byte` rồi giải mã lại trước khi lưu vào danh sách kết quả.
  - *Sau khi sửa:* Bổ sung bước lọc và xóa toàn bộ ký tự `\x00` ngay sau khi chuyển sang chuỗi ký tự, trước khi mã hóa UTF-8 và cắt độ dài `64 byte`. Trường hợp đầu ra không có giá trị vẫn được quy về chuỗi rỗng như trước.
  - *Lý do đặt bước lọc ở đầu quy trình:* Việc loại bỏ `\x00` trước khi cắt `64 byte` vừa bảo đảm dữ liệu lưu xuống PostgreSQL hoàn toàn sạch, vừa tránh để các ký tự rỗng chiếm dụng phần dung lượng trong khung `64 byte` hiển thị đầu ra thực tế của học viên.
- **Bổ sung kịch bản kiểm thử tự động:**
  - Xây dựng thêm ca kiểm thử chuyên biệt mô phỏng đầy đủ quy trình tiếp nhận lượt chấm, chuyển sang trạng thái đang chấm và nhận sự kiện cập nhật kết quả từng bộ kiểm thử với đầu ra chứa ký tự rỗng (`"abba\x00tail"`).
  - Xác nhận hệ thống xử lý và phản hồi thành công (`HTTP 200`), đồng thời dữ liệu lưu trong danh sách kết quả chi tiết của lượt chấm được làm sạch thành `"abbatail"`.

## 3. Luồng xử lý dữ liệu và phạm vi tác động
Sau khi áp dụng thay đổi, dữ liệu đầu ra từng bộ kiểm thử đi qua quy trình ba bước như sau:

1. **Tiếp nhận kết quả từng test từ máy chấm:** Khi máy chấm DMOJ chạy xong một bộ kiểm thử, cầu nối chấm bài chuyển gói tin trạng thái kèm tối đa `64 byte` đầu ra về dịch vụ quản lý chấm bài.
2. **Làm sạch và giới hạn dung lượng:** Dịch vụ chấm bài loại bỏ toàn bộ ký tự `\x00`, cắt giữ tối đa `64 byte` UTF-8 hợp lệ rồi cập nhật vào danh sách kết quả từng test của lượt chấm hiện tại.
3. **Hiển thị và phục vụ học tập:** Chuỗi đầu ra đã làm sạch tiếp tục được giữ nguyên định dạng lưu trữ để phục vụ hiển thị phần test sai được phép công khai cho học viên hoặc làm dữ liệu tham chiếu cho các tính năng hỗ trợ học tập.

Thay đổi này chỉ xử lý lớp làm sạch chuỗi phụ trợ trước khi ghi xuống cơ sở dữ liệu; toàn bộ trình chấm đúng/sai, điểm số, thời gian chạy, giới hạn bộ nhớ và kết luận cuối cùng (`AC`, `WA`, `TLE`, `RE`, `CE`) của bài nộp hoàn toàn không bị ảnh hưởng.

## 4. Các vùng dữ liệu liên quan và điểm cần lưu ý
Qua rà soát toàn bộ các đường nhận kết quả từ máy chấm lưu vào cơ sở dữ liệu trong phân hệ chấm bài, báo cáo ghi nhận khách quan một số điểm lân cận:

- **Các trường phản hồi văn bản khác của bài nộp chính thức:** Thông báo lỗi trình biên dịch (giới hạn `8.192` ký tự) và mô tả chi tiết lỗi hạ tầng từ máy chấm (giới hạn `8.192` ký tự) hiện mới cắt theo giới hạn độ dài, chưa áp dụng bước loại bỏ `\x00` tương tự.
- **Luồng chạy thử nhanh trước khi nộp bài:** Dữ liệu đầu ra (`stdout`) và thông báo biên dịch trong tính năng chạy thử nhanh hiện mới cắt theo giới hạn byte rồi lưu thẳng vào cơ sở dữ liệu mà chưa lọc ký tự `\x00`; hàm chuẩn hóa đối chiếu kết quả chạy thử hiện mới xử lý dấu xuống dòng và khoảng trắng cuối dòng.
- **Cách hiển thị chuỗi sau khi lọc:** Việc xóa trực tiếp ký tự `\x00` làm các phần ký tự đứng hai bên được nối liền nhau (ví dụ `"abba\x00tail"` trở thành `"abbatail"`). Cách làm này bảo đảm an toàn tuyệt đối cho giao dịch cơ sở dữ liệu và phù hợp với mục tiêu lưu nhanh tiền tố `64 byte`, nhưng không giữ lại dấu hiệu cho biết chương trình từng in ký tự rỗng ở vị trí đó.

## 5. Phương pháp kiểm chứng và kết quả thử nghiệm
Quá trình kiểm tra giải pháp được thực hiện có kiểm soát trên bộ mã nguồn sau khi hoàn tất chỉnh sửa:

- **Chạy lại toàn bộ bộ kiểm thử chấm bài:** Thực thi toàn bộ 56 ca kiểm thử của quy trình tiếp nhận, chấm bài và cập nhật kết quả trên môi trường thử nghiệm dùng cơ sở dữ liệu SQLite. Kết quả ghi nhận **56/56 ca kiểm thử đều đạt** (trong 4,18 giây), bao gồm ca kiểm thử mới cho trường hợp đầu ra chứa ký tự `\x00`.
- **Kiểm tra chuẩn mã nguồn tự động:** Chạy kiểm tra cú pháp và quy chuẩn viết mã Python trên các tệp đã chỉnh sửa, kết quả đạt 100% và không phát sinh cảnh báo lỗi.

Phạm vi kiểm chứng hiện tại được thực hiện ngoại tuyến trên cơ sở dữ liệu thử nghiệm SQLite với sự kiện mô phỏng từ máy chấm; chưa thực hiện chạy kiểm thử trực tiếp trên cơ sở dữ liệu PostgreSQL thật và chưa thử nghiệm bằng bài nộp thực tế qua cụm máy chấm DMOJ.

## 6. Giới hạn kỹ thuật và kế hoạch tiếp theo
Báo cáo ghi nhận các giới hạn hiện tại và các bước nên triển khai bổ sung để bảo vệ toàn diện hệ thống:

- **Mở rộng lọc ký tự rỗng sang các đường lưu dữ liệu còn lại:** Nên áp dụng thống nhất bước loại bỏ `\x00` cho thông báo lỗi biên dịch, mô tả lỗi hạ tầng và toàn bộ dữ liệu đầu ra của luồng chạy thử nhanh để ngăn ngừa nguy cơ lỗi ghi cơ sở dữ liệu ở mọi tình huống tương tự.
- **Bổ sung kiểm thử trực tiếp trên PostgreSQL:** Do SQLite cho phép lưu chuỗi chứa ký tự `\x00` nên không tự tái hiện được lỗi từ chối dữ liệu của PostgreSQL. Cần chạy kiểm thử bổ sung trên môi trường PostgreSQL thật (trong quy trình kiểm thử tích hợp hoặc môi trường thử nghiệm trước phát hành) để xác nhận chính xác ở tầng lưu trữ `JSONB` và cột văn bản.
