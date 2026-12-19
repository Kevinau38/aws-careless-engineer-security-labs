---
draft : true
title : "Truy vết và dọn dẹp"
weight : 4
chapter : false
pre : " <b> 4.4  </b> "
---


#### Truy vết bằng CloudTrail

1. CloudTrail → **Event history** (Region **us-east-1**, nơi ghi nhận event của IAM).
2. **Lookup attributes**: **Resource name** = `careless-lab-reader-role`. Bạn sẽ thấy `CreateRole`, `AttachRolePolicy` và `UpdateAssumeRolePolicy`. Event cuối chính là lần sửa trust policy.

![Lịch sử role trong CloudTrail](/images/4-lab2/07-cloudtrail-role-history.png)

3. Đổi lookup thành **Event name** = `SwitchRole`. Mỗi lần switch trên console đều được `signin.amazonaws.com` ghi lại.

![Event SwitchRole](/images/4-lab2/08-cloudtrail-switchrole.png)

#### Dọn dẹp tài nguyên

1. IAM console → **Roles** → `careless-lab-reader-role` → **Delete**, gõ `delete`, rồi chọn **Delete**.
2. Nếu muốn, xóa mục `careless-lab-reader` khỏi **Role history** trong menu account.
3. Kiểm tra danh sách role không còn role `careless-lab-*` nào.

#### Cheat sheet

+ Role = **trust policy** (ai được trở thành) + **permissions policy** (được làm gì).
+ `"AWS": "<account-id>"` tin mọi principal trong account có quyền `sts:AssumeRole`, không chỉ riêng bạn.
+ Ghi rõ principal và thêm `aws:MultiFactorAuthPresent` cho truy cập của con người.
+ Credential của role là tạm thời. Ưu tiên role thay cho access key dài hạn.
+ Thay đổi trust policy hiện thành `UpdateAssumeRolePolicy` trong CloudTrail. Hãy đặt cảnh báo cho nó.

#### Tài liệu tham khảo

+ [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
+ [Switch to an IAM role (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html)
+ [Configuring MFA-protected API access](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_configure-api-require.html)
+ [AWS JSON policy elements: Principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html)
