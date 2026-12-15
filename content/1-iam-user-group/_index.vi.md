---
title: "1. Root, IAM User và Group"
weight: 1
chapter: false
---

## Lời thú tội

Team có một bạn intern mới vào. Bạn ấy cần "xem qua account", nên mình tạo một IAM user rồi gắn thẳng **AdministratorAccess**. Mất 30 giây là xong, chạy ngon.

Nhưng như vậy bạn intern có thể tạo access key, gắn bất kỳ policy nào cho bất kỳ ai, và xóa mọi S3 bucket trong account. Nếu credential đó bị lộ, kẻ tấn công cũng có đúng chừng đó quyền.

Còn phiên bản kinh điển và tệ hơn nữa của lỗi này: dùng **root user** để làm việc hằng ngày, hoặc tạo **root access key** "để chạy script cho nhanh".

> **Một quy tắc cần nhớ:** Root chỉ dùng cho vài tác vụ cấp account. Con người dùng IAM identity, quyền gắn vào **group**, và mỗi group chỉ có **đúng những gì công việc cần**.

## Root, IAM user và group khác nhau thế nào

| Identity | Là gì | IAM policy có giới hạn được không? | Dùng khi nào |
|---|---|---|---|
| Root user | Email dùng để tạo account | Không. Root có toàn quyền với mọi thứ trong account | Chỉ những tác vụ bắt buộc phải dùng root (ví dụ: đóng account, đổi một số cài đặt account) |
| IAM user | Identity dài hạn, có password và/hoặc access key | Có | Người hoặc workload thật sự cần credential dài hạn. Nên ưu tiên role hoặc IAM Identity Center |
| IAM group | Tập hợp các IAM user | Group giữ policy. Group không đăng nhập được | Gom quyền theo chức năng công việc |

## Tổng quan lab

| | |
|---|---|
| Thời gian | Khoảng 15 phút |
| Chi phí | Miễn phí. IAM không tính phí |
| Region | IAM là dịch vụ global |
| Cần có | Một IAM identity có quyền admin và đã bật MFA. **Không** làm lab này bằng root |
| Tạo trong lab | IAM user `careless-lab-intern`, IAM group `careless-lab-readonly` |
| Không bao giờ tạo | Access key, console password, root access key |

## Bước 1. Kiểm tra root account

Mở **IAM → Dashboard** và xem mục **Security recommendations**.

{{< img src="images/1-iam-user-group/01-iam-dashboard.png" alt="IAM dashboard security recommendations" caption="Root user đã có MFA, IAM user hiện tại đã có MFA. Account ID và tên đã được làm mờ." >}}

Bạn cần thấy:

- **Root user has MFA**
- **You have MFA** cho IAM identity đang đăng nhập
- Không có cảnh báo nào về root access key

{{% notice warning %}}
**Root access key không nằm trong lab này.** Đừng tạo, kể cả "để thử". Nếu account đã có root access key, cách sửa là đăng nhập bằng root và xóa chúng. Phần này chỉ mang tính minh họa.
{{% /notice %}}

## Bước 2. Lỗi: gắn AdministratorAccess thẳng vào user

1. Vào **IAM → Users → Create user**.
2. **User name**: `careless-lab-intern`. Không tick **Provide user access to the AWS Management Console**. Lab này không cần password.

{{< img src="images/1-iam-user-group/02-create-user.png" alt="Create user" >}}

3. Ở bước **Set permissions**, kỹ sư cẩu thả bỏ qua lựa chọn được khuyến nghị là **Add user to group** và chọn **Attach policies directly**.
4. Tìm `AdministratorAccess` và chọn nó.

{{< img src="images/1-iam-user-group/03-attach-admin-directly.png" alt="Attach AdministratorAccess directly" caption="Chính AWS cũng khuyến nghị gắn policy vào group thay vì vào user." >}}

5. Thêm tag `project = careless-lab` để dễ tìm và dọn dẹp tài nguyên lab. Sau đó chọn **Create user**.

{{< img src="images/1-iam-user-group/04-review-admin-user.png" alt="Review and create" >}}

## Bước 3. Chứng minh blast radius bằng Policy Simulator

Chúng ta không tạo access key để "thử" user này. **IAM Policy Simulator** đánh giá policy của user mà không gọi API thật nào.

1. Vào **IAM → Policy simulator**.
2. **Add identity** → chọn `careless-lab-intern`.
3. **Add actions**:
   - IAM: `CreateAccessKey`, `AttachUserPolicy`
   - S3: `ListAllMyBuckets`, `DeleteBucket`
