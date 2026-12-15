---
title : "Simulate lại"
weight : 5
chapter : false
pre : " <b> 3.5 </b> "
---


#### Simulate lại

1. Mở **Policy simulator**, thêm identity `careless-lab-intern` và đúng bốn action như trước.
2. Chọn **Simulate**.

![Kết quả sau khi sửa](/images/3-lab1/09-sim-after-denied.png)

| Action | Trước | Sau |
|---|---|---|
| `iam:CreateAccessKey` | Allowed | Denied (implicit deny) |
| `iam:AttachUserPolicy` | Allowed | Denied (implicit deny) |
| `s3:ListAllMyBuckets` | Allowed | Allowed |
| `s3:DeleteBucket` | Allowed | Denied (implicit deny) |

![Trước và sau](/images/3-lab1/00-before-after.png)
