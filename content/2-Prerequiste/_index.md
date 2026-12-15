---
title : "Preparation"
weight : 2
chapter : false
pre : " <b> 2. </b> "
---


#### What you need

+ An AWS account you can use for labs. **Do not use a production account.**
+ An IAM identity with administrator permissions and **MFA enabled**. Do not do any lab as the root user.
+ The Region **Asia Pacific (Singapore) ap-southeast-1** for regional services. IAM is a global service.

#### Naming and tagging

| Item | Convention |
|---|---|
| Resource name prefix | `careless-lab-` |
| Tag | `project = careless-lab` |

The prefix and the tag make it easy to find every lab resource during clean up, and to make sure you never touch resources that already exist in the account.