4. Chọn **Simulate**.

{{< img src="images/1-iam-user-group/05-sim-before-all-allowed.png" alt="All actions allowed" caption="Tất cả đều Allowed. Intern có thể tạo key cho bất kỳ ai, tự cấp mọi quyền và xóa bucket." >}}

`CreateAccessKey` cộng với `AttachUserPolicy` là bộ công cụ leo thang đặc quyền hoàn chỉnh. Ai giữ credential của user này đều có thể tạo key mới cho user khác và gắn bất kỳ policy nào họ muốn.

## Bước 4. Cách sửa: group chỉ có đúng quyền cần thiết

Intern chỉ cần xem. Đó là **ReadOnlyAccess**.

1. Vào **IAM → User groups → Create group**.
2. **Group name**: `careless-lab-readonly`.
3. Ở **Add users to the group**, chọn `careless-lab-intern`.
4. Ở **Attach permissions policies**, lọc theo **AWS managed - job function**, tìm `ReadOnlyAccess` và chọn nó.
5. Chọn **Create user group**.

{{< img src="images/1-iam-user-group/06-create-group-readonly.png" alt="Create group with ReadOnlyAccess" >}}

Giờ mở tab **Permissions** của user. User đang có **hai** policy: `AdministratorAccess` gắn trực tiếp và `ReadOnlyAccess` từ group.

{{< img src="images/1-iam-user-group/07-direct-plus-group.png" alt="Direct and group policies" caption="Thêm group không gỡ policy gắn trực tiếp. Quyền được cộng dồn." >}}

{{% notice note %}}
Quyền IAM là hợp của tất cả các câu lệnh Allow, trừ đi các Deny tường minh. Thêm một group chặt hơn **không** lấy đi quyền admin. Bạn phải tự gỡ policy gắn trực tiếp.
{{% /notice %}}

6. Chọn `AdministratorAccess` (Attached via **Directly**) → **Remove** → **Remove policy**.

{{< img src="images/1-iam-user-group/08-after-fix-group-only.png" alt="Only ReadOnlyAccess via group" >}}

## Bước 5. Simulate lại

Chạy lại đúng bốn action đó trong Policy Simulator.

{{< img src="images/1-iam-user-group/09-sim-after-denied.png" alt="Simulation after fix" caption="Chỉ còn ListAllMyBuckets là Allowed. Các action còn lại bị Denied do implicit deny." >}}

| Action | Trước | Sau |
|---|---|---|
| `iam:CreateAccessKey` | Allowed | Denied (implicit deny) |
| `iam:AttachUserPolicy` | Allowed | Denied (implicit deny) |
| `s3:ListAllMyBuckets` | Allowed | Allowed |
| `s3:DeleteBucket` | Allowed | Denied (implicit deny) |

{{< img src="images/1-iam-user-group/00-before-after.png" alt="Before and after" caption="Trước và sau: cùng bốn action, được Policy Simulator đánh giá." >}}

## Bước 6. Dọn dẹp và kiểm tra lại

1. **IAM → Users →** `careless-lab-intern` **→ Delete**, gõ `confirm`, rồi **Delete user**.
2. **IAM → User groups →** `careless-lab-readonly` **→ Delete**, gõ tên group, rồi **Delete**.
3. Kiểm tra: danh sách user và group không còn tài nguyên `careless-lab-*` nào.

{{< img src="images/1-iam-user-group/10-cleanup-groups.png" alt="Group deleted" caption="careless-lab-readonly đã bị xóa. Các group khác trong account được làm mờ và không bị đụng tới." >}}

## Cheat sheet

- Root: bật MFA, **không có access key**, chỉ dùng cho tác vụ bắt buộc phải dùng root.
- Mỗi người đăng nhập bằng identity riêng và có MFA. Ưu tiên IAM Identity Center hoặc role thay cho access key dài hạn của IAM user.
- Gắn quyền vào **group**, không gắn vào user.
- Bắt đầu từ quyền nhỏ nhất mà công việc cần. `ReadOnlyAccess` là policy theo chức năng công việc, không phải mặc định.
- Quyền được cộng dồn. Thêm group bị giới hạn không hủy được policy admin gắn trực tiếp.
- Kiểm tra quyền bằng **Policy Simulator** trước khi giao credential.

## Tài liệu tham khảo

- [Root user best practices for your AWS account](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- [Tasks that require root user credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html#root-user-tasks)
- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Testing IAM policies with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
