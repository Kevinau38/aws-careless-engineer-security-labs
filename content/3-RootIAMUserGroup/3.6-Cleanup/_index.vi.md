---
title : "Dọn dẹp tài nguyên"
weight : 6
chapter : false
pre : " <b> 3.6 </b> "
---


#### Dọn dẹp tài nguyên

1. IAM console → **Users** → `careless-lab-intern` → **Delete**, gõ `confirm`, rồi chọn **Delete user**.
2. IAM console → **User groups** → `careless-lab-readonly` → **Delete**, gõ tên group, rồi chọn **Delete**.
3. Kiểm tra danh sách user và group không còn tài nguyên `careless-lab-*` nào.

![Group đã bị xóa](/images/3-lab1/10-cleanup-groups.png)

#### Cheat sheet

+ Root: bật MFA, **không có access key**, chỉ dùng cho tác vụ bắt buộc phải dùng root.
+ Mỗi người đăng nhập bằng identity riêng và có MFA. Ưu tiên IAM Identity Center hoặc role thay cho access key dài hạn của IAM user.
+ Gắn quyền vào **group**, không gắn vào user.
+ Bắt đầu từ quyền nhỏ nhất mà công việc cần.
+ Quyền được cộng dồn. Group bị giới hạn không hủy được policy admin gắn trực tiếp.
+ Kiểm tra quyền bằng **Policy Simulator** trước khi giao credential.

#### Tài liệu tham khảo

+ [Root user best practices for your AWS account](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
+ [Tasks that require root user credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html#root-user-tasks)
+ [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
+ [Testing IAM policies with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
