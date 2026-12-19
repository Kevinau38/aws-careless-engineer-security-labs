---
draft : true
title : "Trace and clean up"
weight : 4
chapter : false
pre : " <b> 5.4  </b> "
---


#### Find SourceIdentity in CloudTrail

1. CloudTrail (Region **ap-southeast-1**) → **Event history** → **User name** = `careless-lab-chain-fn`. Events can take a few minutes to appear.
2. The `AssumeRole` events with a resource name are the allowed hops. The one without a resource is the denied call.

![Chain events](/images/5-lab3/05-cloudtrail-chain-events.png)

3. Open the allowed `AssumeRole` event. `requestParameters.sourceIdentity` carries the value set by the first caller.

![sourceIdentity in the event record](/images/5-lab3/06-cloudtrail-sourceidentity.png)

{{% notice warning %}}
The full event record also contains `responseElements.credentials`. Never paste a whole event record into a blog, ticket or chat.
{{% /notice %}}

#### Clean up resources

1. Lambda → `careless-lab-chain-fn` → **Actions** → **Delete function**, type `confirm`.
2. CloudWatch → **Log groups** → `/aws/lambda/careless-lab-chain-fn` → **Actions** → **Delete log group**.
3. IAM → **Roles** → select `careless-lab-chain-lambda-role` and `careless-lab-chain-target-role` → **Delete**, type `delete`. The inline policy is deleted with the role.
4. Verify that no `careless-lab-*` function, log group or role is left.

#### Cheat sheet

+ Role chaining = using role credentials to assume another role. Chained sessions last at most 1 hour.
+ `RoleSessionName` is chosen by the caller on every hop. Do not trust it for attribution.
+ `SourceIdentity` is set once and carried through the chain. It needs `sts:SetSourceIdentity` in the trust policy.
+ Require it with `"Null": {"sts:SourceIdentity": "false"}` on sensitive roles.
+ CloudTrail event records contain temporary credentials. Share only the fields you need.

#### References

+ [Monitor and control actions taken with assumed roles (SourceIdentity)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_monitor.html)
+ [Role chaining](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#iam-term-role-chaining)
+ [AWS STS condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html#ck_sourceidentity)
