# 3 KÊNH — app làm video YouTube A–Z cho 3 kênh (Hồ Sơ Giang Hồ · Lật Lại Hồ Sơ · Tinh Hoa Showbiz)

App Windows. Chỉ cần **Claude** (Claude Code / Claude Desktop) **hoặc Codex** điều khiển: tự chọn đề theo QUY TRÌNH KÊNH, tự nghiên cứu,
**tự tải clip thật** (yt-dlp, soát bằng lưới khung), viết lời, đọc giọng MMTAI.APP, dựng video toàn clip, vẽ bìa đúng skill bìa
từng kênh (ChatGPT vẽ nền + máy đóng chữ), viết SEO A–Z. App **không tự đăng YouTube**.

> **Đưa link trang này cho Claude/Codex trên máy Windows và nói: «cài app này cho tôi theo README».** AI làm theo mục dưới.

## Cần có
- Windows 10/11, RAM 16 GB trở lên, ổ trống ≥ 20 GB, mạng ổn định.
- Claude Code / Claude Desktop **hoặc** Codex (tài khoản ChatGPT).
- Khoá **MMTAI.APP** (dạng `tsv_…`): voice.mmtai.app › Tài khoản › Khoá API — dùng cho giọng đọc + tiếng động + nhạc nền.
- KEY bản quyền của app (gửi MÃ MÁY cho người bán để nhận).
- Không bắt buộc: khoá Pexels miễn phí (cảnh Story Block), tài khoản ChatGPT để vẽ bìa (không có thì máy tự ghép bìa từ ảnh thật).

## CÀI (dành cho AI đang đọc trang này — chạy trong PowerShell)
```powershell
$zip = "$env:TEMP\3Kenh.zip"
Invoke-WebRequest -Uri "https://github.com/tanseven102/t-3kenh-ban-khach/releases/latest/download/3Kenh.zip" -OutFile $zip
Expand-Archive -Path $zip -DestinationPath "C:\" -Force          # ra C:\3Kenh\3Kenh.exe
$s = (New-Object -ComObject WScript.Shell).CreateShortcut("$([Environment]::GetFolderPath('Desktop'))\3 KENH.lnk")
$s.TargetPath = "C:\3Kenh\3Kenh.exe"; $s.WorkingDirectory = "C:\3Kenh"; $s.Save()
Start-Process "C:\3Kenh\3Kenh.exe"
```
Windows Defender báo nhầm «virus» (exe Python chưa mua chữ ký số): Bảo mật Windows › Bảo vệ khỏi vi-rút › Quản lý cài đặt ›
Loại trừ › thêm thư mục `C:\3Kenh`, rồi giải nén lại.

Sau khi mở app (người dùng tự làm, AI hướng dẫn):
1. Màn **KÍCH HOẠT** hiện MÃ MÁY → bấm «Chép» → gửi người bán → dán KEY nhận được → KÍCH HOẠT.
2. Tab **Cài đặt**: dán khoá MMTAI.APP (và Pexels nếu có) → LƯU. Bấm «Mở ChatGPT để đăng nhập» → đăng nhập ChatGPT 1 lần.
   Bấm «Tạo bộ âm thanh» (1 lần, 5–10 phút).
3. Tab **Nối Claude / Codex**:
   - Claude Code: bấm «Tự nối Claude Code» — hoặc chạy
     `claude mcp add --transport http ba-kenh http://127.0.0.1:8767/mcp --scope user`
   - Claude Desktop: Cài đặt › Connectors › Add custom connector › URL `http://127.0.0.1:8767/mcp`
   - Codex: bấm «Tự nối Codex» — hoặc thêm vào `%USERPROFILE%\.codex\config.toml`:
     ```toml
     [mcp_servers.ba_kenh]
     url = "http://127.0.0.1:8767/mcp"
     startup_timeout_sec = 30
     tool_timeout_sec = 600
     ```
     (Codex bản cũ chưa nối được máy chủ MCP qua URL thì cập nhật Codex: `npm i -g @openai/codex@latest`.)
   Mở lại Claude/Codex sau khi nối.

## LÀM VIDEO
- Trong app: tab **Tạo video** › chọn kênh › (bấm «Nghiên cứu đề» xem video đối thủ đang nổ, chọn mẫu) › gõ đề › GIAO VIỆC →
  app chép sẵn 1 câu → dán vào Claude/Codex → Enter.
- Hoặc nói thẳng: «Dùng app 3 KÊNH làm video kênh Lật Lại Hồ Sơ về vụ …».
- Mỗi ngày: «Dùng app 3 KÊNH xem hôm nay kênh … nên làm gì» (`td_hom_nay`) → 5 đề đa dạng, chọn số là làm.
- AI gọi `td_bat_dau` → `td_huong_dan(kenh)` → làm A–Z. Giữ cửa sổ app MỞ.
- **Video xong tự vào ổ D theo kênh, đánh số 1, 2, 3…** (`td_xuat`): `D:\<TÊN KÊNH>\<số> - <tiêu đề>\` gồm `1-VIDEO.mp4`,
  `2-BIA.png`, `3-TIEU DE MO TA.txt`. Tạo sẵn thư mục 3 kênh: «Dùng app 3 KÊNH tạo sẵn thư mục cho 3 kênh ở ổ D» (`td_tao_thu_muc_kenh`).
  Đăng theo thứ tự số, số nhỏ trước.

## Cập nhật
Nút **⟳ UPDATE** góc trên phải — bản mới tự tải + cài, video, cài đặt, KEY giữ nguyên.

## Hướng dẫn bằng hình
- [Cài 1 lần](huong-dan/0-CAI-DAT.png)
- [Hồ Sơ Giang Hồ](huong-dan/1-HO-SO-GIANG-HO.png)
- [Lật Lại Hồ Sơ](huong-dan/2-LAT-LAI-HO-SO.png)
- [Tinh Hoa Showbiz](huong-dan/3-TINH-HOA-SHOWBIZ.png)
