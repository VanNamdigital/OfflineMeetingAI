# Offline Meeting AI

**Nhận dạng giọng nói, dịch phụ đề và lưu nội dung cuộc họp trên máy Windows.**

Miễn phí cho cá nhân, chỉ dùng phi thương mại. Phát triển bởi **VanNamDigital**.

## Tải và cài đặt

**[Tải bộ cài Windows x64 mới nhất](https://github.com/VanNamdigital/OfflineMeetingAI/releases/latest)**

1. Trong mục **Assets**, tải tệp `OfflineMeetingAI-Setup-…-win64.exe`.
2. Chạy bộ cài, đọc và chấp nhận EULA, rồi chọn thư mục cài đặt.
3. Mở app, hoàn tất thiết lập lần đầu và chọn nguồn âm thanh.
4. Bản cài có sẵn nhận dạng **tiếng Anh** và dịch **Anh → Việt**. Chọn
   **Âm thanh máy** để dịch âm thanh đang phát, hoặc **Micro** cho giọng nói
   trực tiếp. Chọn **Cả hai** khi cần cả hai nguồn.
5. Với ngôn ngữ khác, mở **Cài đặt → Gói ngôn ngữ**, tải các model cần thiết
   rồi chọn ngôn ngữ nói/ngôn ngữ dịch cho cuộc họp.

Không cần cài Flutter, Python hoặc công cụ lập trình. Bộ cài dành cho tài
khoản Windows hiện tại, không yêu cầu quyền quản trị.

**Nền tảng:** Windows 10/11, CPU x64. Các model chạy trên CPU. Dung lượng và
bộ nhớ cần thêm phụ thuộc gói ngôn ngữ/model; xem thông tin dung lượng trong
app trước khi tải. Chưa xác nhận trên máy có 8 GB RAM vật lý.

## Có thể làm gì?

- Nhận dạng và dịch âm thanh từ micro, âm thanh máy hoặc cả hai.
- Đọc phụ đề trực tiếp, dùng cửa sổ phụ đề nổi và tìm nội dung đã nói.
- Lưu bản chép lời theo thời gian; tùy chọn ghi âm Opus và nghe lại.
- Quản lý lịch sử, từ điển thuật ngữ và xuất nội dung.
- Tải thêm model cho 10 ngôn ngữ: Anh, Việt, Trung, Nhật, Hàn, Nga,
  Tây Ban Nha, Pháp, Đức và Bồ Đào Nha.
- Tạo ghi chú, tóm tắt và việc cần làm **sau cuộc họp** bằng model AI tùy chọn.
- Đọc bản dịch bằng giọng tổng hợp tùy chọn; hiện chưa có giọng đọc tiếng Trung.

Chất lượng và độ trễ phụ thuộc âm thanh, ngôn ngữ, model và cấu hình máy.
Hãy kiểm tra bản dịch và ghi chú AI trước khi sử dụng.

## Ngoại tuyến và dữ liệu

Nhận dạng, dịch và tạo ghi chú chạy trên máy. Cần mạng để tải ứng dụng và
model bổ sung; sau khi có đủ model, các chức năng đó dùng được ngoại tuyến.
Có thể chép model thủ công theo `HUONG-DAN-LAN-DAU.html` trong thư mục cài.

Dữ liệu được lưu cục bộ tại `%LOCALAPPDATA%\OfflineMeetingAI`. Ghi âm mặc
định tắt; chỉ bật khi có quyền ghi lại cuộc hội thoại. Gỡ cài đặt giữ lại
dữ liệu này để bạn có thể sao lưu hoặc tự xóa sau đó.

## Giấy phép sử dụng

Ứng dụng được cấp phép theo **[EULA cho cá nhân, phi thương mại](LICENSE.txt)**:

- Được dùng miễn phí để tự học, giải trí và các hoạt động cá nhân phi thương mại.
- Được chia sẻ miễn phí bộ cài chính thức, nguyên vẹn và giữ đủ giấy phép.
- Dùng cho công việc kinh doanh, cuộc họp khách hàng, dịch vụ có thu phí,
  bán lại, cho thuê hay đóng gói thương mại cần được cho phép trước bằng văn bản.
- Thư viện, runtime và model có giấy phép riêng; xem
  [thông báo bên thứ ba](THIRD_PARTY_NOTICES.md) và
  [nguồn của thành phần bên thứ ba](THIRD_PARTY_SOURCES.md).

Đây là repo tài liệu và bản phát hành; mã nguồn riêng của ứng dụng được giữ
kín. Các tệp “Source code” mà GitHub tự tạo chỉ chứa tài liệu trong repo này.
Hãy tải bộ cài `.exe` trong **Assets** để sử dụng ứng dụng.

## Kiểm tra tệp tải về và hỗ trợ

Mỗi bản phát hành có tệp `.sha256` đi kèm. Trong PowerShell, chạy
`Get-FileHash .\OfflineMeetingAI-Setup-<version>-win64.exe -Algorithm SHA256`
và so sánh với mã trong tệp đó. Các tệp phát hành hiện chưa có chữ ký số
Authenticode; Windows có thể hiển thị tên nhà phát hành chưa xác minh.

[Báo lỗi hoặc đề nghị cấp phép](https://github.com/VanNamdigital/OfflineMeetingAI/issues).
Khi báo lỗi, ghi phiên bản app, Windows và cách tái hiện; không đăng bản ghi,
transcript hay thông tin riêng tư nếu chưa loại bỏ nội dung nhạy cảm.

## English

Offline Meeting AI is a Windows x64 desktop app for local speech recognition,
live translated subtitles, transcripts, optional audio recording and optional
AI notes after a meeting. The installer includes English ASR and English →
Vietnamese translation. Additional language and AI models can be downloaded
in the app. Processing works offline once the required models are installed.

**[Download the latest Windows installer](https://github.com/VanNamdigital/OfflineMeetingAI/releases/latest)** —
choose the `.exe` file in **Assets**. No developer tools are required.

Free for personal, noncommercial use under the [EULA](LICENSE.txt). Business
use, paid services and resale require prior written permission. Third-party
components retain their own licenses. This repository contains documentation
and releases; the application's private source code is not published here.
