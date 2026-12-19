---
draft : true
title : "Fix with the exact ARN"
weight : 3
chapter : false
pre : " <b> 6.3  </b> "
---


#### The fix: name one bucket and its objects

1. Open `careless-wildcard-reports` in the simulator and replace the resource:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReportsExact",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::careless-lab-reports-<suffix>/*"
    }
  ]
}
```

![Exact ARN policy](/images/6-lab4/04-fixed-exact-arn-policy.png)

2. **Save** → **Back to simulator** → **Simulate** with the secret object again.

![Secret bucket denied](/images/6-lab4/05-fixed-secret-denied.png)

The result is **Denied**: *Implicit deny due to no statement(s) matching*. The reports bucket is still allowed.
