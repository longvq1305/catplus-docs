# Báo cáo kỹ thuật: Rà soát, sửa lỗi và hoàn thiện phân hệ quản trị vận hành trung tâm (13/12/2026)

## 1. Bối cảnh và mục tiêu thực hiện
Trong quá trình kiểm tra vận hành hệ thống CatPlus ở phần quản trị trung tâm (quản lý lớp học, học viên, lịch học, học thử, tài khoản, học phí, công nợ và tính lương), nhiều quy trình nghiệp vụ thực tế bộc lộ lỗi xử lý hoặc thiếu thao tác trên giao diện. Nổi bật là các tình huống người vận hành chưa thể chuyển lớp trọn vẹn cho học viên, chưa thể xóa các lớp học hoặc hồ sơ học viên nhập nhầm, đồng bộ số buổi học phí từ đợt thứ hai trở đi còn sai lệch, đảo bút toán hoa hồng và chi trả lương bị trừ trùng, cùng một số lỗi khiến quy trình kiểm tra tự động không hoàn tất.

Mục tiêu của đợt xử lý là rà soát tổng thể và khắc phục dứt điểm các lỗi và thiếu sót này theo hướng chuẩn hóa đồng bộ giữa giao diện quản trị và các dịch vụ nền phía máy chủ, đồng thời bảo toàn nguyên vẹn toàn bộ các tính năng đang hoạt động ổn định, không can thiệp vào nghiệp vụ chấm bài trực tuyến hay không gian học tập của học viên.

Nội dung báo cáo tóm tắt các nhóm công việc đã thực hiện: hoàn thiện quy trình chuyển lớp, xóa lớp và xóa học viên (Mục 2); củng cố vận hành học vụ, lịch học và tài khoản (Mục 3); chuẩn hóa học phí, công nợ và tính lương (Mục 4); ổn định quy trình kiểm tra tự động (Mục 5); cùng kết quả kiểm chứng và các lưu ý vận hành tiếp theo (Mục 6).

## 2. Hoàn thiện nghiệp vụ chuyển lớp, xóa lớp và xóa học viên
Đây là nhóm thao tác trọng yếu trong quản lý vận hành nhưng trước đây hoạt động chưa đầy đủ hoặc bị khóa cứng để tránh mất dữ liệu:

- **Chuyển lớp cho học viên:**
  - *Trước khi sửa:* Nhân sự chăm sóc khách hàng phụ trách học viên chưa thực hiện được chuyển lớp trực tiếp; dữ liệu số buổi tính phí sau khi chuyển lớp dễ bị chồng lấn với lớp cũ; thỏa thuận học phí vẫn dính chặt vào lớp cũ; giao diện học viên chưa có hộp thoại chuyển lớp hay bảng lịch sử ghi danh, còn giao diện lớp học chưa thể hiện sĩ số thực tế để chặn chọn lớp đã đầy.
  - *Cách xử lý:* Chuẩn hóa quy trình chuyển lớp theo một luồng duy nhất có kiểm soát đồng thời để tránh xung đột dữ liệu, tự động khóa thời điểm tính buổi của bản ghi cũ, hủy lịch học thử trùng ở lớp mới và chặn thao tác chuyển lớp với hồ sơ đã lưu trữ. Bổ sung luồng chuyển thỏa thuận học phí sang lớp mới kèm cảnh báo rõ ràng trên hồ sơ học phí, đồng thời hoàn thiện giao diện chuyển lớp, tạm dừng, rút lớp và lịch sử theo học.
- **Xóa lớp học an toàn:**
  - *Trước khi sửa:* Hệ thống chặn tuyệt đối việc xóa lớp và không có nút thao tác, khiến các lớp nháp hoặc tạo nhầm không thể dọn dẹp.
  - *Cách xử lý:* Cho phép xóa lớp đi kèm cơ chế kiểm tra liên dịch vụ. Hệ thống từ chối xóa và thông báo rõ lý do nếu lớp đã hoàn thành, đã có học viên ghi danh, đã phân công gia sư, đã phát sinh điểm danh, bài tập, học thử hoặc đã có dữ liệu học phí, công nợ liên quan. Nếu lớp hoàn toàn chưa phát sinh hoạt động, hệ thống tự dọn các buổi lịch trống sinh tự động và xóa lớp gọn gàng kèm hộp thoại xác nhận trên giao diện.
