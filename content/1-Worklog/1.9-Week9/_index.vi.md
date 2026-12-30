---
title: "Worklog Tuần 9"
date: 2026-12-14
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

- Đưa nhiều trận trên 1 EC2 (3 slot mỗi máy) vào MVP.
- Đo RAM và CPU của 1 process Unity server trên t3.small.
- Định tuyến WebSocket theo port qua CloudFront (/ws/&lt;host&gt;/&lt;port&gt;).
- Cho Unity client kết nối tới đúng port mà matchmaker trả về.
- Test 3 trận song song trên 1 EC2.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 25 | - Quyết định đưa nhiều trận/máy vào MVP, 3 slot mỗi máy và buffer 2 (chốt số sau khi đo RAM) <br> - Chọn cách làm: mỗi port (7777, 7778, 7779) một process Unity server trên mỗi EC2 | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html> |
| 26 | - Viết code: systemd template unit mm-server@port, serverId = instance-id:port <br> - Sửa CloudFront Function để định tuyến /ws/host/port <br> - Sửa Fleet Monitor để gom slot theo máy <br> - Sửa Matchmaker để chọn slot trống <br> - Đo RAM và CPU của 1 process server bằng top | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html> |
| 27 | - Tạo Launch Template version multi-slot (mỗi EC2 đăng ký 3 slot) <br> - Mở port 7777-7779 trong SG, chỉ cho prefix list của CloudFront <br> - Publish CloudFront Function, test port 7777 và 7778 (đạt), port 22 (403) <br> - Deploy Fleet Monitor và Matchmaker, đặt SLOTS = 3 và BUFFER = 2 <br> - Đổi đường dẫn của client thành /ws/host/port (branch fix/ws-port) và push | 18/12/2026 | 18/12/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html> |
| 28 | - Chuyển git sang tài khoản GitHub Baro2227 (Khang thêm mình làm collaborator) <br> - Build Linux Server và WebGL từ cùng một commit, upload Server.zip và bản web, bật versioning cho cả 2 S3 bucket <br> - Test một trận qua web trên slot 7778 (status 101) <br> - Thêm nút Logout bằng code <br> - Test 3 trận song song trên 1 EC2 | 19/12/2026 | 19/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html> |

### Kết quả đạt được tuần 9

- Đưa nhiều trận/máy vào MVP: 3 trận mỗi EC2 (SLOTS 3, BUFFER 2).
- Đo 1 process Unity server trên t3.small: khoảng 136 MB RAM, CPU khoảng 1.3-1.7% khi rảnh và 2.0-2.7% khi đang đấu, nên t3.small đủ chỗ cho 3 process.
- Mỗi EC2 chạy 3 process Unity server (7777, 7778, 7779) bằng systemd template unit mm-server@port. serverId = instance-id:port.
- Fleet Monitor đếm theo slot, bảo vệ máy có ít nhất 1 slot bận và chỉ terminate máy khi mọi slot đều chết.
- Matchmaker chọn slot trống theo kiểu bin packing (dồn vào ít máy nhất).
- CloudFront Function định tuyến /ws/host/port. Đã test: 7777 và 7778 đạt, port 22 trả về 403.
- Trận qua web trên slot 7778 kết nối bằng wss với status 101.
- Test 3 trận song song trên 1 EC2. Đạt ngày 19/12.
- Học được: systemd template unit, bin packing để chọn slot, CloudFront Function định tuyến theo port, S3 versioning, và bản WebGL với Server phải build từ cùng một commit khi scene thay đổi.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Gõ nhầm biến môi trường SLOT thay vì SLOTS, nên code dùng giá trị mặc định 1 và wanted ra 2 | Xem log DESIRED\_CHANGED (có hiện slots), rồi sửa tên biến thành SLOTS |
| ps -C không tìm thấy process Unity, vì tên của nó là "Unity Main Thre" | Dùng top -d 3 -n 2 để đọc CPU và RAM |
| Khang đang refactor cùng các file matchmaking trên branch graphic/-redesign-the-UI | Tạo branch fix/ws-port từ branch đó và chỉ sửa 1 dòng trong NetworkSession.cs |
| Unity tự đổi file ProjectSettings nên chúng hiện trong git | Stash lại ("unity auto settings 18-12") và chỉ git add từng file cần, không dùng commit -am |
| Server trong Editor tự đăng ký lên AWS vì có file \~/.mm-server-key, và port 7777 bị kẹt sau lần Play trước | Cất file key đi chỗ khác và khởi động lại Unity |
| Tài khoản test p5 bị lỗi mật khẩu | Bỏ p5, dùng p1, p2, p3, p4, p6, p7 để test |

### Kế hoạch tuần tiếp theo

- Ôn Week 9 bằng bài test tình huống (vì sao SG cần port 7777-7779, vì sao slot trên EC2 này không được ghép nhầm sang EC2 khác, bin packing, vì sao scale in tính theo máy).
- Xử lý các trường hợp đặc biệt khi chạy nhiều slot: một process server hoặc cả EC2 chết giữa trận. Đảm bảo người chơi và matchmaker xử lý được.
- Mở rộng test scale: dùng bot tạo nhiều trận, rồi kiểm tra scale out và scale in với nhiều người chơi hơn 4 tài khoản test.
- Bắt đầu chuyển hạ tầng sang CloudFormation để dựng lại được từ template.
- Cập nhật sơ đồ kiến trúc, sequence diagram và ước tính chi phí theo thiết kế nhiều trận/máy.
- Cùng nhóm merge các branch Unity và phần đăng nhập mới, để client và server cùng một phiên bản.
- Bắt đầu làm demo và báo cáo, dựa trên những gì đã chạy được lúc đó.
