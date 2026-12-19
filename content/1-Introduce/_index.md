---
title : "Introduction"
weight : 1
chapter : false
pre : " <b> 1. </b> "
---


#### How this series works

Each lab follows the same four steps:

+ **The confession** – what the careless engineer did.
+ **The blast radius** – proof of why it is dangerous.
+ **The fix** – the secure way to do it.
+ **Clean up and verify** – every lab resource is deleted and checked.

| Section | Lab | Topics |
|---|---|---|
| 3 | Lab 1 – Root, IAM Users and Groups | Root account hygiene, IAM users, groups, AdministratorAccess, Policy Simulator |
| 4 | Lab 2 – IAM Roles and AssumeRole (coming soon) | Trust policy, STS, temporary credentials |
| 5 | Lab 3 – Role chaining and Source Identity (coming soon) | Chained sessions, CloudTrail tracing |
| 6 | Lab 4 – ARNs and wildcards (coming soon) | ARN structure, risks of `*` |
| 7 | Lab 5 – Reading policy JSON like a pentester (coming soon) | Privilege escalation paths |
| 8 | Lab 6 – Identity-based, resource-based policies and permissions boundaries (coming soon) | Policy evaluation, S3 |
| 9 | Lab 7 – EC2 IMDSv1 vs IMDSv2 and GuardDuty (coming soon) | Instance metadata, credential theft detection |

#### Safety rules for the "mistakes"

+ Only resources with the `careless-lab-` prefix and the tag `project = careless-lab` are created.
+ No root access keys are ever created. Root-related risks are shown as illustrations only.
+ Access keys are not created unless a lab truly needs them. When they are, they are deleted right after the step and never shown.
+ Nothing is opened to the internet.
+ Each lab ends with a clean up section and a verification step.

#### Cost

+ IAM, STS and the IAM Policy Simulator have no charge.
+ Labs that use EC2 or GuardDuty state their cost at the start of the lab.
