---
title: Dựng blog cá nhân với Astro và Cloudflare trong một buổi chiều
pubDatetime: 2026-11-06T10:00:00+07:00
draft: false
category: web-tinh-serverless
tags:
  - astro
  - cloudflare
  - web-development
description: Tui dựng datng.me bằng Astro và AstroPaper, deploy lên Cloudflare Workers, trỏ tên miền riêng. Ghi lại từng bước để lần sau không phải mò.
---

Tui muốn một cái blog không server, không database, viết bài bằng Markdown. Bài này ghi lại các bước tui đã làm để có nó.

Stack: Astro + AstroPaper, tìm kiếm bằng Pagefind chạy phía client, host trên Cloudflare Workers dạng static assets, bài là file Markdown trong Git.

## Clone AstroPaper về rồi cắt git cũ

```bash
git clone --depth 1 https://github.com/satnaing/astro-paper datng.me
cd datng.me
rm -rf .git
npm install
```

## Cấu hình site nằm trong astro-paper.config.ts

Tên, mô tả, ngôn ngữ, múi giờ, mạng xã hội đều ở đây.

```ts title="astro-paper.config.ts"
site: {
  url: "https://datng.me/",
  title: "Đạt Ng",
  lang: "vi",
  timezone: "Asia/Ho_Chi_Minh",
}
```

Muốn giao diện tiếng Việt thì thêm file `src/i18n/lang/vi.ts` và đổi `locales` trong `astro.config.ts`.

Chạy thử:

```bash
npm run dev
```

Mở `http://localhost:4321` là thấy.

## Deploy lên Cloudflare bằng wrangler

Tạo `wrangler.jsonc`:

```jsonc title="wrangler.jsonc"
{
  "name": "datng-me",
  "compatibility_date": "2026-11-01",
  "assets": { "directory": "./dist" },
}
```

Rồi build và đẩy lên:

```bash
npm run build
npx wrangler deploy
```

Sau đó vô Cloudflare Dashboard → Workers → Settings → Domains & Routes → thêm `datng.me`. Tên miền vốn nằm sẵn trên Cloudflare DNS nên vài phút là xong.

## Từ giờ chỉ cần git push

Trong Dashboard, nối repo GitHub với Workers Builds. Từ đó mỗi lần `git push` là Cloudflare tự build và deploy bản mới.

Còn thiếu bình luận, ảnh thì tính dời qua R2 với Image Transformations. Còn lại là viết.
