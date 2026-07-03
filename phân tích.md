File 02: Kết quả phân tích nghiệp vụ
Phân tích nghiệp vụ hệ thống mở tài khoản trực tuyến (eKYC)
1. Actors
   Actor	Vai trò
   Khách hàng	Đăng ký mở tài khoản
   Ứng dụng Mobile	Giao diện tương tác với người dùng
   Hệ thống eKYC	Xử lý định danh điện tử
   OCR Service	Đọc dữ liệu trên CCCD
   Face Recognition AI	Đối chiếu khuôn mặt
   Core Banking	Cấp số tài khoản
   SMS/Email Service	Gửi thông báo
   Quản trị viên	Giám sát hệ thống
2. Business Flow
   Khách hàng tải ứng dụng.
   Đăng ký tài khoản.
   Nhập thông tin cá nhân.
   Chụp mặt trước CCCD.
   Chụp mặt sau CCCD.
   OCR đọc dữ liệu.
   Người dùng thực hiện Liveness Check.
   AI đối chiếu khuôn mặt.
   Hệ thống kiểm tra dữ liệu.
   Nếu hợp lệ:
   Sinh CIF
   Sinh số tài khoản
   Gửi thông báo thành công.
   Nếu không hợp lệ:
   Hiển thị lỗi.
   Cho phép thực hiện lại.
3. Functional Requirements

FR01. Đăng ký tài khoản.

FR02. Nhập thông tin cá nhân.

FR03. Chụp CCCD.

FR04. OCR đọc thông tin CCCD.

FR05. Kiểm tra CCCD hợp lệ.

FR06. Liveness Check.

FR07. So khớp khuôn mặt.

FR08. Kiểm tra dữ liệu trùng.

FR09. Tạo CIF.

FR10. Sinh số tài khoản.

FR11. Gửi Email/SMS xác nhận.

FR12. Lưu lịch sử giao dịch.

4. Non-Functional Requirements
   Security
   Mã hóa dữ liệu AES-256.
   Giao tiếp HTTPS/TLS.
   Không lưu ảnh gốc sau xác minh.
   Tuân thủ PCI DSS và ISO 27001.
   Performance
   OCR ≤ 3 giây.
   Face Matching ≤ 5 giây.
   Toàn bộ quy trình ≤ 30 giây.
   Availability
   Uptime ≥ 99.9%.
   Scalability
   Hỗ trợ trên 100.000 yêu cầu/ngày.
   Có khả năng mở rộng ngang.
   Reliability
   Retry khi OCR lỗi.
   Backup dữ liệu định kỳ.
   Audit Logging
   Lưu toàn bộ thao tác.
   Theo dõi lịch sử mở tài khoản.
   Nhật ký không được chỉnh sửa.
5. Assumptions
   Khách hàng có CCCD gắn chip hợp lệ.
   Thiết bị có camera.
   Có kết nối Internet.
   Người dùng đồng ý chia sẻ dữ liệu.
6. Business Rules

BR01. Một CCCD chỉ mở một tài khoản.

BR02. CCCD phải còn hiệu lực.

BR03. Liveness Check bắt buộc.

BR04. Face Matching ≥ 90%.

BR05. Nếu OCR thất bại quá 3 lần thì dừng quy trình.

BR06. Nếu dữ liệu trùng thì từ chối mở tài khoản.

7. User Stories
   User Story 1

As a khách hàng

I want mở tài khoản trực tuyến

So that không cần đến quầy giao dịch.

User Story 2

As a khách hàng

I want chụp CCCD

So that hệ thống tự động đọc thông tin.

User Story 3

As a khách hàng

I want xác thực khuôn mặt

So that hệ thống xác minh đúng danh tính.

User Story 4

As a ngân hàng

I want tự động cấp số tài khoản

So that giảm thao tác thủ công.

User Story 5

As a quản trị viên

I want xem lịch sử eKYC

So that kiểm tra và giám sát hệ thống.

8. Danh sách Use Case
   UC01 - Đăng ký tài khoản

Actor: Khách hàng

Tiền điều kiện

Đã cài ứng dụng.

Luồng chính

Mở ứng dụng.
Chọn Đăng ký.
Nhập thông tin.
Xác nhận.

Luồng ngoại lệ

Thiếu thông tin.
Email đã tồn tại.

Kết quả

Tạo hồ sơ đăng ký.
UC02 - Chụp CCCD

Actor: Khách hàng

Tiền điều kiện

Đăng ký thành công.

Luồng chính

Chụp mặt trước.
Chụp mặt sau.
Gửi ảnh.

Luồng ngoại lệ

Ảnh mờ.
Không đọc được.

Kết quả

OCR nhận dữ liệu.
UC03 - Xác thực khuôn mặt

Actor: Khách hàng

Tiền điều kiện

OCR thành công.

Luồng chính

Quét khuôn mặt.
AI đối chiếu.
Kiểm tra kết quả.

Luồng ngoại lệ

Không khớp.
Liveness thất bại.

Kết quả

Xác thực thành công.
UC04 - Cấp số tài khoản

Actor: Core Banking

Tiền điều kiện

eKYC thành công.

Luồng chính

Sinh CIF.
Sinh số tài khoản.
Lưu dữ liệu.
Gửi SMS.

Luồng ngoại lệ

Lỗi Core Banking.

Kết quả

Tài khoản được tạo thành công.