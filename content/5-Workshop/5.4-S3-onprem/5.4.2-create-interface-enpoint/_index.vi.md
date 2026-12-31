---
title: "Kiểm tra EC2 bằng SSM Session Manager"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

Khi cần kiểm tra sự cố trên máy chủ — hoặc đơn giản là muốn xem trực tiếp trạng thái container — bạn kết nối qua **AWS Systems Manager Session Manager** thay vì dùng SSH.

1. Mở **AWS Management Console** tại vùng **Asia Pacific (Singapore) ap-southeast-1** và tìm kiếm dịch vụ **Systems Manager**.
2. Ở thanh điều hướng bên trái, dưới mục **Node Management**, chọn **Session Manager**, sau đó bấm **Start session**.
3. Chọn máy chủ Amazon EC2 của Project V đang chạy và bấm **Start session** để mở phiên shell có ghi nhật ký kiểm toán ngay trên trình duyệt.


4. Xem phần cuối nhật ký khởi tạo cloud-init và kiểm tra toàn bộ các container Docker trên máy chủ:

```bash
sudo tail -n 50 /var/log/cloud-init-output.log
sudo docker ps -a
```

+ Xác nhận **project_v_migrate** đã thoát với mã trạng thái **0** sau khi chạy xong SQL migrations 001 đến 004.
+ Xác nhận **project-v-api**, **project-v-web** và **Caddy** đều ở trạng thái **Up**.

5. Xác nhận script khởi tạo đã ghi tệp môi trường chạy xuống máy chủ mà không in giá trị secrets ra màn hình:

```bash
ls -l /opt/project-v/.env.prod
```

6. Bấm **Terminate** sau khi hoàn tất để đóng phiên Session Manager gọn gàng.

> **Vị trí ảnh chụp màn hình:** Bổ sung ảnh chụp cửa sổ SSM Session Manager trên trình duyệt hiển thị kết quả lệnh sudo docker ps -a với project_v_migrate exited (0) và project-v-api, project-v-web cùng Caddy đang chạy.

Sau khi xác nhận các container đang chạy khỏe trên máy chủ, bước tiếp theo sẽ kiểm tra cách log của chúng được đẩy về Amazon CloudWatch Logs.
