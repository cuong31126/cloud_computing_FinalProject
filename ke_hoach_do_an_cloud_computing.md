# KẾ HOẠCH THỰC HIỆN ĐỒ ÁN CLOUD COMPUTING (ĐỢT 2 - HK1 2026-2027)

> **Đề tài:** Automated start/stop of resources on a class schedule to save budget *(Tự động bật/tắt tài nguyên AWS theo lịch học để tiết kiệm ngân sách)*  
> **Nhóm:** DevOps & IaC | **GVHD:** Huỳnh Xuân Phụng  
> **Thời gian:** 4 tuần | **Môi trường:** AWS Academy Learner Lab (`us-east-1` hoặc `us-west-2`)

---

## 1. HIỂU ĐƠN GIẢN: ĐỀ BÀI YÊU CẦU LÀM GÌ?

Tưởng tượng bạn chạy 3 loại máy trên AWS là **EC2 (máy ảo)**, **RDS (cơ sở dữ liệu)** và **SageMaker Notebook (máy học AI)**. Nếu quên tắt sau giờ học, nó chạy 24/7 và ngốn sạch tiền $100 của tài khoản Learner Lab!

Đồ án này yêu cầu bạn xây dựng **một hệ thống tự động (robot canh giờ)**:
1. **Gắn nhãn (Tag) lên các máy:** Ví dụ gắn nhãn `Schedule = ClassTime` cho những máy chỉ dùng khi học.
2. **Hẹn giờ tự động (EventBridge):**
   - Đến giờ vào lớp (VD: 7h00 sáng) $\to$ Tự động gọi **Lambda** bật hết các máy có nhãn lên.
   - Hết giờ học (VD: 11h30 trưa) $\to$ Tự động gọi **Lambda** tắt hết các máy đó đi.
3. **Báo cáo hàng ngày (SNS):** Mỗi ngày tự động gửi 1 email báo cáo danh sách các máy nào đang chạy, máy nào đã tắt.
4. **Giám sát & Báo động (Nâng cao - CloudWatch):**
   - Mỗi lần bật/tắt thành công $\to$ Gửi 1 con số thống kê lên **CloudWatch Metric** (để vẽ biểu đồ trực quan).
   - Nếu tắt máy bị lỗi hoặc quá giờ học mà máy vẫn còn đang chạy $\to$ Phát cảnh báo **Alarm** gửi mail ngay lập tức!
5. **Chịu lỗi (Nâng cao - Resilience):**
   - Code Python trong Lambda phải xử lý lỗi thông minh: lỡ 1 máy bị lỗi không tắt được thì vẫn tiếp tục tắt các máy còn lại (không bị sập cả hàm). Có cơ chế thử lại (Retry / Dead Letter Queue) và tài liệu phân tích xử lý khi EventBridge/Lambda gặp sự cố.
6. **Tính tiền tiết kiệm (Nâng cao - AWS Pricing Calculator):**
   - Vào web *AWS Pricing Calculator* bấm tính thử: nếu chạy 24/7 tốn bao nhiêu tiền/tháng vs chỉ chạy theo lịch học tốn bao nhiêu $\to$ Suy ra số tiền tiết kiệm được (thường tiết kiệm **70% - 83%**).
7. **Đóng gói 1 nút bấm (Nâng cao - CloudFormation):**
   - Gom toàn bộ Lambda, EventBridge, SNS, CloudWatch Alarm vào **1 file code `.yaml` (CloudFormation)**. Chỉ cần nạp file này lên AWS là tự động tạo ra toàn bộ hệ thống trong 1 phút, xóa đi cũng sạch sẽ 100%.

---

## 2. CÁC DỊCH VỤ & QUY ĐỊNH BẮT BUỘC PHẢI NHỚ

### 7 Dịch vụ AWS phải có mặt trong bài:
1. **EC2** (Máy ảo)
2. **RDS** (Database)
3. **SageMaker Notebook** (Tài nguyên thứ 3 bắt buộc phải test)
4. **AWS Lambda** (Viết bằng Python + thư viện `boto3` có sẵn)
5. **Amazon EventBridge** (Bộ hẹn giờ Cron)
6. **Amazon SNS** (Dịch vụ gửi Email thông báo & cảnh báo)
7. **CloudWatch** (Lưu Metric vẽ biểu đồ + Đặt Alarm cảnh báo)
8. **AWS CloudFormation** (File `.yaml` đóng gói tự động toàn bộ hệ thống)

