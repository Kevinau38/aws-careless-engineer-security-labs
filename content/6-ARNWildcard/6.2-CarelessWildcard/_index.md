---
draft : true
title : "The careless wildcard"
weight : 2
chapter : false
pre : " <b> 6.2  </b> "
---


#### The mistake: a prefix wildcard

1. IAM console → **Policy simulator** → choose **Custom** mode. A custom policy here is used for simulation only and is **not** created in IAM.
2. **Add policy**, name it `careless-wildcard-reports`, and paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReportsCareless",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::careless-lab-reports*"
    }
  ]
}
```

![Careless wildcard policy](/images/6-lab4/01-careless-wildcard-policy.png)

3. **Save** → **Back to simulator** → **Add actions** → **S3** → `GetObject`.
4. Edit the resource: **Specific** → type **object** → `arn:aws:s3:::careless-lab-reports-<suffix>/q4-report.csv`. Choose **Simulate**. Result: **Allowed**, as intended.

![Reports bucket allowed](/images/6-lab4/02-careless-reports-allowed.png)

#### The blast radius

5. Change the resource to `arn:aws:s3:::careless-lab-reports-secret-<suffix>/payroll-2026.csv` and simulate again.

![Secret bucket also allowed](/images/6-lab4/03-careless-secret-allowed.png)

The secret bucket is **Allowed** too. `careless-lab-reports*` also matches `careless-lab-reports-secret-<suffix>/payroll-2026.csv`.
