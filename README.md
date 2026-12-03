# Lab 9: Kubernetes & Triển khai Microservices — Ôn tập Tổng hợp

**Sinh viên:** Đặng Đức Mạnh — **MSSV:** DTC235180119

Môi trường: Windows 11, Docker Desktop, Minikube v1.39.0 (driver Docker, Kubernetes v1.37.0), kubectl v1.36.

## Cấu trúc

| File | Nội dung |
|------|----------|
| `deployment-nginx.yaml` | Deployment nginx 3 replicas (Bước 2) |
| `service-nginx.yaml` | Service ClusterIP `nginx-service` + NodePort `nginx-service-np` :30080 (Bước 3) |
| `service-nginx-lb.yaml` | Service LoadBalancer `nginx-service-lb` (dùng với `minikube tunnel`) |
| `student-api.yaml` | Deployment `student-api` ×2 + Service `api-svc` NodePort :30000 |
| `student-frontend.yaml` | Deployment `student-frontend` ×2 + Service `frontend-svc` NodePort :30081 |
| `devops-pipeline.html` | Sơ đồ DevOps pipeline hoàn chỉnh (Bước 7) |
| `screenshots/` | Ảnh minh chứng các bước |

## Các bước đã thực hiện

1. **Minikube + kubectl:** `minikube start --driver=docker --memory=4096 --cpus=2` → node `minikube` **Ready** (`01-minikube-ready.png`).
2. **Pod & Deployment:** `kubectl run my-first-pod`, sau đó `kubectl apply -f deployment-nginx.yaml` → 3/3 pods Running (`02-deployment-pods.png`).
   Self-healing: xóa 1 pod → Deployment tự tạo pod mới, vẫn đủ 3/3 (`03-self-healing.png`).
3. **Service:** ClusterIP, NodePort (`minikube service nginx-service-np --url`) và LoadBalancer (`minikube tunnel` → EXTERNAL-IP 127.0.0.1, `curl http://127.0.0.1` trả trang nginx) (`03b-services-nodeport-lb.png`).
4. **Microservices:** deploy `student-api`, lấy URL trình duyệt gọi được bằng `minikube service api-svc --url`, thay vào `fetch(...)` trong `student-frontend.yaml`, rồi deploy frontend (`04-microservices-all.png`). Trình duyệt hiển thị 3 sinh viên, "Connected to API ... K8s Microservices WORKING!" (`05-frontend-browser.png`).
   > URL `http://127.0.0.1:63091` trong `student-frontend.yaml` là cổng do `minikube service api-svc --url` cấp trên máy này; chạy lại trên máy khác cần thay bằng URL mới.
5. **Scale / Update / Rollback:** scale `student-api` lên 5 rồi về 2, `kubectl set image ... api=node:20-alpine` (rolling update), `kubectl rollout undo` quay về `node:18-alpine` (`06-scale-update.png`).
6. **Debug:** `kubectl logs`, `kubectl exec`, `kubectl describe pod`, `kubectl get events`, `kubectl top pods/nodes` (metrics-server) (`06b-debug-logs-exec.png`). Script `verify.sh` của lab: **9/9 PASS** (`06c-verify.png`).
7. **Ôn tập:** sơ đồ pipeline (`07-devops-pipeline.png`), bảng tổng kết và câu hỏi bên dưới.

## Bước 7 — Bảng tổng kết 9 bài

| Bài | Chủ đề | Công cụ chính | Lab đã làm | Kỹ năng đạt được |
|:---:|--------|---------------|:---:|------------------|
| 1 | Tổng quan DevOps | GitHub Actions, Pages | ✅ | CI/CD pipeline đầu tiên |
| 2 | Nguyên tắc CALMS | VS Code, Git, Docker | ✅ | Automation + Lean |
| 3 | IaC | Terraform, AWS | ✅ | Provision hạ tầng bằng code |
| 4 | Config Management | Ansible | ✅ | Quản lý cấu hình server |
| 5 | Version Control | Git, GitHub | ✅ | Git Flow + Code Review (Pull Request) |
| 6 | Testing | Postman, ZAP, SonarQube | ✅ | SAST + DAST + Functional test |
| 7 | CI | Jenkins, Nexus, Maven | ✅ | CI pipeline tự động |
| 8 | CD | Docker, Docker Compose, Docker Hub, Jenkins | ✅ | Container hóa + CD pipeline |
| 9 | Container Orchestration | Kubernetes, Minikube | ✅ | K8s + Microservices, scale, rollback |

## Bước 7 — Câu hỏi ôn tập

1. **Terraform khác Ansible thế nào?** Terraform dùng để *provision* hạ tầng (tạo VPC, EC2, security group...), quản lý theo state, khai báo trạng thái mong muốn. Ansible dùng để *cấu hình* server đã có (cài gói, sửa file, khởi động dịch vụ) qua SSH, không cần agent. Thường dùng Terraform tạo máy trước, sau đó Ansible cài đặt phần mềm lên máy đó.
2. **CI và CD khác nhau thế nào?** CI tự động build + test mỗi khi có commit để phát hiện lỗi sớm, đầu ra là artifact (.jar). CD lấy artifact/image đã qua CI để đóng gói, đẩy lên registry và triển khai tự động ra môi trường chạy, đầu ra là ứng dụng đang chạy (container).
3. **SAST và DAST khác nhau?** SAST (SonarQube) phân tích mã nguồn khi *không chạy* ứng dụng, tìm bug, code smell, lỗ hổng trong code. DAST (OWASP ZAP) tấn công thử ứng dụng *đang chạy* từ bên ngoài (XSS, header thiếu, cấu hình sai...).
4. **Tại sao cần Kubernetes khi đã có Docker?** Docker chạy và đóng gói container trên một máy. Kubernetes điều phối nhiều container trên nhiều máy: tự khởi động lại pod chết (self-healing), scale số replica, rolling update / rollback không downtime, service discovery và cân bằng tải qua Service.
5. **DevOps pipeline của em gồm những giai đoạn nào?** Plan → Code (Git/GitHub) → Build (Jenkins + Maven) → Test (unit test, SonarQube, ZAP) → Release (Docker image, Docker Hub) → Deploy (Jenkins CD, Kubernetes) → Operate (scale, update, rollback) → Monitor (logs, events, `kubectl top`) → quay lại Plan.

## Dọn dẹp

```bash
kubectl delete -f student-frontend.yaml -f student-api.yaml -f service-nginx-lb.yaml -f service-nginx.yaml -f deployment-nginx.yaml
minikube stop
```
