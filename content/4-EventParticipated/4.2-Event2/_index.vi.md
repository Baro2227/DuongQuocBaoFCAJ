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

| Giờ | Phần trình bày | Diễn giả |
| --- | --- | --- |
| 9:00 | Lessons Learned from Building Software Factories | Henry Duc Bui (CloudThinker) |
| 9:30 | Education: bắt đầu với AWS từ đâu | Tuan Tran (FCAJ) |
| 10:00 | AWS Lambda Web Functions: Rethinking Serverless Web Architecture | Thinh Nguyen (STYL Solutions) |
| 10:30 | Amazon SQS: Building Asynchronous Systems | Dao Luong (FCAJ) |
| 11:00 | My 3-Month AWS Internship Journey | Khang Duong (FCAJ) |
| 11:30 | Start & Maintain Consistency with Open Source Contributing | Hung Tran (NAB) |

### Ý chính

**1. Software factory.** Một nhóm có thể dùng AI ở nhiều bước khi làm phần mềm. Nhóm vẫn cần các bước kiểm tra và số liệu để biết quy trình có tốt hay không.

**2. Bắt đầu với AWS từ đâu.** Mỗi trang học có một công dụng riêng. AWS Skill Builder có khoá học, AWS Study Group có lab từng bước, còn AWS Builder Center có bài viết của cộng đồng.

**3. Lambda Web Functions.** Một function có thể chạy như web server bình thường và xử lý nhiều request cùng lúc trong một môi trường. Tiền được tính theo thời gian CPU hoạt động. Request đầu tiên có thể chậm hơn vì cold start.

**4. Amazon SQS.** Hàng đợi đứng giữa hai phần của hệ thống. Phần đầu gửi message rồi không phải chờ. Phần sau xử lý message đó sau. Standard queue nhanh nhưng có thể đổi thứ tự hoặc gửi một message hai lần. FIFO queue giữ đúng thứ tự.

**5. Hành trình thực tập.** Project trong bài này là một game thẻ bài online chạy bằng dịch vụ serverless. Nó gần với đề tài của nhóm em, vì cũng là game nhiều người chơi trên AWS.

**6. Open source.** Người mới có thể bắt đầu bằng một issue nhỏ và rõ ràng, sau đó tiếp tục với các thay đổi nhỏ.

### Liên hệ với project của em

| Ý từ sự kiện | Trong project matchmaking của nhóm |
| --- | --- |
| Lambda không cần quản lý server | 3 Lambda function lo phần ghép trận, API cho server và co giãn |
| Kết nối dài cần lựa chọn khác | Mỗi trận giữ kết nối WebSocket tới một server, nên game server chạy trên Amazon EC2 |
| Hàng đợi tách hai phần của hệ thống | Người đang chờ là các vé trong một bảng DynamoDB. Nhóm không dùng SQS, vì matchmaker phải tìm, huỷ và ghép vé trong một transaction |
| Một request có thể tới hai lần | Nếu server gửi lại kết quả trận, `mm-server-api` trả lời "Already finished" và không tính hai lần |
