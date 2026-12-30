---
title: "Worklog Tuần 3"
date: 2026-11-02
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

- Dọn lại tài liệu project và các link cho nhóm.
- Chuẩn bị project Unity và repo GitHub để làm việc nhóm.
- Tiếp tục lab 000003 (Amazon VPC và Site-to-Site VPN).

### Các công việc cần triển khai trong tuần này

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Dời lịch project để Week 2 bắt đầu từ 02/11 <br> - Lập danh sách dịch vụ AWS của project, mỗi dịch vụ kèm link Cloud Journey <br> - Kiểm tra trang Cloud Journey nào mở được trên tên miền mới (tới 000045 mở được, từ 000046 bị chặn) | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsfcaj.com> |
| 8 | - Đổi toàn bộ link Cloud Journey trong Project Doc sang tên miền mới bằng Google Apps Script (60 link, 42 trang), kiểm tra bản xuất PDF <br> - Lên kế hoạch project Unity 2D mới và cấu trúc repo (unity/, lambda/, bot/, infra/, docs/), quy tắc .gitignore <br> - Thử kết nối GitHub MCP server, học cách dùng fine-grained Personal Access Token <br> - Quay lại lab 000003, kiểm tra VPC dashboard (Sydney, không có NAT Gateway, Elastic IP hay máy đang chạy) | 03/11/2026 | 03/11/2026 | <https://000003.awsfcaj.com> |

### Kết quả đạt được tuần 3

- Cập nhật Project Doc: lịch mới và 60 link Cloud Journey đã chuyển sang tên miền mới bằng Apps Script. Không còn link cũ.
- Lên kế hoạch project Unity 2D gọn gàng và cấu trúc repo cho nhóm.
- Học cách dùng Unity + Git cho nhóm: .gitignore, .gitattributes, Force Text, Visible Meta Files, quy trình branch và PR.
- Học được: EC2 đã stop khi bật lại sẽ có public IP mới (nếu không có Elastic IP). Private IP giữ nguyên.
- Học được chi phí NAT Gateway (khoảng $0.06/giờ cộng Elastic IP) và phải xoá ngay sau lab.
- Học được khác biệt giữa opt-in Region và Region mặc định.

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Quên push project Unity cũ lên GitHub nên bị mất | Tạo project Unity 2D mới và push lên GitHub từ ngày đầu |
| Không nhớ lần trước đã tắt những gì trong lab | Ghi chú việc dọn dẹp sau mỗi buổi lab |
| GitHub MCP server bị lỗi ("does not support dynamic client registration") | Dùng fine-grained Personal Access Token |
| VPC dashboard báo "Unsupported" ở các Region khác Sydney | Tạm giữ lab ở Sydney, kiểm tra quyền dùng Region sau |
| Chưa xong lab 000003 (dừng ở 4.2, trước phần NAT Gateway) | Làm tiếp tuần sau, dọn NAT Gateway và Elastic IP ngay trong buổi đó |

### Kế hoạch tuần tiếp theo

- Ôn Week 3 bằng bài test tình huống (public IP sau khi stop/start, chi phí NAT Gateway, opt-in Region, VPC cơ bản).
- Tạo VPC + Security Group và chạy 1 game server trên 1 EC2.
- Tạo AWS Budget.
- Tiếp tục lab 000003 từ bước 4.2.
