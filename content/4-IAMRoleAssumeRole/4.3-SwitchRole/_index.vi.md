---
draft : true
title : "Switch Role và kiểm tra"
weight : 3
chapter : false
pre : " <b> 4.3  </b> "
---


#### Switch Role

1. Mở menu account (góc trên bên phải) → **Switch role**.
2. **Account ID**: account ID của bạn. **IAM role name**: `careless-lab-reader-role`. **Display name**: `careless-lab-reader`.
3. Chọn **Switch Role**.

![Form Switch Role](/images/4-lab2/04-switch-role-form.png)

#### Kiểm tra temporary credential làm được gì

1. Menu account giờ hiển thị **Currently active as** `careless-lab-reader-role`. Console đang dùng temporary credential từ STS.

![Đang hoạt động dưới role](/images/4-lab2/06-active-as-role.png)

2. Thử việc role không được phép làm: IAM → **Users** → **Create user**, đặt tên `careless-lab-should-fail`, rồi chọn **Create user**.
3. Yêu cầu bị từ chối: `ReadOnlyAccess` không cho phép `iam:CreateUser`. Không có user nào được tạo.

![CreateUser bị từ chối](/images/4-lab2/05-assumed-role-denied.png)

4. Mở menu account → **Switch back**.
