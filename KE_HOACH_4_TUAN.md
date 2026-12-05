# KẾ HOẠCH THỰC HIỆN CHI TIẾT 4 TUẦN (04/12 – 12/01)

**Mục tiêu:** Hoàn thành đầy đủ yêu cầu cốt lõi và 4 yêu cầu nâng cao (Monitoring/Alarm, Resilience, Cost Optimization, CloudFormation IaC) với tổng chi phí Learner Lab tiết kiệm tối đa (dự kiến tiêu tốn < $5 trên tổng $50).

---

## LỊCH TRÌNH CÁC MỐC NỘP BÀI CHÍNH THỨC
* **04/12:** Bắt đầu thực hiện dự án
* **11/12:** Nộp Báo cáo Tuần 1
* **18/12:** Nộp Báo cáo Tuần 2
* **25/12:** Nộp Báo cáo Tuần 3
* **01/01:** Nộp Báo cáo Tuần 4
* **04/01:** Báo cáo phản biện
* **12/01:** Báo cáo hội đồng

---

## TUẦN 1 (04/12 – 11/12): NGHIÊN CỨU DỊCH VỤ, THIẾT KẾ KIẾN TRÚC & GẮN TAG NỀN TẢNG
**Thời lượng dự kiến:** ~8 - 10 giờ  
**Hạn nộp báo cáo:** `11/12`

### Công việc chi tiết:
1. **Khởi tạo GitHub Repository & Cấu trúc thư mục:** Tạo repo GitHub cho đồ án (`doancuoiki/`), thiết lập quy trình commit code và nhật ký AI minh bạch.
2. **Nghiên cứu tài liệu & Ràng buộc Learner Lab:**
   * Kiểm tra quyền hạn của `LabRole` trên Learner Lab (`us-east-1`): xác nhận `LabRole` có quyền gọi API của EC2, RDS, SageMaker, SNS, CloudWatch, EventBridge.
   * Nghiên cứu sự khác biệt trạng thái (State) giữa 3 dịch vụ khi bật/tắt bằng `boto3`:
     * **EC2:** `running` ⇄ `stopped` (`start_instances` / `stop_instances`).
     * **RDS:** `available` ⇄ `stopped` (`start_db_instance` / `stop_db_instance`).
     * **SageMaker:** `InService` ⇄ `Stopped` (`start_notebook_instance` / `stop_notebook_instance`).
3. **Thiết kế Kiến trúc & Vẽ Sơ đồ:**
   * Vẽ sơ đồ kiến trúc tổng thể (EventBridge -> Lambda -> EC2/RDS/SageMaker -> CloudWatch -> SNS).
   * Quy chuẩn bộ Tag thống nhất: `Project=ClassScheduler`, `Owner=24110174`, `Schedule=class-hours`.
4. **Thực hành dựng nền tảng thử nghiệm (chi phí ~ $0.1):**
   * Tạo 1 EC2 `t2.micro`, gắn thử Tag `Schedule=class-hours` rồi Stop ngay sau khi chụp ảnh minh chứng.
   * Tạo SNS Topic `ClassScheduleReport` và đăng ký nhận mail `24110174@student.hcmute.edu.vn`.
5. **Viết Báo cáo Tuần 1:** Lưu tại `weekly_reports/BaoCao_Tuan_01.md` + cập nhật `AI_USAGE_LOG.md`.

---

## TUẦN 2 (12/12 – 18/12): LẬP TRÌNH TÍNH NĂNG CỐT LÕI (LAMBDA BOTO3 + EVENTBRIDGE + SNS)
**Thời lượng dự kiến:** ~10 giờ  
**Hạn nộp báo cáo:** `18/12`

### Công việc chi tiết:
1. **Viết mã nguồn Python Lambda (`src/scheduler.py`):**
   * Viết hàm quét tài nguyên theo tag `Schedule`:
     * `ec2.describe_instances` -> lọc tag `Schedule` -> gọi `start_instances` / `stop_instances`.
     * `rds.describe_db_instances` -> gọi `list_tags_for_resource` kiểm tra tag `Schedule` -> gọi `start_db_instance` / `stop_db_instance`.
     * `sagemaker.list_notebook_instances` -> gọi `list_tags` kiểm tra tag `Schedule` -> gọi `start_notebook_instance` / `stop_notebook_instance`.
   * Viết module tổng hợp danh sách các tài nguyên **đang chạy** gửi báo cáo về **SNS Email** hàng ngày.
2. **Thiết lập EventBridge Rules:**
   * Rule 1 (`StartSchedule`): Chạy vào giờ vào lớp (ví dụ `cron(0 0 ? * MON-SAT *)` theo giờ UTC = 07:00 sáng VN).
   * Rule 2 (`StopSchedule`): Chạy vào giờ tan học (ví dụ `cron(30 10 ? * MON-SAT *)` theo giờ UTC = 17:30 chiều VN).
