---
title: "Lời thú tội của một kỹ sư cloud cẩu thả"
weight: 1
chapter: false
---

# Lời thú tội của một kỹ sư cloud cẩu thả: Bảo mật AWS qua thực hành

Mỗi bài lab trong series bắt đầu bằng một lỗi mà một kỹ sư cẩu thả hay mắc phải trên AWS, rồi sửa lại cho đúng.

Các lỗi chỉ là **đóng vai**. Chúng được làm có kiểm soát: tồn tại trong thời gian ngắn, chỉ trên tài nguyên tạo riêng cho lab, không mở gì ra internet, và mọi thứ được dọn dẹp, kiểm tra lại ở cuối bài.

Mỗi bài lab có cùng cấu trúc:

1. **Lời thú tội**: kỹ sư cẩu thả đã làm gì.
2. **Blast radius**: chứng minh vì sao nó nguy hiểm.
3. **Cách sửa**: làm sao cho đúng và an toàn.
4. **Dọn dẹp và kiểm tra lại**.

### Danh sách lab

| # | Lab | Nội dung |
|---|-----|----------|
| 1 | [Root, IAM User và Group]({{< relref "1-iam-user-group" >}}) | Bảo vệ root account, IAM user, group, AdministratorAccess, Policy Simulator |
| 2 | IAM Role và AssumeRole (sắp ra mắt) | Trust policy, STS, temporary credentials |
| 3 | Role chaining và Source Identity (sắp ra mắt) | Chained session, truy vết bằng CloudTrail |
| 4 | ARN và wildcard (sắp ra mắt) | Cấu trúc ARN, rủi ro của `*` |
| 5 | Đọc policy JSON như một pentester (sắp ra mắt) | Các đường leo thang đặc quyền |
| 6 | Identity-based, resource-based và permission boundary (sắp ra mắt) | Policy evaluation, S3 |
| 7 | EC2 IMDSv1 và IMDSv2, GuardDuty (sắp ra mắt) | Instance metadata, phát hiện đánh cắp credential |

### Yêu cầu

- Một AWS account mà bạn có quyền IAM admin. **Không dùng account production.**
- Một IAM user hoặc role đã bật MFA để thao tác. Không bao giờ làm việc bằng root.
- Region: **Asia Pacific (Singapore) ap-southeast-1** cho các dịch vụ theo region. IAM là dịch vụ global.

### Ghi nguồn

Dàn ý chủ đề lấy cảm hứng từ [AWS Cloud Security Mindmap – CyberJutsu](https://cyberjutsu.io/blog/aws-cloud-security-mindmap). Toàn bộ lab, ảnh chụp màn hình và sơ đồ là do mình tự thực hiện.

Đây là dự án cá nhân, không liên kết và không được Amazon Web Services bảo trợ.
