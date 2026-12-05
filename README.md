# Arch Linux · Hyprland

Cấu hình Waybar và Hyprland Lua hướng tới laptop NEC VersaPro VKT12/SG: giao diện 12,5 inch Full HD và CPU Intel Core i5-7Y54. Hiệu ứng blur và shadow được tắt để giảm tải; không ép scale màn hình, nên màn hình rời không bị phóng to theo panel laptop.

## Cài cấu hình

Chép `hypr/hyprland.lua` vào `~/.config/hypr/hyprland.lua` và toàn bộ thư mục `waybar/` vào `~/.config/waybar/`. Cấu hình này dùng Lua API gốc của Hyprland 0.55 trở lên. Đăng xuất rồi đăng nhập lại Hyprland để nạp autostart và cấu hình; chỉnh sửa tiếp theo có thể nạp bằng `hyprctl reload` và khởi động lại Waybar.

Waybar giữ chiều cao và kích thước nút workspace gọn như cấu hình ban đầu. Âm lượng và độ sáng có thanh trượt chạm/kéo trực tiếp. Hyprland bật touch device và để tự ánh xạ màn hình; nếu thiết bị chạm bị ánh xạ nhầm, xem tên output bằng `hyprctl monitors` rồi đặt `input.touchdevice.output` trong `hyprland.lua`.

## Ứng dụng và tiện ích

Các lệnh gọi trực tiếp trong Hyprland: `kitty`, `dolphin`, `hyprlauncher`, `waybar`, `wpctl` và `brightnessctl`. Hãy sửa các biến `terminal`, `fileManager`, `menu` ở đầu `hyprland.lua` nếu ứng dụng trên máy có tên khác.

Waybar dùng các module có sẵn của Waybar và phụ thuộc biểu tượng từ Nerd Font. Cài `JetBrainsMono Nerd Font` hoặc một Nerd Font khác để hiển thị biểu tượng đầy đủ. Một số thao tác mở ứng dụng tùy chọn:

- `wlogout`: nhấp phải biểu tượng logo hoặc nhấn `Super + Shift + E` để mở menu đăng xuất.
- `hyprlock`: nhấn `Super + L` để khóa màn hình.
- `pavucontrol`: nhấp vào âm thanh để chỉnh thiết bị và âm lượng.
- `nm-connection-editor` và `nmcli`: quản lý mạng qua NetworkManager; nhấp phải biểu tượng mạng tắt Wi-Fi, nhấp giữa bật lại.
- `blueman-manager` và `bluetoothctl`: quản lý Bluetooth; nhấp phải tắt Bluetooth, nhấp giữa bật lại.
- `grim`, `slurp`, `wl-clipboard`: chụp toàn màn hình bằng `Print`, chụp vùng chọn bằng `Shift + Print`.
- `playerctl`: điều khiển media bằng các phím media.
- `cliphist`, `wl-clipboard`, `wofi`: lưu lịch sử clipboard và mở bằng `Super + Shift + V`. Clipboard history lưu nội dung đã sao chép trong cache người dùng; xóa bằng `cliphist wipe` khi cần.
- `pacman-contrib`: cung cấp `checkupdates` để Waybar đếm gói Arch đang chờ. Nhấp vào số cập nhật sẽ mở `pacman -Syu` trong terminal.
- `code` (hoặc `codium` / `code-oss`): editor mở bằng `Super + D`; đổi tên lệnh ở đầu `hyprland.lua` nếu cần.

## Phím tắt chính

| Phím | Tác vụ |
| --- | --- |
| `Super + Return` | Mở terminal |
| `Super + E` | Mở trình quản lý tệp |
| `Super + R` | Mở launcher |
| `Super + D` | Mở code editor |
| `Super + Q` | Đóng cửa sổ hiện tại |
| `Super + L` | Khóa màn hình (cần `hyprlock`) |
| `Super + Tab` / `Super + Shift + Tab` | Chuyển cửa sổ |
| `Super + 1…0` | Chuyển workspace 1…10 |
| `Super + Shift + 1…0` | Chuyển cửa sổ sang workspace 1…10 |
| `Super + S` | Hiện/ẩn scratchpad |
| `Super + mũi tên` | Chuyển tiêu điểm cửa sổ |
| `Super + Shift + mũi tên` | Di chuyển cửa sổ |
| `Super + G` | Gom/tách cửa sổ thành nhóm tab |
| `Super + Ctrl + R`, sau đó `H/J/K/L` hoặc mũi tên | Vào chế độ resize; `Esc` để thoát |
| `Super + Shift + V` | Mở lịch sử clipboard (cần tiện ích tùy chọn) |
| Phím âm lượng/độ sáng | Điều chỉnh âm thanh và độ sáng |

Waybar bổ sung bộ đếm cửa sổ workspace, trạng thái chế độ resize và layout bàn phím, mức dùng phân vùng `/`, cùng số gói Arch đang chờ cập nhật. Bộ đếm cập nhật cần `pacman-contrib`; nó chỉ kiểm tra và hiển thị, chỉ chạy cập nhật sau khi bạn nhấp và xác nhận trong terminal.

Bố cục bàn phím mặc định là US. Tỷ lệ màn hình giữ mặc định của Hyprland; nếu chữ nhỏ, điều chỉnh scale theo output thực tế bằng `hyprctl monitors` trước khi thêm cấu hình monitor cố định.
