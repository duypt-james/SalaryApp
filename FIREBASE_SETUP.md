# Firebase của app

- Dự án: **`jeams-salary`** (Realtime Database ở Singapore, `asia-southeast1`).
- Đăng nhập: **Email/Password** (Authentication → Sign-in method).
- Mỗi tài khoản chỉ đọc/ghi được dữ liệu của chính mình ở `users/<uid>/app`.

> `apiKey` trong `index.html` không phải bí mật — thứ bảo vệ dữ liệu là **Security Rules** bên dưới.

## Security Rules (Realtime Database → Rules)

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

## Chuyển dữ liệu từ dự án cũ (`salary-sync-afbed`)

Lần đầu đăng nhập, nếu tài khoản còn trống, app đọc dữ liệu cũ từ
`LEGACY_DATA_URL` (database cũ, đang đọc công khai) và hỏi có chép vào tài khoản không.

Sau khi đã chép xong và kiểm tra đủ dữ liệu:

1. Xóa dự án cũ `salary-sync-afbed` (Project settings → Delete project) bằng tài khoản đang sở hữu nó.
   Việc này cũng chấm dứt việc dữ liệu cũ bị đọc công khai.
2. Xóa hằng `LEGACY_DATA_URL` và hàm `maybeMigrateLegacy` trong `index.html`.

## Đăng nhập trên thiết bị

Mở app → lần đầu bấm **Tạo tài khoản mới**, các thiết bị sau bấm **Đăng nhập**
bằng cùng email/mật khẩu. Quên mật khẩu: nhập email → **Quên mật khẩu?**.
