# Cổng (port) trên máy chủ: dùng cho dịch vụ gì, nên mở hay đóng

> Ghi chú tổng hợp từ video "PORT_SERVER" (4 phút 36 giây).

## Cổng là gì

Hình dung máy chủ như một cảng biển: **IP là địa chỉ cảng, cổng là số bến**. Ví dụ `203.0.113.10:443` là bến 443 của cảng đó.

Cổng chỉ hoạt động khi có chương trình đang lắng nghe ở đó.

## Quy hoạch dải cổng (0–65535)

| Dải | Nhóm | Dùng cho |
|---|---|---|
| 0–1023 | Cổng hệ thống | Web, email, SSH, FTP… |
| 1024–49151 | Cổng đăng ký | Ứng dụng như MySQL, Remote Desktop… |
| 49152–65535 | Cổng tạm thời | Máy bạn dùng khi kết nối ra ngoài |

## Cổng theo dịch vụ

| Nhóm | Cổng | Dịch vụ | Khuyến nghị |
|---|---|---|---|
| Web | 80 | HTTP, không mã hóa | Mở, chủ yếu để chuyển khách sang 443 |
| Web | 443 | HTTPS, có mã hóa | Mở cho mọi người |
| Quản trị | 22 | SSH (Linux), SFTP | Chỉ cho người quản trị |
| Quản trị | 3389 | Remote Desktop (Windows) | Chỉ cho người quản trị |
| Chuyển file | 21 | FTP, kiểu cũ lộ cả mật khẩu | Thay bằng SFTP (cổng 22) hoặc FTPS |
| Email | 25 | Các máy chủ mail chuyển thư cho nhau | Mở theo nhu cầu |
| Email | 465, 587 | Ứng dụng gửi thư đi | Mở theo nhu cầu |
| Email | 993, 995 | Nhận thư về (IMAP, POP3 có mã hóa) | Mở theo nhu cầu |
| Database | 3306 | MySQL | Không mở ra Internet |
| Database | 5432 | PostgreSQL | Không mở ra Internet |
| Database | 1433 | SQL Server | Không mở ra Internet |
| Database | 6379 | Redis | Không mở ra Internet |
| Database | 27017 | MongoDB | Không mở ra Internet |

**Có nên đóng luôn cổng 80?** Được, nhưng khách gõ địa chỉ `http://` kiểu cũ có thể gặp lỗi, và một số cách cấp chứng chỉ SSL tự động cần cổng này. Vì thế nhiều website vẫn mở cả hai.

## 4 việc cần làm để an toàn

1. **Mặc định đóng hết**, chỉ mở cổng thật sự cần. Website thông thường chỉ cần 80 và 443.
2. **Khóa cổng 22 và 3389.** Chỉ cho IP của bạn hoặc bắt buộc qua VPN. SSH nên dùng khóa thay mật khẩu, Remote Desktop nên có xác thực nhiều lớp.
3. **Đừng tin đổi số cổng là đủ.** Đổi 3389 sang 53389 chỉ giảm lượt dò tự động, công cụ quét vẫn tìm ra.
4. **Kiểm tra lại từ bên ngoài.** Có phần mềm tự mở cổng, như Docker khi publish một cổng có thể đi vòng qua tường lửa UFW. Hãy quét thử máy chủ của chính mình từ một mạng khác:

   ```bash
   nmap -Pn 203.0.113.10
   ```

   Thay `203.0.113.10` bằng IP máy chủ của bạn.

## Xem máy chủ đang nghe ở cổng nào

Linux:

```bash
ss -tulpn
```

Windows:

```bat
netstat -ano
```

- `127.0.0.1`: chỉ nội bộ máy dùng được.
- `0.0.0.0`: đang nghe trên mọi địa chỉ mạng của máy.

## Xử lý sự cố

| Hiện tượng | Nguyên nhân thường gặp |
|---|---|
| `Connection refused` | Đã tới được máy chủ nhưng không có chương trình nào nghe ở cổng đó |
| `Connection timed out` | Bị tường lửa chặn, hoặc sai địa chỉ |
| Mở cổng rồi vẫn không vào được | Cloud thường có hai lớp tường lửa (nhà cung cấp và hệ điều hành), phải mở cả hai |
| VPS không gửi được mail | Nhiều nhà cung cấp chặn chiều gửi ra của cổng 25, hãy gửi qua dịch vụ mail bằng cổng 587 hoặc 465 |

## Ghi nhớ

Cổng mở không xấu, cổng đóng cũng không tự làm bạn an toàn. Quan trọng là chương trình phía sau có được cập nhật không, và ai được phép chạm tới nó.

> Mỗi cổng mở là một lời mời. Hãy chắc rằng bạn biết mình đang mời ai.
