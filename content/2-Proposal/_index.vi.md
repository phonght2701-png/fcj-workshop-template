---
title: "Bản đề xuất"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Project V
## Nền tảng Điều phối AI Hợp nhất & Knowledge Vault

### 1. Tóm tắt điều hành
**Project V** là không gian làm việc AI hợp nhất tích hợp Retrieval-Augmented Generation (RAG), xây dựng cho lập trình viên, sinh viên và các nhóm nhỏ muốn định tuyến đa mô hình LLM mà không bị phân tán tab trình duyệt, phụ thuộc vào một nhà cung cấp duy nhất hay phát sinh chi phí đám mây khó kiểm soát. Hệ thống kết hợp giao diện React (Vite) Chat Arena, backend Node.js/Express điều phối trạng thái bằng LangGraph, cùng cơ sở dữ liệu PostgreSQL 16 (pgvector) làm Knowledge Vault lưu trữ tài liệu gốc trên Amazon S3.

Thay vì cấu hình thủ công trên AWS Console hay mở cổng SSH với khóa tĩnh, toàn bộ hạ tầng tại ap-southeast-1 (Singapore) được định nghĩa bằng mã nguồn với Terraform. Kiến trúc ghép nối một máy chủ Amazon EC2 t3.micro đã siết chặt bảo mật (tự động cấp HTTPS bằng Caddy) với một Amazon RDS PostgreSQL nội bộ, AWS Systems Manager (SSM) Parameter Store và Session Manager, Amazon CloudWatch Logs, cùng luồng triển khai zero-SSH qua GitHub Actions OIDC. Thiết kế này hỗ trợ chu trình demo theo nhu cầu ở mức $0.00/tháng (chạy terraform destroy giữa các phiên) và có thể chuyển sang chế độ public launch (Elastic IP, custom domain, sao lưu RDS tự động) chỉ bằng cách bật ba biến Terraform.

### 2. Tuyên bố vấn đề
### Vấn đề hiện tại
Quy trình làm việc với AI hiện nay thường bị chia nhỏ trên nhiều giao diện web tách biệt như Gemini, Groq và OpenRouter. Giới hạn tốc độ giữa các nền tảng không đồng bộ, lịch sử hội thoại nằm rải rác và không có bộ nhớ tài liệu dùng chung giữa các mô hình. Các công cụ SaaS đa mô hình thương mại buộc nhóm nhỏ trả phí định kỳ theo từng tài khoản, trong khi các bản dựng tự host lại dễ vướng lỗi bảo mật như lưu cứng secret trong tệp .env, mở công khai cơ sở dữ liệu ra internet, để mở cổng SSH 22 và quên tắt tài nguyên đám mây gây phát sinh chi phí ngoài ý muốn.

### Giải pháp
Project V gom việc định tuyến đa nhà cung cấp LLM và RAG tài liệu vào một ứng dụng web tự host duy nhất, triển khai trên AWS bằng Terraform:
* **Định tuyến đa nhà cung cấp & Luồng xử lý:** Chuyển đổi linh hoạt giữa Gemini, Groq và OpenRouter theo thứ tự ưu tiên dự phòng (provider_priority), phát luồng phản hồi theo thời gian thực qua SSE (/api/chat/stream) và lưu bền vững trạng thái workflow trong PostgreSQL bằng LangGraph (langgraph_state_table, pending_actions, sessions).
* **Vector Knowledge Vault (RAG):** Lưu tệp gốc người dùng tải lên trong một Amazon S3 bucket nội bộ có mã hóa, đồng thời lập chỉ mục vector 768/1536 chiều trong PostgreSQL (pgvector, document_memories) để truy xuất ngữ nghĩa.
* **Quản trị hạn mức & BYOK:** Ghi nhận số token và độ trễ trong telemetry_logs, kết hợp cơ chế Bring-Your-Own-Key (BYOK) để người vận hành không phải gánh hóa đơn LLM API vượt tầm kiểm soát.
* **Vận hành đám mây Zero-SSH:** Đóng mặc định cổng SSH 22, dùng EC2 IAM role không khóa tĩnh và SSM SecureString cho secrets, gom toàn bộ container logs về Amazon CloudWatch Logs, và kích hoạt cập nhật qua GitHub Actions OIDC kết hợp SSM Run Command.

