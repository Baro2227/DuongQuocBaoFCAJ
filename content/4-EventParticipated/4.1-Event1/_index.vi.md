---
title: "Event 1"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Weekly Meet Up 24/10 - First Cloud AI Journey

| | |
| --- | --- |
| **Thời gian** | 9:00 - 12:00, thứ Bảy, 24/10/2026 |
| **Địa điểm** | Tầng 26, Bitexco Financial Tower, thành phố Hồ Chí Minh |
| **Vai trò** | Người tham dự |
| **Link** | [Video trên YouTube](https://www.youtube.com/live/dJiP5890kTg), [Bài trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2315876889177270/) |

### Về sự kiện

Đây là buổi meet up của cộng đồng First Cloud AI Journey. Các kỹ sư và tech lead chia sẻ cách họ dùng cloud và AI agent trong công việc thật. Buổi sáng có 5 phần trình bày.

### Nội dung và diễn giả

| STT | Phần trình bày | Diễn giả |
| --- | --- | --- |
| 1 | Hear, Think, Speak - Building a Vietnamese voice-AI contact center on AWS | Anh Kiệt Trần (Revve AI) |
| 2 | AWS Resource Access Manager | Anh Long Huỳnh (Styl Solution) |
| 3 | AWS Pentest with AWS Continuum / Security Agent | Anh Thịnh Nguyễn (Styl Solution) |
| 4 | Amazon Bedrock AgentCore | Anh Xuân An (Leader, AWS Student Builder Group HCMUTE) |
| 5 | Kiro Crew | Anh Khoa Kiều (Tech Lead, ACB) và anh Nghi Danh (AWS Community Builder) |

### Điều em học được

**1. Voice AI.** Khi nói chuyện qua điện thoại, trả lời chậm sẽ mất tự nhiên. Nhóm của diễn giả đã đưa độ trễ xuống khoảng 1.8 giây. Trong phần demo trực tiếp, AI gọi điện và phỏng vấn vòng đầu bằng tiếng Việt cho vị trí Cloud Engineer.

**2. AWS Resource Access Manager (RAM).** Công ty có nhiều tài khoản AWS có thể chia sẻ một tài nguyên, không phải tạo lại ở từng tài khoản. Cách này tiết kiệm tiền và gom phần mạng về một chỗ. Có hai lớp kiểm soát: IAM policy cấp quyền, còn SCP (Service Control Policy) đặt giới hạn cao nhất.

**3. Kiểm thử bảo mật.** Việc kiểm tra bảo mật có thể bắt đầu sớm, trước khi deploy. Công cụ này review code Terraform, nhận xét ngay trên pull request ở GitHub hoặc GitLab, rồi kiểm thử ứng dụng đang chạy ở môi trường test.

**4. Amazon Bedrock AgentCore.** AI agent cần một nơi để chạy và một nơi để nhớ. AgentCore Runtime là nơi chạy agent. AgentCore Memory có bộ nhớ ngắn hạn cho cuộc trò chuyện hiện tại và bộ nhớ dài hạn cho thông tin về người dùng.

**5. Kiro Crew.** AI agent có thể làm việc cả ngày để hỗ trợ review code và kiểm tra hệ thống. Diễn giả cũng nói về giới hạn: theo dõi mỗi phần dùng bao nhiêu token, nén context trước khi đầy, xoá memory cũ, và đặt guardrail để agent không xoá hạ tầng hay làm lộ secret.

### Liên hệ với project của em

| Ý từ sự kiện | Trong project matchmaking của nhóm |
| --- | --- |
| Chỉ cấp đúng quyền cần dùng | Mỗi Lambda function có một IAM role riêng |
| Giữ secret an toàn | Server key nằm trong Parameter Store dạng SecureString, không nằm trong code |
| Tốc độ ảnh hưởng tới người dùng | Warm pool giúp game server mới sẵn sàng trong khoảng 17-22 giây |
| Để ý chi phí | Một máy EC2 chạy 3 trận |

### Hình ảnh

![Ảnh check-in tại sự kiện](/images/4-Event/event1-checkin.jpg)

![Ảnh nhóm tại văn phòng AWS](/images/4-Event/event1-group.jpg)

![Trong phòng họp](/images/4-Event/event1-seats.jpg)
