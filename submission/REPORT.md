# Báo cáo Day 16 · Triển khai chatbot trên cloud

**Trạng thái — Đã triển khai, kiểm chứng API, đối chiếu CloudWatch và thu hồi tài nguyên.**

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Lâm Hoàng · 2A202603448 |
| Cloud và cách triển khai | AWS · AWS CLI với CloudFormation và ECS Fargate |
| Tên lab và Region | `day16-2a202603448` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openrouter` · `openai/gpt-4.1-mini` |
| Image digest | `sha256:72cf7a799c985be39f9c4bc64462573849f938b3a7fcfe7dc7403dd7661cb461` |

## Deploy và kiểm chứng API

```text
Successfully created/updated stack - day16-2a202603448
Deployed v1 (sha256:72cf7a799c985be39f9c4bc64462573849f938b3a7fcfe7dc7403dd7661cb461). Run aws/lab.sh endpoint to get the task URL.
```

ECS service `chatbot` thuộc cluster `day16-2a202603448` có trạng thái `ACTIVE`, rollout `COMPLETED` và đang chạy 1/1 task tại `ap-southeast-2`. Digest trong bảng được đọc từ tag `v1` trên ECR.

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "742e28ff5dfd45dc93b76a1aa9a43c96", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud như sau:\n\n- Trên AWS: Đầu tiên đẩy image chatbot lên ECR, sau đó ECS lên lịch chạy dịch vụ này. Fargate cung cấp tính toán cho container và CloudWatch nhận các log để giám sát.\n- Trên Google Cloud: Đẩy image lên Artifact Registry, Cloud Run dùng để chạy container chatbot, và Cloud Logging nhận log để theo dõi.\n\nĐây là các bước cơ bản để triển khai và vận hành chatbot trên cloud. Bạn cần chuẩn bị image, lưu trữ, dịch vụ chạy container và hệ thống log tương ứng."}
```


## Đối chiếu log

Dòng trên CloudWatch Logs của ECS có cùng `request_id` và release `v1` với phản hồi API. Request đã gọi 2 công cụ.

```text
chat_ok request_id=742e28ff5dfd45dc93b76a1aa9a43c96 version=v1 latency_ms=5214 tool_calls=2
```

## Danh tính, đường request và secret

- **Danh tính triển khai.** Profile AWS CLI `day16` dùng phiên của `AccountFullAccessRole` để tạo secret chứa key LLM trong AWS Secrets Manager, gọi CloudFormation triển khai stack và push image vào ECR.
- **Danh tính khi chạy.** ECS dùng task execution role để kéo image theo digest từ ECR, gửi stdout và stderr vào CloudWatch Logs, và đọc secret được tham chiếu trong task definition. Khi task khởi động, ECS đưa giá trị secret vào biến môi trường `LLM_API_KEY` của container.
- **Đường request.** Máy học viên gọi HTTP đến IPv4 công cộng của task ECS Fargate qua cổng 8080. Security group chỉ cho phép inbound từ IPv4 `/32` cấu hình cho lượt chạy. Container xử lý `/chat` và gọi nhà cung cấp LLM qua HTTPS.

## Dọn tài nguyên

Lệnh đã chạy từ thư mục gốc cho lab `day16-2a202603448` tại `ap-southeast-2`, sau khi lưu kết quả verify và log.

```bash
bash aws/lab.sh destroy
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$secret_arn" --query '{DeletionDate:DeletionDate}' --output json
```

`secret_arn` được lấy từ secret đã tạo cho provider OpenRouter của đúng lab. CloudFormation xác nhận stack đã biến mất sau khi dọn. Secrets Manager xác nhận đã lên lịch xóa secret theo thời gian khôi phục mặc định.

```text
cleanup_ok lab=day16-2a202603448
{
    "DeletionDate": "2026-12-31T11:53:19.671000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

CP0 đã cài AWS CLI v2 và xác minh lệnh `aws --version`. Bản checkout Windows có xuống dòng CRLF khiến Bash trên WSL báo `set: pipefail: invalid option name`. Sau khi chuyển các script shell sang LF, cả 7 kiểm thử cleanup bằng mock chạy thành công trên WSL.

Docker Engine ban đầu trả về `failed to connect to the docker API`. Sau khi khởi động lại Docker Desktop, `docker version` xác nhận Docker Engine 29.9.3 đang chạy. Image Linux amd64 build thành công trên máy. Kiểm tra cục bộ bằng key giữ chỗ và container tắt mạng cho kết quả `/healthz` là `status: ok` và `/version` trả đúng cấu hình thử.

CP0 đã xác minh danh tính AWS qua `aws sts get-caller-identity` và kiểm tra cục bộ cấu hình `.env` có key LLM. Lượt thử ở `us-east-1` bị AWS từ chối quyền `secretsmanager:CreateSecret` do SCP. Kiểm tra chỉ đọc của cùng profile cho thấy Secrets Manager truy cập được tại `ap-southeast-2`. Lượt triển khai tiếp tục tại Region này. Giá trị key và các định danh tài khoản được giữ riêng.

Docker trên Windows gặp `The stub received bad data.` khi lưu token đăng nhập ECR. Lượt deploy tiếp tục bằng cấu hình Docker tạm. Khi kiểm chứng API, cài đặt mã hóa mặc định của Python trên Windows khiến dòng phản hồi tiếng Việt gặp `UnicodeEncodeError`. Chạy lại `verify` với `PYTHONUTF8=1` đã lưu được đầy đủ kết quả.
