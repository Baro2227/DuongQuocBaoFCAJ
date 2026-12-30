---
title: "Worklog Tuần 5"
date: 2026-11-16
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

- Xem game của bạn trong nhóm và lên kế hoạch nối với matchmaking.
- Chọn tech stack và vẽ thiết kế trước khi dựng.
- Dựng bản matchmaking thử đầu tiên trên AWS.
- Chọn Region và tài khoản cho project.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 12 | - Học các sơ đồ cần làm trước khi dựng (sequence, state, data model kèm access pattern, API contract) <br> - Xem repo game boxing của bạn trong nhóm: chưa có code mạng, phiên bản Unity khác Project Doc <br> - Học RDS (Multi-AZ và Read Replica), quyết định giữ DynamoDB <br> - Lên kế hoạch thay đổi thiết kế cho Cognito: JWT authorizer, sub làm ID người chơi, bảng Players, matchToken | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/> |
| 13 | - Chọn tech stack: WebGL + WebSocket, Cognito + JWT, DynamoDB <br> - Viết API contract <br> - Vẽ 3 sequence diagram bằng Mermaid (tìm trận, vòng đời server, huỷ và lỗi) | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html> |
| 14 | - Dựng bản matchmaking thử ở Sydney (tài khoản cũ): 3 bảng DynamoDB có GSI và TTL <br> - Tạo IAM role least privilege thay cho role mặc định có PowerUserAccess <br> - Tạo Lambda matchmaker (arm64, biến môi trường), test event → WAITING <br> - Học GSI và LSI, TTL, ARN, cold start | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> <br> <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |
| 15 | - Học ElastiCache (Redis) và quyết định không dùng <br> - Chuyển project sang Singapore trên tài khoản AWS mới <br> - Đọc luật chấm điểm FCAJ <br> - Cập nhật tài liệu project; sửa và test Lambda matchmaker (vé hết hạn, lastSeen), 9/9 test cục bộ đạt | 20/11/2026 | 20/11/2026 | <https://000061.awsstudygroup.com> <br> <https://hcm-rules.awsfcaj.com/scoring/workshop> |
| 16 | - Đối chiếu tài liệu project với nguồn: sửa chi phí, ghi chú Free plan, CORS preflight | 21/11/2026 | 21/11/2026 | <https://aws.amazon.com/pricing/> |

### Kết quả đạt được tuần 5

- Chọn tech stack: Unity WebGL + WebSocket (TCP 7777), Cognito + JWT, API Gateway, Lambda, DynamoDB.
- Viết API contract và 3 sequence diagram.
- Dựng bản matchmaking thử đầu tiên:
  - 3 bảng DynamoDB có GSI và TTL.
  - Một IAM role least privilege cho Lambda.
  - Lambda matchmaker trả về WAITING khi chạy test event.
- Sửa matchmaker cho vé hết hạn và người chơi đã thoát. 9/9 test cục bộ đạt.
- Đưa ra 2 quyết định thiết kế có lý do:
  - DynamoDB, không RDS: dữ liệu nhỏ, có conditional write, gần $0 khi không dùng.
  - Không ElastiCache: không cần và tốn tiền 24/7.
- Chuyển project sang Singapore trên tài khoản mới, gần Việt Nam hơn.
- Học được: GSI và LSI, TTL xoá trễ, ARN, Lambda cold start, RDS Multi-AZ và Read Replica, cache-aside.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Console báo "Missing the key serverId" dù đã gõ "serverID" | Tên thuộc tính DynamoDB phân biệt hoa thường. Dùng cùng một kiểu camelCase ở mọi nơi (serverId, matchId) |
| Lambda console tạo role mặc định có PowerUserAccess (quyền quá rộng) | Tạo role mới chỉ có các action và ARN bảng mà Lambda cần |
| Vé hết hạn vẫn còn trong bảng sau thời điểm TTL | TTL xoá trễ, nên code tự lọc thêm theo thời gian (ttl, lastSeen) |
| Tài khoản cũ có giới hạn, chưa chắc dùng được Singapore | Tạo tài khoản mới và chuyển project sang Singapore |
| State diagram, data model và API contract còn mới với mình | Học cách đọc từng loại, rồi viết cho project |

### Kế hoạch tuần tiếp theo

- Ôn Week 5 bằng bài test tình huống (lỗi quyền GSI, key phân biệt hoa thường, TTL trễ, PowerUserAccess và least privilege, vì sao không dùng ElastiCache).
- Thiết lập tài khoản mới: MFA cho root, AWS Budgets, kiểm tra credit.
- Dựng lại các bảng DynamoDB và Lambda matchmaker ở Singapore.
- Tạo Cognito User Pool và API Gateway HTTP API có JWT authorizer, test bằng curl.
- Tạo VPC và Security Group cho project.
