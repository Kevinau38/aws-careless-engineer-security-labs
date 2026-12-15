---
title : "Prove the blast radius"
weight : 3
chapter : false
pre : " <b> 3.3 </b> "
---


#### Prove the blast radius with the IAM Policy Simulator

We do not create access keys to "test" this user. The **IAM Policy Simulator** evaluates the user's policies without making any real API call.

1. In the IAM console, choose **Policy simulator**.
2. Choose **Add identity** and select `careless-lab-intern`.
3. Choose **Add actions** and add:
   + IAM: `CreateAccessKey`, `AttachUserPolicy`
   + S3: `ListAllMyBuckets`, `DeleteBucket`
4. Choose **Simulate**.

![All actions allowed](/images/3-lab1/05-sim-before-all-allowed.png)

Every action is **Allowed**. `CreateAccessKey` plus `AttachUserPolicy` is a complete privilege escalation kit: anyone holding this user's credentials can create keys for other users and attach any policy they want.
