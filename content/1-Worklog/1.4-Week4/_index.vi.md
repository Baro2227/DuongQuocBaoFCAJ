---
title: "Worklog Tuần 4"
date: 2026-11-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

- Tìm hiểu AWS có hạ tầng nào gần Việt Nam (Region, Local Zone, edge location).
- Hiểu matchmaking hoạt động thế nào và vai trò mới của mình trong nhóm.
- Tìm hiểu client web (WebGL) làm thay đổi gì trong thiết kế mạng.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 9 | - Tìm hiểu AWS ở Việt Nam: không có Region đầy đủ, Local Zone ở Hà Nội (Region cha là Singapore), edge location của CloudFront <br> - Quyết định Local Zone chỉ là ý tưởng "cải tiến sau này" của project | 12/11/2026 | 12/11/2026 | <https://aws.amazon.com/about-aws/global-infrastructure/localzones/> |
| 10 | - Đổi vai trò: bạn trong nhóm làm cơ chế game, mình tập trung hạ tầng AWS (matchmaking với Lambda + DynamoDB) <br> - Nhóm quyết định client là bản build Unity WebGL <br> - Tìm hiểu matchmaking: luồng dữ liệu, đầu vào/đầu ra giữa game và matchmaker, bản web thay đổi điều gì | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/> |
| 11 | - Học WebSocket: ws&#58;// và wss&#58;//, vì sao trang HTTPS chặn ws&#58;// <br> - Chọn S3 static website (http) cho MVP | 14/11/2026 | 14/11/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html> |

### Kết quả đạt được tuần 4

- Hiểu AWS Region, Local Zone, edge location khác nhau thế nào và Việt Nam đang có gì.
- Có vai trò rõ ràng trong nhóm: hạ tầng AWS, chủ yếu là matchmaking.
- Hiểu ý tưởng matchmaking:
  - Lambda là stateless, DynamoDB giữ trạng thái chung.
  - Client hỏi API liên tục (poll) để biết khi nào có trận.
  - Có thể chặn race condition bằng conditional write và TransactWriteItems.
- Hiểu giới hạn của trình duyệt với game WebGL:
  - Không có UDP, nên game dùng WebSocket trên TCP.
  - Mixed content: trang HTTPS không mở được ws&#58;//.
  - CORS, và nén Brotli chỉ dùng được qua HTTPS.
- Chọn S3 static website (http) cho bản đầu tiên của web client.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Lúc đầu chưa hiểu ws&#58;//, wss&#58;// và HTTPS | Nhờ giải thích đơn giản có ví dụ, rồi ghi lại quy tắc: trang https → chỉ dùng wss |
| Chuyển sang web client làm thay đổi thiết kế cũ (UDP, game Space) | Tìm hiểu lại luồng dữ liệu mới và liệt kê những gì cần đổi |
| Nhóm chưa thống nhất phiên bản Unity | Ghi thành vấn đề mở cho buổi họp nhóm tiếp theo |

### Kế hoạch tuần tiếp theo

- Ôn Week 4 bằng bài test tình huống (Region, Local Zone và edge location, ws và wss, mixed content, vì sao Lambda cần DynamoDB để giữ trạng thái).
- Xem repo game của bạn trong nhóm và liệt kê những gì cần để nối với matchmaking.
- Vẽ thiết kế trước khi dựng: sequence diagram, data model, API contract.
- Tạo các bảng DynamoDB đầu tiên và Lambda matchmaker.
- Chọn Region cho project.
