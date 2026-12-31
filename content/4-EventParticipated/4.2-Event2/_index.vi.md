---
title: "Event 2"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Community Day 31/10 - First Cloud AI Journey

| | |
| --- | --- |
| **Thời gian** | 9:00 - 12:00, thứ Bảy, 31/10/2026 |
| **Địa điểm** | Bitexco Financial Tower, số 2 Hải Triều, thành phố Hồ Chí Minh |
| **Vai trò** | Người tham dự |
| **Link** | [Video trên YouTube](https://www.youtube.com/live/qRSxBAPYttM), [Agenda trên Luma](https://luma.com/1izeyind) |

### Về sự kiện

FCAJ Community Day có 6 bài chia sẻ ngắn trong một buổi sáng. Một số bài nói về dịch vụ AWS. Các bài còn lại nói về cách học, cách làm việc với AI và cách tham gia open source.

### Nội dung và diễn giả

| STT | Phần trình bày | Diễn giả |
| --- | --- | --- |
| 1 | Education: bắt đầu với AWS từ đâu | Tuan Tran (FCAJ) |
| 2 | Lessons Learned from Building Software Factories | Henry Duc Bui (CloudThinker) |
| 3 | My 3-Month AWS Internship Journey | Khang Duong (FCAJ) |
| 4 | AWS Lambda Web Functions: Rethinking Serverless Web Architecture | Thinh Nguyen (STYL Solutions) |
| 5 | Amazon SQS: Building Asynchronous Systems | Dao Luong (FCAJ) |
| 6 | Start & Maintain Consistency with Open Source Contributing | Hung Tran (NAB) |

### Điều em học được

**1. Bắt đầu với AWS từ đâu.** Diễn giả đưa ra một lộ trình rõ ràng: học lý thuyết trên AWS Skill Builder, làm lab trên AWS Study Group, ghi lại lỗi đã gặp, làm một project nhỏ, rồi viết bài chia sẻ trên AWS Builder Center. AWS Cloud Quest là một game 3D để vừa chơi vừa học.

**2. Software factory.** Khi nhóm đã có đủ công cụ AI, giới hạn mới là con người, vì một người không điều khiển được nhiều agent cùng lúc. Ở nhóm này, AI agent review phần lớn merge request. Để tin được kết quả, agent phải chạy end-to-end test và đưa ảnh trước, sau hoặc video.

**3. Hành trình thực tập.** Project là một game thẻ bài online chạy bằng dịch vụ serverless. Nếu 1.000 trận kết thúc cùng lúc, ghi hết kết quả vào database một lượt có thể làm nó quá tải. Nhóm đặt Amazon SQS ở giữa, rồi một Lambda function lưu kết quả từ từ. Diễn giả cũng kể vài lỗi đã gặp. Hàng đợi bị gọi quá thường xuyên, tạo ra hơn 800.000 request, nên nhóm chuyển phần đếm giờ lượt chơi sang Amazon EventBridge. Lúc đầu mọi function dùng chung một IAM role, và secret key được lưu trong biến môi trường.

**4. Lambda Web Functions.** Trước tiên diễn giả nêu các vấn đề của Lambda function thông thường: cold start khi nhiều request tới cùng lúc, phải có adapter để đọc event, và vẫn tốn tiền trong lúc chỉ ngồi chờ database. Web Functions nhận HTTP trực tiếp, phục vụ nhiều request trong một môi trường và tính tiền theo thời gian CPU hoạt động. Phần demo là một trang web trắc nghiệm tính cách.

**5. Amazon SQS.** Hàng đợi giúp service đầu tiên chạy tiếp mà không phải chờ service thứ hai. Kết hợp với Amazon SNS, một message có thể tới nhiều hàng đợi. Một bạn khán giả hỏi câu khó: làm sao để khách không bị thanh toán hai lần, nếu bên nhận gặp lỗi trước khi xoá message? Trên sân khấu chưa có câu trả lời đầy đủ. Câu hỏi này làm em xem lại cách project của mình xử lý request bị lặp.

**6. Open source.** Bắt đầu với các issue có nhãn "good first issue". Sau đó đừng ngồi chờ issue. Diễn giả đọc trang "What's New" của AWS mỗi ngày và cố gắng là người đầu tiên thêm version mới vào AWS CDK.

### Liên hệ với project của em

| Ý từ sự kiện | Trong project matchmaking của nhóm |
| --- | --- |
| Request đơn giản dùng HTTP, chơi thời gian thực dùng WebSocket (phần 3) | Phần ghép trận dùng HTTP API. Trận đấu dùng kết nối WebSocket tới game server |
| Mỗi function một role, không để secret trong code (phần 3) | Mỗi Lambda function có IAM role riêng, server key là SecureString trong Parameter Store |
| Không trả tiền cho thời gian chờ (phần 4) | 3 Lambda function chỉ chạy khi cần. Game server cần giữ kết nối lâu nên chạy trên Amazon EC2 |
| Hàng đợi tách hai phần của hệ thống (phần 5) | Người đang chờ là các vé trong một bảng DynamoDB. Nhóm không dùng SQS, vì matchmaker phải tìm, huỷ và ghép vé trong một transaction |
| Một message có thể tới hai lần (phần 5) | Nếu server gửi lại kết quả trận, `mm-server-api` trả lời "Already finished" và không tính hai lần |

### Hình ảnh

![Ảnh check-in trong phần chia sẻ về open source](/images/4-Event/event2-checkin.jpg)
