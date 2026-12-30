---
title: "Worklog Tuần 1"
date: 2026-10-21
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1

- Làm quen với các dịch vụ và thao tác AWS cơ bản (EC2, Lambda, RDS, Bedrock, Budgets, giá và support plans).
- Làm quen với môi trường làm việc và văn hoá của First Cloud AI Journey.

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | - Học AWS Free Tier và giá: Free plan và Paid plan, Budgets, các cách mua EC2 <br> - Thực hành: 5 hoạt động Explore AWS (EC2, Lambda, Budget, Bedrock, RDS) | 21/10/2026 | 21/10/2026 | <https://000001.awsstudygroup.com> <br> <https://000007.awsstudygroup.com> |
| 2 | - Học AWS Support Plans và các loại support case <br> - Học Amazon S3 cơ bản | 22/10/2026 | 22/10/2026 | <https://000009.awsstudygroup.com> <br> <https://000057.awsstudygroup.com> |
| 3 | - Học Amazon VPC: subnet, routing, gateway, bảo mật, kết nối hybrid <br> - Thực hành: tạo VPC riêng, chạy EC2 trong public/private subnet, SSH qua jump host | 23/10/2026 | 23/10/2026 | <https://000003.awsstudygroup.com> |

### Kết quả đạt được tuần 1

- Hiểu cách tính giá và quản lý chi phí trên AWS:
  - Free plan và Paid plan (credit, giới hạn 6 tháng, giới hạn chi tiêu)
  - Các cách mua EC2: On-Demand, Reserved Instances, Spot, Dedicated Hosts, Savings Plans
  - Các loại AWS Budgets (Cost, Usage, RI, Savings Plans), utilization và coverage
  - Những thứ hay "đốt" credit: NAT Gateway, public IPv4, RDS, EC2 quên tắt
- Hoàn thành 5 hoạt động Explore AWS:
  - Chạy và terminate một EC2 instance
  - Tạo, deploy và test một Lambda function (web form)
  - Tạo Cost Budget có cảnh báo qua email
  - Chat với một mô hình AI trong Amazon Bedrock Playground
  - Tạo database RDS (Express configuration)
- Mở rộng bài Lambda thành một ứng dụng serverless nhỏ:
  - Lưu dữ liệu form vào DynamoDB bằng AWS SDK v3
  - Cấp quyền bằng IAM Role và inline policy theo least privilege
  - Tìm lỗi bằng CloudWatch Logs (lỗi cú pháp, ES Module, sai Region)
- Học các gói AWS Support (Basic, Business Support+, Enterprise, Unified Operations) và 3 loại support case (Account &amp; Billing, Service Limit Increase, Technical); mở một case thật và làm xác minh tài khoản với AWS Support.
- Hiểu các khái niệm chính của IAM:
  - Root user, IAM User, Group, Policy, Role
  - Cách làm tốt: least privilege, MFA, dùng role thay cho access key
- Hiểu Amazon S3 cơ bản: bucket, object, key, storage class; so sánh S3 với EC2, S3 với DynamoDB, CloudFront (cache) với Cross-Region Replication (copy).
- Tạo VPC riêng và kết nối tới EC2:
  - Tạo VPC, public/private subnet, Internet Gateway, Route Table, Security Group, Flow Logs
  - Chạy EC2 trong public subnet và private subnet
  - SSH vào EC2 public rồi dùng nó làm jump host để vào EC2 private
  - Hiểu Security Group (stateful) và NACL (stateless), NAT Gateway, VPC Endpoint, VPN, Peering, Transit Gateway
- Có thói quen an toàn và tiết kiệm: kiểm tra Region trước khi tạo tài nguyên, giữ kỹ file private key, tắt/xoá tài nguyên sau mỗi lab.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Đăng ký tài khoản AWS cá nhân bị lỗi ở bước xác minh số điện thoại (Error 83740); tài khoản bị tạm khoá để kiểm tra | Liên hệ AWS Support, gửi giấy tờ tuỳ thân và sao kê ngân hàng (nén dưới 4 MB); dùng tài khoản phụ để học tiếp trong lúc chờ |
| Lambda lỗi liên tục: thừa dấu ngoặc, thiếu tham số event, không dùng được require trong ES module | Đọc stack trace trong CloudWatch Logs, sửa từng lỗi, chuyển code sang AWS SDK v3 |
| Lambda không tìm thấy bảng DynamoDB (ResourceNotFoundException) | Bảng nằm ở us-east-1 còn Lambda ở ap-southeast-2 → tạo lại bảng cùng Region, xoá bảng cũ |
| Không tìm thấy User groups trong IAM | Tài khoản Free plan (kiểu đăng ký mới) khoá tính năng này → học Group qua lý thuyết, thực hành với Role và Policy |
| SSH vào EC2 bị từ chối (UNPROTECTED PRIVATE KEY FILE) | Giới hạn quyền của file .pem bằng icacls (giống chmod 400 trên Windows) |
| Lỗi khi gõ lệnh: gõ nguyên chữ &lt;placeholder&gt;, chạy lệnh nhầm máy, dùng private IP từ máy cá nhân | Học cách đọc dấu nhắc lệnh để biết đang ở máy nào; private IP chỉ dùng được trong VPC |

### Kế hoạch tuần tiếp theo

- Ôn Week 1 bằng bài test tình huống, tập trung vào điểm yếu:
  - IAM Role cho dịch vụ (Lambda, EC2)
  - Security Group tham chiếu Security Group khác
  - Giới hạn chi phí Lambda bằng Reserved concurrency
  - Thiết kế chịu lỗi Multi-AZ (Load Balancer, NAT mỗi AZ, RDS Multi-AZ)
- Làm xong lab VPC: NAT Gateway, Reachability Analyzer, Session Manager, Site-to-Site VPN
- Học sâu về EC2: instance type, AMI, EBS, Elastic IP
- Thực hành IAM Role cho EC2
