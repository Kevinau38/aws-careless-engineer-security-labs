---
title: "1. Root, IAM Users and Groups"
weight: 1
chapter: false
---

## The confession

A new intern joined the team. They needed to "look around the account", so I created an IAM user for them and attached **AdministratorAccess** directly. It took 30 seconds and it worked.

It also meant the intern could create access keys, attach any policy to anyone, and delete any S3 bucket in the account. If those credentials ever leaked, the attacker would get the same power.

And the classic, even worse version of this mistake: using the **root user** for daily work, or creating **root access keys** "just for a quick script".

> **One rule to remember:** Root is for a handful of account-level tasks only. People get IAM identities, permissions go on **groups**, and each group gets **only what the job needs**.

## Root vs IAM user vs group

| Identity | What it is | Can it be limited by IAM policies? | Use it for |
|---|---|---|---|
| Root user | The email that created the account | No. Root has full access to everything in the account | Only the few tasks that require root (for example, closing the account or changing some account settings) |
| IAM user | A long-term identity with a password and/or access keys | Yes | A human or workload that truly needs long-term credentials. Prefer roles or IAM Identity Center when possible |
| IAM group | A collection of IAM users | Groups hold policies. A group cannot sign in | Grouping permissions by job function |

## Lab overview

| | |
|---|---|
| Time | About 15 minutes |
| Cost | Free. IAM has no charge |
| Region | IAM is global |
| You need | An IAM identity with admin permissions and MFA enabled. Do **not** do this lab as root |
| Created in this lab | IAM user `careless-lab-intern`, IAM group `careless-lab-readonly` |
| Never created | Access keys, console passwords, root access keys |

## Step 1. Check root account hygiene

Open **IAM → Dashboard** and look at **Security recommendations**.

{{< img src="images/1-iam-user-group/01-iam-dashboard.png" alt="IAM dashboard security recommendations" caption="Root user has MFA, and the current IAM user has MFA. Account ID and names are blurred." >}}

You want to see:

- **Root user has MFA**
- **You have MFA** for the IAM identity you are signed in with
- No warning about root access keys

{{% notice warning %}}
**Root access keys are not part of this lab.** Do not create them, not even "to test". If an account already has root access keys, the fix is to delete them while signed in as root. This step is shown as an illustration only.
{{% /notice %}}

## Step 2. The mistake: attach AdministratorAccess directly to a user

1. Go to **IAM → Users → Create user**.
2. **User name**: `careless-lab-intern`. Leave **Provide user access to the AWS Management Console** unchecked. No password is needed for this lab.

{{< img src="images/1-iam-user-group/02-create-user.png" alt="Create user" >}}

3. On **Set permissions**, the careless engineer ignores the recommended **Add user to group** and picks **Attach policies directly**.
4. Search for `AdministratorAccess` and select it.

{{< img src="images/1-iam-user-group/03-attach-admin-directly.png" alt="Attach AdministratorAccess directly" caption="AWS itself recommends attaching policies to a group instead." >}}

5. Add the tag `project = careless-lab` so the lab resources are easy to find and clean up. Then choose **Create user**.

{{< img src="images/1-iam-user-group/04-review-admin-user.png" alt="Review and create" >}}

## Step 3. Prove the blast radius with the Policy Simulator

We will not create access keys to "test" this user. The **IAM Policy Simulator** evaluates the user's policies without making any real API call.

1. Go to **IAM → Policy simulator**.
2. **Add identity** → select `careless-lab-intern`.
3. **Add actions**:
   - IAM: `CreateAccessKey`, `AttachUserPolicy`
   - S3: `ListAllMyBuckets`, `DeleteBucket`
4. Choose **Simulate**.

{{< img src="images/1-iam-user-group/05-sim-before-all-allowed.png" alt="All actions allowed" caption="Everything is Allowed. The intern can create keys for anyone, grant themselves anything, and delete buckets." >}}

`CreateAccessKey` plus `AttachUserPolicy` is a full privilege escalation kit. Anyone holding this user's credentials can create new keys for other users and attach any policy they want.

## Step 4. The fix: a group with only what the job needs

The intern only needs to look around. That is **ReadOnlyAccess**.

1. Go to **IAM → User groups → Create group**.
2. **Group name**: `careless-lab-readonly`.
3. Under **Add users to the group**, select `careless-lab-intern`.
4. Under **Attach permissions policies**, filter by **AWS managed - job function**, search `ReadOnlyAccess` and select it.
5. Choose **Create user group**.

{{< img src="images/1-iam-user-group/06-create-group-readonly.png" alt="Create group with ReadOnlyAccess" >}}

Now open the user's **Permissions** tab. The user has **two** policies: the direct `AdministratorAccess` and the `ReadOnlyAccess` from the group.

{{< img src="images/1-iam-user-group/07-direct-plus-group.png" alt="Direct and group policies" caption="Adding a group does not remove the direct policy. Permissions add up." >}}

{{% notice note %}}
IAM permissions are a union of all Allow statements, minus any explicit Deny. Adding a stricter group does **not** take away the admin access. You must remove the direct policy.
{{% /notice %}}

6. Select `AdministratorAccess` (Attached via **Directly**) → **Remove** → **Remove policy**.

{{< img src="images/1-iam-user-group/08-after-fix-group-only.png" alt="Only ReadOnlyAccess via group" >}}

## Step 5. Simulate again

Run the same four actions in the Policy Simulator.

{{< img src="images/1-iam-user-group/09-sim-after-denied.png" alt="Simulation after fix" caption="Only ListAllMyBuckets is Allowed. The rest are Denied by implicit deny." >}}

| Action | Before | After |
|---|---|---|
| `iam:CreateAccessKey` | Allowed | Denied (implicit deny) |
| `iam:AttachUserPolicy` | Allowed | Denied (implicit deny) |
| `s3:ListAllMyBuckets` | Allowed | Allowed |
| `s3:DeleteBucket` | Allowed | Denied (implicit deny) |

{{< img src="images/1-iam-user-group/00-before-after.png" alt="Before and after" caption="Before and after: the same four actions, evaluated by the Policy Simulator." >}}

## Step 6. Clean up and verify

1. **IAM → Users →** `careless-lab-intern` **→ Delete**, type `confirm`, then **Delete user**.
2. **IAM → User groups →** `careless-lab-readonly` **→ Delete**, type the group name, then **Delete**.
3. Verify: the user list and the group list no longer contain any `careless-lab-*` resource.

{{< img src="images/1-iam-user-group/10-cleanup-groups.png" alt="Group deleted" caption="careless-lab-readonly is gone. Other groups in the account are blurred and were not touched." >}}

## Cheat sheet

- Root: MFA on, **no access keys**, used only for tasks that require root.
- Every human signs in with their own identity and MFA. Prefer IAM Identity Center or roles over long-term IAM user keys.
- Attach permissions to **groups**, not users.
- Start from the smallest permission the job needs. `ReadOnlyAccess` is a job-function policy, not a default.
- Permissions add up. Adding a restricted group does not cancel a direct admin policy.
- Test permissions with the **Policy Simulator** before handing out credentials.

## References

- [Root user best practices for your AWS account](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- [Tasks that require root user credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html#root-user-tasks)
- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Testing IAM policies with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
