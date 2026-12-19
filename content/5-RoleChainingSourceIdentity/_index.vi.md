---
draft : true
title : "Lab 3 – Role chaining và Source Identity"
weight : 5
chapter : false
pre : " <b> 5.  </b> "
---


#### Lời thú tội

Automation của team assume một role, rồi role đó assume tiếp một role khác để làm việc thật. Khi có sự cố, mình mở CloudTrail và chỉ thấy `assumed-role/target-role/careless-lab-chain`. Session name là bất cứ thứ gì người gọi tự gõ. Mình không thể biết **người nào hay ticket nào** đã khởi động chuỗi đó.

Mình chưa bao giờ yêu cầu **Source Identity**, nên dấu vết dừng lại ngay ở bước nhảy đầu tiên.

{{% notice tip %}}
**Một quy tắc cần nhớ:** Trong role chain, session name có thể là bất cứ gì. **SourceIdentity** chỉ được đặt một lần, đi theo mọi bước nhảy và không thể đổi. Hãy bắt buộc nó trong trust policy của các role nhạy cảm.
{{% /notice %}}

#### RoleSessionName và SourceIdentity khác nhau thế nào

| | RoleSessionName | SourceIdentity |
|---|---|---|
| Ai đặt | Người gọi, ở mỗi lần AssumeRole | Người gọi đầu tiên, một lần |
| Còn giữ qua role chaining | Không, mỗi bước chọn tên mới | Có, được mang theo mọi bước |
| Có đổi được sau đó | Có | Không |
| Trust policy cần | `sts:AssumeRole` | `sts:AssumeRole` **và** `sts:SetSourceIdentity` |
| Bắt buộc được không | Không | Có, bằng condition key `sts:SourceIdentity` |

#### Trong bài lab này bạn sẽ

| Phần | Nội dung |
|---|---|
| 5.1 | Dựng chuỗi hai bước: Lambda role → target role |
| 5.2 | Mắc lỗi: target role không yêu cầu SourceIdentity |
| 5.3 | Sửa trust policy và test lại |
| 5.4 | Tìm SourceIdentity trong CloudTrail, dọn dẹp và kiểm tra lại |

#### Tổng quan lab

| | |
|---|---|
| Thời gian | Khoảng 20 phút |
| Chi phí | Miễn phí trong free tier của Lambda |
| Tạo trong lab | IAM role `careless-lab-chain-lambda-role`, `careless-lab-chain-target-role`, Lambda function `careless-lab-chain-fn` và log group của nó |
| Không bao giờ tạo | Access key, user. Function không bao giờ in credential |

{{% notice note %}}
Không cần AWS CLI. Một Lambda function nhỏ đóng vai bước nhảy đầu tiên, nên cả bài lab chạy trên console.
{{% /notice %}}
