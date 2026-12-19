---
draft : true
title : "Bắt buộc SourceIdentity"
weight : 3
chapter : false
pre : " <b> 5.3  </b> "
---


#### Cách sửa: bắt buộc SourceIdentity trong trust policy

1. `careless-lab-chain-target-role` → **Trust relationships** → **Edit trust policy**.
2. Thêm condition. `Null` = `false` nghĩa là "key này bắt buộc phải có".

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowLambdaRoleToChainOnlyWithSourceIdentity",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<account-id>:role/careless-lab-chain-lambda-role"
      },
      "Action": ["sts:AssumeRole", "sts:SetSourceIdentity"],
      "Condition": {
        "Null": {
          "sts:SourceIdentity": "false"
        }
      }
    }
  ]
}
```

![Trust policy bắt buộc SourceIdentity](/images/5-lab3/03-target-trust-require-source-identity.png)

3. Chọn **Update policy**, rồi chạy lại **Test**.

![Không có SourceIdentity bị từ chối, có SourceIdentity được phép](/images/5-lab3/04-test-fixed-denied-allowed.png)

+ `chain_without_source_identity` → **DENIED**.
+ `chain_with_source_identity` → **ALLOWED**.
