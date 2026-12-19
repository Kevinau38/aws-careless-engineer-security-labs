---
draft : true
title : "Truy vết và dọn dẹp"
weight : 4
chapter : false
pre : " <b> 5.4  </b> "
---


#### Tìm SourceIdentity trong CloudTrail

1. CloudTrail (Region **ap-southeast-1**) → **Event history** → **User name** = `careless-lab-chain-fn`. Event có thể mất vài phút mới hiện.
2. Các event `AssumeRole` có resource name là các bước nhảy thành công. Event không có resource là lần gọi bị từ chối.

![Các event của chuỗi](/images/5-lab3/05-cloudtrail-chain-events.png)

3. Mở event `AssumeRole` thành công. `requestParameters.sourceIdentity` mang giá trị do người gọi đầu tiên đặt.

![sourceIdentity trong event record](/images/5-lab3/06-cloudtrail-sourceidentity.png)

{{% notice warning %}}
Event record đầy đủ còn chứa `responseElements.credentials`. Đừng bao giờ dán nguyên event record vào blog, ticket hay chat.
{{% /notice %}}

#### Dọn dẹp tài nguyên

1. Lambda → `careless-lab-chain-fn` → **Actions** → **Delete function**, gõ `confirm`.
2. CloudWatch → **Log groups** → `/aws/lambda/careless-lab-chain-fn` → **Actions** → **Delete log group**.
3. IAM → **Roles** → chọn `careless-lab-chain-lambda-role` và `careless-lab-chain-target-role` → **Delete**, gõ `delete`. Inline policy bị xóa cùng role.
4. Kiểm tra không còn function, log group hay role `careless-lab-*` nào.

#### Cheat sheet

+ Role chaining = dùng credential của role để assume role khác. Session bị chain kéo dài tối đa 1 giờ.
+ `RoleSessionName` do người gọi chọn ở mỗi bước. Đừng dựa vào nó để truy trách nhiệm.
+ `SourceIdentity` được đặt một lần và mang theo suốt chuỗi. Trust policy cần `sts:SetSourceIdentity`.
+ Bắt buộc nó bằng `"Null": {"sts:SourceIdentity": "false"}` trên các role nhạy cảm.
+ Event record của CloudTrail có chứa temporary credential. Chỉ chia sẻ những field cần thiết.

#### Tài liệu tham khảo

+ [Monitor and control actions taken with assumed roles (SourceIdentity)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_monitor.html)
+ [Role chaining](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#iam-term-role-chaining)
+ [AWS STS condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html#ck_sourceidentity)
