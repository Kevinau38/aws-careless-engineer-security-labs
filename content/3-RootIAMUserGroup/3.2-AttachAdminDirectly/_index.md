---
title : "Attach AdministratorAccess directly"
weight : 2
chapter : false
pre : " <b> 3.2 </b> "
---


#### The mistake: attach AdministratorAccess directly to a user

1. In the IAM console, choose **Users** → **Create user**.
2. **User name**: `careless-lab-intern`. Leave **Provide user access to the AWS Management Console** cleared. This lab does not need a password.
3. Choose **Next**.

![Create user](/images/3-lab1/02-create-user.png)

4. On **Set permissions**, the careless engineer ignores the recommended **Add user to group** and chooses **Attach policies directly**.
5. Search for `AdministratorAccess` and select it, then choose **Next**.

![Attach AdministratorAccess directly](/images/3-lab1/03-attach-admin-directly.png)

{{% notice note %}}
The console itself recommends attaching policies to a group instead of to a user.
{{% /notice %}}

6. Add the tag `project` = `careless-lab`.
7. Choose **Create user**.

![Review and create](/images/3-lab1/04-review-admin-user.png)