### Luật chơi của AWS Academy Learner Lab (Vi phạm là mất điểm/lỗi):
- **Region:** Chỉ dùng **`us-east-1`** hoặc **`us-west-2`**.
- **Quyền (IAM):** Tuyệt đối **KHÔNG tự tạo Role hay User mới**. Lambda bắt buộc dùng **`LabRole`** có sẵn.
- **Cấu hình máy:** EC2 chỉ dùng loại nhỏ (`t2.micro` / `t3.micro`... tối đa `large`), ổ cứng EBS $\le 100$ GB (`gp2`/`gp3`).
- **Tag bắt buộc:** Mọi tài nguyên đều phải gắn Tag **`Project`** và **`Owner`** (kèm tag **`Schedule`** để tool nhận diện).
- **Dọn dẹp:** Cuối mỗi buổi làm việc phải tắt/xóa EC2, RDS, SageMaker để không bị cháy tiền Lab.

---

## 3. KIẾN TRÚC HỆ THỐNG DỰ KIẾN (DỄ HÌNH DUNG)

```
[EventBridge (Hẹn giờ)] ──(Kích hoạt)──> [AWS Lambda (Python Boto3 - Dùng LabRole)]
                                                │
           ┌────────────────────────────────────┼────────────────────────────────────┐
           ▼                                    ▼                                    ▼
   (1) Quét & Bật/Tắt                   (2) Gửi thông báo                    (3) Ghi chỉ số
  theo Tag "Schedule"                    báo cáo hàng ngày                  lên biểu đồ & Alarm
  ┌─────────────────┐                   ┌─────────────────┐                  ┌─────────────────┐
  │ - EC2 Instance  │                   │   Amazon SNS    │                  │   CloudWatch    │
  │ - RDS Database  │                   │  (Gửi Email)    │                  │ Metric + Alarm  │
  │ - SageMaker NB  │                   └─────────────────┘                  └─────────────────┘
  └─────────────────┘
```
*(Tất cả được đóng gói gọn trong **1 file `template.yaml` của CloudFormation**).*

---

## 4. KẾ HOẠCH THỰC HIỆN CHI TIẾT TRONG 4 TUẦN (TỐI THIỂU 8H/TUẦN/NGƯỜI)

### 📅 Tuần 1: Chuẩn bị nền tảng & Dựng tài nguyên mẫu
- **Mục tiêu:** Hiểu dịch vụ và có sẵn 3 loại máy để test.
- **Công việc cụ thể:**
  1. Mở **AWS Academy Learner Lab**, chọn vùng `us-east-1`.
  2. Vẽ sơ đồ kiến trúc hệ thống (dùng Draw.io hoặc Canva).
  3. Tạo thử 3 tài nguyên nhỏ nhất để test:
     - 1 máy **EC2** (`t2.micro` hoặc `t3.micro`).
     - 1 **RDS** (MySQL/PostgreSQL `db.t3.micro`).
     - 1 **SageMaker Notebook Instance** (`ml.t2.medium` hoặc nhỏ nhất có thể).
  4. Gắn đầy đủ Tag cho cả 3 máy: `Project=AutoScheduler`, `Owner=TenCuaBan`, `Schedule=ClassTime`.
  5. **Tắt ngay 3 máy này** sau khi tạo xong để giữ tiền Lab!
  6. Tạo **SNS Topic** và đăng ký (Subscribe) Email cá nhân để nhận thông báo.

### 📅 Tuần 2: Code lõi Lambda (Boto3) & Hẹn giờ EventBridge
- **Mục tiêu:** Chạy được chức năng Bật/Tắt tự động và gửi báo cáo.
- **Công việc cụ thể:**
  1. Tạo **AWS Lambda** (Python 3.x), chọn Role là **`LabRole`**.
  2. Viết code Python `boto3` làm 3 việc:
     - Đọc tham số đầu vào (`action = "start"` hoặc `"stop"` hoặc `"report"`).
     - Quét EC2, RDS, SageMaker nào có tag `Schedule = ClassTime` $\to$ Ra lệnh Bật hoặc Tắt.
     - Bọc `try ... except` cho từng máy để đảm bảo lỗi máy này không làm sập cả hàm.
     - Gửi danh sách kết quả qua **SNS** về Email.
  3. Tạo **EventBridge Rules** (Cron expression):
     - Rule 1: Giờ vào học $\to$ Gọi Lambda (`action = start`).
     - Rule 2: Giờ tan học $\to$ Gọi Lambda (`action = stop`).
     - Rule 3: Cuối ngày $\to$ Gọi Lambda (`action = report`).
  4. Chạy test từng phần và **chụp ảnh màn hình** (nhớ lấy rõ Account ID, Region, giờ chạy).

