---
title: "Worklog Tuần 2"
date: 2026-10-27
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

- Ôn kiến thức Week 1 bằng bài test tình huống.
- Chọn đề tài nhóm FCAJ và kiểm tra có làm được trên tài khoản AWS của mình không.
- Thiết kế kiến trúc đầu tiên và ước tính chi phí.
- Trình bày ý tưởng với nhóm và chuẩn bị tài liệu project.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 4 | - Viết xong worklog Week 1 (Achievements, Difficulties, Next Week Plan) <br> - Ôn Week 1 bằng 2 bài test tình huống (18 + 16 câu) <br> - Tìm ý tưởng project FCAJ, chọn matchmaking + auto-scaling game server (tự dựng, không dùng GameLift) <br> - Thực hành: Launch Template + Auto Scaling Group (3 EC2 trên 2 AZ, test tự thay máy) <br> - Cài công cụ: AWS CLI, module Unity Linux Dedicated Server, repo GitHub <br> - Bắt đầu bản thử multiplayer bằng Unity (NGO, NetworkManager, Player prefab) | 27/10/2026 | 27/10/2026 | <https://000003.awsstudygroup.com> <br> <https://000006.awsstudygroup.com> |
| 5 | - Thiết kế kiến trúc project trên draw.io (luồng 1-10, quyết định thiết kế) <br> - Ước tính chi phí cho 3 trường hợp (không có / ít / nhiều người chơi) <br> - Cập nhật phạm vi: game Space 2D 1v1, phương án dự phòng (1 EC2 server) <br> - Xác nhận proposal được nộp chung với workshop <br> - Viết bản tóm tắt project cho nhóm, chuẩn bị trình bày | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/> |
| 6 | - Trình bày ý tưởng project với nhóm <br> - Viết tài liệu project cho nhóm (kiến trúc, luồng, API, lộ trình, chi phí, hướng dẫn) <br> - Học VPC CIDR và quan hệ giữa VPC / subnet / EC2 / trận đấu | 30/10/2026 | 30/10/2026 | <https://000003.awsstudygroup.com> |

### Kết quả đạt được tuần 2

- Ôn Week 1 bằng bài test tình huống. Bài thứ hai: 9 câu đúng, 4 câu đúng một phần, 2 câu sai. Tốt hơn bài đầu.
- Tìm ra điểm yếu: IAM Role cho dịch vụ, Security Group tham chiếu Security Group khác.
- Chọn đề tài nhóm: Multiplayer Matchmaking &amp; Auto-scaling Game Server trên AWS.
  - So sánh 4 kiến trúc game server. Chọn matchmaking + đội server, tự dựng, không dùng GameLift.
  - Xác định MVP, phương án dự phòng (một EC2 server) và các rủi ro chính.
  - Giữ game đơn giản (2D 1v1) để khoảng 80% công việc là AWS.
- Chứng minh ý tưởng chạy được trên tài khoản của mình: Launch Template và ASG chạy 3 EC2 trên 2 AZ. Mình terminate một máy và ASG tự thay máy đó.
- Thiết kế kiến trúc đầu tiên:
  - Matchmaking: API Gateway → Lambda → DynamoDB.
  - Game server: EC2 Auto Scaling trong public subnet, scale theo custom metric của CloudWatch.
  - Không ALB, không NAT Gateway, dùng DynamoDB thay cho RDS.
  - Ước tính chi phí mỗi tháng: khoảng $1 (không có người chơi), $3-5 (ít), $100-200 (nhiều).
- Viết bản tóm tắt và tài liệu project đầy đủ cho nhóm. Đã trình bày ý tưởng; nhóm hiểu và sẵn sàng bắt đầu.
- Cài công cụ: AWS CLI, Unity 6.3 với module Linux Dedicated Server, Netcode for GameObjects, repo GitHub và quy tắc nhóm (branch, Pull Request, .gitignore).
- Học VPC CIDR: /16 = 65.536 địa chỉ, /24 = 256, AWS giữ 5 địa chỉ mỗi subnet. VPC và subnet miễn phí; EC2 mới là thứ scale và tốn tiền. Mỗi trận chạy bằng một process server.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Lệnh aws login không chạy trên loại tài khoản mới | Dùng CloudShell |
| Yêu cầu lên văn phòng làm việc ngày 30/10 không được duyệt | Gặp nhóm vào giờ ăn trưa ở ngoài văn phòng để trình bày ý tưởng |
| Xuất tài liệu project sang Google Docs bị lỗi ("You need access") vì khác tài khoản Google | Đổi tài khoản hoặc chia sẻ quyền Editor |
| Chưa biết một EC2 chứa được bao nhiêu trận | Bắt đầu với 1 trận mỗi EC2, đo RAM/CPU sau khi server chạy trên EC2 |

### Kế hoạch tuần tiếp theo

- Ôn Week 2 bằng bài test tình huống (ASG tự thay máy, VPC CIDR, IAM Role, Security Group tham chiếu nhau).
- Chốt đề tài và chia việc trong nhóm.
- Tạo repo GitHub và chạy được game trên máy cá nhân.
- Build Unity Linux Dedicated Server.
- Viết API contract đầu tiên cho matchmaking.
