---
title : "Chứng minh blast radius"
weight : 3
chapter : false
pre : " <b> 3.3 </b> "
---


#### Chứng minh blast radius bằng IAM Policy Simulator

Chúng ta không tạo access key để "thử" user này. **IAM Policy Simulator** đánh giá policy của user mà không gọi API thật nào.

1. Trong IAM console, chọn **Policy simulator**.
2. Chọn **Add identity** và chọn `careless-lab-intern`.
3. Chọn **Add actions** và thêm:
   + IAM: `CreateAccessKey`, `AttachUserPolicy`
   + S3: `ListAllMyBuckets`, `DeleteBucket`
4. Chọn **Simulate**.

![Tất cả action đều Allowed](/images/3-lab1/05-sim-before-all-allowed.png)

Tất cả action đều **Allowed**. `CreateAccessKey` cộng với `AttachUserPolicy` là bộ công cụ leo thang đặc quyền hoàn chỉnh: ai giữ credential của user này đều có thể tạo key cho user khác và gắn bất kỳ policy nào họ muốn.
