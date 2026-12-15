---
title : "Fix it with a group"
weight : 4
chapter : false
pre : " <b> 3.4 </b> "
---


#### The fix: a group with only what the job needs

The intern only needs to look around. That is **ReadOnlyAccess**.

1. In the IAM console, choose **User groups** → **Create group**.
2. **User group name**: `careless-lab-readonly`.
3. Under **Add users to the group**, select `careless-lab-intern`.
4. Under **Attach permissions policies**, set **Filter by Type** to **AWS managed - job function**, search for `ReadOnlyAccess` and select it.
5. Choose **Create user group**.

![Create group](/images/3-lab1/06-create-group-readonly.png)

6. Open the user `careless-lab-intern` → **Permissions** tab. The user now has **two** policies: `AdministratorAccess` attached directly, and `ReadOnlyAccess` from the group.

![Direct and group policies](/images/3-lab1/07-direct-plus-group.png)

{{% notice warning %}}
IAM permissions are the union of all Allow statements, minus any explicit Deny. Adding a stricter group does **not** take away the admin access. You must remove the direct policy.
{{% /notice %}}

7. Select `AdministratorAccess` (Attached via **Directly**) → **Remove** → **Remove policy**.

![Only ReadOnlyAccess remains](/images/3-lab1/08-after-fix-group-only.png)
