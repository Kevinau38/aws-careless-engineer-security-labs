---
draft : true
title : "Tin cả account"
weight : 1
chapter : false
pre : " <b> 4.1  </b> "
---


#### Mắc lỗi: tin "This account" mà không cần MFA

1. IAM console → **Roles** → **Create role**.
2. **Trusted entity type**: **AWS account** → **This account**.
3. Bỏ trống **Require external ID** và **Require MFA**. Đây là chỗ cẩu thả.

![Trusted entity: This account](/images/4-lab2/01-trust-this-account.png)

4. Chọn **Next**, gắn AWS managed policy `ReadOnlyAccess`, rồi chọn **Next**.
5. **Role name**: `careless-lab-reader-role`. Thêm tag `project` = `careless-lab`.
6. Xem trust policy được sinh ra ở trang review trước khi chọn **Create role**.

![Trust policy tin cả account](/images/4-lab2/02-trust-policy-whole-account.png)

#### Blast radius

+ `"AWS": "<account-id>"` nghĩa là chính account đó, **không** phải "chỉ mình tôi". IAM sẽ cho bất kỳ principal nào trong account assume role nếu quyền của chính principal đó cho phép `sts:AssumeRole` lên role.
+ `"Condition": {}` trống, nên session không có MFA cũng được.
+ Hôm nay role chỉ đọc. Ngày nào đó có người gắn policy mạnh hơn vào role, tất cả những ai đứng sau cánh cửa này đều có quyền đó.
