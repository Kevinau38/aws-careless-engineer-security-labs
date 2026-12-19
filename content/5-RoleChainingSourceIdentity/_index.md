---
draft : true
title : "Lab 3 – Role chaining and Source Identity"
weight : 5
chapter : false
pre : " <b> 5.  </b> "
---


#### The confession

Our automation assumes a role, and that role assumes another role to do the real work. When something went wrong, I opened CloudTrail and saw only `assumed-role/target-role/careless-lab-chain`. The session name is whatever the caller typed. I could not tell **which person or ticket** started the chain.

I never asked for a **Source Identity**, so the trail stopped at the first hop.

{{% notice tip %}}
**One rule to remember:** In a role chain, the session name can be anything. **SourceIdentity** is set once, travels through every hop and cannot be changed. Require it in the trust policy of sensitive roles.
{{% /notice %}}

#### RoleSessionName vs SourceIdentity

| | RoleSessionName | SourceIdentity |
|---|---|---|
| Who sets it | The caller, on every AssumeRole | The first caller, once |
| Survives role chaining | No, each hop picks a new one | Yes, it is carried to every hop |
| Can it be changed later | Yes | No |
| Trust policy needs | `sts:AssumeRole` | `sts:AssumeRole` **and** `sts:SetSourceIdentity` |
| Can be required | No | Yes, with the `sts:SourceIdentity` condition key |

#### In this lab you will

| Section | What you do |
|---|---|
| 5.1 | Build a two-hop chain: Lambda role → target role |
| 5.2 | Make the mistake: the target role does not require SourceIdentity |
| 5.3 | Fix the trust policy and test again |
| 5.4 | Find SourceIdentity in CloudTrail, clean up and verify |

#### Lab overview

| | |
|---|---|
| Time | About 20 minutes |
| Cost | Free within the Lambda free tier |
| Created in this lab | IAM roles `careless-lab-chain-lambda-role`, `careless-lab-chain-target-role`, Lambda function `careless-lab-chain-fn` and its log group |
| Never created | Access keys, users. The function never prints credentials |

{{% notice note %}}
No AWS CLI is needed. A small Lambda function plays the first hop, so the whole lab runs in the console.
{{% /notice %}}
