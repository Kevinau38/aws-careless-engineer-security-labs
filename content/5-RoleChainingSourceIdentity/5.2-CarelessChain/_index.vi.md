---
draft : true
title : "Chạy chuỗi cẩu thả"
weight : 2
chapter : false
pre : " <b> 5.2  </b> "
---


#### Chạy thử

1. Tab **Test** → **Test** (event JSON nào cũng được).
2. Mở **Details**.

![Cả hai chuỗi đều được phép](/images/5-lab3/02-test-careless-both-allowed.png)

#### Blast radius

+ `chain_without_source_identity` là **ALLOWED**. Ai vào được bước 1 thì vào được bước 2 mà không cần khai mình là ai.
+ Trong CloudTrail, bước 2 chỉ hiện `assumed-role/careless-lab-chain-target-role/careless-lab-chain`. Session name đó do người gọi tự chọn, không chứng minh được gì.
