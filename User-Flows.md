
## 1) Xác thực bằng tài khoản **edu.vn**  

### Mục đích  
Cho phép sinh viên đăng ký/đăng nhập nhanh bằng email trường (`@*.edu.vn`) để đảm bảo là sinh viên làng đại học.
<img width="400" height="700" alt="Đăng nhập, đăng ký" src="https://github.com/user-attachments/assets/9723d7b8-5b34-4f38-9e38-4821f07fffae" />

---

### Luồng người dùng (Step-by-step)

1. **Người dùng mở app** -> chọn **"Đăng nhập bằng email trường"**.  
2. **App hiển thị form** nhập email `@edu.vn` hoặc nút **OAuth** nếu trường hỗ trợ (ví dụ: *Login via Uni SSO*).  
3. **Người dùng nhập email.edu.vn** và nhấn **Gửi mã** (hoặc chọn OAuth).  
4. **Backend kiểm tra domain**:
   - Nếu **không hợp lệ** → hiển thị lỗi: `"Vui lòng dùng email edu.vn"`.
   - Nếu **hợp lệ** → gửi **mã OTP** đến email (hoặc chuyển sang quy trình OAuth redirect).  
5. **Người dùng nhập mã OTP trong app** -> nhấn **Xác thực**.  
6. **Backend xác thực OTP**:
   - Nếu **đúng** -> tạo tài khoản, khởi tạo profile , đăng nhập → chuyển đến **màn hình chính*.
   - Nếu **sai hoặc hết hạn** -> hiển thị lỗi, cho phép gửi lại mã (có **throttle giới hạn**).  
7. **Trường hợp OAuth thành công** -> nhận thông tin từ IdP, tạo account nếu cần, đăng nhập -> chuyển sang **on-boarding**.

---


## 2) Đăng bài & Quản lý sản phẩm   


### Mục đích   
Cho phép người dùng đăng món đồ **tặng hoặc bán**, quản lý bài viết (**chỉnh sửa, xóa, đánh dấu đã trao**), và theo dõi trạng thái.
<img width="300" height="500" alt="Đăng bài" src="https://github.com/user-attachments/assets/62201d86-77a8-461a-800b-b7eb81005283" />

---

### Luồng người dùng

1. **Người dùng đã đăng nhập** -> vào màn **Đăng bài** -> nhấn nút **“+ (Create)”**.  
2. **Form đăng bài** bao gồm:
   - Tiêu đề  
   - Mô tả  
   - Danh mục  
   - Tình trạng: *Mới / Khá / Đã qua sử dụng*  
   - Hình ảnh: >= 1, tối đa 8 ảnh  
   - Giá (chỉ khi bán)  
   - Loại: *Tặng / Bán*  
   - Khu vực: *Ký túc xá / Khu A / …*  
   - Liên hệ hiển thị: *Ẩn / Hiện*  
3. **Người dùng điền thông tin** -> nhấn **Đăng**.  
4. **Client gửi request lên Backend**, Backend thực hiện **validation**:
   - Bắt buộc: Tiêu đề, Mô tả, Ít nhất 1 ảnh.  
   - Nếu là loại “Bán” -> kiểm tra giá hợp lệ.  
5. **Nếu validation thất bại** -> trả lỗi, client hiển thị thông báo và highlight field.  
6. **Nếu hợp lệ** -> tạo bài đăng, lưu ảnh lên storage -> trả về **success** -> redirect đến **Chi tiết bài**.

---

## 3) Tìm kiếm & Lọc sản phẩm   


### Mục đích   
Giúp người dùng dễ dàng tìm món đồ theo **tên**, **danh mục**, hoặc **khu vực**, tăng khả năng tiếp cận tới món đồ cần. 
<img width="900" height="100" alt="search" src="https://github.com/user-attachments/assets/403435b4-de87-4f9c-9025-ccbdda0ee5ee" />

---

### Luồng người dùng 

1. **Người dùng vào Search** ở thanh header.  
2. Nhập **từ khóa**, chọn **danh mục** hoặc **khu vực**.  
3. **Client gọi API**
4. **Backend trả về danh sách kết quả** theo điều kiện lọc.  
5. **App hiển thị kết quả**.   
6. Người dùng có thể:
- Nhấn để **xem Chi tiết bài**, hoặc  
- Tiếp tục **lọc / thay đổi điều kiện tìm kiếm**.
---