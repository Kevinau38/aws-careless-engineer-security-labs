---
title : "Giới thiệu"
weight : 1
chapter : false
pre : " <b> 1. </b> "
---


#### Cách series vận hành

Mỗi bài lab có cùng bốn bước:

+ **Lời thú tội** – kỹ sư cẩu thả đã làm gì.
+ **Blast radius** – chứng minh vì sao nó nguy hiểm.
+ **Cách sửa** – làm sao cho đúng và an toàn.
+ **Dọn dẹp và kiểm tra** – mọi tài nguyên lab đều được xóa và kiểm tra lại.

| Phần | Lab | Nội dung |
|---|---|---|
| 3 | Lab 1 – Root, IAM User và Group | Bảo vệ root account, IAM user, group, AdministratorAccess, Policy Simulator |
| 4 | Lab 2 – IAM Role và AssumeRole (sắp ra mắt) | Trust policy, STS, temporary credentials |
| 5 | Lab 3 – Role chaining và Source Identity (sắp ra mắt) | Chained session, truy vết bằng CloudTrail |
| 6 | Lab 4 – ARN và wildcard (sắp ra mắt) | Cấu trúc ARN, rủi ro của `*` |
| 7 | Lab 5 – Đọc policy JSON như một pentester (sắp ra mắt) | Các đường leo thang đặc quyền |
| 8 | Lab 6 – Identity-based, resource-based policy và permissions boundary (sắp ra mắt) | Policy evaluation, S3 |
| 9 | Lab 7 – EC2 IMDSv1 và IMDSv2, GuardDuty (sắp ra mắt) | Instance metadata, phát hiện đánh cắp credential |

#### Quy tắc an toàn cho các "lỗi"

+ Chỉ tạo tài nguyên có tiền tố `careless-lab-` và tag `project = careless-lab`.
+ Không bao giờ tạo root access key. Rủi ro liên quan đến root chỉ được minh họa.
+ Không tạo access key trừ khi lab thật sự cần. Nếu có, key được xóa ngay sau bước đó và không bao giờ hiển thị.
+ Không mở gì ra internet.
+ Mỗi bài lab kết thúc bằng phần dọn dẹp và bước kiểm tra lại.

#### Chi phí

+ IAM, STS và IAM Policy Simulator không tính phí.
+ Các lab dùng EC2 hoặc GuardDuty sẽ ghi rõ chi phí ở đầu bài.
