---
title: "DNS cho người mới: nameserver, bản ghi A, CNAME, MX, TXT và đám mây cam của Cloudflare"
pubDatetime: 2026-11-17T10:00:00+07:00
draft: false
category: ten-mien-dns
tags:
  - dns
  - ten-mien
  - cloudflare
description: "Mua tên miền xong rồi trỏ về đâu: nameserver, mấy loại bản ghi hay dùng, TTL, nút proxy của Cloudflare và cách kiểm tra bằng dig hoặc nslookup."
---

`datng.me` không có server nào để trỏ. Nó được gắn thẳng vào Cloudflare Workers bằng tính năng Custom Domain, Cloudflare tự tạo bản ghi và cấp chứng chỉ HTTPS. Trỏ tên miền về một cái VPS thì khác, và đó là chỗ người ta hay kẹt, có khi cả buổi chỉ vì sửa bản ghi ở sai chỗ. Bài này tui đi từ khái niệm tới cách kiểm tra, đủ để bạn tự trỏ tên miền về VPS hay một dịch vụ bất kỳ.

## DNS là cuốn danh bạ

Máy tính nói chuyện với nhau bằng địa chỉ IP, như `203.0.113.10`. Người thì nhớ tên, như `datng.me`. DNS (Domain Name System) là hệ thống tra từ tên ra IP, kèm vài thông tin khác.

Gõ `datng.me` vào trình duyệt thì máy bạn hỏi một DNS resolver (của nhà mạng, hoặc `1.1.1.1`, `8.8.8.8`). Resolver đi hỏi tiếp cho tới khi gặp máy chủ DNS có thẩm quyền của tên miền đó, lấy câu trả lời về và nhớ (cache) trong một khoảng thời gian.

## Chỗ mua tên miền và chỗ sửa DNS có thể là hai công ty

Đây là chỗ hay nhầm nhất.

- **Nhà đăng ký (registrar)** là nơi mua và gia hạn tên miền.
- **Nameserver** là nơi giữ các bản ghi DNS, tức là nơi thật sự sửa A, CNAME, MX.

Ví dụ: mua tên miền ở nhà đăng ký A, rồi đổi nameserver sang Cloudflare. Từ lúc đó **mọi bản ghi phải sửa trên Cloudflare**. Sửa ở trang quản lý DNS của nhà đăng ký A thì không có tác dụng, và đó là gốc của rất nhiều câu "sửa rồi mà sao không ăn".

Muốn biết tên miền đang dùng nameserver nào thì xem phần kiểm tra ở cuối bài.

## Năm loại bản ghi hay dùng

| Loại | Trỏ tới | Dùng khi | Ví dụ |
| --- | --- | --- | --- |
| A | Địa chỉ IPv4 | Trỏ tên miền về VPS | `@ → 203.0.113.10` |
| AAAA | Địa chỉ IPv6 | Như A, nhưng cho IPv6 | `@ → 2001:db8::10` |
| CNAME | Một tên miền khác | Trỏ subdomain sang dịch vụ có sẵn | `www → datng.me` |
| MX | Máy chủ nhận email | Dùng email theo tên miền | `@ → mx.nha-cung-cap-mail.com` (ưu tiên 10) |
| TXT | Một đoạn chữ | Xác minh tên miền, SPF/DKIM cho email | `@ → "v=spf1 include:... ~all"` |

`@` nghĩa là chính tên miền gốc (`datng.me`). `www` nghĩa là `www.datng.me`.

CNAME thì có luật riêng: nó không được nằm chung tên với bản ghi nào khác. Tên gốc `@` theo chuẩn luôn có sẵn bản ghi NS và SOA, nên không đặt CNAME ở `@` được. Cloudflare lách chuyện này bằng "CNAME flattening": vẫn nhập CNAME ở `@`, nó tự đổi thành IP khi trả lời. Nhiều nhà cung cấp DNS khác không có tính năng này.

MX và TXT là của email. Đổi nameserver mà quên chép hai loại này sang thì email theo tên miền ngừng nhận thư mà không báo gì.

## Sửa rồi mà chưa thấy thì thường là do TTL

Mỗi bản ghi có TTL (time to live): số giây resolver được phép nhớ câu trả lời. TTL 3600 thì trong tối đa 1 tiếng, vẫn có người nhận IP cũ.

Sắp chuyển server thì hạ TTL xuống 300 (5 phút) từ một ngày trước, đổi IP, chạy ổn rồi nâng TTL lên lại.

Riêng đổi nameserver thì chậm hơn nhiều, có thể mất vài tiếng tới một ngày, vì phải chờ thông tin cập nhật lên cấp quản lý đuôi tên miền (`.me`, `.com`...).

## Đám mây cam chỉ dành cho web

Trên Cloudflare, cạnh mỗi bản ghi A, AAAA, CNAME có một nút đám mây:

- **Cam (Proxied):** người dùng kết nối tới Cloudflare, rồi Cloudflare mới kết nối tới server. Được thêm HTTPS, cache, chống DDoS, và IP thật của server bị giấu đi.
- **Xám (DNS only):** Cloudflare chỉ trả lời DNS như mọi nhà cung cấp khác, người dùng kết nối thẳng tới IP của server.

Bật cam chỉ có tác dụng với web (HTTP/HTTPS). Mấy thứ khác thì để xám. Muốn SSH vào server qua tên miền thì tạo một bản ghi xám riêng, ví dụ `ssh.ten-mien.com`, hoặc SSH thẳng bằng IP. Bản ghi trỏ tới máy chủ email thì luôn để xám.

## Kiểm tra bằng `dig` hoặc `nslookup`

macOS và Linux có `dig`. Windows có `nslookup`, hoặc `Resolve-DnsName` trong PowerShell.

```bash
# Tên miền đang dùng nameserver nào?
dig NS datng.me +short

# Bản ghi A hiện tại
dig A datng.me +short

# Hỏi thẳng một resolver cụ thể, không dính cache của máy mình
dig @1.1.1.1 A datng.me +short
dig @8.8.8.8 A datng.me +short
```

Trên Windows:

```powershell
nslookup -type=NS datng.me
Resolve-DnsName datng.me -Type A -Server 1.1.1.1
```

`1.1.1.1` đã trả IP mới mà trình duyệt vẫn vào chỗ cũ thì khả năng cao là máy bạn còn cache. Trên Windows chạy `ipconfig /flushdns`, rồi mở lại trình duyệt.

Bản ghi A ra IP của Cloudflare (thường bắt đầu bằng `104.` hoặc `172.`) thay vì IP VPS thì cũng đừng hoảng. Đám mây cam đang bật, nó trả IP của nó là đúng.

Bài sau dùng luôn tên miền vừa trỏ: cài Nginx, WordPress và bật HTTPS miễn phí — [Cài WordPress trên VPS](/posts/cai-wordpress-tren-vps-nginx/).
