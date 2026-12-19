---
title : "Lời thú tội của kỹ sư cloud cẩu thả"
weight : 1
chapter : false
---

# Lời thú tội của kỹ sư cloud cẩu thả: Bảo mật AWS qua thực hành

#### Tổng quan

Trong series workshop này, một kỹ sư cloud cẩu thả mắc một lỗi bảo mật AWS phổ biến, chứng minh vì sao nó nguy hiểm, rồi sửa lại cho đúng. Mỗi bài lab tập trung vào một chủ đề: root và IAM user, role và STS, ARN, policy, và EC2 instance metadata.

![Trước và sau](/images/3-lab1/00-before-after.png)

{{% notice info %}}
Các lỗi trong series chỉ là **đóng vai**. Chúng được làm có kiểm soát: tồn tại trong thời gian ngắn, chỉ trên tài nguyên tạo riêng cho lab, không mở gì ra internet, và mọi thứ được dọn dẹp, kiểm tra lại ở cuối bài. Toàn bộ ảnh chụp được thực hiện tại **Asia Pacific (Singapore) ap-southeast-1**. Account ID, ARN và tài nguyên của người khác đã được làm mờ.
{{% /notice %}}

#### Nội dung

1. [Giới thiệu](1-introduce/)
2. [Chuẩn bị](2-prerequiste/)
3. [Lab 1 – Root, IAM User và Group](3-rootiamusergroup/)
4. [Lab 2 – IAM Role và AssumeRole](4-iamroleassumerole/)
5. [Lab 3 – Role chaining và Source Identity](5-rolechainingsourceidentity/)
6. [Lab 4 – ARN và wildcard](6-arnwildcard/)

#### Ghi nguồn

Dàn ý chủ đề lấy cảm hứng từ [AWS Cloud Security Mindmap – CyberJutsu](https://cyberjutsu.io/blog/aws-cloud-security-mindmap). Toàn bộ lab, ảnh chụp và sơ đồ là do mình tự thực hiện. Đây là dự án cá nhân, không liên kết và không được Amazon Web Services bảo trợ.
