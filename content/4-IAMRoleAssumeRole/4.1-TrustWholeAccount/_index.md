---
draft : true
title : "Trust the whole account"
weight : 1
chapter : false
pre : " <b> 4.1  </b> "
---


#### The mistake: trust "This account" without MFA

1. IAM console → **Roles** → **Create role**.
2. **Trusted entity type**: **AWS account** → **This account**.
3. Leave **Require external ID** and **Require MFA** cleared. This is the careless part.

![Trusted entity: This account](/images/4-lab2/01-trust-this-account.png)

4. Choose **Next**, attach the AWS managed policy `ReadOnlyAccess`, then choose **Next**.
5. **Role name**: `careless-lab-reader-role`. Add the tag `project` = `careless-lab`.
6. Look at the generated trust policy on the review page before you choose **Create role**.

![Trust policy that trusts the whole account](/images/4-lab2/02-trust-policy-whole-account.png)

#### The blast radius

+ `"AWS": "<account-id>"` means the account itself. It does **not** mean "only me". IAM then lets any principal in the account assume the role if its own permissions allow `sts:AssumeRole` on it.
+ `"Condition": {}` is empty, so a session without MFA is fine too.
+ Today the role is read-only. The day someone attaches a stronger policy to it, everyone behind this door gets that power.
