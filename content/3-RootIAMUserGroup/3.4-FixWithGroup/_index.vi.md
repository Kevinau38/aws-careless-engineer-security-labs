---
title : "Sửa bằng group"
weight : 4
chapter : false
pre : " <b> 3.4 </b> "
---


#### Cách sửa: group chỉ có đúng quyền cần thiết

Intern chỉ cần xem. Đó là **ReadOnlyAccess**.

1. Trong IAM console, chọn **User groups** → **Create group**.
2. **User group name**: `careless-lab-readonly`.
3. Ở **Add users to the group**, chọn `careless-lab-intern`.
4. Ở **Attach permissions policies**, đặt **Filter by Type** là **AWS managed - job function**, tìm `ReadOnlyAccess` và chọn nó.
5. Chọn **Create user group**.

![Create group](/images/3-lab1/06-create-group-readonly.png)

6. Mở user `careless-lab-intern` → tab **Permissions**. User đang có **hai** policy: `AdministratorAccess` gắn trực tiếp và `ReadOnlyAccess` từ group.

![Policy trực tiếp và policy từ group](/images/3-lab1/07-direct-plus-group.png)

{{% notice warning %}}
Quyền IAM là hợp của tất cả các câu lệnh Allow, trừ đi các Deny tường minh. Thêm một group chặt hơn **không** lấy đi quyền admin. Bạn phải tự gỡ policy gắn trực tiếp.
{{% /notice %}}

7. Chọn `AdministratorAccess` (Attached via **Directly**) → **Remove** → **Remove policy**.

![Chỉ còn ReadOnlyAccess](/images/3-lab1/08-after-fix-group-only.png)
