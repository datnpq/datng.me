---
title: "5 việc làm ngay sau khi có VPS: khoá SSH, tường lửa, fail2ban, tự cập nhật, sao lưu"
pubDatetime: 2026-11-17T09:00:00+07:00
draft: false
category: bao-mat-sao-luu
tags:
  - vps
  - linux
  - bao-mat
description: Server vừa lên mạng vài phút là đã có bot thử đăng nhập. Năm việc nên làm ngay trên Ubuntu 24.04, mỗi việc vài lệnh, kèm cách kiểm tra lại cho chắc.
---

Thử gõ lệnh này trên một VPS vừa tạo được vài tiếng:

```bash
sudo journalctl -u ssh --since "1 hour ago" | grep -c "Invalid user"
```

Con số thường không nhỏ. Đó là bot quét khắp Internet, thử mấy user kiểu `admin`, `test`, `oracle` với mật khẩu phổ biến. Không ai nhắm riêng vào cái server này hết. Nhưng cũng chẳng có lý do gì để cửa mở cho tụi nó.

Bài này nối tiếp [VPS là gì và SSH vào lần đầu](/posts/vps-la-gi-ssh-lan-dau/), nên tui coi như bạn đã có:

- VPS Ubuntu 24.04,
- một user thường có quyền `sudo`,
- đăng nhập được bằng SSH key.

> **Trong lúc sửa SSH và tường lửa, luôn giữ một phiên SSH đang mở** và thử đăng nhập bằng một cửa sổ khác. Lỡ tay khoá mình ở ngoài thì hầu hết nhà cung cấp VPS có "Console" trên web để vào cứu.

## Năm việc trong một bảng

| Việc | Lệnh chính | Kiểm tra |
| --- | --- | --- |
| Khoá SSH | `sshd_config.d/00-hardening.conf` | `sudo sshd -T` |
| Tường lửa | `ufw allow OpenSSH` → `ufw enable` | `ufw status verbose` |
| fail2ban | `jail.local` với `[sshd]` | `fail2ban-client status sshd` |
| Tự vá | `unattended-upgrades` | `dpkg-reconfigure` |
| Sao lưu | backup/snapshot của nhà cung cấp | khôi phục thử một lần |

Chi tiết từng việc ở dưới.

## Việc 1: Tắt đăng nhập bằng root và bằng mật khẩu

Đừng sửa thẳng `/etc/ssh/sshd_config`. Tạo một file riêng trong thư mục `sshd_config.d`:

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

```text title="/etc/ssh/sshd_config.d/00-hardening.conf"
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Cái tên `00-` có lý do. Với OpenSSH, giá trị nào được đọc trước thì thắng, và file trong thư mục này được đọc theo thứ tự tên. Nhiều VPS có sẵn file `50-cloud-init.conf` bật `PasswordAuthentication yes`. Đặt tên bắt đầu bằng `00-` thì file của bạn được đọc trước, nên thắng.

Kiểm tra cú pháp, xem cấu hình thực tế đang áp dụng, rồi khởi động lại:

```bash
sudo sshd -t                                     # không in gì = cú pháp ổn
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
sudo systemctl restart ssh
```

Lệnh thứ hai phải ra `permitrootlogin no` và `passwordauthentication no`. Giờ mở cửa sổ mới, thử `ssh root@IP`: phải bị từ chối. Thử `ssh user@IP` bằng key: vẫn phải vào được.

## Việc 2: Bật tường lửa UFW, mở SSH trước

UFW (Uncomplicated Firewall) có sẵn trên Ubuntu. Chặn hết chiều vào, chỉ mở thứ cần. **Mở SSH rồi mới bật**, làm ngược là tự khoá mình ở ngoài.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

Sau này cài web server thì mở thêm cổng web:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Nhiều nhà cung cấp còn có firewall ở tầng mạng (Cloud Firewall, Security Group…). Dùng cả hai cũng được, miễn nhớ là có hai lớp. Mở cổng ở UFW rồi mà vẫn không vào được thì đi coi lớp kia.

## Việc 3: Cài fail2ban cho đỡ rác log

Tắt mật khẩu rồi thì bot không đoán trúng được nữa. fail2ban vẫn có ích ở chỗ khác: IP nào cứ thử hoài thì bị cấm luôn, log đỡ rác.

```bash
sudo apt install -y fail2ban python3-systemd
```

Đừng sửa `jail.conf`, file đó bị ghi đè mỗi lần cập nhật. Tạo `jail.local`:

```bash
sudo nano /etc/fail2ban/jail.local
```

```ini title="/etc/fail2ban/jail.local"
[sshd]
enabled  = true
backend  = systemd
maxretry = 5
findtime = 10m
bantime  = 1h
```

Đọc ra là: trong 10 phút, IP nào sai 5 lần thì bị chặn 1 tiếng. `backend = systemd` để fail2ban đọc log từ journal của systemd. Bật và kiểm tra:

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

Đợi một lúc rồi chạy lại lệnh cuối, dòng `Currently banned` sẽ bắt đầu có IP.

## Việc 4: Để server tự cài bản vá bảo mật

Ubuntu có gói `unattended-upgrades` để tự cài bản vá bảo mật. Kiểm tra cho chắc là nó đang bật:

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades   # chọn Yes
```

Mặc định nó chỉ cài bản vá bảo mật, không tự nâng phiên bản lớn, nên khá an toàn. Thỉnh thoảng SSH vào thấy dòng `*** System restart required ***` thì chọn lúc vắng người dùng mà `sudo reboot`.

## Việc 5: Sao lưu, và thử khôi phục ít nhất một lần

Bốn việc trên làm server khó bị phá. Việc này để lỡ có chuyện thì không mất gì: xoá nhầm, cập nhật hỏng, hoặc chính mình gõ nhầm lệnh.

Mức tối thiểu, xếp theo độ dễ:

1. Bật backup tự động của nhà cung cấp, thường tốn thêm khoảng 10–20% tiền VPS. Rẻ nhất, đỡ việc nhất.
2. Chụp snapshot thủ công trước mỗi thay đổi lớn: nâng cấp hệ điều hành, cài thứ lạ, sửa cấu hình mạng.
3. Có một bản nằm ngoài nhà cung cấp đó, ví dụ dump database rồi đẩy sang chỗ lưu trữ khác. Tài khoản VPS bị khoá thì backup nằm chung chỗ cũng đi theo.

Backup chưa từng thử khôi phục thì coi như chưa có. Làm thử một lần: tạo VPS mới từ snapshot, xem nó chạy không, rồi xoá. Tốn vài phút với chút tiền. Lần sau có chuyện thì khỏi lần mò.

Bước kế là trỏ tên miền về VPS: [DNS cho người mới](/posts/dns-cho-nguoi-moi/).
