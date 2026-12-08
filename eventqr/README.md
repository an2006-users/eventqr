# EventQR – Hệ thống quản lý sự kiện và check-in bằng mã QR

Đồ án môn Cloud Computing – Đợt 2, HK1 2026–2027 · GVHD: Huỳnh Xuân Phụng

| Thành viên | MSSV | Vai trò |
|---|---|---|
| Trương Hưởng Ân | 24110005 | Nhóm trưởng – Kiến trúc & bảo mật |
| Vạn Thành Phát | 24110044 | Thành viên – Dữ liệu & hạ tầng |

## Kiến trúc

Serverless trên AWS (us-east-1, Learner Lab, LabRole):
API Gateway (HTTP API) → Lambda → DynamoDB / S3 / SNS / Secrets Manager, giám sát bằng CloudWatch.

- Đăng ký: `POST /register` → Lambda `register` → bảng Tickets → Lambda `generate-qr` (ký HMAC, lưu ảnh QR vào S3, gửi link qua SNS).
- Check-in: `POST /checkin` → Lambda `checkin` → xác minh HMAC + hạn → tra Blocklist → ghi có điều kiện vào Tickets (chống check-in trùng).
- Thống kê: `GET /stats`.

Chi tiết: [docs/design.md](docs/design.md).

## Cấu trúc thư mục

```
docs/            báo cáo, sơ đồ, quy ước, thiết kế, worklog
evidence/week1/  ảnh bằng chứng tuần 1
infra/           script dựng hạ tầng (sau này SAM/CloudFormation)
lambdas/         mã nguồn các hàm Lambda
web/checkin/     trang quét QR tại cổng
loadtest/        kịch bản load test (tuần 3–4)
```

## Dựng hạ tầng tuần 1

Trong AWS CloudShell (us-east-1):

```bash
bash infra/week1_setup.sh <MSSV> <email-nhan-thong-bao>
```

Xóa tài nguyên (chỉ dùng trên tài khoản kiểm thử):

```bash
bash infra/week1_teardown.sh <MSSV>
```

## Bảo mật

Không commit khóa HMAC, access key hay file `.env`. Khóa HMAC chỉ nằm trong AWS Secrets Manager (`eventqr/hmac-key`).

## Sử dụng AI

Một phần cấu trúc repo, script và bản nháp tài liệu được gợi ý bởi Claude (Anthropic); nhóm đã chạy thử trên Learner Lab và chịu trách nhiệm giải thích toàn bộ nội dung.
