# 🎮 Cẩm Nang Nhật Ký & Bộ Lọc Lệnh — UniCommandLog

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Bảo Vệ Người Chơi & Ẩn Lệnh Quản Trị (`command-filter`)

- **Chặn cú pháp `plugin:lệnh` (`hide-colon-commands`):** `True` — ngăn người chơi gõ các lệnh dạng `essentials:fly` hoặc lộ danh sách plugin qua Tab-Complete.
- **Ẩn/chặn `47` lệnh quản trị** (`op`, `plugins`, `ver`, `spark`, `lp`, `ttadmin`, `asadmin`, `uatadmin`, `uniregen`, `ugadmin`, v.v.) và chỉ hiển thị danh sách lệnh công khai an toàn khi bấm Tab.
- **26 lệnh công khai được mở Tab-Complete (`public-whitelist`):**
  `tutien, tt, tuvi, cauca, unifish, banca, suutamca, doica, topcauca, dongphu, dp, tongmon, tm, spawn, tpa, tpaccept, tpdeny, msg, r, tell, w, pay, balance, bal, money, ping`

---

## 2. Giám Sát An Ninh Cho Staff (`Command Spy`)

- **Bảo mật mật khẩu (`blacklisted-commands`):** Tuyệt đối **không ghi log / không spy** 6 lệnh đăng nhập/đổi mật khẩu: `/login, /register, /l, /reg, /changepassword, /cp`.
- **Cảnh báo lệnh nhạy cảm (`suspicious-commands`):** Lập tức báo đỏ tới Staff khi có người thử gõ 18 lệnh nhạy cảm (`op`, `deop`, `ban`, `stop`, `gamemode`, `give`, `lp`, `cmdlog`, v.v.).
