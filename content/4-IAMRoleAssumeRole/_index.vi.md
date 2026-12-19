---
draft : true
title : "Lab 2 – IAM Role và AssumeRole"
weight : 4
chapter : false
pre : " <b> 4.  </b> "
---


#### Lời thú tội

Một bạn trong team cần quyền chỉ đọc trong một buổi chiều. Thay vì nghĩ xem chính xác ai sẽ dùng role, mình tạo role với trusted entity **This account** và bỏ trống **Require MFA**. "Account nhà mình mà, an toàn."

Trust policy đó có nghĩa là: *bất kỳ* user hay role nào trong account có quyền `sts:AssumeRole` lên role này đều có thể trở thành nó, có MFA hay không cũng được. Mọi admin, mọi CI role có `sts:*` rộng, và mọi access key bị lộ có quyền đó giờ có thêm một cánh cửa nữa.

{{% notice tip %}}
**Một quy tắc cần nhớ:** Role có hai ổ khóa. **Trust policy** quyết định *ai được trở thành* role. **Permissions policy** quyết định *role được làm gì*. Ghi rõ principal trong trust policy và thêm điều kiện như MFA.
{{% /notice %}}

#### IAM user và IAM role khác nhau thế nào

| | IAM user | IAM role |
|---|---|---|
| Credential | Password và/hoặc access key dài hạn | Temporary credential từ STS, có hạn dùng |
| Ai dùng | Một người hoặc một workload | Bất kỳ ai **trust policy** cho phép |
| Cách vào | Đăng nhập | `sts:AssumeRole` (console: **Switch Role**) |
| Rủi ro chính | Lộ access key dài hạn | Trust policy tin quá nhiều principal |

#### Trong bài lab này bạn sẽ

| Phần | Nội dung |
|---|---|
| 4.1 | Mắc lỗi: role tin cả account, không cần MFA |
| 4.2 | Sửa trust policy: đúng một principal + MFA |
| 4.3 | Switch Role và kiểm tra temporary credential làm được gì |
| 4.4 | Truy vết bằng CloudTrail, dọn dẹp và kiểm tra lại |

#### Tổng quan lab

| | |
|---|---|
| Thời gian | Khoảng 15 phút |
| Chi phí | Miễn phí. IAM và STS không tính phí |
| Tạo trong lab | IAM role `careless-lab-reader-role` với `ReadOnlyAccess` |
| Không bao giờ tạo | Access key, user, root access key |
