## Nguyên nhân gốc rễ khiến tài khoản user (không phải ADMIN) vẫn truy cập được /admin/orders là do:
- Trong cấu hình SecurityFilterChain, Dòng anyRequest().authenticated() áp dụng cho tất cả các request chưa được khai báo trước đó, bao gồm cả /admin/** và /user/**, /public/**, ...
- Quy tắc này chỉ yêu cầu người dùng đã đăng nhập (authenticated) chứ không kiểm tra vai trò (role).
- Vì tài khoản user đã đăng nhập thành công (authenticated = true), nên nó được phép truy cập mọi URL, kể cả /admin/orders.