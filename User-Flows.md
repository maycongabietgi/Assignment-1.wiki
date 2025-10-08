#Users Flow

##Xác thực bằng tài khoản **edu.vn**  

### Mục đích  
Cho phép sinh viên đăng ký/đăng nhập nhanh bằng email trường (`@*.edu.vn`) để đảm bảo danh tính và giới hạn cộng đồng.
<img width="1435/4" height="2675/4" alt="Đăng nhập, đăng ký" src="https://github.com/user-attachments/assets/9723d7b8-5b34-4f38-9e38-4821f07fffae" />

---

### Luồng người dùng (Step-by-step)

1. **Người dùng mở app** → chọn **"Đăng nhập bằng email trường"**.  
2. **App hiển thị form** nhập email `@edu.vn` hoặc nút **OAuth** nếu trường hỗ trợ (ví dụ: *Login via Uni SSO*).  
3. **Người dùng nhập email.edu.vn** và nhấn **Gửi mã** (hoặc chọn OAuth).  
4. **Backend kiểm tra domain**:
   - Nếu **không hợp lệ** → hiển thị lỗi: `"Vui lòng dùng email edu.vn"`.
   - Nếu **hợp lệ** → gửi **mã OTP** đến email (hoặc chuyển sang quy trình OAuth redirect).  
5. **Người dùng nhập mã OTP trong app** → nhấn **Xác thực**.  
6. **Backend xác thực OTP**:
   - Nếu **đúng** → tạo tài khoản (nếu chưa có), khởi tạo profile (tên từ email hoặc yêu cầu nhập thêm), đăng nhập → chuyển đến **màn hình chính / on-boarding**.
   - Nếu **sai hoặc hết hạn** → hiển thị lỗi, cho phép gửi lại mã (có **throttle giới hạn**).  
7. **Trường hợp OAuth thành công** → nhận thông tin từ IdP, tạo account nếu cần, đăng nhập → chuyển sang **on-boarding**.

---


## Đăng bài & Quản lý sản phẩm   


### Mục đích   
Cho phép người dùng đăng món đồ **tặng hoặc bán**, quản lý bài viết (**chỉnh sửa, xóa, đánh dấu đã trao**), và theo dõi trạng thái.
<img width="1242/4" height="2024/4" alt="Đăng bài" src="https://github.com/user-attachments/assets/62201d86-77a8-461a-800b-b7eb81005283" />

---

### Luồng người dùng (Step-by-step) 

1. **Người dùng đã đăng nhập** → vào màn **Đăng bài** hoặc nhấn nút **“+ (Create)”**.  
2. **Form đăng bài** bao gồm:
   - Tiêu đề  
   - Mô tả  
   - Danh mục  
   - Tình trạng: *Mới / Khá / Đã qua sử dụng*  
   - Hình ảnh: ≥1, tối đa 8 ảnh  
   - Giá (chỉ khi bán)  
   - Loại: *Tặng / Bán*  
   - Khu vực: *Ký túc xá / Khu A / …*  
   - Liên hệ hiển thị: *Ẩn / Hiện*  
3. **Người dùng điền thông tin** → nhấn **Đăng**.  
4. **Client gửi request lên Backend**, Backend thực hiện **validation**:
   - Bắt buộc: Tiêu đề, Mô tả, Ít nhất 1 ảnh.  
   - Nếu là loại “Bán” → kiểm tra giá hợp lệ.  
5. **Nếu validation thất bại** → trả lỗi, client hiển thị thông báo và highlight field.  
6. **Nếu hợp lệ** → tạo bài đăng, lưu ảnh lên storage → trả về **success** → redirect đến **Chi tiết bài**.

---
