# ⌨️ Lệnh & Quyền Hạn — UniCommandLog

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)


## Danh Sách Lệnh

| Lệnh | Bí danh (Aliases) | Cú pháp (Usage) | Quyền yêu cầu | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| `/cmdlog` | `/ucl`, `/commandlog` | `/cmdlog [bypass\|filter\|refresh\|reload\|help]` | — | Quản lý theo dõi lệnh và bộ lọc ẩn lệnh theo permission |

## Danh Sách Quyền Hạn (Permissions)

| Permission Node | Mặc định | Mô tả |
| :--- | :---: | :--- |
| `unicmdlog.spy` | `op` | Cho phép bật/tắt chế độ theo dõi lệnh người chơi |
| `unicmdlog.bypass` | `op` | Cho phép ẩn lệnh của mình khỏi người theo dõi (Spy) |
| `unicmdlog.reload` | `op` | Cho phép tải lại cấu hình plugin |
| `unicmdlog.filter.bypass` | `op` | Cho phép bypass bộ lọc lệnh (thấy và dùng tất cả lệnh) |
| `unicmdlog.filter.admin` | `op` | Cho phép quản lý bật/tắt bộ lọc lệnh và refresh tab gợi ý lệnh |
