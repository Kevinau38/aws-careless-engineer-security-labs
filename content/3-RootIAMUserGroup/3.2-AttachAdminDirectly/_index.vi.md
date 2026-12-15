---
title : "Gắn AdministratorAccess trực tiếp"
weight : 2
chapter : false
pre : " <b> 3.2 </b> "
---


#### Lỗi: gắn AdministratorAccess thẳng vào user

1. Trong IAM console, chọn **Users** → **Create user**.
2. **User name**: `careless-lab-intern`. Không tick **Provide user access to the AWS Management Console**. Lab này không cần password.
3. Chọn **Next**.

![Create user](/images/3-lab1/02-create-user.png)

4. Ở bước **Set permissions**, kỹ sư cẩu thả bỏ qua lựa chọn được khuyến nghị là **Add user to group** và chọn **Attach policies directly**.
5. Tìm `AdministratorAccess`, chọn nó, rồi chọn **Next**.

![Attach AdministratorAccess directly](/images/3-lab1/03-attach-admin-directly.png)

{{% notice note %}}
Chính console cũng khuyến nghị gắn policy vào group thay vì vào user.
{{% /notice %}}

6. Thêm tag `project` = `careless-lab`.
7. Chọn **Create user**.

![Review and create](/images/3-lab1/04-review-admin-user.png)
