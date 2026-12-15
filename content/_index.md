---
title: "Confessions of a Careless Cloud Engineer"
weight: 1
chapter: false
---

# Confessions of a Careless Cloud Engineer: AWS Security, Hands-on

Every lab in this series starts with a mistake that a careless engineer would make on AWS, and then fixes it.

The mistakes are **role-play**. They are done in a controlled way: short-lived, on resources created only for the lab, nothing exposed to the internet, and everything cleaned up and verified at the end.

Each lab follows the same shape:

1. **The confession**: what the careless engineer did.
2. **The blast radius**: proof of why it is dangerous.
3. **The fix**: the secure way to do it.
4. **Clean up and verify**.

### Labs

| # | Lab | Topics |
|---|-----|--------|
| 1 | [Root, IAM Users and Groups]({{< relref "1-iam-user-group" >}}) | Root account hygiene, IAM users, groups, AdministratorAccess, Policy Simulator |
| 2 | IAM Roles and AssumeRole (coming soon) | Trust policy, STS, temporary credentials |
| 3 | Role chaining and Source Identity (coming soon) | Chained sessions, CloudTrail tracing |
| 4 | ARNs and wildcards (coming soon) | ARN structure, `*` risks |
| 5 | Reading policy JSON like a pentester (coming soon) | Privilege escalation paths |
| 6 | Identity-based, resource-based and permission boundaries (coming soon) | Policy evaluation, S3 |
| 7 | EC2 IMDSv1 vs IMDSv2 and GuardDuty (coming soon) | Instance metadata, credential theft detection |

### Requirements

- An AWS account where you have IAM admin permissions. **Do not use a production account.**
- An IAM user or role with MFA enabled to work in. Never work as root.
- Region: **Asia Pacific (Singapore) ap-southeast-1** for regional services. IAM is global.

### Credits

The topic outline is inspired by the [AWS Cloud Security Mindmap – CyberJutsu](https://cyberjutsu.io/blog/aws-cloud-security-mindmap). All labs, screenshots and diagrams are my own.

This is a personal project and is not affiliated with or endorsed by Amazon Web Services.
