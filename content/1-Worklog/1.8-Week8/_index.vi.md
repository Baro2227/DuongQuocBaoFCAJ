---
title: "Worklog Tuần 8"
date: 2026-12-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

- Viết Fleet Monitor (Lambda + EventBridge Scheduler) để đánh dấu server chết và đặt desired capacity cho ASG.
- Đẩy custom metric lên CloudWatch và tạo dashboard.
- Test scale out và scale in với 4 người chơi.
- Làm server mới khởi động nhanh hơn bằng warm pool.
- Chỉ cho CloudFront kết nối tới port 7777 của game server.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 22 | - Viết Lambda mm-fleet-monitor (Node.js 22.x, arm64): đánh dấu server DEAD sau 45 giây không có heartbeat, đặt desired capacity cho ASG, bật scale-in protection cho server đang bận, terminate máy chết <br> - Chạy theo lịch bằng EventBridge Scheduler (mỗi 1 phút, không retry) <br> - Gửi custom metric lên CloudWatch (namespace Matchmaking) và tạo dashboard mm-demo <br> - Thêm warm pool (Stopped, min 1) và lifecycle hook mm-launch-hook, sửa User Data để báo cho hook <br> - Test scale out và scale in với 4 người chơi | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html> <br> <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html> |
| 23 | - Dọn dẹp sau buổi test 08/12: tắt Scheduler, đặt desired 0, xoá warm pool, xoá item test trong mm-servers và mm-tickets <br> - Viết thứ tự dọn dẹp cho mỗi buổi lab | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-warm-pool.html> |
| 24 | - Chỉ cho TCP 7777 từ prefix list origin-facing của CloudFront, sau đó xoá rule 0.0.0.0/0 <br> - Thêm độ trễ scale in (300 giây) và DynamoDB TTL trên mm-servers <br> - Test scale in sau độ trễ và kiểm tra item DEAD có TTL | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/working-with-aws-managed-prefix-lists.html> |

### Kết quả đạt được tuần 8

- Viết xong Fleet Monitor. Nó chạy mỗi phút, đánh dấu server DEAD sau 45 giây không có heartbeat, đặt desired capacity cho ASG và terminate máy chết để ASG thay.
- Server chết giữa trận thì trận chuyển thành ABORTED với lý do SERVER\_DEAD, người chơi quay về sảnh.
- Server đang bận được bảo vệ khỏi scale in. Server trống thì không.
- Warm pool và lifecycle hook: server mới sẵn sàng sau khoảng 17-22 giây. Cặp người chơi thứ hai vào trận sau khoảng 40 giây thay vì bị huỷ.
- Test scale out từ 1 lên 3 với 4 người chơi, sau đó scale in về 1. Hai trận chạy cùng lúc trên 2 EC2.
- Gửi custom metric (FreeServers, BusyServers, WaitingPlayers, DesiredServers) lên CloudWatch và tạo dashboard mm-demo.
- Chỉ scale in sau khi dư máy liên tục 300 giây. Đã test: scale in ở giây 325.
- Port 7777 chỉ nhận kết nối từ CloudFront. Gọi thẳng vào public IP thì timeout, game web vẫn chạy.
- Item DEAD được xoá bằng DynamoDB TTL (ttl = lúc chết + 1 giờ).
- Học được: warm pool và lifecycle hook, scale-in protection, độ trễ scale in để chống bật/tắt liên tục, managed prefix list, DynamoDB TTL xoá trễ, và GSI là eventually consistent nên phải đọc heartbeat bằng GetItem với ConsistentRead.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Quên dọn dẹp sau buổi test 08/12. Scheduler vẫn bật, một server chạy khoảng 29 giờ (khoảng $0.9), cộng 3 server đã stop trong warm pool | Phát hiện ngày 09/12. Tắt Scheduler, đặt desired 0, xoá warm pool và item test. Viết thứ tự dọn dẹp cho mỗi buổi |
| Bốn người chơi vào cùng lúc: cặp thứ hai chờ 3 phút rồi bị huỷ | Thêm warm pool và lifecycle hook. Server sẵn sàng sau khoảng 17-22 giây |
| Port 7777 mở cho 0.0.0.0/0, nên ai cũng nối thẳng vào IP của EC2 được | Đổi nguồn thành prefix list origin-facing của CloudFront. Thêm rule mới trước, rồi mới xoá rule cũ |
| Item DEAD dồn lại trong mm-servers | Bật DynamoDB TTL trên thuộc tính ttl. Item DEAD có ttl = lúc chết + 1 giờ |
| Server bị scale in vẫn là FREE khoảng 1 phút, nên vẫn có thể bị ghép trận | Chưa sửa. Dự định: server tự báo offline khi tắt |

### Kế hoạch tuần tiếp theo

- Ôn Week 8 bằng bài test tình huống (warm pool và khởi động từ đầu, vì sao cần scale-in protection, độ trễ scale in, DynamoDB TTL xoá trễ, vì sao SG dùng prefix list của CloudFront).
- Đo RAM và CPU của một process Unity server trên t3.small.
- Chạy 3 trận trên 1 EC2 (SLOTS 3, BUFFER 2).
- Bắt đầu CloudFormation cho hạ tầng.
