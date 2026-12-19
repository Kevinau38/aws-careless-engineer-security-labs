---
title : "Lab 1 – Root, IAM User và Group"
weight : 3
chapter : false
pre : " <b> 3. </b> "
---


#### Lời thú tội

Team có một bạn intern mới vào. Bạn ấy cần "xem qua account", nên mình tạo một IAM user rồi gắn thẳng **AdministratorAccess**. Mất 30 giây là xong, chạy ngon.

Nhưng như vậy bạn intern có thể tạo access key, gắn bất kỳ policy nào cho bất kỳ ai, và xóa mọi S3 bucket trong account. Nếu credential đó bị lộ, kẻ tấn công cũng có đúng chừng đó quyền.

Phiên bản tệ hơn nữa của lỗi này là dùng **root user** để làm việc hằng ngày, hoặc tạo **root access key** "để chạy script cho nhanh".

{{% notice tip %}}
**Một quy tắc cần nhớ:** Root chỉ dùng cho vài tác vụ cấp account. Con người dùng IAM identity, quyền gắn vào **group**, và mỗi group chỉ có **đúng những gì công việc cần**.
{{% /notice %}}

#### Root, IAM user và group khác nhau thế nào

| Identity | Là gì | IAM policy có giới hạn được không? | Dùng khi nào |
|---|---|---|---|
| Root user | Email dùng để tạo account | Không. IAM policy không giới hạn được root. Chỉ SCP trong AWS Organizations mới giới hạn được root user của member account | Chỉ những tác vụ bắt buộc phải dùng root |
| IAM user | Identity dài hạn, có password và/hoặc access key | Có | Người hoặc workload thật sự cần credential dài hạn. Nên ưu tiên IAM Identity Center hoặc role |
| IAM group | Tập hợp các IAM user | Group giữ policy. Group không đăng nhập được | Gom quyền theo chức năng công việc |

#### Trong bài lab này bạn sẽ

| Phần | Nội dung |
|---|---|
| 3.1 | Kiểm tra root account |
| 3.2 | Mắc lỗi: gắn AdministratorAccess thẳng vào user |
| 3.3 | Chứng minh blast radius bằng IAM Policy Simulator |
| 3.4 | Sửa bằng group có quyền tối thiểu |
| 3.5 | Simulate lại |
| 3.6 | Dọn dẹp và kiểm tra lại |

#### Tổng quan lab

| | |
|---|---|
| Thời gian | Khoảng 15 phút |
| Chi phí | Miễn phí. IAM không tính phí |
| Tạo trong lab | IAM user `careless-lab-intern`, IAM group `careless-lab-readonly` |
| Không bao giờ tạo | Access key, console password, root access key |
