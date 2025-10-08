# User flows

## 1. Xác thực bằng tài khoản `edu.vn`

**Mục đích:** cho phép sinh viên đăng ký/đăng nhập nhanh bằng email trường để đảm bảo danh tính và giới hạn cộng đồng.

**Các bước chính:**

1. Người dùng mở app -> chọn **Đăng nhập bằng email trường**.
2. App hiển thị input email `*.edu.vn` hoặc nút OAuth (nếu trường hỗ trợ SSO).
3. Người dùng nhập email và nhấn **Gửi mã** (hoặc chọn OAuth).
4. Backend kiểm tra domain `@*.edu.vn`. Nếu không hợp lệ -> trả lỗi `400` với message: "Vui lòng dùng email edu.vn".
5. Nếu hợp lệ -> gửi mã OTP tới email (hoặc redirect OAuth tới IdP).
6. Người dùng nhập mã OTP -> gửi `POST /auth/edu/verify-otp`.
7. Backend xác thực OTP:

   * Nếu đúng: tạo account (nếu chưa có), khởi tạo profile (lấy name từ email hoặc yêu cầu bổ sung), trả `200` với token (JWT/session). Redirect tới on-boarding.
   * Nếu sai/hết hạn: trả lỗi `401` hoặc `410`; client hiển thị lỗi, cho phép gửi lại mã (có throttle, ví dụ 1 lần/60s, max 5 lần/24h).
8. OAuth thành công: nhận thông tin từ IdP, tạo account nếu cần, trả token và chuyển về on-boarding.


## 2. Đăng bài & Quản lý sản phẩm

**Mục đích:** cho phép người dùng đăng món đồ để tặng hoặc bán, quản lý bài viết, và theo dõi trạng thái.

**Các bước chính:**

1. Người dùng đã đăng nhập -> nhấn nút **Đăng bài** (hoặc `+`).
2. Form đăng bài gồm: `title`, `description`, `category`, `condition` (new/good/used), `images` (>=1, <=8), `price` (nếu bán), `type` (give/sell), `area`, `contact_visibility`.
3. Người dùng điền -> nhấn **Đăng**.
4. Client gửi `POST /posts` -> backend validate:

   * `title`, `description`, `images` required.
   * Nếu `type == sell` -> `price` must be > 0.
   * `images` count: 1..8, mỗi ảnh <= X MB, mime-type allowed.
5. Nếu validation fail -> trả `422` với field errors.
6. Nếu pass -> backend lưu ảnh lên storage (S3 / object-store), lưu record `posts`, trả `201` với detail -> redirect tới trang chi tiết bài.
7. Chi tiết bài: cho phép `Edit`, `Delete`, `Mark as Given`, `Share`, `Toggle Visible`.

   * `Edit`: GET prefilled form -> PUT `/posts/:id` -> validate -> update.
   * `Delete`: xác nhận -> soft-delete (set `deleted_at`) hoặc hard-delete theo config.
   * `Mark as Given`: set status = `given` -> remove khỏi feed mặc định.


