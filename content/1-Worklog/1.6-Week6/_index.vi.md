---
title: "Worklog Tuần 6"
date: 2026-11-23
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

- Dựng lại matchmaking ở Singapore trên tài khoản mới.
- Thêm đăng nhập bằng Cognito và API có JWT authorizer.
- Tạo VPC cho game server.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 17 | - Học HTTP/WS và HTTPS/WSS (TLS chạy trên TCP, mixed content) <br> - Dựng lại các bảng mm-tickets, mm-servers, mm-matches và Lambda mm-matchmaker ở Singapore; test POST/GET/DELETE <br> - Tạo Cognito User Pool và user test p1, p2; lấy ID token bằng curl <br> - Tạo API Gateway HTTP API mm-api có JWT authorizer và throttling; test cả luồng bằng curl <br> - Tách các bước dựng khỏi tài liệu project thành một runbook riêng | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html> <br> <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html> |
| 18 | - Tạo VPC mm-vpc: 2 public subnet ở 2 AZ, Internet Gateway, route table <br> - Thêm S3 Gateway Endpoint (server tải build từ S3 mà không cần NAT) <br> - Tạo Security Group mm-gameserver-sg (chỉ mở TCP 7777) | 29/11/2026 | 29/11/2026 | <https://000003.awsfcaj.com> <br> <https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html> |

### Kết quả đạt được tuần 6

- Matchmaking chạy ở Singapore: 3 bảng DynamoDB + Lambda mm-matchmaker, đã test trên console (WAITING → MATCHED).
- Người chơi đăng nhập được bằng Cognito và nhận JWT. ID người chơi là sub.
- API Gateway kiểm tra JWT và giới hạn số request:
  - Không có token → 401.
  - Có token: p1 WAITING, sau đó p2 MATCHED.
  - Throttling 20/40 để chặn spam.
- Tạo VPC của project với 2 AZ, S3 Gateway Endpoint (miễn phí, không cần NAT Gateway) và Security Group chỉ mở TCP 7777.
- Hiểu HTTPS/WSS: https = http + TLS, wss = ws + TLS. Trang https chỉ mở được wss.
- Học được: Cognito User Pool và Identity Pool, route, integration và authorizer của API Gateway, VPC endpoint và route table, test API bằng curl.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Mở nhầm Cognito Identity Pool | Học được khác biệt: User Pool = đăng nhập và JWT, Identity Pool = AWS credentials. Dùng User Pool |
| CloudShell bị khoá trong lúc tài khoản mới đang được xác minh | Test bằng curl trong Git Bash trên máy cá nhân |
| Dán lệnh vào Git Bash bị lỗi làm hỏng lệnh curl | Dán từng lệnh một, kiểm tra dấu nháy và chỗ xuống dòng |

### Kế hoạch tuần tiếp theo

- Ôn Week 6 bằng bài test tình huống (User Pool và Identity Pool, 401 và 429, S3 Gateway Endpoint không cần NAT, trang https với ws&#58;//).
- Viết API cho game server (Lambda mm-server-api): register, heartbeat, result.
- Lưu server key trong SSM Parameter Store.
- Chạy Linux game server trên EC2 và chơi thử một trận.
- Nối Unity client với matchmaking.
