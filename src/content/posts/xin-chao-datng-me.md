---
title: Bài đầu tiên trên datng.me
pubDatetime: 2026-11-06T09:00:00+07:00
featured: true
draft: false
tags:
  - blogging
description: Tui lập blog này làm sổ tay cho chính tui. Viết về web, hạ tầng, AI và đồ nghề linh tinh, dựng bằng Astro và chạy trên Cloudflare.
---

Năm 2008 tui dựng teenstyle9x.info, hồi còn đi học. Cùng thời đó có một blog Yahoo! 360. Năm 2010 dựng a12nct.tk, cái forum cho lớp. Giờ thêm một chỗ nữa, là chỗ này. Chuyện mấy chỗ cũ tui kể riêng trong [Từ teenstyle9x.info tới datng.me](/posts/hanh-trinh-lam-web-tu-2008/).

## Chỗ này trước hết là sổ tay của tui

Ngày nào tui cũng học thêm được ít thứ, mà không ghi lại thì vài tháng sau quên sạch. Nên blog này để ghi: cách gỡ một vấn đề, cách cấu hình một công cụ, hay bài học sau một lần làm trật.

Ai tìm trên Google mà lọt vô đây rồi thấy có ích thì càng tốt.

## Viết về web, hạ tầng và AI

Chủ yếu là web với Astro, TypeScript, và self-hosting trên Cloudflare, VPS, Docker, mạng trong nhà. Thêm AI và LLM theo hướng xài cho làm việc đỡ cực, cộng mấy món công cụ, mẹo vặt gặp đâu ghi đó.

## Blog dựng bằng Astro, không có server

Blog chạy [Astro](https://astro.build/) với theme [AstroPaper](https://github.com/satnaing/astro-paper). Tui viết Markdown trong VS Code, push lên GitHub, Cloudflare tự build và deploy. Không server, không database, không có plugin nào bắt cập nhật.

Viết một bài mới thì vầy:

1. Tạo file `.md` trong `src/content/posts/`
2. Viết bài
3. `git push`

Cách dựng chi tiết tui để riêng một bài: [Dựng blog cá nhân với Astro và Cloudflare](/posts/dung-blog-astro-cloudflare/).

Chỗ thứ tư.