- **Xóa và lưu trữ mềm học viên:**
  - *Trước khi sửa:* Hồ sơ học viên nhập nhầm hoặc học viên đã nghỉ hoàn toàn không thể đóng khỏi danh sách quản lý.
  - *Cách xử lý:* Áp dụng cơ chế bảo vệ hai tầng. Trước hết, hệ thống chặn xóa nếu học viên đang còn theo học trong lớp hoặc còn thỏa thuận học phí, đợt thu phí hay công nợ chưa tất toán. Với hồ sơ mới tạo nhầm và chưa có bất kỳ lịch sử nào, hệ thống cho phép xóa hẳn. Với học viên đã có lịch sử học tập hoặc giao dịch đã tất toán, hệ thống chuyển sang trạng thái lưu trữ mềm để giữ trọn dữ liệu đối soát, tự động hủy các lịch học thử tương lai và tạm ngưng tài khoản đăng nhập liên kết.

## 3. Khắc phục các thiếu sót trong quản trị học vụ, lịch học và tài khoản
Song song với các luồng vòng đời học viên và lớp học, hệ thống quản trị được rà soát để xử lý triệt để các lỗi phát sinh trong quá trình thao tác hằng ngày:

- **Xác thực phiên và cầu nối giao diện:** Chuẩn hóa phản hồi khi phiên đăng nhập hết hạn để trình duyệt tự làm mới phiên đúng quy trình thay vì báo lỗi từ chối truy cập. Khắc phục lỗi cầu nối giao diện xử lý hỏng các phản hồi rỗng sau thao tác xóa (khiến các lệnh xóa lớp, xóa học viên, xóa buổi học thử hoặc xóa bài tập báo lỗi), đồng thời bổ sung đầy đủ nhãn hiển thị tiếng Việt và ràng buộc phân quyền truy cập.
- **Tài khoản nhân sự và hồ sơ gia sư:** Bổ sung tính năng đặt lại mật khẩu tạm thời và thu hồi phiên đăng nhập cho tài khoản nhân sự (trước đây mới có cho học viên), đồng bộ tên hiển thị học viên khi chỉnh sửa hồ sơ, tối ưu tốc độ tải danh sách tài khoản, bổ sung bộ lọc tài khoản bị khóa và hiển thị đầy đủ kinh nghiệm, thành tích cùng thông tin ngân hàng khi xét duyệt hồ sơ gia sư.
- **Lịch học, điểm danh, bài tập và buổi học thử:** Tự động đóng các ghi danh còn mở khi lớp học chuyển sang hoàn thành; bảo vệ các buổi gắn lịch học thử khi thay đổi khung lịch hàng tuần; sửa lỗi mất khung lịch của lớp khai giảng trong tương lai và lỗi khi sửa học viên chưa có bản ghi chăm sóc. Bổ sung thao tác xóa an toàn cho buổi học thử chưa diễn ra (tránh lỗi hệ thống do ràng buộc dữ liệu), sửa hiển thị giờ kết thúc buổi học thử, kích hoạt hộp thoại đổi lịch buổi học trên màn hình điểm danh, cho phép xóa bài tập buổi học chưa chốt và hoàn thiện tương tác theo dõi hành trình chăm sóc khách hàng.

## 4. Chuẩn hóa nghiệp vụ học phí, công nợ và tính lương
Các quy trình tài chính được kiểm tra kỹ nhằm bảo đảm số liệu thu chi và quyết toán không bị sai lệch khi điều chỉnh hoặc hủy giao dịch:

- **Học phí và công nợ:** Khắc phục lỗi đồng bộ tiến độ buổi học từ đợt thu phí thứ hai trở đi bằng cách loại trừ các buổi điểm danh đã được tính ở các đợt hợp lệ trước đó, tự động hoàn tất đợt khi đủ số buổi định mức và giải phóng lại các buổi đã gán nếu đợt học phí bị hủy. Bổ sung thao tác hủy cho thỏa thuận chưa xuất đợt thu phí, khóa sửa thông số cốt lõi đối với gói học phí đã đưa vào sử dụng, đồng thời bổ sung các thao tác xem danh sách đợt học phí, tạo khoản học phí mới và đồng bộ buổi học trực tiếp trên giao diện.
- **Tính lương, hoa hồng và quyết toán:**
  - *Khắc phục lỗi trừ trùng khi đảo bút toán:* Trước đây, khi hủy phiếu thu học phí hoặc đảo khoản chi trả lương, hệ thống vừa loại bản ghi gốc vừa cộng thêm dòng đảo âm khiến tổng thu nhập hoặc số đã chi bị trừ hai lần. Hệ thống đã được sửa để thống nhất trạng thái các dòng đảo, chỉ tổng hợp trên bút toán hiệu lực, chặn đảo lặp hai lần và tự mở lại kỳ lương khi phát sinh biến động.
  - *Bảo toàn số tiền đã chi khi tính lại kỳ lương:* Khi tính lại một kỳ lương đã thanh toán một phần, hệ thống giữ nguyên số tiền thực tế đã chi, tính lại số còn nợ tương ứng và từ chối tính lại nếu tổng thu nhập mới thấp hơn số đã trả.
  - *Siết chặt kiểm soát điều chỉnh và hoàn thiện giao diện:* Chặn thêm hoặc sửa khoản thưởng, khấu trừ trên kỳ lương đã khóa và trên các điều chỉnh đã áp dụng; tự động đóng ngoại lệ thu nhập khi tính lại thành công và bổ sung thao tác bỏ qua ngoại lệ; làm sạch hoàn toàn lỗi hiển thị tiếng Việt trên các màn hình thu nhập, đồng thời gắn đầy đủ các nút mở kỳ lương, tính lại kỳ, điều chỉnh thủ công và đảo thanh toán.

