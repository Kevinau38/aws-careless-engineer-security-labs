---
draft : true
title : "Create two buckets"
weight : 1
chapter : false
pre : " <b> 6.1  </b> "
---


#### Two buckets with similar names

Bucket names are global, so add your own short suffix (this lab uses `k7q2`).

1. S3 console (Region **ap-southeast-1**) → **Create bucket**.
2. **Bucket namespace**: **Global namespace**. **Bucket name**: `careless-lab-reports-<suffix>`.
3. Keep **Block all public access** turned on. Add the tag `project` = `careless-lab`. Choose **Create bucket**.
4. Repeat for `careless-lab-reports-secret-<suffix>`.

{{% notice note %}}
Both buckets stay empty and private. The lab only needs their names.
{{% /notice %}}