3. **Kiểm thử thực tế trên cả 3 loại tài nguyên:**
   * Bật thử 1 EC2 `t2.micro`, 1 RDS `db.t3.micro`, 1 SageMaker `ml.t2.medium`.
   * Chạy test Lambda với payload `{"action": "stop"}` và `{"action": "start"}`.
   * Chụp ảnh Console/CLI kèm Account ID, Region, thời gian và email SNS nhận được.
   * **Xóa/Stop ngay RDS và SageMaker sau khi test xong** để giữ nguyên ngân sách $50.
4. **Viết Báo cáo Tuần 2:** Lưu tại `weekly_reports/BaoCao_Tuan_02.md` + push code lên GitHub.

---

## TUẦN 3 (19/12 – 25/12): NÂNG CAO (CLOUDWATCH MONITORING, RESILIENCE & CLOUDFORMATION IAC)
**Thời lượng dự kiến:** ~10 giờ  
**Hạn nộp báo cáo:** `25/12`

### Công việc chi tiết:
1. **Tích hợp CloudWatch Monitoring & Alarming (Yêu cầu nâng cao 1):**
   * Bổ sung code `cloudwatch.put_metric_data(...)` đẩy Custom Metric (ví dụ `ResourcesStoppedCount`, `StopFailureCount`, `StillRunningAfterWindowCount`) mỗi khi Lambda chạy.
   * Thêm lịch quét kiểm tra quá giờ (ví dụ 20:00 tối): nếu vẫn còn tài nguyên mang tag `Schedule` đang ở trạng thái chạy -> đẩy metric lỗi + gửi cảnh báo khẩn qua SNS.
   * Tạo CloudWatch Alarm theo dõi `Errors` của hàm Lambda và `StopFailureCount > 0` để tự động gửi mail báo động qua SNS.
2. **Xử lý Resilience & Viết tài liệu Failure Mode (Yêu cầu nâng cao 2):**
   * Bọc khối `try/except` độc lập cho từng tài nguyên (nếu 1 máy RDS đang ở trạng thái `backing-up` chưa Stop được thì vẫn tiếp tục Stop các EC2 và SageMaker khác, không bị chết giữa chừng, đồng thời ghi nhận lỗi báo qua SNS).
   * Viết tài liệu phân tích chế độ lỗi (Failure Modes): điều gì xảy ra nếu EventBridge trễ lịch, Lambda timeout, hoặc RDS đang backup không cho Stop, kèm hướng khắc phục.
3. **Đóng gói Infrastructure as Code với CloudFormation (Yêu cầu nâng cao 4):**
   * Viết 1 file `cloudformation/scheduler-stack.yaml` duy nhất có đủ `Parameters` (Email thông báo, tên Tag, giờ Start/Stop Cron, sử dụng `LabRole`), `Resources` (SNS Topic, Lambda Function, EventBridge Rules, Lambda Permissions, CloudWatch Alarms) và `Outputs`.
   * Triển khai thử 1 stack hoàn chỉnh trên `us-east-1`, test chạy thành công rồi test xóa stack (`Delete Stack`) kiểm tra không còn sót tài nguyên rác.
4. **Viết Báo cáo Tuần 3:** Lưu tại `weekly_reports/BaoCao_Tuan_03.md`.

---

## TUẦN 4 (26/12 – 01/01): KIỂM THỬ TỔNG THỂ, TỐI ƯU CHI PHÍ, DỌN DẸP & QUAY DEMO
**Thời lượng dự kiến:** ~10 giờ  
**Hạn nộp báo cáo:** `01/01` (Chuẩn bị cho Phản biện `04/01` và Hội đồng `12/01`)

### Công việc chi tiết:
1. **Kiểm thử End-to-End (E2E) toàn bộ Stack CloudFormation:**
   * Triển khai từ đầu bằng 1 lệnh `aws cloudformation deploy` / Console -> test Start -> test Stop -> test cố tình để 1 máy chạy quá giờ cho CloudWatch Alarm hú còi gửi mail SNS -> chụp đầy đủ bằng chứng (Account ID, Region, Timestamp).
2. **Phân tích Tối ưu Chi phí bằng AWS Pricing Calculator (Yêu cầu nâng cao 3):**
   * Lập bảng tính trên AWS Pricing Calculator so sánh chi phí chạy 24/7 (730 giờ/tháng) so với chạy theo lịch học (khoảng 10 giờ/ngày x 22 ngày = 220 giờ/tháng, giảm ~70% chi phí).
   * Chụp ảnh chi phí thực tế cuối đợt trên Learner Lab (Cost/Billing).
3. **Dọn dẹp toàn bộ tài nguyên (Cleanup):** Xóa CloudFormation stack, xóa các DB/Notebook/EC2 test để khóa sổ ngân sách an toàn.
4. **Hoàn thiện Tài liệu & Quay Video Demo (<= 10 phút):**
   * Quay video demo (< 10 phút): giới thiệu kiến trúc, deploy CloudFormation, xem tài nguyên tự bật/tắt, nhận email báo cáo & cảnh báo CloudWatch, xóa stack sạch sẽ.
   * Tổng hợp báo cáo cuối kỳ, rà soát lại toàn bộ code trên GitHub và `AI_USAGE_LOG.md` để chuẩn bị cho buổi **Phản biện (04/01)** và **Hội đồng (12/01)**.
