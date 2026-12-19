---
draft : true
title : "Lab 4 – ARNs and wildcards"
weight : 6
chapter : false
pre : " <b> 6.  </b> "
---


#### The confession

The reporting job needed to read files from the reports bucket. I did not want to look up the exact bucket name, so I wrote `arn:aws:s3:::careless-lab-reports*`. Short, and it worked.

A few weeks later someone created `careless-lab-reports-secret-...` for payroll exports. My wildcard matched it on day one. Nobody changed the policy, and nobody noticed.

{{% notice tip %}}
**One rule to remember:** `*` in an ARN matches **any** characters, including `-` and `/`. A prefix wildcard also grants access to every future resource whose name starts the same way. Write the exact ARN.
{{% /notice %}}

#### Reading an ARN

`arn:partition:service:region:account-id:resource`

| Example | What it matches |
|---|---|
| `arn:aws:s3:::careless-lab-reports-k7q2/*` | Every object in **one** bucket |
| `arn:aws:s3:::careless-lab-reports-k7q2` | The bucket itself (for `s3:ListBucket`), not its objects |
| `arn:aws:s3:::careless-lab-reports*` | Every bucket **and** object whose name starts with `careless-lab-reports`, today and in the future |
| `*` | Everything |

S3 ARNs have no Region and no account ID, because bucket names are global.

#### In this lab you will

| Section | What you do |
|---|---|
| 6.1 | Create two private buckets with similar names |
| 6.2 | Make the mistake: a prefix wildcard, then simulate |
| 6.3 | Fix it with the exact ARN and simulate again |
| 6.4 | Clean up and verify |

#### Lab overview

| | |
|---|---|
| Time | About 10 minutes |
| Cost | Free. Empty buckets and the Policy Simulator have no charge |
| Created in this lab | Two empty S3 buckets `careless-lab-reports-<suffix>` and `careless-lab-reports-secret-<suffix>` |
| Never created | IAM users, roles or policies. The policy only exists inside the simulator |
