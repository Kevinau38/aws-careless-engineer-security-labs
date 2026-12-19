---
draft : true
title : "Dọn dẹp tài nguyên"
weight : 4
chapter : false
pre : " <b> 6.4  </b> "
---


#### Dọn dẹp tài nguyên

1. S3 → chọn `careless-lab-reports-<suffix>` → **Delete**, gõ tên bucket, rồi chọn **Delete bucket**.
2. Làm lại với `careless-lab-reports-secret-<suffix>`.
3. Policy trong simulator chưa bao giờ được tạo trong IAM. Đóng simulator và chọn **Leave** nếu trình duyệt hỏi.
4. Kiểm tra không còn bucket `careless-lab-*` nào và số lượng IAM policy không thay đổi.

#### Cheat sheet

+ ARN = `arn:partition:service:region:account-id:resource`. ARN của S3 không có Region và account.
+ `*` khớp mọi ký tự, kể cả `-` và `/`. `?` khớp đúng một ký tự.
+ Wildcard theo tiền tố còn bao luôn cả tài nguyên **tương lai** có cùng tiền tố.
+ ARN của bucket (`.../bucket`) và ARN của object (`.../bucket/*`) là hai tài nguyên khác nhau.
+ Kiểm tra mọi thay đổi policy bằng Policy Simulator trước khi đưa vào dùng.

#### Tài liệu tham khảo

+ [IAM identifiers (ARNs)](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html)
+ [IAM JSON policy elements: Resource](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_resource.html)
+ [Policy resources for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html#security_iam_service-with-iam-id-based-policies-resources)
+ [Testing IAM policies with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
