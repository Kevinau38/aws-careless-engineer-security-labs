---
draft : true
title : "Dựng chuỗi role"
weight : 1
chapter : false
pre : " <b> 5.1  </b> "
---


#### Bước 1: Lambda role

1. IAM console → **Roles** → **Create role** → **AWS service** → **Lambda**.
2. Gắn `AWSLambdaBasicExecutionRole`. **Role name**: `careless-lab-chain-lambda-role`. Thêm tag `project` = `careless-lab`.
3. Mở role → **Add permissions** → **Create inline policy** → **JSON**, đặt tên `careless-lab-chain-assume`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["sts:AssumeRole", "sts:SetSourceIdentity"],
      "Resource": "arn:aws:iam::<account-id>:role/careless-lab-chain-target-role"
    }
  ]
}
```

#### Bước 2: target role

1. **Create role** → **Custom trust policy**. Đây là bản cẩu thả: tin Lambda role và **không** yêu cầu SourceIdentity.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowLambdaRoleToChain",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<account-id>:role/careless-lab-chain-lambda-role"
      },
      "Action": ["sts:AssumeRole", "sts:SetSourceIdentity"]
    }
  ]
}
```

![Trust policy cẩu thả của target role](/images/5-lab3/01-target-trust-careless.png)

2. Không gắn permissions policy nào. Bước 2 chỉ cần chứng minh nó là ai.
3. **Role name**: `careless-lab-chain-target-role`. Thêm tag `project` = `careless-lab`.

#### Lambda function

1. Lambda console (Region **ap-southeast-1**) → **Create function** → **Author from scratch**.
2. **Function name**: `careless-lab-chain-fn`. **Runtime**: Python. **Execution role**: dùng `careless-lab-chain-lambda-role`.
3. Dán đoạn code dưới đây vào `lambda_function.py` rồi chọn **Deploy**.

```python
import os
import boto3

TARGET_ROLE_ARN = os.environ["TARGET_ROLE_ARN"]
SOURCE_IDENTITY = "yourname-ticket-CL-42"


def try_hop(sts, source_identity=None):
    args = {
        "RoleArn": TARGET_ROLE_ARN,
        "RoleSessionName": "careless-lab-chain",
        "DurationSeconds": 900,
    }
    if source_identity:
        args["SourceIdentity"] = source_identity
    try:
        creds = sts.assume_role(**args)["Credentials"]
        hop2 = boto3.client(
            "sts",
            aws_access_key_id=creds["AccessKeyId"],
            aws_secret_access_key=creds["SecretAccessKey"],
            aws_session_token=creds["SessionToken"],
        )
        # Only the identity ARN is returned. Credentials are never printed.
        return {"result": "ALLOWED", "hop2_identity": hop2.get_caller_identity()["Arn"]}
    except Exception as e:
        return {"result": "DENIED", "error": type(e).__name__}


def lambda_handler(event, context):
    sts = boto3.client("sts")
    return {
        "hop1_identity": sts.get_caller_identity()["Arn"],
        "chain_without_source_identity": try_hop(sts),
        "chain_with_source_identity": try_hop(sts, SOURCE_IDENTITY),
    }
```

4. **Configuration** → **Environment variables**: `TARGET_ROLE_ARN` = ARN của `careless-lab-chain-target-role`.
5. **Configuration** → **General configuration**: đặt **Timeout** là 15 giây.
