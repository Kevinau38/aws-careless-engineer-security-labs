---
title : "Kiểm tra root account"
weight : 1
chapter : false
pre : " <b> 3.1 </b> "
---


#### Kiểm tra root account

1. Mở **IAM console** → **Dashboard**.
2. Xem mục **Security recommendations**. Bạn cần thấy:
   + **Root user has MFA**
   + **You have MFA** cho IAM identity đang đăng nhập
   + Không có cảnh báo nào về root access key

![IAM dashboard](/images/3-lab1/01-iam-dashboard.png)

{{% notice warning %}}
**Root access key không nằm trong lab này.** Đừng tạo, kể cả "để thử". Nếu account đã có root access key, hãy đăng nhập bằng root và xóa chúng. Phần này chỉ mang tính minh họa.
{{% /notice %}}
