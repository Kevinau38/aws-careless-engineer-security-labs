---
title : "Lab 1 – Root, IAM Users and Groups"
weight : 3
chapter : false
pre : " <b> 3. </b> "
---


#### The confession

A new intern joined the team. They needed to "look around the account", so I created an IAM user for them and attached **AdministratorAccess** directly. It took 30 seconds and it worked.

It also meant the intern could create access keys, attach any policy to anyone, and delete any S3 bucket in the account. If those credentials ever leaked, an attacker would get the same power.

The even worse version of this mistake is using the **root user** for daily work, or creating **root access keys** "just for a quick script".

{{% notice tip %}}
**One rule to remember:** Root is for a handful of account-level tasks only. People get IAM identities, permissions go on **groups**, and each group gets **only what the job needs**.
{{% /notice %}}

#### Root vs IAM user vs group

| Identity | What it is | Can IAM policies limit it? | Use it for |
|---|---|---|---|
| Root user | The email that created the account | No. IAM policies cannot limit root. Only SCPs in AWS Organizations can restrict the root user of a member account | Only the tasks that require root |
| IAM user | A long-term identity with a password and/or access keys | Yes | A person or workload that truly needs long-term credentials. Prefer IAM Identity Center or roles |
| IAM group | A collection of IAM users | Groups hold policies. A group cannot sign in | Grouping permissions by job function |

#### In this lab you will

| Section | What you do |
|---|---|
| 3.1 | Check root account hygiene |
| 3.2 | Make the mistake: attach AdministratorAccess directly to a user |
| 3.3 | Prove the blast radius with the IAM Policy Simulator |
| 3.4 | Fix it with a least-privilege group |
| 3.5 | Simulate again |
| 3.6 | Clean up and verify |

#### Lab overview

| | |
|---|---|
| Time | About 15 minutes |
| Cost | Free. IAM has no charge |
| Created in this lab | IAM user `careless-lab-intern`, IAM group `careless-lab-readonly` |
| Never created | Access keys, console passwords, root access keys |
