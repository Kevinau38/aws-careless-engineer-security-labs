---
title : "Clean up resources"
weight : 6
chapter : false
pre : " <b> 3.6 </b> "
---


#### Clean up resources

1. IAM console → **Users** → `careless-lab-intern` → **Delete**, type `confirm`, then choose **Delete user**.
2. IAM console → **User groups** → `careless-lab-readonly` → **Delete**, type the group name, then choose **Delete**.
3. Verify that the user list and the group list no longer contain any `careless-lab-*` resource.

![Group deleted](/images/3-lab1/10-cleanup-groups.png)

#### Cheat sheet

+ Root: MFA on, **no access keys**, used only for tasks that require root.
+ Every person signs in with their own identity and MFA. Prefer IAM Identity Center or roles over long-term IAM user keys.
+ Attach permissions to **groups**, not to users.
+ Start from the smallest permission the job needs.
+ Permissions add up. A restricted group does not cancel a direct admin policy.
+ Test permissions with the **Policy Simulator** before handing out credentials.

#### References

+ [Root user best practices for your AWS account](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
+ [Tasks that require root user credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html#root-user-tasks)
+ [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
+ [Testing IAM policies with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
