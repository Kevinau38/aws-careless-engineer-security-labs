---
draft : true
title : "Clean up resources"
weight : 4
chapter : false
pre : " <b> 6.4  </b> "
---


#### Clean up resources

1. S3 → select `careless-lab-reports-<suffix>` → **Delete**, type the bucket name, then choose **Delete bucket**.
2. Repeat for `careless-lab-reports-secret-<suffix>`.
3. The simulator policy was never created in IAM. Close the simulator and choose **Leave** if the browser asks.
4. Verify that no `careless-lab-*` bucket is left and that the IAM policy count did not change.

#### Cheat sheet

+ ARN = `arn:partition:service:region:account-id:resource`. S3 has no Region or account in its ARN.
+ `*` matches any characters, including `-` and `/`. `?` matches one character.
+ A prefix wildcard also covers **future** resources with that prefix.
+ Bucket ARN (`.../bucket`) and object ARN (`.../bucket/*`) are different resources.
+ Test every policy change with the Policy Simulator before you ship it.

#### References

+ [IAM identifiers (ARNs)](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html)
+ [IAM JSON policy elements: Resource](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_resource.html)
+ [Policy resources for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html#security_iam_service-with-iam-id-based-policies-resources)
+ [Testing IAM policies with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
