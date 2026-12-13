# ChatGPT Wallpaper cho Windows

Đổi hình nền cửa sổ ChatGPT và Codex Desktop bằng 21 nền có sẵn hoặc bằng ảnh và video riêng của bạn. Bộ cài đã chứa toàn bộ thư viện, bạn chỉ cần tải một tệp.

**[Tải bộ cài Windows x64 (.msi)](https://github.com/truongthinh994/chatgpt-wallpaper-windows/releases/latest/download/ChatGPT-Wallpaper-x64.msi)** · [Xem phiên bản và mã SHA-256](https://github.com/truongthinh994/chatgpt-wallpaper-windows/releases/latest)

## Cài đặt lần đầu

Cần Windows x64, ứng dụng ChatGPT Desktop tương thích (gói `OpenAI.Codex`) và Microsoft Edge hoặc Google Chrome để mở Studio. Tiện ích không áp dụng cho trang web ChatGPT trong trình duyệt.

1. Tải **ChatGPT-Wallpaper-x64.msi** ở liên kết trên. Mở tệp, chọn **Install** rồi **Finish**. Bộ cài dành cho tài khoản Windows hiện tại. Không cần tải mã nguồn, cài Rust hay có ổ E.
2. Mở **Start → Wallpaper Studio**. Chọn một nền rồi bấm **Dùng trên ChatGPT**.
3. Nếu ứng dụng hỏi mở lại ChatGPT, hãy lưu công việc và chờ các tác vụ đang chạy hoàn tất trước khi đồng ý.
4. Những lần sau, mở **Start → ChatGPT Wallpaper** để bật nền. Nhấn **Alt + Shift + T** để chỉnh nhanh khi nền đang bật.

## Bật hoặc tắt hình nền động

Trong **Wallpaper Studio**, chọn mẫu có biểu tượng phát rồi bật **Phát video**. Tắt tùy chọn này để dùng ảnh tĩnh tương ứng. Chọn **Dùng trên ChatGPT** hoặc **Lưu và áp dụng** để xác nhận.

| Loại nền | Mẫu có sẵn |
| --- | --- |
| 11 mẫu có cả ảnh và video | Crystal Eyes, Pine Forest, Persica, Misty Pine Forest, Horizon 4K, Koi Pond Magic, Starry Sky City, Cloud & Night, Autumn First Snow, Gemini-chan Live, Furina Live |
| 1 mẫu ảnh tĩnh | WLOP Cosmic |
| 9 nền chuyển sắc | Midnight Obsidian, Aurora, Dusk, Midnight, Lagoon, Rose Quartz, Pine, Iris, Graphite |

Để cập nhật từ bản 0.8.1, mở **Wallpaper Restore**, đóng Studio rồi chạy bộ cài mới. Không cần gỡ bản cũ trước.

Bộ preset gốc lấy từ [Antigravity Custom Theme Mod (Tawa)](https://github.com/furinamikuvn/antigravity-custom-theme-mod). Bộ cài có kèm tệp ghi công và giấy phép trong thư mục `licenses`.

## Dùng ảnh hoặc video của bạn

Mở **Start → Wallpaper Media**, chép tệp trực tiếp vào thư mục đó rồi đóng và mở lại **Wallpaper Studio**. Chọn tab **Của bạn**, chọn tệp và bấm **Dùng trên ChatGPT** hoặc **Lưu và áp dụng**.

- Hỗ trợ JPG, JPEG, PNG, WebP, MP4 và WebM. Khả năng phát video tùy codec trên máy.
- Có thể mở thư mục bằng **Win + R** rồi nhập `%LOCALAPPDATA%\ChatGPT Wallpaper\themes\user_media`.
- Nếu đã xóa tệp đang dùng và Studio báo lỗi, hãy đặt lại tệp đúng tên hoặc đóng ứng dụng rồi đổi tên `%LOCALAPPDATA%\ChatGPT Wallpaper\wallpaper.json` thành `wallpaper.json.bak` để dùng lại thiết lập mặc định.

## Tắt nền hoặc gỡ cài đặt

Nhấn **Alt + Shift + R** hoặc mở **Start → Wallpaper Restore** để trả lại giao diện. Thoát hẳn ChatGPT để đóng cổng gỡ lỗi. Để gỡ ứng dụng, đóng Studio rồi chọn **Settings → Apps → Installed apps → ChatGPT Wallpaper → Uninstall**. Ảnh, video cá nhân và cấu hình được giữ lại nếu có.

## Trước khi chạy

Đây là tiện ích độc lập, không phải sản phẩm chính thức của OpenAI. Khi áp dụng nền, tiện ích sử dụng cổng gỡ lỗi cục bộ (CDP) có quyền truy cập nhạy cảm vào ứng dụng. Chỉ sử dụng trên máy đáng tin cậy. Bản cập nhật của ChatGPT có thể ảnh hưởng đến khả năng tương thích.

Bộ cài chưa được ký số nên Windows có thể cảnh báo nhà phát hành chưa xác định. Hãy tải từ mục **Releases** của repo này và đối chiếu mã SHA-256 trước khi chạy. Nếu mã không khớp, hãy xóa tệp. Không tắt các cơ chế bảo vệ của Windows.

Để kiểm tra tệp trong thư mục đã tải, mở PowerShell tại đó và chạy

```powershell
Get-FileHash .\ChatGPT-Wallpaper-x64.msi -Algorithm SHA256
```
