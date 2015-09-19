1 - Xác thực người dùng
- Dữ liệu đăng nhập được lưu tại bảng **tbl_user**
- Khi người dùng đăng nhập sẽ lưu lại các thông tin: username, role, role_type

2 - Phân quyền người dùng
Quyền người người dùng được lưu tại bảng **tbl_user_auth**
- Với trường thông tin type
+ type = 0: Tướng ứng với nhóm người dùng Super User
+ type = 1: Tương ứng với nhóm người dùng Administrator
+ type = 2: Tương ứng với nhóm người dùng Moderator
+ type = 3: Tương ứng với nhóm người dùng Publisher & Author
+ type = 4: Tương ứng với nhóm người dùng Member
+ type = 5: Tương ứng với nhóm quyền cho toàn bộ Module
+ type = 6: Tương ứng với nhóm quyền cho toàn bộ Controller
+ type = 7: Tương ứng với nhóm quyền cho các Action

Lý do đưa ra trường thông tin này:
- Người dùng Super User khi thêm mới user có thể thêm user vào 1 nhóm bất kỳ, tuy nhiên Moderator thì thêm người dùng nhóm Publisher & Author. Nên trường thông tin type sẽ giúp lọc ra nhóm cần thêm