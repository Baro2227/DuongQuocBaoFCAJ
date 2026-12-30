---
title: "Worklog Tuần 11"
date: 2026-12-28
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

- Hiểu quy định nộp bài và barem chấm mới.
- Ước tính chi phí project bằng AWS Pricing Calculator.
- Dừng thêm tính năng và sửa mọi tài liệu cho khớp hệ thống đang chạy.
- Viết proposal bằng tiếng Anh và tiếng Việt.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 34 | - Đọc hướng dẫn nộp bài FCAJ, barem chấm mới và quy định nội dung báo cáo <br> - Lập bảng theo dõi proposal: phải nộp gì, còn thiếu gì, checklist cuối <br> - Liệt kê ảnh chụp AWS Console cần có | 28/12/2026 | 28/12/2026 | <https://hcm-rules.awsfcaj.com/instructions/fcaj-submission> <br> <https://hcm-rules.awsfcaj.com/scoring/workshop> |
| 35 | - Ước tính chi phí bằng AWS Pricing Calculator cho 3 trường hợp (demo, nhỏ, đông) <br> - Dùng số đo thật của project: thời gian chạy Lambda, dữ liệu WebSocket mỗi trận, dung lượng bản web <br> - Tính chi phí mỗi trận và viết ghi chú tối ưu chi phí | 29/12/2026 | 29/12/2026 | <https://docs.aws.amazon.com/pricing-calculator/latest/userguide/what-is-pricing-calculator.html> |
| 36 | - Quyết định dừng thêm tính năng, đưa CloudFormation và bot load test vào hướng phát triển <br> - Cập nhật tài liệu project, runbook và sequence diagram theo 3 trận mỗi EC2 <br> - Xem lại sơ đồ kiến trúc và liệt kê chỗ cần sửa <br> - Kiểm tra phần đăng nhập trên web đang chạy đúng phiên bản của branch master <br> - Viết proposal đầy đủ (tiếng Anh và tiếng Việt) từ bản nháp của nhóm | 30/12/2026 | 30/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |

### Kết quả đạt được tuần 11

- Hiểu cách nộp: nhóm nộp một file .md và một sơ đồ .xml, chỉ một lần. Mỗi thành viên còn nộp báo cáo cá nhân.
- Hoàn thành ước tính chi phí (Singapore, On-Demand):
  - Demo: $34.11/tháng.
  - Nhỏ: $67.48/tháng.
  - Đông: $127.82/tháng.
- Viết xong bản nháp đầy đủ của proposal bằng tiếng Anh và tiếng Việt: vấn đề, giải pháp, luồng hoạt động, dịch vụ AWS, chi phí và thông tin bổ sung.
- Tài liệu project, runbook và sequence diagram đã khớp với hệ thống đang chạy.
- Học được: cách nhóm dịch vụ trong Pricing Calculator, cách giải thích thiết kế theo các trụ cột Well-Architected, và dịch vụ global như CloudFront, IAM phải nằm ngoài khung Region trên sơ đồ.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Không đủ thời gian làm CloudFormation và bot load test trước hạn | Dừng thêm tính năng và ghi hai việc này vào hướng phát triển |
| Tài liệu cũ vẫn ghi 1 trận mỗi EC2 | Cập nhật toàn bộ tài liệu thành 3 trận mỗi EC2 |
| Bản nháp của nhóm có vài ý sai, ví dụ scale bằng CloudWatch alarm | Đối chiếu bản nháp với hệ thống đang chạy và sửa lại |
| Sơ đồ kiến trúc để dịch vụ global bên trong khung Region | Lập danh sách chỗ cần sửa trước khi xuất file .xml |
| Chỉ được nộp một lần | Làm checklist để kiểm tra mọi thứ trước khi nộp |

### Kế hoạch tuần tiếp theo

- Ôn Week 11 bằng bài test tình huống (Pricing Calculator, các trụ cột Well-Architected, dịch vụ global và dịch vụ theo Region, chi phí mỗi trận).
- Hoàn thành báo cáo workshop, demo và bài nộp cuối.
- Dọn tài nguyên AWS khi không còn cần demo trực tiếp.
- Tiếp tục học thi chứng chỉ AWS Certified Cloud Practitioner.
- Cải tiến project sau này: infrastructure as code, load test và bảo mật mạnh hơn.
