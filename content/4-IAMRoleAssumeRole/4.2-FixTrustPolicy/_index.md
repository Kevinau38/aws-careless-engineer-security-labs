---
draft : true
title : "Fix the trust policy"
weight : 2
chapter : false
pre : " <b> 4.2  </b> "
---


#### The fix: one exact principal and MFA

1. Open `careless-lab-reader-role` → **Trust relationships** → **Edit trust policy**.
2. Replace the policy with the one below. Use the ARN of **your own** IAM user (or the role you sign in with).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<account-id>:user/<your-user>"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

3. Choose **Update policy**.

![Fixed trust policy](/images/4-lab2/03-trust-policy-fixed.png)

{{% notice note %}}
The principal must sign in with MFA, otherwise **Switch Role** in the next step fails. That is the point.
{{% /notice %}}
