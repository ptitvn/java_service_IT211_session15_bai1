Phần 1 – Phân tích logic
Trong cấu hình hiện tại, ta có đoạn sau:

java
.authorizeHttpRequests(authorize -> authorize
.requestMatchers("/").permitAll()
.anyRequest().authenticated()
)

Quy tắc .anyRequest().authenticated() nghĩa là mọi request khác ngoài / đều chỉ cần đăng nhập là được truy cập.

Không có quy tắc nào kiểm tra vai trò cho /admin/**. Vì vậy, khi một người dùng thường (role USER) đăng nhập, họ vẫn
được coi là “authenticated” và có thể vào /admin/orders.

Nguyên nhân : 
- thiếu quy tắc phân quyền chi tiết cho đường dẫn /admin/**. Spring Security mặc định chỉ kiểm tra
trạng thái đăng nhập, không tự động phân biệt vai trò nếu ta không cấu hình.