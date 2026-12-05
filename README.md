# ĐỒ ÁN CUỐI KỲ CLOUD COMPUTING (ĐỢT 2 - HK1 2026-2027)
**Đề tài:** Automated start/stop of resources on a class schedule to save budget (Group: DevOps & IaC)  
**Giảng viên hướng dẫn:** Thầy Huỳnh Xuân Phụng  
**Sinh viên thực hiện:** Lê Quốc Cường - MSSV: `24110174` (Trưởng nhóm)

---

## 1. GIẢI THÍCH CÁC KHÁI NIỆM CƠ BẢN (HIỂU BẢN CHẤT ĐỂ VẤN ĐÁP)

1. **Bài toán thực tế là gì?**  
   Trên AWS Learner Lab (ngân sách giới hạn **$50**), sinh viên hay tạo máy chủ EC2, cơ sở dữ liệu RDS, hoặc SageMaker Notebook để học rồi **quên tắt** khi hết giờ học. Các dịch vụ này vẫn tính tiền theo giờ kể cả khi không ai dùng tới. Đề tài này xây dựng một hệ thống tự động bật tài nguyên khi tới giờ học và tự động tắt khi hết giờ dựa vào nhãn (**Tag**) gắn trên từng tài nguyên.

2. **Vai trò từng dịch vụ AWS trong hệ thống:**
   * **Resource Tags (`Schedule`, `Project`, `Owner`):** Là cái nhãn dán lên từng EC2, RDS, SageMaker (ví dụ `Schedule = class-hours`). Thay vì viết cứng ID từng máy vào code, Lambda chỉ cần quét xem máy nào có nhãn này thì mới bật/tắt.
   * **Amazon EventBridge (Schedule Rule):** Đóng vai trò như "chiếc đồng hồ báo thức" chạy theo lịch Cron (ví dụ: 07:00 sáng thứ 2–7 gọi bật máy; 17:30 chiều gọi tắt máy; 21:00 tối chạy quét kiểm tra xem còn máy nào chạy sót không).
   * **AWS Lambda (Python `boto3`):** Là nơi chạy đoạn code xử lý chính. Khi được EventBridge đánh thức, Lambda dùng thư viện `boto3` gọi API của EC2, RDS, SageMaker để kiểm tra trạng thái và ra lệnh `Start` hoặc `Stop`.
   * **IAM `LabRole`:** Vì Learner Lab cấm tự tạo Role mới, toàn bộ hàm Lambda sẽ dùng chung quyền **`LabRole`** có sẵn để được phép đọc/bật/tắt các dịch vụ trên.
   * **Amazon CloudWatch (Custom Metrics & Alarms):** Mỗi lần Lambda bật hoặc tắt thành công/thất bại, nó gửi một con số thống kê (Metric) lên CloudWatch. Nếu lệnh tắt bị lỗi hoặc phát hiện tài nguyên vẫn còn chạy ngoài giờ học, CloudWatch/EventBridge sẽ bật báo động.
   * **Amazon SNS (Simple Notification Service):** Kênh gửi email thông báo hàng ngày: liệt kê danh sách các tài nguyên đang chạy, báo kết quả bật/tắt, và gửi cảnh báo khẩn nếu có tài nguyên không chịu tắt.
   * **AWS CloudFormation (IaC):** Thay vì bấm tay từng dịch vụ trên web, toàn bộ cấu hình (Lambda, EventBridge, SNS, CloudWatch Alarm) được viết thành **1 file YAML mẫu duy nhất**. Khi cần dùng chỉ việc chạy tạo Stack là có đủ hết; khi không dùng nữa xóa Stack là sạch sẽ, không tốn tiền thừa.

---

## 2. KIẾN TRÚC TỔNG QUAN & HƯỚNG ĐI KỸ THUẬT

Luồng chạy của hệ thống gồm 2 nhánh chính:
1. **Luồng Bật/Tắt theo lịch:**  
   `EventBridge (Cron)` ➔ `Lambda (boto3 quét Tag Schedule)` ➔ `EC2 / RDS / SageMaker (Start hoặc Stop)` ➔ `Đẩy Metric lên CloudWatch` + `Gửi báo cáo qua SNS Email`.
2. **Luồng Giám sát & Cảnh báo (Yêu cầu nâng cao):**  
   `CloudWatch Alarm (bắt lỗi Lambda / lỗi Stop / tài nguyên chạy quá giờ)` ➔ `SNS Topic` ➔ `Gửi Email cảnh báo ngay cho sinh viên`.

---

## 3. CHIẾN LƯỢC BẢO VỆ NGÂN SÁCH $50 LEARNER LAB (TRÁNH MẤT TIỀN OAN)

Ngân sách $50 dùng cho cả 4 tuần rất dễ cạn nếu để quên tài nguyên đắt tiền chạy ngầm. Cần tuân thủ 5 nguyên tắc sống còn sau:
1. **Chỉ dùng cấu hình nhỏ nhất (Free/Low-cost Tier):**
   * EC2: Chỉ dùng `t2.micro` hoặc `t3.micro` (~$0.01/giờ), ổ đĩa EBS tối đa 8–20 GB `gp3`.
   * RDS: Chỉ dùng `db.t3.micro` Single-AZ (~$0.017/giờ). *Lưu ý:* AWS RDS sau khi Stop sẽ **tự động bật lại sau 7 ngày**, nên cuối mỗi tuần hoặc khi chưa test tới thì nên xóa RDS (chụp snapshot nếu cần) hoặc theo dõi sát.
   * SageMaker Notebook: Dùng `ml.t2.medium` hoặc `ml.t3.medium` (~$0.05/giờ — **đắt nhất trong 3 loại**). Chỉ tạo ra lúc test script Tuần 2–4, test xong phải Stop/Delete ngay.
2. **Mẹo tránh mất tiền khi quên tắt Lab:**
   * Sau mỗi buổi làm việc, **luôn mở CloudFormation xóa Stack** (nếu đã đóng gói) hoặc vào kiểm tra lại bảng điều khiển EC2, RDS, SageMaker ở đúng Region (`us-east-1`) đảm bảo tất cả đều `Stopped` hoặc `Terminated`.
   * Không tắt ngang trình duyệt mà chưa kiểm tra, vì tài nguyên vẫn chạy bên trong Learner Lab ngay cả khi hết giờ session (một số dịch vụ như RDS/SageMaker vẫn giữ trạng thái chạy khi bạn bật lại session mới nếu không Stop).
3. **Bật Billing Alert / Kiểm tra chi phí đầu mỗi buổi:** Vào trang chủ **Learner Lab -> AWS Details / Billing** xem số dư $50 còn bao nhiêu trước khi bắt đầu test.

---

## 4. CẤU TRÚC THƯ MỤC DỰ ÁN (ĐẨY LÊN GITHUB)
```text
doancuoiki/
├── README.md                  # Tài liệu giải thích tổng quan & hướng đi
├── KE_HOACH_4_TUAN.md         # Kế hoạch chi tiết từng tuần khớp lịch nộp
├── AI_USAGE_LOG.md            # Nhật ký khai báo AI & Prompt trung thực
├── src/                       # Mã nguồn Python Lambda (boto3)
├── cloudformation/            # File template YAML đóng gói toàn hệ thống
├── docs/                      # Hình ảnh kiến trúc, ảnh chụp minh chứng CLI/Console
└── weekly_reports/            # Báo cáo chi tiết Tuần 1, 2, 3, 4 (.md)
```
