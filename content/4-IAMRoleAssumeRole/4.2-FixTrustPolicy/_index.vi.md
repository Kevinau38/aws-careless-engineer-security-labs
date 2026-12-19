---
draft : true
title : "Sửa trust policy"
weight : 2
chapter : false
pre : " <b> 4.2  </b> "
---


#### Cách sửa: đúng một principal và có MFA

1. Mở `careless-lab-reader-role` → **Trust relationships** → **Edit trust policy**.
2. Thay bằng policy dưới đây. Dùng ARN của **chính** IAM user của bạn (hoặc role bạn dùng để đăng nhập).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<account-id>:user/<your-user>"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

3. Chọn **Update policy**.

![Trust policy đã sửa](/images/4-lab2/03-trust-policy-fixed.png)

{{% notice note %}}
Principal phải đăng nhập bằng MFA, nếu không thì **Switch Role** ở bước sau sẽ thất bại. Đó chính là mục đích.
{{% /notice %}}
