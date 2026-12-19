---
draft : true
title : "Tạo hai bucket"
weight : 1
chapter : false
pre : " <b> 6.1  </b> "
---


#### Hai bucket có tên gần giống nhau

Tên bucket là duy nhất toàn cầu, nên hãy thêm hậu tố ngắn của riêng bạn (lab này dùng `k7q2`).

1. S3 console (Region **ap-southeast-1**) → **Create bucket**.
2. **Bucket namespace**: **Global namespace**. **Bucket name**: `careless-lab-reports-<suffix>`.
3. Giữ nguyên **Block all public access**. Thêm tag `project` = `careless-lab`. Chọn **Create bucket**.
4. Làm lại với `careless-lab-reports-secret-<suffix>`.

{{% notice note %}}
Cả hai bucket đều rỗng và private. Lab chỉ cần tên của chúng.
{{% /notice %}}
