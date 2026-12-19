---
draft : true
title : "Lab 2 – IAM Roles and AssumeRole"
weight : 4
chapter : false
pre : " <b> 4.  </b> "
---


#### The confession

A teammate needed read-only access for an afternoon. Instead of thinking about who exactly should use the role, I created it with the trusted entity **This account** and left **Require MFA** unchecked. "It is our own account, so it is safe."

That trust policy says: *any* user or role in this account whose permissions allow `sts:AssumeRole` on this role can become it, with or without MFA. Every admin, every CI role with broad `sts:*`, and every leaked access key with those permissions now has a second door.

{{% notice tip %}}
**One rule to remember:** A role has two locks. The **trust policy** decides *who can become* the role. The **permissions policy** decides *what the role can do*. Name exact principals in the trust policy and add conditions such as MFA.
{{% /notice %}}

#### IAM user vs IAM role

| | IAM user | IAM role |
|---|---|---|
| Credentials | Long-term password and/or access keys | Temporary credentials from STS, they expire |
| Who uses it | One person or workload | Anyone the **trust policy** allows |
| How you get in | Sign in | `sts:AssumeRole` (console: **Switch Role**) |
| Main risk | Leaked long-term keys | A trust policy that trusts too many principals |

#### In this lab you will

| Section | What you do |
|---|---|
| 4.1 | Make the mistake: a role that trusts the whole account, no MFA |
| 4.2 | Fix the trust policy: one exact principal + MFA |
| 4.3 | Switch Role and check what the temporary credentials can do |
| 4.4 | Trace it in CloudTrail, clean up and verify |

#### Lab overview

| | |
|---|---|
| Time | About 15 minutes |
| Cost | Free. IAM and STS have no charge |
| Created in this lab | IAM role `careless-lab-reader-role` with `ReadOnlyAccess` |
| Never created | Access keys, users, root access keys |
