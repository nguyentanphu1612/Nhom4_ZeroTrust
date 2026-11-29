# 🛡️ NGHIÊN CỨU GIẢI PHÁP BẢO MẬT KẾT NỐI ZERO TRUST CHO ĐIỆN TOÁN ĐÁM MÂY

> **Đồ án môn học:** Điện toán đám mây  
> **Đơn vị:** Viện Công nghệ số – Trường Đại học Thủ Dầu Một  
> **Giảng viên hướng dẫn:** ThS. Nguyễn Xuân Cường  
> **Nhóm thực hiện:** Nhóm 4  

---

## 📌 1. Phạm vi đề tài & Ghi chú về Mô hình Mô phỏng

Repository này lưu trữ **tài liệu thiết kế kiến trúc** và **video mô phỏng trực quan (Interactive Simulation)** cho giải pháp bảo mật kết nối **Zero Trust** trên nền tảng Điện toán đám mây, được xây dựng dựa trên khung kiến trúc tham chiếu chuẩn **NIST SP 800-207**.

### Tại sao nhóm lựa chọn phương pháp Thiết kế Kiến trúc & Mô phỏng thay vì triển khai cụm Server thực tế?

Trong thực tế, để vận hành đồng bộ một hệ sinh thái Zero Trust hoàn chỉnh cho cả hai luồng lưu lượng **North-South** và **East-West** đòi hỏi một cụm hạ tầng đa nút (Multi-node Cluster) với chi phí tài nguyên phần cứng (RAM, CPU) rất lớn:

| Thành phần kiến trúc (NIST SP 800-207) | Công cụ triển khai thực tế | Mức tiêu tốn tài nguyên tối thiểu (Ước tính) |
| :--- | :--- | :--- |
| **Hạ tầng điều phối (Cloud Workloads)** | Kubernetes Cluster (1 Master + 2 Workers) | ~4 GB – 6 GB RAM, 4 vCPU |
| **Lớp 1: Xác thực & Thiết bị (IAM)** | Keycloak (OIDC / OAuth 2.0 / MFA) | ~1.5 GB – 2 GB RAM, 1 vCPU |
| **Mặt phẳng điều khiển (PE & PEP/ZTNA)** | Open Policy Agent (OPA) + Pomerium / Envoy | ~1 GB – 1.5 GB RAM, 1 vCPU |
| **Lớp 2: Service Mesh & mTLS (East-West)** | Istio Control Plane + Envoy Sidecar Proxies | ~2 GB – 4 GB RAM, 2 vCPU |
| **Lớp 3: Giám sát liên tục (SIEM)** | Elastic Stack (ELK) / Wazuh + Prometheus | ~6 GB – 8 GB RAM, 4 vCPU |
| **Tổng cộng hạ tầng tối thiểu để chạy ổn định** | **Toàn bộ hệ sinh thái tích hợp** | **~16 GB – 24 GB+ RAM (chưa tính OS & tải kiểm thử)** |

Do giới hạn về cấu hình phần cứng máy tính cá nhân, **đề tài này tập trung vào việc nghiên cứu chuyên sâu kiến trúc, xây dựng công thức lượng hóa Điểm tin cậy động (*Dynamic Trust Score*) và mô hình hóa ma trận đối chứng 8 trường hợp (TH1 – TH8)** nhằm chứng minh tính đúng đắn của mô hình về mặt nguyên lý trước khi triển khai thực tế trên hạ tầng Cloud quy mô lớn.

---

## 🎥 2. Video Mô phỏng Kiến trúc & Ma trận 8 trường hợp (TH1 – TH8)


https://github.com/user-attachments/assets/cb2f0ebd-5fe5-4a96-934b-142b05acb3ea



### Nội dung thể hiện trong Video:
* **Tách biệt hai mặt phẳng theo chuẩn NIST SP 800-207:**
  * **Data Plane (Mặt phẳng dữ liệu):** Luồng kết nối từ *Subject (Người dùng/Thiết bị)* $\rightarrow$ chốt chặn *PEP / ZTNA Gateway* $\rightarrow$ *Cloud Workloads (Microservices)*.
  * **Control Plane (Mặt phẳng điều khiển):** Quá trình thẩm định và điều phối giữa *Policy Engine (PE)*, *Policy Admin (PA)* và hệ thống giám sát *SIEM & Trust*.
* **Kiểm thử đối chứng 8 trường hợp cấu hình:**
  * **TH1 (Bật cả 3 lớp IAM, mTLS, SIEM):** Mô hình Zero Trust hoàn chỉnh – Đạt mức độ an toàn tối ưu (100%).
  * **TH5 (Chỉ bật IAM, tắt mTLS & SIEM):** Mô hình đối chứng đại diện cho **VPN/Firewall truyền thống** – Bộc lộ lỗ hổng nghiêm trọng ở luồng nội bộ (di chuyển ngang, nghe lén) và thiếu giám sát thu hồi phiên.
  * **TH2, TH3, TH4, TH6, TH7, TH8:** Mô phỏng trực quan các điểm nghẽn và lỗ hổng bảo mật phát sinh (hiển thị bằng đường cảnh báo đỏ) khi khuyết thiếu một hoặc nhiều lớp phòng thủ.

---
