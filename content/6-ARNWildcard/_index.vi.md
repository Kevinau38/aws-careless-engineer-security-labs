---
draft : true
title : "Lab 4 – ARN và wildcard"
weight : 6
chapter : false
pre : " <b> 6.  </b> "
---


#### Lời thú tội

Job báo cáo cần đọc file trong bucket reports. Mình lười tra tên bucket chính xác, nên viết `arn:aws:s3:::careless-lab-reports*`. Ngắn gọn, chạy được.

Vài tuần sau có người tạo `careless-lab-reports-secret-...` để chứa file lương. Wildcard của mình khớp với nó ngay từ ngày đầu. Không ai sửa policy, và cũng không ai để ý.

{{% notice tip %}}
**Một quy tắc cần nhớ:** `*` trong ARN khớp **mọi** ký tự, kể cả `-` và `/`. Wildcard theo tiền tố còn cấp quyền cho mọi tài nguyên tương lai có tên bắt đầu giống vậy. Hãy viết ARN chính xác.
{{% /notice %}}

#### Đọc một ARN

`arn:partition:service:region:account-id:resource`

| Ví dụ | Khớp với |
|---|---|
| `arn:aws:s3:::careless-lab-reports-k7q2/*` | Mọi object trong **một** bucket |
| `arn:aws:s3:::careless-lab-reports-k7q2` | Chính bucket đó (cho `s3:ListBucket`), không phải object bên trong |
| `arn:aws:s3:::careless-lab-reports*` | Mọi bucket **và** object có tên bắt đầu bằng `careless-lab-reports`, hôm nay và sau này |
| `*` | Tất cả |

ARN của S3 không có Region và account ID, vì tên bucket là duy nhất toàn cầu.

#### Trong bài lab này bạn sẽ

| Phần | Nội dung |
|---|---|
| 6.1 | Tạo hai bucket private có tên gần giống nhau |
| 6.2 | Mắc lỗi: wildcard theo tiền tố, rồi simulate |
| 6.3 | Sửa bằng ARN chính xác và simulate lại |
| 6.4 | Dọn dẹp và kiểm tra lại |

#### Tổng quan lab

| | |
|---|---|
| Thời gian | Khoảng 10 phút |
| Chi phí | Miễn phí. Bucket rỗng và Policy Simulator không tính phí |
| Tạo trong lab | Hai S3 bucket rỗng `careless-lab-reports-<suffix>` và `careless-lab-reports-secret-<suffix>` |
| Không bao giờ tạo | IAM user, role hay policy. Policy chỉ tồn tại trong simulator |
