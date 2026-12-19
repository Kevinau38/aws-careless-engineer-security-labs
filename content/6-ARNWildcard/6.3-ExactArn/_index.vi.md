---
draft : true
title : "Sửa bằng ARN chính xác"
weight : 3
chapter : false
pre : " <b> 6.3  </b> "
---


#### Cách sửa: chỉ đúng một bucket và object bên trong

1. Mở `careless-wildcard-reports` trong simulator và thay resource:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReportsExact",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::careless-lab-reports-<suffix>/*"
    }
  ]
}
```

![Policy dùng ARN chính xác](/images/6-lab4/04-fixed-exact-arn-policy.png)

2. **Save** → **Back to simulator** → **Simulate** lại với object trong bucket secret.

![Bucket secret bị từ chối](/images/6-lab4/05-fixed-secret-denied.png)

Kết quả là **Denied**: *Implicit deny due to no statement(s) matching*. Bucket reports vẫn được phép.
