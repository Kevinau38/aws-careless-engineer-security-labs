---
title : "Simulate again"
weight : 5
chapter : false
pre : " <b> 3.5 </b> "
---


#### Simulate again

1. Open **Policy simulator**, add the identity `careless-lab-intern` and the same four actions.
2. Choose **Simulate**.

![Simulation after the fix](/images/3-lab1/09-sim-after-denied.png)

| Action | Before | After |
|---|---|---|
| `iam:CreateAccessKey` | Allowed | Denied (implicit deny) |
| `iam:AttachUserPolicy` | Allowed | Denied (implicit deny) |
| `s3:ListAllMyBuckets` | Allowed | Allowed |
| `s3:DeleteBucket` | Allowed | Denied (implicit deny) |

![Before and after](/images/3-lab1/00-before-after.png)
