---
title : "Check root account hygiene"
weight : 1
chapter : false
pre : " <b> 3.1 </b> "
---


#### Check root account hygiene

1. Open the **IAM console** → **Dashboard**.
2. Look at **Security recommendations**. You want to see:
   + **Root user has MFA**
   + **You have MFA** for the IAM identity you are signed in with
   + No warning about root access keys

![IAM dashboard](/images/3-lab1/01-iam-dashboard.png)

{{% notice warning %}}
**Root access keys are not part of this lab.** Do not create them, not even "to test". If an account already has root access keys, sign in as root and delete them. This part is an illustration only.
{{% /notice %}}
