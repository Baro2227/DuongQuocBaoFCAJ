---
title: "Worklog Tuần 10"
date: 2026-12-21
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

- Merge các branch Unity để client và server cùng một bộ code.
- Sửa màn hình tìm trận (nút huỷ, trạng thái tìm trận, lớp hiển thị người chơi trên web).
- Nối phần đăng nhập mới của nhóm (Cognito Hosted UI) vào game web.
- Vẽ lại sơ đồ kiến trúc theo thiết kế cuối cùng.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 29 | - Merge origin/graphic/-redesign-the-UI vào fix/ws-port (không conflict) <br> - Sửa MatchmakingClient.cs để tìm được Cancel\_Btn kể cả khi nút bị ẩn, chỉ hiện nút khi đang tìm trận | 21/12/2026 | 21/12/2026 | <https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges> |
| 30 | - Sửa sorting layer của Player.prefab thành Characters để người chơi đứng trước khán giả <br> - Build Linux Server và WebGL, upload Server.zip và bản web, invalidate /\* <br> - Ẩn Logout\_Btn và Join\_Btn khi đang tìm trận, hiện Cancel\_Btn và dòng "Finding a match... Ns" | 22/12/2026 | 22/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html> |
| 31 | - Test phần đăng nhập mới bằng Cognito Hosted UI trên web (Khang làm, authorization code + PKCE, đã merge vào master) | 24/12/2026 | 24/12/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-app-integration.html> |
| 32 | - Vẽ lại sơ đồ kiến trúc trên draw.io với icon AWS, luồng 1-12 (Hosted UI, CloudFront Function với wss, Scheduler, Fleet Monitor, ASG, warm pool, S3 Gateway Endpoint) | 26/12/2026 | 26/12/2026 | <https://aws.amazon.com/architecture/icons/> |
| 33 | - Viết bù worklog (Week 8 đến Week 10) <br> - Tìm link tham khảo cho từng ngày | 27/12/2026 | 27/12/2026 | <https://workshop-sample.awsfcaj.com/> |

### Kết quả đạt được tuần 10

- Merge branch UI của Khang vào fix/ws-port, không có conflict.
- Tìm được nút huỷ kể cả khi nút bị ẩn trong scene. Nút chỉ hiện khi đang tìm trận, kèm dòng "Finding a match... Ns".
- Người chơi đã đứng trước khán giả trên web sau khi sửa sorting layer của prefab. Đã test qua CloudFront lúc 16:00 ngày 22/12.
- Đăng nhập bằng Cognito Hosted UI (Khang làm) chạy được trên web qua CloudFront.
- Vẽ lại sơ đồ kiến trúc với icon AWS và 12 luồng có đánh số.
- Học được: FindObjects cần tuỳ chọn inactive mới tìm được object đang ẩn, tên sorting layer trong TagManager chưa có tác dụng cho tới khi prefab dùng nó, và Cognito Hosted UI cần callback HTTPS, CloudFront đáp ứng được điều này.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Cancel\_Btn bị ẩn trong scene nên code không tìm thấy | Dùng FindObjectsByType với FindObjectsInactive.Include, và chỉ hiện nút khi đang tìm trận |
| Người chơi bị khán giả che trên web. Tên sorting layer đã có trong TagManager, nhưng Player.prefab vẫn dùng Default | Đổi sorting layer của prefab thành Characters, build lại, upload, invalidate /\* và test trong tab ẩn danh |
| Hiện thông báo "Authentication failed" ngày 22/12 | Khang đổi sang đăng nhập redirect bằng Hosted UI ngày 24/12. Thông báo lỗi đã hết |

### Kế hoạch tuần tiếp theo

- Ôn Week 10 bằng bài test tình huống (luồng đăng nhập Cognito, sorting layer, vì sao tìm được nút huỷ khi bị ẩn, chuyện gì xảy ra khi một process hoặc một máy chết giữa trận).
- Làm xong template CloudFormation để dựng lại toàn bộ hệ thống từ code.
- Chạy bot load test để cho thấy scale out và scale in với nhiều người chơi.
- Cập nhật ước tính chi phí và sequence diagram theo thiết kế cuối cùng.
- Chuẩn bị bài nộp cuối: proposal, báo cáo workshop và video demo.
- Dùng những ngày cuối để sửa lỗi, và dọn tài nguyên sau lần test cuối (tắt Scheduler, ASG desired 0, xoá warm pool).