### Lợi ích và Hoàn vốn đầu tư (ROI)
Project V loại bỏ phí thuê bao SaaS theo đầu người cho nhóm nhỏ và cung cấp một mẫu kiến trúc Infrastructure as Code trên AWS có thể tái sử dụng cho các ứng dụng AI. Vì người dùng tự mang khóa miễn phí hoặc trả theo mức dùng (Gemini, Groq, OpenRouter), đồng thời hạ tầng AWS dựng xong trong khoảng 5–8 phút bằng terraform apply và xóa sạch về $0.00/tháng bằng terraform destroy, chi phí thử nghiệm và demo gần như bằng không. Ngay cả khi giữ chạy 24/7 tại ap-southeast-1, toàn bộ hệ thống RAG có HTTPS chỉ tốn khoảng $32.70/tháng trước tín dụng Free Tier — xấp xỉ một gói thuê bao AI Pro cá nhân.

### 3. Kiến trúc giải pháp
Project V chạy một ngăn xếp web đóng gói bằng container tại ap-southeast-1 (Singapore) với ranh giới mạng chặt chẽ và không lưu bất kỳ khóa truy cập AWS tĩnh nào trên máy chủ. Lưu lượng HTTP/HTTPS công khai đi qua Caddy trên Amazon EC2; Caddy tự động cấp chứng chỉ TLS Let's Encrypt rồi chuyển tiếp yêu cầu tới giao diện React (project-v-web) và API Node.js (project-v-api). Lớp API kết nối nội bộ tới Amazon RDS PostgreSQL (pgvector) bên trong VPC thông qua quy tắc Security Group, đồng thời dùng IAM role gắn trên EC2 Instance Profile để truy cập Amazon S3, SSM Parameter Store và Amazon CloudWatch Logs.

![Kiến trúc Giải pháp AWS của Project V](/fcaj-internship-report/images/project-v-architecture.png)
*Hình 1: Kiến trúc Giải pháp AWS của Project V tại ap-southeast-1 (Singapore) — ngăn xếp zero-SSH quản lý bằng Terraform gồm Amazon EC2 (Caddy HTTPS), Amazon RDS PostgreSQL (pgvector), Amazon S3, SSM, Amazon CloudWatch Logs và GitHub Actions OIDC.*

