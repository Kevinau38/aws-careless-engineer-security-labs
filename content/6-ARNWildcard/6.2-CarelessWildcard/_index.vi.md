---
draft : true
title : "Wildcard cẩu thả"
weight : 2
chapter : false
pre : " <b> 6.2  </b> "
---


#### Mắc lỗi: wildcard theo tiền tố

1. IAM console → **Policy simulator** → chọn chế độ **Custom**. Custom policy ở đây chỉ dùng để mô phỏng và **không** được tạo trong IAM.
2. **Add policy**, đặt tên `careless-wildcard-reports`, rồi dán:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReportsCareless",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::careless-lab-reports*"
    }
  ]
}
```

![Policy wildcard cẩu thả](/images/6-lab4/01-careless-wildcard-policy.png)

3. **Save** → **Back to simulator** → **Add actions** → **S3** → `GetObject`.
4. Sửa resource: **Specific** → type **object** → `arn:aws:s3:::careless-lab-reports-<suffix>/q4-report.csv`. Chọn **Simulate**. Kết quả: **Allowed**, đúng như mong muốn.

![Bucket reports được phép](/images/6-lab4/02-careless-reports-allowed.png)

#### Blast radius

5. Đổi resource thành `arn:aws:s3:::careless-lab-reports-secret-<suffix>/payroll-2026.csv` rồi simulate lại.

![Bucket secret cũng được phép](/images/6-lab4/03-careless-secret-allowed.png)

Bucket secret cũng **Allowed**. `careless-lab-reports*` khớp luôn cả `careless-lab-reports-secret-<suffix>/payroll-2026.csv`.
