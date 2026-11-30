---
title: "Làm blog kiểu Yahoo! 360 năm 2026: nền đen, Blast, tuyết rơi và nhạc nền"
pubDatetime: 2026-11-06T21:30:00+07:00
featured: true
draft: false
tags:
  - astro
  - hoai-niem
  - web-development
description: Tui thêm theme "Retro 360" cho blog này, học theo layout Yahoo! 360 ngày xưa. Kể cách làm, kèm ảnh ba skin Đen, Hồng, Xanh và cái máy nghe nhạc Winamp.
ogImage: ../../assets/images/retro/retro-den.jpg
---

Ai vô blog này lần đầu sẽ thấy nó giống một trang Yahoo! 360. Đó là theme Retro, tui để mặc định. Lỡ đổi qua theme sáng hay tối rồi thì cứ bấm nút đổi theme trên header, nó xoay vòng sáng, tối, Retro.

![Theme Retro 360 skin Đen: nền đen, khung viền trắng, Blast bong bóng, tuyết rơi](@/assets/images/retro/retro-den.jpg)

## Blog 360 cũ mất rồi, còn cái không khí thì làm lại được

Yahoo! 360 đóng cửa năm 2009. Blog 360 của tui mất sạch, Web Archive cũng không còn dấu vết. Nội dung không lấy lại được thì lấy lại cái không khí vậy.

Blog này dựng bằng Astro, mọi thứ chỉ là HTML và CSS, nên thêm một theme nữa không phá gì. Ai thích thì để, ai không thích thì đổi qua theme thường mà đọc.

## Tui lục ảnh chụp cũ để nhớ cho đúng layout

Tui tìm lại mấy ảnh chụp blog 360 trên mạng. Đây là mấy thứ tui ghi ra:

- Nền đen là theme phổ biến nhất, bên cạnh hồng và xanh dương.
- Mọi thứ nằm trong khung viền trắng mỏng, bo góc: Blog, Profile Information, Photos, Friends.
- Blast: một dòng trạng thái trong bong bóng suy nghĩ, chữ đỏ, font Georgia, phía trên profile.
- Menu kiểu "Top Page | Blog | Friends" ngăn bằng dấu gạch đứng.
- Font Verdana / Tahoma cỡ nhỏ, link gạch chân.

Và dĩ nhiên là nhạc nền, chữ chạy, hình động lấp lánh gắn khắp nơi.

## Làm từng món một

### AstroPaper vốn có hai theme, tui thêm cái thứ ba

AstroPaper có sẵn sáng/tối qua `data-theme` trên thẻ `html`. Tui sửa script đổi theme cho xoay vòng ba giá trị `light → dark → retro`, rồi viết CSS cho `.retro`:

```css
[data-theme="retro"] {
  --background: #000;
  --foreground: #e6e6e6;
  --accent: #fff;
  --border: #8c8c8c;
}
.retro section#featured,
.retro #hero {
  border: 1px solid #9a9a9a;
  border-radius: 6px;
  background: #000;
}
```

### Blast trong bong bóng

Blast đọc từ frontmatter trang `/now` và hiện ở mọi theme. Riêng ở Retro thì nó được bọc thành bong bóng bằng hai pseudo-element hình tròn:

```css
.retro #blast {
  border: 1px solid #fff;
  border-radius: 999px;
  color: #ff4b4b;
  font-family: Georgia, serif;
}
.retro #blast::before,
.retro #blast::after {
  content: "";
  position: absolute;
  border: 1px solid #fff;
  border-radius: 50%;
}
```

### Tuyết rơi, sao, đuôi chuột

Tuyết là một `canvas` cố định phủ toàn màn hình, 60–90 bông, vẽ bằng `requestAnimationFrame`. Sao là `background-image` với vài `radial-gradient` lặp lại, cộng animation đổi `opacity`. Đuôi chuột thì mỗi lần `mousemove` tạo một `span` ✦ rồi xoá sau 0.9 giây.

Ba hiệu ứng này chỉ chạy khi `html` có class `retro`, và tắt hẳn nếu người xem bật "giảm chuyển động" trong hệ điều hành. Không vậy thì blog thành cái máy ngốn pin.

### Ba skin như hồi đó

![Skin Hồng](@/assets/images/retro/retro-hong.jpg)

Yahoo! 360 cho chọn theme, nên Retro ở đây cũng có ba skin: Đen, Hồng, Xanh. Chọn bằng ba chấm tròn trong profile, lưu vào `localStorage`. Về kỹ thuật chỉ là một `data-skin` trên thẻ `html` và vài bộ biến CSS.

### Máy nghe nhạc là phần tui khoái nhất

![Máy nghe nhạc skin Winamp trong theme Retro](@/assets/images/retro/winamp-player.png)

Nhạc phát qua YouTube IFrame API nên không phải host file, không vi phạm bản quyền. Player nằm ngoài vùng chuyển trang của Astro (`transition:persist`), bấm qua bài khác nhạc vẫn chạy tiếp.

Có cái dở: trình duyệt bây giờ chặn tự phát nhạc có tiếng, người xem phải bấm Play một lần. Bù lại player nhớ bài đang nghe và tự phát tiếp khi quay lại.

Playlist hiện tại là nhạc Giáng sinh. Hết mùa thì đổi danh sách trong một file.

### Quick comment giờ thành Lưu bút

![Trang Lưu bút](@/assets/images/retro/luu-but.jpg)

"Quick comment" của 360 giờ là trang [Lưu bút](/guestbook/), chạy bằng Giscus trên GitHub Discussions. Không hoành tráng gì, nhưng ai ghé cũng để lại được vài dòng.

## Code ở đâu

Toàn bộ code nằm trên [GitHub](https://github.com/datnpq/datng.me). Phần Retro ở `src/styles/global.css` và `src/components/RetroEffects.astro`.

Làm xong tui ngồi bật skin Hồng, mở Last Christmas, nhìn tuyết rơi trên nền đen rồi tự thấy buồn cười. Năm 2026 chẳng ai cần một cái blog như vầy. Nhưng mà vui.