### Các dịch vụ AWS sử dụng
* **Amazon EC2 (t3.micro, Ubuntu 24.04 LTS):** Chạy Docker Engine và Caddy đóng vai trò reverse proxy tự động cấp HTTPS, kéo ảnh container project-v-web và project-v-api từ GitHub Container Registry (GHCR). Bắt buộc IMDSv2 và dùng ổ gốc gp3 dung lượng 20 GB có mã hóa.
* **Amazon RDS (PostgreSQL 16, db.t4g.micro):** Cơ sở dữ liệu quan hệ kiêm lưu trữ vector được quản lý (pgvector) với 20 GB lưu trữ gp3 mã hóa, publicly_accessible = false và chỉ mở cổng 5432 cho Security Group của EC2.
* **Amazon S3 (Standard):** Bucket Knowledge Vault nội bộ cấu hình BucketOwnerEnforced, mã hóa phía máy chủ AES256 và chặn toàn bộ truy cập công khai để lưu tài liệu nguồn tải lên.
* **AWS Systems Manager (Parameter Store, Session Manager, Run Command):** Lưu secrets môi trường production dưới đường dẫn /project-v/prod/* ở dạng SecureString có mã hóa, cung cấp phiên shell có ghi nhật ký kiểm toán khi cổng 22 đóng, và chạy lệnh triển khai từ xa không cần SSH.
* **Amazon CloudWatch Logs (/project-v/prod):** Tập trung log JSON có cấu trúc từ các container migrate, api và web thông qua driver awslogs của Docker với chính sách lưu giữ 7 ngày để kiểm soát chi phí lưu trữ.
* **AWS IAM & OIDC:** Gắn instance profile phân quyền tối thiểu, không dùng khóa tĩnh (ProjectV-EC2-Role) cho EC2 và hỗ trợ IAM role triển khai qua GitHub OIDC tùy chọn để GitHub Secrets không bao giờ phải lưu khóa AWS tĩnh.
* **Amazon VPC & Elastic IP (Tùy chọn):** Cô lập RDS khỏi internet công khai bằng cơ chế nối chuỗi Security Group, đồng thời cung cấp tùy chọn aws_eip tĩnh và custom_domain khi mở public launch.

### Thiết kế thành phần
* **Frontend & Reverse Proxy (project-v-web + Caddy):** Phục vụ ứng dụng SPA Chat Arena viết bằng React/Vite phía sau Caddy; Caddy tự động cấp chứng chỉ TLS Let's Encrypt và bật HTTP/3 (QUIC). Mặc định dùng tên miền <dashed-ip>.sslip.io ở chế độ demo và tự động chuyển sang custom_domain khi được cấu hình.
* **Backend API & Bộ điều phối Agent (project-v-api):** Máy chủ Node.js/Express xử lý xác thực JWT (HS256) và OAuth2 qua Google/GitHub, chuyển trạng thái LangGraph, phát luồng token qua SSE, chạy pipeline tạo embedding tài liệu và theo dõi hạn mức trong telemetry_logs.
* **Trình chạy Migration cơ sở dữ liệu (project_v_migrate):** Container chạy ngắn hạn thực thi các bản SQL migration có đánh phiên bản (001–004) trên RDS ở mỗi lần khởi động hoặc triển khai trước khi API nhận lưu lượng.
* **Khởi tạo tự động không cần thao tác tay (seed-ssm.ps1 + sync-and-up.sh):** Người vận hành chạy seed-ssm.ps1 một lần để nạp secrets đã mã hóa lên SSM Parameter Store. Khi EC2 khởi động hoặc cập nhật, sync-and-up.sh đọc các tham số từ SSM, ghi tệp .env.prod, kéo ảnh dựng sẵn từ GHCR và khởi chạy hệ thống bằng docker-compose.release.yml ghép chồng docker-compose.aws.yml.
* **Quy trình CI/CD (GitHub Actions + GHCR):** Dựng và đẩy ảnh container gắn phiên bản lên GHCR mỗi khi có release tag. Khi kích hoạt, deploy-aws.yml đảm nhận IAM role qua GitHub OIDC rồi gọi /opt/project-v/sync-and-up.sh trên EC2 bằng SSM Run Command.

### 4. Triển khai kỹ thuật
**Các giai đoạn triển khai**

1. **Giai đoạn 1 — Nền tảng & Phát triển cục bộ:** Thiết kế lược đồ PostgreSQL và các bản migration 001–004, xây dựng xác thực JWT cùng Google/GitHub OAuth2 trên Express, phát triển giao diện React Chat Arena và đóng gói môi trường cục bộ với Docker Compose.
2. **Giai đoạn 2 — AI đa nhà cung cấp & Knowledge Vault:** Bổ sung định tuyến ưu tiên qua Gemini, Groq và OpenRouter, tích hợp lưu trạng thái LangGraph và phát luồng SSE, dựng pipeline nạp tài liệu S3 + pgvector và thêm cơ chế giới hạn hạn mức với telemetry_logs.
3. **Giai đoạn 3 — Đóng gói phát hành & AWS IaC:** Xuất bản ảnh project-v-api và project-v-web lên GHCR, viết bộ cấu hình Terraform trong infra/, tạo script seed-ssm.ps1 (nạp SSM Parameter Store) và sync-and-up.sh (kéo secrets rồi chạy container trên EC2), bổ sung tệp ghi đè docker-compose.aws.yml cho CloudWatch Logs và thiết lập workflow GitHub Actions OIDC deploy-aws.yml.
4. **Giai đoạn 4 — Diễn tập thực tế, Gia cố bảo mật & Cờ chuyển đổi Launch:** Triển khai trọn vẹn hệ thống tại ap-southeast-1, xử lý lỗi null của biến kms_key_arn trong Terraform và tùy chọn driver awslogs-stream của Docker Engine, kiểm chứng HTTPS tự động cùng luồng log CloudWatch, bổ sung ba cờ tùy chọn enable_elastic_ip, custom_domain, production_mode và kiểm tra xóa sạch về $0.00.

**Yêu cầu kỹ thuật**
- Ứng dụng và môi trường chạy: Backend Node.js/Express, frontend React/Vite, PostgreSQL 16 tích hợp pgvector, Caddy phiên bản 2 làm reverse proxy, Docker Engine cùng Docker Compose phiên bản 2 để dựng và chạy container, và GitHub Container Registry để lưu trữ ảnh.
- Về hạ tầng trên AWS: Sử dụng Terraform phiên bản 1.17 trở lên với provider aws phiên bản khoảng 5.100, đi kèm các script PowerShell và Bash kết hợp GitHub Actions dùng OIDC để nhận quyền IAM role cần thiết.
- Về bảo mật: Không mở truy cập SSH tới EC2, bắt buộc dùng IMDSv2, giới hạn quyền IAM trên các tài nguyên mang tiền tố project-v/prod. Secrets được mã hóa và lưu trên SSM Parameter Store ở kiểu SecureString, đồng thời tách riêng khóa LOCAL_KMS_KEY để bọc khóa BYOK của người dùng. Mã nguồn hạ tầng được giữ tách biệt với mã ứng dụng để tránh xung đột khi hợp nhất tính năng vào nhánh main.

### 5. Lộ trình & Mốc triển khai
**Tiến độ dự án**
- Giai đoạn 1, Lõi ứng dụng & Xác thực (Tuần 1–2, đầu tháng 11/2026): Migration cơ sở dữ liệu (001–004), JWT + Google/GitHub OAuth2, giao diện React Chat Arena, ngăn xếp Docker Compose cục bộ.
- Giai đoạn 2, Định tuyến AI & RAG (Tuần 3–4, cuối tháng 11/2026): Định tuyến đa nhà cung cấp (Gemini/Groq/OpenRouter), bảng trạng thái LangGraph, phát luồng SSE, Knowledge Vault dùng pgvector, ghi nhận telemetry.
- Giai đoạn 3, Phát hành & AWS IaC (Tuần 5–6, đầu tháng 12/2026): Đóng gói bản phát hành v1.0.0 trên GHCR, viết Terraform IaC (infra/), khởi động qua SSM Parameter Store, ghi đè CloudWatch Logs, workflow GitHub Actions OIDC.
- Giai đoạn 4, Kiểm chứng & Bàn giao (Tuần 7–8, cuối tháng 12/2026): Diễn tập trực tiếp trên ap-southeast-1 và sửa lỗi, kiểm chứng HTTPS cùng CloudWatch, thêm cờ tùy chọn Elastic IP / custom domain / RDS production_mode, kiểm thử xóa sạch về $0.00 và hoàn thiện tài liệu workshop/báo cáo.

### 6. Ước tính ngân sách
Bạn có thể xem bảng ước tính trực tiếp trên [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=8c2e71734d5147827573f926fa9d6f0b9d536047),

hoặc mở [Tệp Ước tính Ngân sách (PDF)](/fcaj-internship-report/images/project-v-budget.pdf).

### Chi phí hạ tầng
- **Các dịch vụ AWS (ap-southeast-1 — Singapore, tính theo On-Demand 24/7 trước tín dụng Free Tier):**
    - Amazon EC2: khoảng $11.56/tháng (1 máy chủ Linux chạy 730 giờ/tháng, Docker Engine, Caddy reverse proxy).
    - Amazon VPC: khoảng $3.65/tháng (1 địa chỉ public IPv4 đang sử dụng ở mức $0.005/giờ).
    - Amazon RDS for PostgreSQL 16: khoảng $21.01/tháng (khoảng $18.25 tính toán + khoảng $2.76 lưu trữ mã hóa).
    - Amazon S3 (Standard): khoảng $0.13/tháng (khoảng 5 GB tài liệu Knowledge Vault và khoảng 2.000 lượt yêu cầu).
    - Amazon CloudWatch Logs: khoảng $0.00/tháng (lưu giữ 7 ngày, nằm trong hạn mức 5 GB/tháng của Free Tier).
    - AWS Systems Manager: $0.00/tháng (tham số SecureString chuẩn; quản lý EC2 không phát sinh thêm phí Systems Manager).
    - AWS IAM & GitHub OIDC: $0.00/tháng (EC2 instance profile không khóa tĩnh và IAM role triển khai liên kết).
    - Lưu lượng truyền dữ liệu ra ngoài (Data Transfer Out): khoảng $0.00/tháng (dưới hạn mức 100 GB/tháng của Free Tier).

**Tổng (Chế độ chạy 24/7):** khoảng $36.35/tháng (khoảng $436.20/12 tháng).

**Tổng (Chế độ Demo tắt tài nguyên):** $0.00/tháng ($0.00/12 tháng).

**Phần cứng & Bản quyền phần mềm:** $0.00 một lần.

**Chi phí LLM API:** $0.00 chi phí cố định cho người vận hành nhờ mô hình Bring-Your-Own-Key.

### 7. Đánh giá rủi ro
#### Ma trận rủi ro
- **Nhà cung cấp LLM gián đoạn hoặc chạm giới hạn tốc độ:** Mức ảnh hưởng cao, xác suất trung bình.
- **Rò rỉ thông tin xác thực hoặc truy cập máy chủ trái phép:** Mức ảnh hưởng cao, xác suất thấp.
- **Phát sinh chi phí nhàn rỗi hoặc quên tắt tài nguyên AWS:** Mức ảnh hưởng trung bình, xác suất trung bình.
- **Gián đoạn đơn nút (t3.micro / RDS Single-AZ):** Mức ảnh hưởng trung bình, xác suất thấp đến trung bình.
- **Xóa nhầm cơ sở dữ liệu hoặc lỗi migration lược đồ:** Mức ảnh hưởng cao, xác suất thấp.

#### Chiến lược giảm thiểu
- **Nhà cung cấp LLM:** Định tuyến dự phòng theo độ ưu tiên (provider_priority) qua Gemini, Groq và OpenRouter, kết hợp theo dõi token và hạn mức trong telemetry_logs để chặn yêu cầu vượt ngưỡng.
- **Bảo mật & Quyền truy cập:** Đóng mặc định cổng SSH 22, bắt buộc IMDSv2 trên EC2, cô lập RDS nội bộ bằng nối chuỗi Security Group, gắn IAM role phân quyền tối thiểu (ProjectV-EC2-Role), lưu secrets dạng SSM SecureString (kèm LOCAL_KMS_KEY bọc khóa BYOK người dùng trong PostgreSQL) và dùng GitHub Actions OIDC thay cho khóa AWS tĩnh.
- **Kiểm soát chi phí:** Giới hạn lưu log CloudWatch 7 ngày, đặt cảnh báo ngân sách với AWS Budgets và dùng Terraform xóa hạ tầng giữa các phiên demo.
- **Tính sẵn sàng & Quy mô:** Sử dụng ảnh dựng sẵn trên GHCR để giữ mức tiêu thụ RAM ổn định trên t3.micro, đồng thời tách container phi trạng thái khỏi dữ liệu bền vững trên RDS và S3.
- **An toàn dữ liệu:** Cung cấp cờ Terraform tùy chọn production_mode để bật sao lưu RDS tự động 7 ngày, chụp snapshot cuối trước khi xóa (project-v-db-final-snapshot) và bật deletion_protection = true khi đã có dữ liệu người dùng thực.

#### Kế hoạch dự phòng
- **Nếu một nhà cung cấp LLM lỗi hoặc hết hạn mức:** Tự động chuyển sang nhà cung cấp tiếp theo trong provider_priority hoặc thông báo người dùng đổi/cập nhật khóa BYOK.
- **Nếu bản triển khai gặp lỗi hoặc container không khởi động:** Quay lại phiên bản ảnh GHCR đã gắn tag trước đó (ví dụ v1.0.0) qua workflow deploy-aws.yml hoặc chạy lại /opt/project-v/sync-and-up.sh bằng SSM Session Manager.
- **Nếu AWS gián đoạn hoặc ngân sách demo cạn:** Chạy nguyên ngăn xếp container giống hệt tại máy cục bộ bằng docker-compose.release.yml (--profile local-db) không phụ thuộc AWS, hoặc chạy terraform destroy để dừng tính phí theo giờ của EC2, RDS và IPv4 trong khi vẫn giữ nguyên tham số SSM dưới /project-v/prod/*.
- **Nếu nghi ngờ rò rỉ thông tin xác thực:** Xoay vòng giá trị bằng seed-ssm.ps1 rồi chạy lại sync-and-up.sh qua SSM Run Command để làm mới .env.prod và khởi động lại container.
- **Nếu dữ liệu RDS hỏng hoặc bị xóa nhầm (khi bật production_mode):** Khôi phục PostgreSQL từ bản sao lưu tự động của RDS hoặc snapshot cuối cùng.

### 8. Kết quả kỳ vọng
#### Cải tiến kỹ thuật
- **Quy trình AI & RAG hợp nhất:** Thay thế các tab chat rời rạc theo từng nhà cung cấp bằng một không gian làm việc duy nhất hỗ trợ định tuyến đa LLM theo ưu tiên, phản hồi streaming, lưu trạng thái LangGraph và truy xuất tài liệu pgvector dựa trên lưu trữ S3 nội bộ.
- **Vận hành Zero-SSH có thể tái lập:** Thay việc cấu hình tay trên AWS Console bằng Terraform IaC (infra/), giúp dựng đồng nhất toàn bộ ngăn xếp HTTPS (EC2, Caddy, RDS, S3, SSM, CloudWatch) trong khoảng 5–8 phút và xóa sạch khi không dùng.
- **Triển khai dễ quan sát và gia cố bảo mật:** Đẩy log container có cấu trúc về Amazon CloudWatch Logs (/project-v/prod) mà không mở SSH, không lưu khóa AWS tĩnh trên GitHub và không để lộ cổng cơ sở dữ liệu ra internet.
- **Linh hoạt mở rộng và lộ trình công bố:** Dễ dàng nâng cấu hình máy chủ bằng cách đổi biến ec2_instance_type (ví dụ từ t3.micro lên t3.small hoặc t3.medium), đồng thời chuyển từ bản demo sslip.io sang tên miền riêng qua ba cờ Terraform tùy chọn (enable_elastic_ip, custom_domain, production_mode).

#### Giá trị dài hạn
- **Kiến trúc tham chiếu Cloud + AI tái sử dụng:** Cung cấp bản thiết kế đã kiểm chứng kết hợp đóng gói Docker tự host (docker-compose.release.yml) với AWS IaC hướng vận hành thực tế cho các dự án nhóm hoặc hồ sơ năng lực sau này.
- **Mở rộng nhóm không xung đột:** Việc tách infra/ khỏi client/ và server/ giúp các thành viên phát triển tính năng thoải mái bổ sung mô hình mới, giao diện và cải tiến RAG trên các nhánh riêng mà không làm gãy luồng triển khai.
- **Mức chi phí thực tế dễ tiếp cận:** Chứng minh nhóm sinh viên hoặc startup nhỏ hoàn toàn có thể vận hành nền tảng RAG đa nhà cung cấp có HTTPS ở mức $0.00/tháng khi nhàn rỗi hoặc khoảng $36/tháng khi chạy 24/7 (trước tín dụng), tránh chi phí SaaS theo đầu người và vẫn còn dư địa nâng lên Multi-AZ hoặc thêm lớp CDN khi lưu lượng tăng.
