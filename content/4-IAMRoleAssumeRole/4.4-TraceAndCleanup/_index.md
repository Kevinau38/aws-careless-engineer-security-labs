---
draft : true
title : "Trace and clean up"
weight : 4
chapter : false
pre : " <b> 4.4  </b> "
---


#### Trace it in CloudTrail

1. CloudTrail → **Event history** (Region **us-east-1**, where IAM events are recorded).
2. **Lookup attributes**: **Resource name** = `careless-lab-reader-role`. You can see `CreateRole`, `AttachRolePolicy` and `UpdateAssumeRolePolicy`. The last one is the trust policy fix.

![Role history in CloudTrail](/images/4-lab2/07-cloudtrail-role-history.png)

3. Change the lookup to **Event name** = `SwitchRole`. Each console switch is recorded by `signin.amazonaws.com`.

![SwitchRole events](/images/4-lab2/08-cloudtrail-switchrole.png)

#### Clean up resources

1. IAM console → **Roles** → `careless-lab-reader-role` → **Delete**, type `delete`, then choose **Delete**.
2. Remove the `careless-lab-reader` entry from **Role history** in the account menu if you want.
3. Verify that the role list no longer contains any `careless-lab-*` role.

#### Cheat sheet

+ A role = **trust policy** (who can become it) + **permissions policy** (what it can do).
+ `"AWS": "<account-id>"` trusts every principal in the account that has `sts:AssumeRole` permission, not only you.
+ Name exact principals and add `aws:MultiFactorAuthPresent` for human access.
+ Role credentials are temporary. Prefer roles over long-term access keys.
+ Trust policy changes show up as `UpdateAssumeRolePolicy` in CloudTrail. Alert on them.

#### References

+ [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
+ [Switch to an IAM role (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html)
+ [Configuring MFA-protected API access](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_configure-api-require.html)
+ [AWS JSON policy elements: Principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html)
