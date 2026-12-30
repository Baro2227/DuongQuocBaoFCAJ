---
title: "Worklog Tuần 7"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

- Viết API để game server nói chuyện với matchmaking.
- Nối game Unity với matchmaking và chơi trọn một trận.
- Đưa game web lên HTTPS và kết nối tới game server bằng WSS.
- Chạy game server trên EC2 bằng Launch Template và Auto Scaling Group.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 19 | - Viết Lambda mm-server-api: /server/register, /heartbeat, /result <br> - Lưu server key trong SSM Parameter Store (SecureString) <br> - Thêm bảng mm-players để lưu thắng/thua <br> - Test 14 trường hợp cục bộ, sau đó test bằng curl trên AWS <br> - Nhóm: Khang chạy Linux server và bản WebGL trên EC2 (tài khoản của Khang) | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html> |
| 20 | - Viết code Unity nối game với matchmaking (branch feature/matchmaking) <br> - Sửa lỗi ProtocolError khi vào trận (MaxPacketQueueSize = 1024) <br> - Chơi trọn một trận trong Unity Editor + MPPM qua matchmaking <br> - So sánh 3 cách đưa game lên web và kết nối tới server (S3 website, CloudFront http, CloudFront https + wss) <br> - Lambda trả về host; client dùng wss&#58;//&lt;cloudfront&gt;/ws/&lt;host&gt; <br> - Test định tuyến bằng CloudFront Function với curl (101 Switching Protocols, trên tài khoản của Quân) | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html> |
| 21 | - Chọn cách 3 và dựng toàn bộ trên tài khoản của mình <br> - Tạo IAM user baro-admin để làm việc hằng ngày (không dùng root) <br> - S3 bucket private + CloudFront (OAC) cho bản WebGL; CloudFront Function mm-ws-router cho /ws\* <br> - S3 bucket chứa bản build server, EC2 role, EC2 với User Data + systemd <br> - Chơi p1 với p2 qua web trên EC2 bằng wss <br> - Viết danh sách mối đe doạ (gian lận, kết nối thẳng, DDoS) và công thức scale <br> - Đổi server key; tạo Launch Template + ASG (2 AZ), test ASG thay máy bị terminate | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> <br> <https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html> |

### Kết quả đạt được tuần 7

- Game server đăng ký, gửi heartbeat và báo kết quả được. Key nằm trong SSM, không nằm trong code.
- Chơi trọn một trận qua matchmaking, đầu tiên trong Unity Editor, sau đó qua web trên EC2.
- Game web chạy bằng HTTPS (CloudFront + S3 private). Người chơi kết nối tới server bằng wss qua CloudFront Function, nên nhiều server vẫn chạy được.
- Chuyển toàn bộ tài nguyên project về tài khoản của mình, nên hệ thống thật khớp với kiến trúc.
- Đăng nhập hằng ngày bằng IAM user, không dùng root.
- Launch Template + ASG trên 2 AZ chạy đúng: khi mình terminate một máy, ASG bật máy mới.
- Chốt quy tắc scale: luôn giữ 1 server trống (desired = ⌈(BUSY + BUFFER) / SLOTS⌉). Buffer 2 quá đắt (\~$47/tháng so với \~$24/tháng).
- Học được: SSM SecureString, xác thực server với server bằng key chung, DynamoDB transaction, CloudFront OAC, behavior và Function, edge location, IMDSv2, systemd, Session Manager.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Server key dùng để test bị lộ trong ảnh chụp | Đổi key trong SSM và cập nhật Lambda |
| ProtocolError khi người chơi vào trận | Tăng MaxPacketQueueSize lên 1024 |
| Trang https không mở được ws&#58;//ip:7777, và ACM không gắn được vào EC2 | Kết thúc TLS ở CloudFront, dùng CloudFront Function chuyển /ws/&lt;host&gt; tới đúng EC2 |
| CloudFront cần xác minh tài khoản với tài khoản mới | Mở case với AWS Support |
| Unity server báo "Insecure connection not allowed" khi đọc thông tin EC2 | Dùng bash script đọc IMDSv2 rồi truyền -serverId, -publicIp, -publicHost cho Unity |
| set -x trong User Data in server key ra log | Bỏ set -x và đổi key |
| Cache cũ ở CloudFront và trình duyệt làm test sai | Invalidation /\* và test trong tab ẩn danh |

### Kế hoạch tuần tiếp theo

- Ôn Week 7 bằng bài test tình huống (vì sao wss cần CloudFront, OAC và bucket public, IMDSv2, ASG tự thay máy, chi phí buffer).
- Viết Fleet Monitor (Lambda + EventBridge Scheduler): đánh dấu server chết, đặt desired capacity cho ASG, scale-in protection.
- Đẩy custom metric lên CloudWatch và tạo dashboard.
- Test scale out và scale in với 4 người chơi.
- Làm cho server mới khởi động nhanh hơn.
