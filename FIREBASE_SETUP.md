# Cấu hình Firebase cho bản có đăng nhập

Từ bản này mỗi người đăng nhập bằng email + mật khẩu, dữ liệu lưu riêng ở
`users/<uid>/app`. Bản cũ lưu chung ở nhánh `app/`, ai đăng nhập ẩn danh cũng đọc/ghi được.

> `apiKey` trong mã nguồn không phải bí mật — thứ bảo vệ dữ liệu là **Security Rules** bên dưới.

## Bước 1 — Bật đăng nhập Email/Password

Firebase Console → dự án `salary-sync-afbed` → **Authentication** → **Sign-in method**
→ bật **Email/Password** (không cần bật "Email link").

Có thể tắt luôn **Anonymous** — app không còn dùng.

## Bước 2 — Rule tạm thời (để chép dữ liệu cũ)

**Realtime Database** → **Rules**, dán rồi bấm **Publish**
(thay `EMAIL_CUA_BAN` bằng email bạn sẽ dùng để đăng nhập, chữ thường):

```json
{
  "rules": {
    "users": {
      "$uid": {
        ".read": "auth != null && auth.uid === $uid",
        ".write": "auth != null && auth.uid === $uid"
      }
    },
    "app": {
      ".read": "auth != null && auth.token.email === 'EMAIL_CUA_BAN'",
      ".write": false
    }
  }
}
```

## Bước 3 — Đăng nhập và chép dữ liệu cũ

Mở app → **Tạo tài khoản mới** bằng đúng email ở bước 2. Vì tài khoản còn trống,
app sẽ hỏi *"Tìm thấy dữ liệu của phiên bản cũ… Chép vào tài khoản này?"* → chọn **OK**.
Kiểm tra các tháng cũ đã hiện đủ.

## Bước 4 — Rule chính thức

Sau khi chép xong: xóa nhánh `app` trong tab **Data** (bấm vào `app` → biểu tượng thùng rác),
rồi thay Rules bằng:

```json
{
  "rules": {
    "users": {
      "$uid": {
        ".read": "auth != null && auth.uid === $uid",
        ".write": "auth != null && auth.uid === $uid"
      }
    }
  }
}
```

Mọi đường dẫn khác mặc định bị chặn.

## Lưu ý

- `migrate.html` (chuyển dữ liệu localStorage cũ lên `app/`) sẽ không chạy được nữa sau bước 4.
  Nếu còn thiết bị nào giữ dữ liệu localStorage chưa chuyển, chạy nó **trước** bước 2.
- Trên mỗi thiết bị (điện thoại, máy tính) đăng nhập cùng một tài khoản là dữ liệu đồng bộ.
