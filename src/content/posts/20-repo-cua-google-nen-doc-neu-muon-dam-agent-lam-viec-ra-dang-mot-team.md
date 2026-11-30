---
title: 20 repo của Google nên đọc nếu muốn đám agent làm việc ra dáng một team
description: Tui recook lại một bài trên X liệt kê 20 repo GitHub của hệ Google cho ai đang chơi Gemini và Antigravity. Gom theo nhóm, ghi chú ngắn, và ba cái nên cài trước.
pubDatetime: 2026-11-30T08:16:00+07:00
modDatetime: ''
tags:
  - ai
  - agent
  - gemini
  - github
category: ''
featured: false
draft: false
ogImage: ''
---
Sáng nay lướt X gặp một bài của bạn 何笠同学 ([@HeLi8866](https://x.com/heli8866/status/2126521014733648244)), mở đầu bằng câu "đây đúng là một kho báu". Đọc xong thấy cũng đúng thật: 20 repo GitHub, đa phần của Google, giúp đám agent (Antigravity, Claude Code, Codex…) làm việc giống một team kỹ sư hơn là một con bot gõ code.

Bài gốc viết tiếng Trung. Tui gom lại, viết theo kiểu của tui, kèm link. Số sao là con số trong bài gốc ngày 28/11/2026, giờ chắc đã nhảy khác.

## 1. Nền tảng Gemini

- **[gemini-cli](https://github.com/google-gemini/gemini-cli)** (~109K ⭐): đưa Gemini vào terminal thành một agent viết code mã nguồn mở. Giờ chủ yếu dành cho khách doanh nghiệp dùng Code Assist; dùng cá nhân thì chuyển qua Antigravity CLI.
- **[gemini-api-cli](https://github.com/google-gemini/gemini-api-cli)** (~4.2K ⭐): CLI thử nghiệm, cho agent gọi thẳng các khả năng đa phương thức của Gemini.
- **[cookbook](https://github.com/google-gemini/cookbook)** (~18K ⭐): kho ví dụ và hướng dẫn chính chủ cho Gemini API. Không biết gọi API sao thì vô đây copy.
- **[gemini-skills](https://github.com/google-gemini/gemini-skills)** (~4.8K ⭐): bộ Skills giúp agent dùng đúng Gemini API, SDK và các model của Google.

## 2. Dựng agent

- **[adk-python](https://github.com/google/adk-python)** (~22.4K ⭐): framework làm agent chính thức của Google. Có đủ từ dựng agent, gọi tool, điều phối tác vụ, đánh giá tới deploy.
- **[adk-recipes](https://github.com/google/adk-recipes)** (~10.7K ⭐): bộ ví dụ thực tế xây trên ADK, có sẵn design pattern, workflow và plugin theo từng lĩnh vực.
- **[agents-cli](https://github.com/google/agents-cli)** (~6.4K ⭐): dạy mấy agent viết code như Antigravity, Claude Code, Codex nắm trọn quy trình làm agent, từ phát triển, đánh giá tới deploy lên cloud.
- **[agent-starter-pack](https://github.com/GoogleCloudPlatform/agent-starter-pack)** (~6.6K ⭐): template làm agent chạy production, có sẵn CI/CD, đánh giá hiệu năng, observability. Đã được gộp vô agents-cli, nên dự án mới thì dùng agents-cli luôn.

## 3. Trang bị kỹ năng nghề cho agent

- **[agent-skills](https://github.com/addyosmani/agent-skills)** (~120.7K ⭐): bộ Skills kỹ thuật cấp production của Addy Osmani (kỹ sư Google). Đi từ phân tích yêu cầu, thiết kế kiến trúc, viết code, test, review tới bàn giao. Tác giả bài gốc nói đây là cái nên học đầu tiên trong cả danh sách, tui cũng thấy vậy.
- **[google/skills](https://github.com/google/skills)** (~24.7K ⭐): Skills chính chủ của Google để agent dùng đúng cách Google Cloud, Firebase và các sản phẩm khác.
- **[stitch-skills](https://github.com/google-labs-code/stitch-skills)** (~13.5K ⭐): bộ Skills thiết kế đi kèm Google Stitch MCP, giúp agent làm UI và frontend có gu hơn.
- **[elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** (~23.3K ⭐): cái này ý tưởng hay. Agent "con voi" nhớ hết ngữ cảnh và lo thiết kế. Agent "con cá vàng" không mang theo gì từ cuộc trò chuyện trước, đọc bản thiết kế với con mắt mới để soi lỗi. Hai góc nhìn khác nhau nên dễ lòi ra chỗ hở.

## 4. Cho nhiều agent làm chung

- **[ax](https://github.com/google/ax)** (~14.9K ⭐): Agent Executor của Google, runtime lo điều phối và quản lý việc chạy tác vụ của agent.
- **[A2A](https://github.com/a2aproject/A2A)** (~26.7K ⭐): giao thức mở do Google khởi xướng, để agent viết bằng framework và nền tảng khác nhau nói chuyện và phối hợp được với nhau.
- **[agentmesh](https://github.com/google/agentmesh)** (~1.5K ⭐): mạng riêng cho agent, chia sẻ tool, tìm thấy nhau, xác thực danh tính và kết nối xuyên thiết bị.
- **[genkit](https://github.com/genkit-ai/genkit)** (~6.6K ⭐): framework làm app AI mã nguồn mở của Google, đang chạy production, hỗ trợ JavaScript, Python, Go và Dart.

## 5. Đồ nghề thực chiến

- **[chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** (~59.6K ⭐): cho agent điều khiển thẳng Chrome DevTools để debug web, đo hiệu năng, chạy test tự động.
- **[mcp-toolbox](https://github.com/googleapis/mcp-toolbox)** (~17K ⭐): MCP server cho database, agent truy vấn và thao tác dữ liệu qua các tool đã cấu hình sẵn.
- **[langextract](https://github.com/google/langextract)** (~39.4K ⭐): dùng LLM rút dữ liệu có cấu trúc từ văn bản lộn xộn, mỗi kết quả trỏ ngược về đúng chỗ trong văn bản gốc để dễ kiểm tra.
- **[mantis](https://github.com/google/mantis)** (~2.8K ⭐): bộ công cụ bảo mật cho agent viết code, tìm, xác minh và vá lỗ hổng trong môi trường được cho phép.

## Đừng cài hết một lượt

Lời khuyên cuối bài gốc tui thấy hợp lý: đừng cài cả 20 cái ngay. Bắt đầu với ba cái thôi:

1. **Antigravity CLI** làm cửa ngõ để làm việc với agent.
2. **adk-python** để dựng agent.
3. **agent-skills** để bổ sung kỹ năng kỹ thuật cho agent.

Còn lại thì làm như tác giả gợi ý: quăng cả danh sách này cho agent của bạn, bảo nó xem dự án đang cần tool và Skills nào rồi cài dần.

Nguồn: bài của [@HeLi8866 trên X](https://x.com/heli8866/status/2126521014733648244), ngày 28/11/2026.
