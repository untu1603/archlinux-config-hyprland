# Arch Linux · Hyprland

Cấu hình Waybar và Hyprland Lua hướng tới laptop NEC VersaPro VKT12/SG: giao diện 12,5 inch Full HD và CPU Intel Core i5-7Y54. Hiệu ứng blur và shadow được tắt để giảm tải; không ép scale màn hình, nên màn hình rời không bị phóng to theo panel laptop.

## Cài cấu hình

Chép `hypr/hyprland.lua` vào `~/.config/hypr/hyprland.lua` và toàn bộ thư mục `waybar/` vào `~/.config/waybar/`. Cấu hình này dùng Lua API gốc của Hyprland 0.55 trở lên. Đăng xuất rồi đăng nhập lại Hyprland để nạp autostart và cấu hình; chỉnh sửa tiếp theo có thể nạp bằng `hyprctl reload` và khởi động lại Waybar.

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

## Phím tắt chính

| Phím | Tác vụ |
| --- | --- |
| `Super + Return` | Mở terminal |
| `Super + E` | Mở trình quản lý tệp |
| `Super + R` | Mở launcher |
| `Super + Q` | Đóng cửa sổ hiện tại |
| `Super + L` | Khóa màn hình (cần `hyprlock`) |
| `Super + Tab` / `Super + Shift + Tab` | Chuyển cửa sổ |
| `Super + 1…0` | Chuyển workspace 1…10 |
| `Super + Shift + 1…0` | Chuyển cửa sổ sang workspace 1…10 |
| `Super + S` | Hiện/ẩn scratchpad |
| `Super + mũi tên` | Chuyển tiêu điểm cửa sổ |
| `Super + Shift + mũi tên` | Di chuyển cửa sổ |
| Phím âm lượng/độ sáng | Điều chỉnh âm thanh và độ sáng |

Bố cục bàn phím mặc định là US. Tỷ lệ màn hình giữ mặc định của Hyprland; nếu chữ nhỏ, điều chỉnh scale theo output thực tế bằng `hyprctl monitors` trước khi thêm cấu hình monitor cố định.
