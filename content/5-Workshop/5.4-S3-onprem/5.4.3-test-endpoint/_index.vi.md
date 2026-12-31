---
title: "Kiểm tra Container Logs trên CloudWatch"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

#### Kiểm tra Log Streams trên AWS Console

1. Mở dịch vụ **Amazon CloudWatch** tại **ap-southeast-1** và chọn **Log groups** ở thanh điều hướng bên trái.
2. Nhấn vào log group **/project-v/prod** đã được Terraform tạo sẵn.
3. Xác nhận log dạng JSON có cấu trúc xuất hiện trên ba stream riêng biệt do driver **awslogs** của Docker gửi lên (cấu hình qua tệp ghi đè **docker-compose.aws.yml**):
+ Stream **migrate** xác nhận các bản SQL migration 001 đến 004 đã chạy thành công trên Amazon RDS.
+ Stream **api** ghi lại thông báo khởi động Express, log các yêu cầu đi tới và hoạt động định tuyến đa nhà cung cấp LLM.
+ Stream **web** ghi lại hoạt động phục vụ của container frontend.
4. Kiểm tra cột **Retention** của **/project-v/prod** và xác nhận giá trị là **7 days**. Khoảng lưu giữ ngắn này giữ dung lượng log nằm gọn trong hạn mức 5 GB/tháng của CloudWatch Free Tier.

#### Kiểm tra nhanh bằng AWS CLI (Tùy chọn)

1. Nếu muốn kiểm tra từ terminal trên máy cá nhân, hãy liệt kê các log stream đang hoạt động bằng AWS CLI:

```powershell
aws logs describe-log-streams --log-group-name /project-v/prod --region ap-southeast-1 --profile project-v-cli
```

2. Một chi tiết thực tế đáng lưu ý nếu sau này bạn chỉnh sửa **docker-compose.aws.yml**: Docker Engine yêu cầu đúng tên tùy chọn **awslogs-stream** (đã phát hiện và khắc phục trong buổi diễn tập thực tế) để từng container đẩy log vào đúng stream riêng mà không bị lỗi khi khởi chạy.

> **Vị trí ảnh chụp màn hình:** Bổ sung ảnh chụp log group /project-v/prod trên Amazon CloudWatch hiển thị ba stream migrate, api, web cùng một số bản ghi log JSON mẫu.
