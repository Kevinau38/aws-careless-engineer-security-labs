---
draft : true
title : "Require SourceIdentity"
weight : 3
chapter : false
pre : " <b> 5.3  </b> "
---


#### The fix: require SourceIdentity in the trust policy

1. `careless-lab-chain-target-role` → **Trust relationships** → **Edit trust policy**.
2. Add the condition. `Null` = `false` means "this key must be present".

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

![Trust policy that requires SourceIdentity](/images/5-lab3/03-target-trust-require-source-identity.png)

3. Choose **Update policy**, then run the **Test** again.

![Without SourceIdentity denied, with SourceIdentity allowed](/images/5-lab3/04-test-fixed-denied-allowed.png)

+ `chain_without_source_identity` → **DENIED**.
+ `chain_with_source_identity` → **ALLOWED**.
