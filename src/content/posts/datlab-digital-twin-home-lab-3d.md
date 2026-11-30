---
title: 'Tui chỉ muốn cái sơ đồ mạng, cuối cùng ra một cái game: chuyện DatLab Digital Twin'
pubDatetime: 2026-11-17T21:00:00+07:00
featured: true
draft: false
category: home-lab
tags:
  - home-lab
  - digital-twin
  - threejs
  - proxmox
  - web-audio
  - claude-code
description: "Home lab ở TP. Hồ Chí Minh thành một bản sao 3D chạy trong trình duyệt: dữ liệu mạng thật, ping và Wake-on-LAN thật, đi bộ kiểu GTA, nhiệm vụ hằng ngày, rủ bạn bè vô chơi chung."
ogImage: ../../assets/images/datlab/09-balcony-sunset-chill.webp
---

Home lab ở nhà tui có hai node Proxmox, vài chục máy ảo và một đống thiết bị trong LAN. Trước giờ tui chỉ xem chúng qua bảng biểu, terminal với mấy trang quản trị. Tui muốn một cái sơ đồ mạng cho dễ nhìn: máy nào nằm đâu, cái nào bật, cái nào tắt.

Cái ra đời là một bản sao 3D của cả home lab, chạy trong trình duyệt. Có Trái Đất nhìn từ vũ trụ, có pha rơi xuyên mây, có căn hộ tối giản, có nhân vật đi lại kiểu GTA, có nhiệm vụ hằng ngày, có nhạc lofi, bạn bè vô chơi chung được. Thiết bị, trạng thái bật tắt và tải CPU trên đó đều là dữ liệu thật của mạng nhà tui. Tên nó là DatLab Digital Twin.

Coi video trước cho dễ hình dung, khoảng 80 giây, có tiếng nên bật loa:

<video controls playsinline preload="metadata" poster="/videos/datlab/poster.jpg" width="1280" height="720" style="width:100%;height:auto;border-radius:6px">
  <source src="/videos/datlab/datlab-digital-twin.mp4" type="video/mp4" />
</video>

*Mọi ảnh và video trong bài đều quay ở chế độ ẩn danh: tên VM được thay bằng "VM &lt;id&gt;", máy tính của một người trong nhà được đổi tên, địa chỉ MAC bị che. Toạ độ hiện trên bản đồ là trung tâm TP. Hồ Chí Minh, không phải nhà tui; các địa chỉ IP trong ảnh chỉ là địa chỉ mạng nội bộ.*

Nói trước cho rõ: tui làm project này chung với Claude Code, một AI coding agent, trong một phiên làm việc rất dài. Câu đầu tiên tui gõ đại ý là "làm cho nó trông giống protocol-explorer". Nghe cũng khiêm tốn.

Rồi tui đòi thêm. "Cho nó giống phim Marvel." Rồi "metaverse". Rồi "GTA". Lần nào nâng yêu cầu lên một bậc agent cũng làm được, nên tui nâng tiếp. Tui lo ý tưởng, hạ tầng thật và kiểm tra, agent viết phần lớn code. Bước nào cũng là một vòng thử, nhìn, sửa. Phần dưới kể đại khái nó phình ra kiểu gì.

## Sơ đồ vẽ tay thì hôm sau đã sai

Nên việc đầu tiên là cho nó dữ liệu thật. Kiến trúc tui cố giữ gọn, ba mảnh:

1. Một server Python nhỏ chạy trên PC của tui, chỉ dùng thư viện chuẩn, không cài thêm gói nào. Nó phục vụ file tĩnh và một API trạng thái.
2. Một collector chạy nền trong chính server đó. Cứ khoảng mười mấy giây nó hỏi một node Proxmox trong mạng nội bộ xem thiết bị nào trong LAN đang sống, máy ảo nào đang chạy, CPU và RAM ra sao.
3. Trang 3D viết bằng Three.js, nạp thẳng từ CDN, không có bước build. Server đưa gì thì vẽ nấy.

Lúc viết bài này bản đồ đang hiện khoảng 70 thiết bị và VM, trong đó gần 50 là máy ảo Proxmox nằm trên 2 node. Chỗ tui thích nhất: thiết bị lạ nào xuất hiện trong LAN sẽ tự rớt vô khu "Chưa nhận diện". Không khai báo gì hết, có trong mạng là lên bản đồ.

