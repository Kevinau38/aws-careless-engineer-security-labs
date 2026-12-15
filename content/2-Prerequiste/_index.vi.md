---
title : "Chuẩn bị"
weight : 2
chapter : false
pre : " <b> 2. </b> "
---


#### Bạn cần có

+ Một AWS account dùng cho lab. **Không dùng account production.**
+ Một IAM identity có quyền administrator và **đã bật MFA**. Không làm bất kỳ lab nào bằng root user.
+ Region **Asia Pacific (Singapore) ap-southeast-1** cho các dịch vụ theo region. IAM là dịch vụ global.

#### Quy ước đặt tên và gắn tag

| Mục | Quy ước |
|---|---|
| Tiền tố tên tài nguyên | `careless-lab-` |
| Tag | `project = careless-lab` |

Tiền tố và tag giúp dễ tìm mọi tài nguyên lab khi dọn dẹp, và đảm bảo bạn không bao giờ đụng vào tài nguyên đã có sẵn trong account.
