---
title : "Confessions of a Careless Cloud Engineer"
weight : 1
chapter : false
---

# Confessions of a Careless Cloud Engineer: AWS Security, Hands-on

#### Overview

In this workshop series, a careless cloud engineer makes a common AWS security mistake, proves why it is dangerous, and then fixes it. Each lab focuses on one topic: root and IAM users, roles and STS, ARNs, policies, and EC2 instance metadata.

![Before and after](/images/3-lab1/00-before-after.png)

{{% notice info %}}
The mistakes in this series are **role-play**. They are done in a controlled way: short-lived, only on resources created for the lab, nothing exposed to the internet, and everything is cleaned up and verified at the end. All screenshots were taken in **Asia Pacific (Singapore) ap-southeast-1**. Account IDs, ARNs and other people's resources are blurred.
{{% /notice %}}

#### Content

1. [Introduction](1-introduce/)
2. [Preparation](2-prerequiste/)
3. [Lab 1 – Root, IAM Users and Groups](3-rootiamusergroup/)
4. [Lab 2 – IAM Roles and AssumeRole](4-iamroleassumerole/)
5. [Lab 3 – Role chaining and Source Identity](5-rolechainingsourceidentity/)
6. [Lab 4 – ARNs and wildcards](6-arnwildcard/)

#### Credits

The topic outline is inspired by the [AWS Cloud Security Mindmap – CyberJutsu](https://cyberjutsu.io/blog/aws-cloud-security-mindmap). Labs, screenshots and diagrams are my own. This is a personal project and is not affiliated with or endorsed by Amazon Web Services.