![Toàn cảnh lab ở chế độ hologram: thiết bị, các node Proxmox và các tầng VM](@/assets/images/datlab/04-hologram-overview.webp)

Bản đồ không chỉ để ngắm. Từ giao diện bấm ping hay Wake-on-LAN là chạy thật: magic packet đi ra từ node Proxmox, vì node đó nằm thẳng trong LAN. Trên màn hình gói tin là một chấm sáng chạy dọc theo dây. Bấm ping một cái máy rồi ngồi nhìn chấm sáng bò tới nó, khá đã mắt.

![Một lệnh ping thật đang chạy dọc theo dây, đường đi phát sáng](@/assets/images/datlab/05-hologram-ping.webp)

## Có dữ liệu rồi thì tới phần làm màu

"Cho nó giống phim Marvel" ra một giao diện HUD hologram khoa học viễn tưởng: bloom, sàn lưới phát sáng, sóng xung kích lan ra mỗi lần chọn, ping hay đánh thức một thiết bị. Nhìn vô như đang ngồi trong phòng điều khiển của một tập đoàn phản diện nào đó. Thật ra chỉ là cái lab ở nhà.

Mô hình thiết bị (server, router, PC…) được sinh bằng một script Python chạy trong Blender rồi xuất ra glTF. Không ai ngồi nặn từng cái bằng tay.

Phim Marvel thì phải có cảnh mở đầu. Trang đầu là Trái Đất nhìn từ vũ trụ, mỗi Digital Twin là một đèn hiệu (beacon). Giờ mới có một cái là DatLab, nhưng danh sách site nằm trong file `sites.json`, sau này muốn thêm chỗ khác thì thêm một mục. Bấm "Nhảy vào" là camera lao thẳng về toạ độ đó.

![Lao về phía beacon, có hiệu ứng vệt tốc độ](@/assets/images/datlab/02-space-dive.webp)

Gần tới nơi camera chuyển sang giai đoạn hai: rơi thẳng đứng xuyên qua mấy lớp mây, bên dưới là ảnh vệ tinh thật từ Esri World Imagery, chồng nhiều tầng zoom từ 3 tới 17. Càng xuống thấp ảnh càng nét, tới khi thấy trung tâm TP. Hồ Chí Minh rồi chuyển vô lab. Đoạn này tui xem lại nhiều lần nhất.

![Rơi xuyên qua các lớp mây, bên dưới là ảnh vệ tinh TP. Hồ Chí Minh](@/assets/images/datlab/03-satellite-descent.webp)

## "Metaverse" thì xây luôn cái nhà

Hologram đẹp nhưng lạnh. Nên cùng bộ dữ liệu, cùng layout thiết bị, có thêm chế độ thứ hai là "nhà thật": một căn hộ tối giản, chill, có tường, sàn gỗ với sàn bê tông, sofa thấp, vườn có cây và hồ nước, ban công đặt trên cột có cầu thang đi lên. Thiết bị vẫn nằm đúng chỗ, giờ thì nằm trong từng phòng.

![Chế độ nhà thật nhìn từ trên cao: các phòng, khu vườn, thiết bị nằm trong phòng](@/assets/images/datlab/06-house-overview.webp)

Ngày đêm chạy theo giờ thật ở TP. Hồ Chí Minh. 6 giờ mặt trời mọc hướng đông, 18 giờ lặn hướng tây, chiều có nắng vàng, tối có sao và đèn trong nhà bật lên. Nửa đêm mở bản đồ kiểm tra server thì ngoài trời cũng tối, đèn vàng trong nhà và ngoài vườn sáng. Chi tiết nhỏ mà cảnh sống hẳn lên.

## Tới "GTA" thì tui không dừng được nữa

Tui muốn đi bộ trong cái nhà đó. Thế là có nhân vật góc nhìn thứ ba, điều khiển bằng WASD và chuột, camera kiểu GTA, chạy được, nhảy được. Nhân vật là model Soldier miễn phí trong bộ ví dụ của three.js, gốc từ Mixamo.

![Nhân vật đi qua phòng khách tối giản, góc màn hình có bảng nhiệm vụ](@/assets/images/datlab/07-walk-living-room.webp)

Có nhân vật thì phải có nhiệm vụ. Mỗi ngày game chọn vài nhiệm vụ dựa trên trạng thái mạng thật lúc đó: đánh thức một thiết bị đang tắt, kiểm tra con VM đang ngốn CPU nhiều nhất, điều tra một thiết bị lạ, ping thử một thiết bị tự nhiên im lặng, hoặc ra ban công ngồi chơi. Làm xong có XP, lên level, có minimap, tiến độ lưu trong trình duyệt.

