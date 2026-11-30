---
title: "VPS là gì, có cần không, và SSH vào VPS lần đầu"
pubDatetime: 2026-11-17T08:00:00+07:00
draft: false
category: vps-linux
tags:
  - vps
  - linux
  - ssh
description: Bài mở đầu mục VPS & Linux. Hosting, VPS và serverless khác nhau chỗ nào, khi nào mới cần VPS, thuê cấu hình nào, rồi tạo SSH key và đăng nhập lần đầu trên Ubuntu.
---

Blog này không chạy trên VPS nào cả. Nhưng mục Kỹ thuật thì phải mở bằng VPS, vì cái gì cũng bắt đầu từ đó. Bài viết cho người chưa từng đụng tới server. Ai rành rồi thì lướt xuống cuối, có mấy mẹo nhỏ về SSH config.

## Hosting, VPS và serverless khác nhau ở chỗ ai lo hệ điều hành

| | Shared hosting | VPS | Serverless / web tĩnh |
| --- | --- | --- | --- |
| Bạn được gì | Một thư mục trên server chung | Một máy ảo riêng, quyền root | Chỗ để chạy code hoặc file tĩnh, không thấy server |
| Ai lo hệ điều hành | Nhà cung cấp | Bạn | Nhà cung cấp |
| Hợp với | WordPress nhỏ, web PHP | App chạy liên tục, database, bot, VPN | Blog, landing page, API nhẹ |

Blog này nằm ở cột thứ ba: Astro build ra file tĩnh, đẩy lên Cloudflare Workers, xong. Tui có viết riêng [cách dựng blog này](/posts/dung-blog-astro-cloudflare/).

VPS chỉ cần khi có một thứ phải chạy liên tục và bạn muốn tự quyết mọi thứ: một con bot Telegram, một database, một app Node/PHP/Python có tiến trình nền. Hoặc đơn giản là muốn học Linux cho đàng hoàng. Học server thì không có cách nào nhanh hơn là tự thuê một cái rồi tự làm hỏng nó.

## Cấu hình rẻ nhất là đủ

Bước này đừng nghĩ nhiều. Người mới học thì lấy:

- 1 vCPU, 1–2 GB RAM, 20–25 GB SSD. Gói rẻ nhất của hầu hết nhà cung cấp.
- Ubuntu 24.04 LTS. LTS là bản hỗ trợ dài hạn, tài liệu với hỏi đáp trên mạng nhiều nhất.
- Đặt ở Singapore, hoặc Việt Nam nếu dùng nhà cung cấp trong nước, để ping từ Việt Nam thấp.
- Nhà cung cấp nào tính tiền theo giờ thì càng tốt. Làm hỏng thì xoá, tạo cái mới, mất vài nghìn đồng.

Giá với khuyến mãi đổi liên tục nên tui không ghi số ở đây.

## Bước 1: Tạo SSH key trước khi tạo VPS

Vào server có hai cách: mật khẩu hoặc SSH key. Dùng key ngay từ đầu, khỏi phải đổi sau.

SSH key là một cặp. Khoá riêng (private key) nằm trên máy bạn, không bao giờ gửi cho ai. Khoá công khai (public key) thì đem dán lên server. Server chỉ cho vào ai cầm đúng khoá riêng.

Windows 10/11, macOS và Linux đều có sẵn `ssh-keygen`. Mở Terminal (Windows thì PowerShell) và chạy:

```bash
ssh-keygen -t ed25519 -C "laptop-cua-minh"
```

Cứ Enter để lưu ở chỗ mặc định. Tới chỗ hỏi passphrase thì nên đặt một cái, lỡ mất laptop thì khoá riêng vẫn bị khoá. Xong sẽ có hai file:

```text
~/.ssh/id_ed25519       ← khoá riêng, giữ kỹ
~/.ssh/id_ed25519.pub   ← khoá công khai, đem đi dán
```

Xem khoá công khai để copy:

```bash
cat ~/.ssh/id_ed25519.pub
```

Lúc tạo VPS, nhà cung cấp sẽ có ô SSH Keys. Dán dòng đó vô.

## Bước 2: SSH vô lần đầu

VPS tạo xong sẽ có một địa chỉ IP. Đăng nhập bằng user `root`:

```bash
ssh root@203.0.113.10
```

Thay bằng IP thật của bạn. Dải `203.0.113.x` là dải dành riêng cho ví dụ.

Lần đầu kết nối, SSH hỏi có tin "fingerprint" của server không. Gõ `yes`. Từ giờ máy bạn nhớ server này. Nếu một ngày nó báo fingerprint **đã thay đổi** mà bạn không hề cài lại server, dừng tay, tìm hiểu cho ra rồi mới gõ tiếp.

## Bước 3: Cập nhật hệ thống

Việc đầu tiên trên mọi server mới:

```bash
apt update && apt upgrade -y
```

`apt update` tải danh sách gói mới nhất, `apt upgrade` cài bản cập nhật. Nó báo cần khởi động lại thì `reboot`, đợi một phút rồi SSH vào lại.

## Bước 4: Tạo user riêng, thôi dùng root

`root` làm được mọi thứ, kể cả xoá sạch server chỉ vì một lệnh gõ nhầm. Thói quen tốt là dùng user thường, khi nào cần quyền cao thì gõ `sudo`.

```bash
adduser dat              # đổi "dat" thành tên bạn muốn, đặt mật khẩu khi được hỏi
usermod -aG sudo dat     # cho user này dùng sudo
```

Mật khẩu này dùng cho `sudo`, không phải để đăng nhập SSH. Giờ chép SSH key từ root sang user mới để user này vào được bằng key:

```bash
rsync --archive --chown=dat:dat ~/.ssh /home/dat
```

**Khoan thoát phiên root.** Mở một cửa sổ terminal khác và thử:

```bash
ssh dat@203.0.113.10
sudo whoami    # phải in ra: root
```

Vào được, `sudo` chạy được, lúc đó mới yên tâm. Nguyên tắc này dùng suốt: **sửa gì dính tới đăng nhập thì luôn giữ một phiên cũ đang mở.** Lỡ tự khoá mình ở ngoài thì còn đường quay lại.

## Gõ IP hoài thì mệt

Trên máy của bạn, không phải trên server, mở file `~/.ssh/config` (chưa có thì tạo) và thêm:

```text title="~/.ssh/config"
Host vps
    HostName 203.0.113.10
    User dat
    IdentityFile ~/.ssh/id_ed25519
```

Từ giờ chỉ cần:

```bash
ssh vps
```

`scp` với `rsync` cũng hiểu tên tắt này, ví dụ `scp file.txt vps:~/`.

Còn hở vài chỗ: root vẫn đăng nhập được, mật khẩu vẫn dùng được, chưa có tường lửa. Bài sau vá mấy chỗ đó: [5 việc làm ngay sau khi có VPS](/posts/5-viec-lam-ngay-sau-khi-co-vps/).
