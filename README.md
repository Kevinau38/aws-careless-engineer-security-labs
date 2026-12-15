# Confessions of a Careless Cloud Engineer: AWS Security, Hands-on

Hands-on AWS security labs that accompany my blog series on AWS Builder Center.

Each lab starts with a mistake a careless engineer would make, proves why it is dangerous, fixes it, and ends with cleanup and verification. The mistakes are role-play, done in a controlled way on lab-only resources.

**Site (EN / VI):** https://kevinau38.github.io/aws-careless-engineer-security-labs/

| # | Lab |
|---|-----|
| 1 | Root, IAM Users and Groups |
| 2 | IAM Roles and AssumeRole (coming soon) |
| 3 | Role chaining and Source Identity (coming soon) |
| 4 | ARNs and wildcards (coming soon) |
| 5 | Reading policy JSON like a pentester (coming soon) |
| 6 | Identity-based, resource-based and permission boundaries (coming soon) |
| 7 | EC2 IMDSv1 vs IMDSv2 and GuardDuty (coming soon) |

## Run locally

```bash
git clone --depth 1 https://github.com/matcornic/hugo-theme-learn.git themes/hugo-theme-learn
hugo server
```

## Credits

Topic outline inspired by the [AWS Cloud Security Mindmap – CyberJutsu](https://cyberjutsu.io/blog/aws-cloud-security-mindmap).

This is a personal project and is not affiliated with or endorsed by Amazon Web Services.