Tức là "chơi game" ở đây chính là đi một vòng kiểm tra home lab. Lần đầu tiên tui thấy đi ping một con máy im lặng mà cũng ra cảm giác làm quest.

![Nhân vật trong phòng server, có các điểm đánh dấu nhiệm vụ](@/assets/images/datlab/08-walk-server-room-missions.webp)

Cái nhiệm vụ ngồi ban công nghe lạc đề, mà lại là phần tui chăm chút nhất. Nhân vật ngồi được lên sofa, ghế và ban công. Tư thế ngồi không lấy từ clip animation có sẵn mà tạo bằng code. Vừa ngồi xuống là lofi bắt đầu phát.

![Nhân vật ngồi ngoài ban công lúc hoàng hôn, giao diện được ẩn](@/assets/images/datlab/09-balcony-sunset-chill.webp)

![Cũng ban công đó vào ban đêm, có dây đèn và sao trời](@/assets/images/datlab/10-balcony-night.webp)

Ở nhà một mình thì buồn, nên có luôn multiplayer. Vài người bạn tui mời riêng vô chung được, thấy nhau đi lại và ngồi theo thời gian thực. Khách chỉ xem và đi dạo, không điều khiển được thiết bị. Server không mở ra Internet, chỉ chạy trong mạng riêng.

![Hai người chơi trong phòng khách, một người đang ngồi sofa](@/assets/images/datlab/11-multiplayer.webp)

## Âm thanh không có lấy một file

Về kỹ thuật thì đây là phần tui thấy vui nhất. Toàn bộ âm thanh được tổng hợp ngay trong trình duyệt bằng Web Audio. Tiếng bước chân đổi theo mặt sàn gỗ, gạch, cỏ. Ping thì kêu bíp, Wake-on-LAN thì có tiếng quét "vút". Ban ngày chim hót, ban đêm dế kêu. Nhạc lofi là một vòng lặp sinh bằng code, nhạc nền kiểu trailer trong video cũng vậy.

Vì cái gì cũng là code nên dựng lại được đúng những âm thanh đó, đúng thời điểm, ở chỗ khác. Phần quay video dựa vô đúng chỗ này.

## Video quay bằng đồng hồ ảo

Quay màn hình trực tiếp thì giật, nhất là cảnh nặng bloom. Nên video demo làm theo kiểu từng khung hình: một script điều khiển Chrome headless qua DevTools protocol và chạy trang trên một đồng hồ ảo. Thời gian trong trang do script quyết định, mỗi bước chụp một frame, máy chậm cỡ nào video vẫn đều 30 fps.

Âm thanh tính riêng. Trong lúc quay, mỗi sự kiện âm thanh được ghi lại theo frame. Xong thì soundtrack được render offline bằng chính bộ code âm thanh của trang, rồi ffmpeg chuẩn hoá độ lớn về -14 LUFS. Hình với tiếng bám chung một trục thời gian nên khớp nhau từng frame.

## Đồ nghề

- Three.js r160, nạp từ CDN, không có bước build
- Blender 5.3 (script Python) để sinh mô hình thiết bị, xuất glTF
- Python HTTP server, chỉ dùng thư viện chuẩn, kiêm collector
- Web Audio API cho toàn bộ âm thanh
- Proxmox VE (2 node) làm nguồn dữ liệu và điểm gửi ping/WOL
- Chrome headless qua DevTools protocol và ffmpeg để quay video

## Cái sơ đồ 2D thì vẫn là bản nháp

Cái sơ đồ 2D gọn gàng như ý định ban đầu tới giờ vẫn là bản nháp chạy dữ liệu mẫu. DatLab cũng không thay được công cụ giám sát nghiêm túc. Bù lại tui có một chỗ để về nhà mỗi tối: rơi từ vũ trụ xuống, đi một vòng xem máy nào im lặng, đánh thức con nào đang ngủ, rồi ra ban công ngồi nghe lofi nhìn trời TP. Hồ Chí Minh tối dần.

Lần sau nói "cho nó giống phim Marvel" với một con AI biết code, tui sẽ suy nghĩ lâu hơn. Bước tiếp theo chắc là thêm một đèn hiệu nữa vô `sites.json`.