## 5. Ổn định quy trình kiểm tra tự động và kiểm thử chấp nhận
Trong quá trình đưa toàn bộ bản cập nhật qua hệ thống kiểm tra tự động, báo cáo ghi nhận và đã xử lý dứt điểm ba nhóm nguyên nhân khiến kiểm tra bị gián đoạn:

- **Đồng bộ môi trường Python của quy trình tự động:** Môi trường chạy kiểm tra mặc định nâng lên phiên bản Python mới hơn không tương thích với gói kết nối cơ sở dữ liệu đã khóa phiên bản, khiến toàn bộ kiểm tra phía máy chủ dừng sớm. Cấu hình quy trình đã được cố định đúng phiên bản Python 3.13 để cài đặt phụ thuộc ổn định.
- **Ổn định kịch bản kiểm thử chấp nhận đầu-cuối:** Bổ sung khả năng giữ trạng thái chờ khi tạo mới ghi danh theo đúng luồng kiểm thử nghiệp vụ, tự động bảo đảm có kỳ lương đang mở phủ thời điểm chạy để không bị lỗi theo mốc thời gian thực tế, và tinh chỉnh bước chờ dịch vụ khởi động trên môi trường Docker.
- **Làm sạch kiểm tra chuẩn mã nguồn và dữ liệu kiểm thử quá hạn:** Xử lý toàn bộ cảnh báo chuẩn mã nguồn tồn đọng trên các dịch vụ (không làm thay đổi logic chấm bài) và cập nhật các mốc ngày cố định trong dữ liệu kiểm thử đã quá hạn để các bộ kiểm thử chạy ổn định về sau.

## 6. Kết quả kiểm chứng và các lưu ý vận hành
Sau khi hoàn tất chỉnh sửa, toàn bộ hệ thống quản trị đã được kiểm chứng lại bằng các bộ kiểm thử tự động và kiểm tra tĩnh:

- **Kiểm tra phía máy chủ:** Toàn bộ kiểm tra chuẩn mã nguồn và kiểm tra cấu hình dịch vụ đều đạt không lỗi; các bộ kiểm thử tự động của toàn bộ dịch vụ quản trị (định danh, học vụ, vận hành khách hàng, báo cáo và các dịch vụ liên quan) đều vượt qua 100%, bao gồm các kịch bản mới cho chuyển lớp, xóa lớp an toàn, xóa hoặc lưu trữ mềm học viên, đồng bộ đợt học phí và đảo bút toán lương.
- **Kiểm tra phía giao diện:** Đạt kiểm tra kiểu dữ liệu tĩnh, kiểm tra chuẩn mã nguồn, các bộ kiểm thử phân quyền và phiên đăng nhập, kiểm tra quét lỗi hiển thị tiếng Việt và vượt qua kiểm tra biên dịch giao diện trên hệ thống kiểm tra tự động.

Báo cáo ghi nhận một số lưu ý khách quan để thuận tiện cho quá trình đưa vào vận hành thực tế:

- **Cấu hình đồng bộ khóa nội bộ:** Các cơ chế kiểm tra liên dịch vụ khi xóa lớp, xóa học viên và đồng bộ tên hiển thị yêu cầu khóa xác thực nội bộ giữa các dịch vụ được thiết lập thống nhất trên môi trường triển khai.
- **Chính sách lưu trữ mềm học viên:** Hồ sơ học viên đã có lịch sử được giữ ở trạng thái lưu trữ mềm thay vì xóa vật lý để bảo toàn sổ sách đối soát; hiện giao diện chưa có thao tác khôi phục lại học viên đã lưu trữ.
- **Chủ động xác nhận chuyển thỏa thuận học phí:** Sau khi chuyển lớp, hệ thống hiển thị cảnh báo để người vận hành chủ động bấm chuyển thỏa thuận sang lớp mới thay vì tự đổi ngầm, nhằm tránh áp sai mức phí khi lớp mới dùng gói học phí khác.
- **Xác nhận kiểm thử trên môi trường Linux và PostgreSQL:** Cần theo dõi hoàn tất toàn bộ lượt kiểm tra tự động trên môi trường máy chủ Linux và cơ sở dữ liệu PostgreSQL (bao gồm kịch bản kiểm thử chấp nhận tổng thể) trước khi hợp nhất và phát hành chính thức.
