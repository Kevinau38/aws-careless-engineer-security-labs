---
draft : true
title : "Switch Role and test"
weight : 3
chapter : false
pre : " <b> 4.3  </b> "
---


#### Switch Role

1. Open the account menu (top right) → **Switch role**.
2. **Account ID**: your account ID. **IAM role name**: `careless-lab-reader-role`. **Display name**: `careless-lab-reader`.
3. Choose **Switch Role**.

![Switch Role form](/images/4-lab2/04-switch-role-form.png)

#### Check what the temporary credentials can do

1. The account menu now shows **Currently active as** `careless-lab-reader-role`. The console is using temporary credentials from STS.

![Active as the role](/images/4-lab2/06-active-as-role.png)

2. Try something the role is not allowed to do: IAM → **Users** → **Create user**, name it `careless-lab-should-fail`, and choose **Create user**.
3. The request is denied: `ReadOnlyAccess` does not allow `iam:CreateUser`. No user is created.

![CreateUser denied](/images/4-lab2/05-assumed-role-denied.png)

4. Open the account menu → **Switch back**.
