---
title: "Event 3"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# AWS Student Community Day Vietnam 2026

| | |
| --- | --- |
| **Thời gian** | 9:00, thứ Bảy, 21/11/2026 (khoảng 3 tiếng) |
| **Địa điểm** | Tầng 26, Bitexco Financial Tower, số 2 Hải Triều, thành phố Hồ Chí Minh |
| **Vai trò** | Người tham dự |
| **Ban tổ chức** | AWS Student Builder Group của HUFLIT, HCMUTE, PTIT và SGU |
| **Link** | [Trang sự kiện trên Meetup](https://www.meetup.com/aws-sbg-at-hcmc-univ-of-foreign-languages-and-info-tech/events/317238332/) |

### Về sự kiện

Sự kiện này do sinh viên tổ chức cho sinh viên. Phần đầu là chia sẻ của các chuyên gia. Sau đó 4 nhóm sinh viên lên sân khấu kể câu chuyện của mình.

### Hoạt động chính

| Hoạt động | Nội dung |
| --- | --- |
| Chia sẻ của chuyên gia | Bảo mật trong môi trường cloud của doanh nghiệp, và cách đồng hành cùng lập trình viên trẻ |
| Chia sẻ của 4 nhóm builder sinh viên | HCMUTE, SGU, HUFLIT và PTIT chia sẻ kiến thức và cách họ xây dựng cộng đồng cloud ở trường |
| Quiz Quest và Word Quest | Hai minigame về cloud, có quà |
| Giao lưu | Gặp các bạn sinh viên cũng thích cloud và AI |

### Điều em học được

**1. Bảo mật có nhiều lớp.** Một quy tắc không đủ để bảo vệ cả hệ thống. Mỗi lớp cần cách kiểm soát riêng: phía public, mạng, ứng dụng và quyền của người dùng.

**2. Chỉ cấp quyền truy cập cần thiết.** Trước khi mở port hoặc cấp quyền, cần hỏi ai thật sự cần nó.

**3. Sinh viên có thể dạy sinh viên.** Diễn giả của 4 nhóm cũng là sinh viên. Giải thích một chủ đề cho người khác là cách tốt để kiểm tra mình đã hiểu chưa.

### Liên hệ với project của em

| Ý từ sự kiện | Trong project matchmaking của nhóm |
| --- | --- |
| Giới hạn ai được kết nối | Security group chỉ mở port 7777-7779 cho CloudFront. Lúc đầu port mở cho tất cả, nhóm đã đóng lại ngày 11/12/2026 |
| Không để hở port SSH | Port 22 đóng. Nhóm dùng Session Manager để mở shell trên server |
| Giới hạn quyền | Mỗi Lambda function có một IAM role riêng |

### Hình ảnh

![Ảnh check-in tại sự kiện](/images/4-Event/event3-checkin.jpg)