### 📅 Tuần 3: Làm các yêu cầu nâng cao & Đóng gói CloudFormation
- **Mục tiêu:** Ăn trọn điểm phần nâng cao (90–100đ).
- **Công việc cụ thể:**
  1. **CloudWatch Monitoring & Alarming:**
     - Nâng cấp code Lambda: mỗi lần Bật/Tắt xong gọi `cloudwatch.put_metric_data(...)` gửi số lượng máy đã tắt/bật và số máy bị lỗi lên CloudWatch.
     - Tạo **CloudWatch Dashboard** vẽ biểu đồ đường/cột trực quan.
     - Tạo **CloudWatch Alarm**: nếu `FailedStopCount > 0` (tắt thất bại) hoặc quá giờ học vẫn có máy `Running` $\to$ Bắn cảnh báo về SNS Email.
  2. **Resilience (Chịu lỗi):**
     - Cấu hình Retry Policy (2 lần) và Dead Letter Queue (SQS) cho Lambda nếu chạy lỗi.
     - Viết phần giải thích trong báo cáo: nếu EventBridge hoặc Lambda sập thì hệ thống xử lý thế nào (CloudWatch Alarm phát hiện không có metric gửi về / SQS giữ event lại).
  3. **CloudFormation (IaC):**
     - Viết 1 file `stack.yaml` chứa toàn bộ: SNS Topic, Lambda Function, EventBridge Rules, CloudWatch Alarm (có `Parameters` cho Email, Giờ bật, Giờ tắt và `Outputs`).
     - Xóa hết mấy cái tạo tay ở Tuần 2, thử bấm **Deploy 1 phát bằng file `stack.yaml`** xem hệ thống có tự mọc lên chạy ngon lành không!

### 📅 Tuần 4: Tính chi phí, Quay Video Demo & Hoàn thiện Báo cáo
- **Mục tiêu:** Đóng gói sạch đẹp, sẵn sàng bảo vệ vấn đáp.
- **Công việc cụ thể:**
  1. **Phân tích chi phí:** Lên [AWS Pricing Calculator](https://calculator.aws/) nhập đúng cấu hình EC2 + RDS + SageMaker đang dùng, xuất bảng so sánh chi phí Trước (24/7) và Sau (chạy theo lịch học).
  2. **Test tổng thể & Quay Video Demo ($\le 10$ phút):**
     - Kịch bản quay nhanh: Show Stack CloudFormation $\to$ Show 3 máy đang `Running` $\to$ Chỉnh giờ EventBridge chạy thử $\to$ Thấy máy tự chuyển `Stopping/Stopped` + Email SNS bay về + Biểu đồ CloudWatch nhảy số $\to$ Cố tình test 1 ca lỗi để Alarm hú còi gửi mail cảnh báo.
  3. **Dọn dẹp sạch sẽ:** Xóa CloudFormation Stack, xóa RDS, SageMaker, EC2 dư thừa, kiểm tra tổng tiền đã tiêu trong Learner Lab để ghi vào báo cáo.
  4. **Hoàn thiện hồ sơ nộp:**
     - Báo cáo (kèm Sơ đồ kiến trúc, Bảng chi phí, Ảnh chụp minh chứng có Account ID/Region, Phần ghi chú công cụ AI đã hỗ trợ).
     - File **Worklog hàng tuần** (ghi rõ công việc và số giờ của từng thành viên).
     - Đẩy toàn bộ code Python + file CloudFormation `stack.yaml` lên **GitHub**.

---

## 5. CHECKLIST MINH CHỨNG BẮT BUỘC KHI NỘP BÀI
- [ ] **GitHub Repository:** Chứa code Python Lambda + file CloudFormation `.yaml` + README hướng dẫn.
- [ ] **Ảnh chụp màn hình (Screenshots):** Chụp rõ **Account ID** (góc phải trên AWS), **Region (`us-east-1`)** và **Thời gian** lúc test thành công cả EC2, RDS, SageMaker, SNS Email, CloudWatch Biểu đồ/Alarm.
- [ ] **Báo cáo cuối kỳ (PDF/Word):** Đủ kiến trúc, giải thích code, phân tích chịu lỗi, bảng AWS Pricing Calculator, tổng kết chi phí Learner Lab, và **mục kê khai phần nào có dùng AI hỗ trợ**.
- [ ] **Worklog 4 tuần:** Đủ số giờ $\ge 8$ tiếng/tuần cho mỗi thành viên.
- [ ] **Video Demo ($\le 10$ phút):** Quay mượt mà từ lúc deploy CloudFormation đến lúc thấy máy tự tắt và nổ email cảnh báo.
