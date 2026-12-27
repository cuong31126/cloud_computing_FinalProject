# BÁO CÁO TIẾN ĐỘ TUẦN 4: ĐỒ ÁN CUỐI KỲ CLOUD COMPUTING

# ĐỀ TÀI: AUTOMATED START/STOP OF RESOURCES ON A CLASS SCHEDULE TO SAVE BUDGET

**Thông tin sinh viên:**

- Sinh viên thực hiện: Lê Quốc Cường
- Mã số sinh viên (MSSV): 24110174
- Lớp học phần: CLCO330179_24_2_04
- Giảng viên hướng dẫn: Thầy Huỳnh Xuân Phụng
- Thời gian thực hiện: Tuần 4 (26/12/2026 – 01/01/2027)
- Link commit GitHub Tuần 4: `<DAN_LINK_COMMIT_TUAN_4_TAI_DAY>`
- Link video demo (tối đa 10 phút): `<DAN_LINK_VIDEO_DEMO_TAI_DAY>`

---

## 1. MỤC TIÊU VÀ PHẠM VI TUẦN 4

Tuần 4 là giai đoạn kiểm thử tổng thể, hoàn thiện yêu cầu nâng cao cuối cùng về phân tích tối ưu chi phí, dọn dẹp tài nguyên và tổng kết đồ án:

- Chạy kiểm thử toàn trình (**End-to-End Test**) sử dụng trực tiếp lịch **Amazon EventBridge Scheduler** thật để kích hoạt hàm Lambda `ClassScheduleManager`, tự động bật/tắt đủ 3 loại tài nguyên (EC2, RDS, SageMaker) và nhận email báo cáo qua **Amazon SNS**.
- Thực hiện phân tích tối ưu chi phí bằng công cụ **AWS Pricing Calculator** (`calculator.aws`) cho 2 kịch bản trước và sau khi áp dụng lịch học (Yêu cầu nâng cao số 3).
- Rà soát ngân sách thực tế trên AWS Academy Learner Lab, tắt/dọn dẹp toàn bộ tài nguyên (Cleanup) để không phát sinh thêm chi phí, đồng thời bổ sung minh chứng S3 Bucket (`doancuoiki-879666178819-artifacts`) theo góp ý từ Tuần 1.
- Hoàn thiện báo cáo tổng kết và quay video demo đồ án.

---

## 2. KIỂM THỬ TỔNG THỂ (END-TO-END TEST)

### 2.1. Kịch bản kiểm thử bằng lịch EventBridge thật

Thay vì kích hoạt thủ công bằng nút Test trong Lambda như Tuần 2, Tuần 4 tiến hành điều chỉnh tạm thời giờ hẹn (Cron expression) trên **Amazon EventBridge Scheduler** theo múi giờ `Asia/Saigon` (UTC+07:00) vào ngày 27/12/2026 để kiểm chứng toàn bộ luồng tự động:

1. **Kích hoạt tự động bật (`ClassSchedule-Start`):**
   - Tạm chỉnh Cron thành `3 17 ? * * *` (17:03 ngày 27/12/2026).
   - **Kết quả:** Đúng 17:03, EventBridge tự gọi hàm `ClassScheduleManager` với payload `{"action": "start"}`. Cả 3 tài nguyên gắn nhãn `Schedule=class-hours` đồng loạt khởi động:
     - EC2 `Test-ClassScheduler` (`i-02c64b760bed3c3d5`, `t2.micro`): chuyển sang `Running` sau ~30 giây.
     - SageMaker `class-scheduler-nb` (`ml.t3.medium`): chuyển `Pending` $\rightarrow$ `InService` (ảnh ghi nhận lúc `17:09`).
     - RDS `class-scheduler-db` (`db.t3.micro`): chuyển `Starting` $\rightarrow$ `Available` (ảnh ghi nhận lúc `17:10`).
2. **Kích hoạt báo cáo trạng thái (`ClassSchedule-Report`):**
   - Tạm chỉnh Cron thành `16 17 ? * * *` (17:16 ngày 27/12/2026) sau khi cả 3 tài nguyên đã sẵn sàng.
   - **Kết quả:** Hộp thư sinh viên (`24110174@student.hcmute.edu.vn`) nhận được email tự động từ AWS Notifications với tiêu đề `[ClassScheduler] Báo cáo tài nguyên ngày 2026-12-27`, liệt kê đầy đủ cả 3 tài nguyên đang chạy (`EC2: i-02c64b760bed3c3d5`, `RDS: class-scheduler-db`, `SageMaker: class-scheduler-nb`).
3. **Dừng tài nguyên & Khóa lịch an toàn:**
   - Sau khi thu thập đủ minh chứng, toàn bộ EC2, RDS và SageMaker được đưa về trạng thái dừng (`Stopped` / `Stopped temporarily`).
   - Khôi phục giờ Cron của 3 lịch về lịch chuẩn (`07:00`, `17:30`, `20:00`) và chuyển `ClassSchedule-Start` sang trạng thái `Disabled` để ngăn hệ thống tự động khởi động lại vào ngày hôm sau gây tốn ngân sách.

---

## 3. PHÂN TÍCH TỐI ƯU CHI PHÍ (AWS PRICING CALCULATOR)

### 3.1. Cơ sở tính toán

Ước tính được thực hiện trên công cụ **AWS Pricing Calculator** (`https://calculator.aws/`) tại Region **US East (N. Virginia) – `us-east-1`** cho đúng 3 tài nguyên thực tế của đồ án:

- **Kịch bản 1 – Trước tối ưu (Chạy 24/7):** $730\text{ giờ/tháng}$ (Utilization = $100\%$).
- **Kịch bản 2 – Sau tối ưu (Lịch học 07:00 – 17:30, Thứ 2 – Thứ 6):**
  - Thời gian hoạt động mỗi ngày: $10{,}5\text{ giờ/ngày}$.
  - Số ngày học trung bình mỗi tháng: $22\text{ ngày/tháng}$.
  - Tổng thời gian chạy compute mỗi tháng: $10{,}5 \times 22 = 231\text{ giờ/tháng}$.
  - Tỷ lệ sử dụng (Utilization): $\frac{231}{730} \times 100\% \approx 31{,}6\%$ (giảm $68{,}4\%$ thời gian chạy compute).
  - *Lưu ý:* Dung lượng lưu trữ cố định (EBS 8 GB cho EC2, Storage 20 GB cho RDS và ML Storage 5 GB cho SageMaker) vẫn được tính phí $100\%$ cả tháng vì dữ liệu vẫn được duy trì khi tài nguyên ở trạng thái `Stopped`.

### 3.2. Bảng so sánh chi phí trước và sau khi áp dụng lịch

| Dịch vụ (Cấu hình tại `us-east-1`) | Trước tối ưu (24/7 – 730h) | Sau tối ưu (Lịch học – 231h) | Tiết kiệm / tháng | Tỷ lệ giảm |
| :--- | :---: | :---: | :---: | :---: |
| **Amazon EC2** (`t2.micro`, Linux, 8 GB `gp3`) | $9.11 | $2.83 | $6.28 | 68,9% |
| **Amazon RDS for MySQL** (`db.t3.micro`, Single-AZ, 20 GB) | $14.71 | $6.23 | $8.48 | 57,6% |
| **Amazon SageMaker** (`ml.t3.medium`, 5 GB `gp2`) | $36.70 | $12.25 | $24.45 | 66,6% |
| **TỔNG CỘNG (1 tháng)** | **$60.52** | **$21.31** | **$39.21** | **64,8%** |
| **Ước tính cả năm (12 tháng)** | **$726.24** | **$255.72** | **$470.52** | **64,8%** |

### 3.3. Nhận xét hiệu quả tối ưu

- Áp dụng hệ thống tự động bật/tắt theo lịch học giúp tiết kiệm dự kiến **$39.21/tháng** (tương đương **64,8%** tổng chi phí, hay **$470.52/năm**).
- **Amazon SageMaker** là dịch vụ chiếm tỷ trọng chi phí lớn nhất và mang lại mức tiết kiệm cao nhất (**$24.45/tháng**), tiếp theo là **Amazon RDS** (**$8.48/tháng**) và **Amazon EC2** (**$6.28/tháng**).
- Chi phí vận hành của lớp điều phối (**EventBridge Scheduler**, **AWS Lambda**, **Amazon SNS**) là rất nhỏ (gần như bằng $0 trong mức sử dụng 3 lần gọi/ngày), không ảnh hưởng đáng kể đến hiệu quả tiết kiệm.
- Tỷ lệ giảm tổng chi phí ($64{,}8\%$) thấp hơn một chút so với tỷ lệ giảm thời gian chạy ($68{,}4\%$) là do chi phí lưu trữ cố định (EBS/RDS/ML Storage) vẫn phát sinh trong thời gian máy dừng.

---

## 4. KIỂM SOÁT NGÂN SÁCH & DỌN DẸP TÀI NGUYÊN (CLEANUP)

- **Chi phí thực tế trên AWS Academy Learner Lab:** Tổng số tiền đã sử dụng trong suốt 4 tuần thực hiện đồ án là **`$2.xx / $50.00`** *(cập nhật con số chính xác từ thanh trạng thái Learner Lab)*. Tài khoản Learner Lab khóa quyền truy cập mục *Billing and Cost Management*, nên số dư được theo dõi trực tiếp qua bảng điều khiển của AWS Academy.
- **Quy trình dọn dẹp tài nguyên sau khi hoàn tất quay video demo:**
  1. Xóa SageMaker Notebook Instance `class-scheduler-nb` (`Delete`).
  2. Xóa Amazon RDS `class-scheduler-db` (`Delete`, bỏ chọn *Create final snapshot* và *Retain automated backups*).
  3. Xóa máy ảo EC2 `Test-ClassScheduler` (`Terminate instance`) và kiểm tra không còn EBS Volume dư thừa.
  4. Xóa 3 lịch trên EventBridge Scheduler, CloudWatch Alarm `ClassScheduleManager-Error-Alarm`, hàm Lambda `ClassScheduleManager` và SNS Topic `ClassScheduleReport`.
- **Xử lý bổ sung góp ý các tuần trước:**
  - Đã chụp bổ sung ảnh tab `Properties` của S3 Bucket `doancuoiki-879666178819-artifacts` (hiển thị ngày tạo `December 5, 2026`, Region `us-east-1`, Account ID `8796-6617-8819`).

---

## 5. DANH MỤC HÌNH ẢNH MINH CHỨNG TUẦN 4

- **Hình 4.1:** Máy ảo EC2 `Test-ClassScheduler` (`t2.micro`) tự động khởi động sang trạng thái `Running` theo lịch EventBridge.
  ![Hình 4.1: EC2 Running](./ec2.png)

- **Hình 4.2:** Cơ sở dữ liệu RDS `class-scheduler-db` (`db.t3.micro`) tự động khởi động theo lịch EventBridge.
  ![Hình 4.2: RDS Available](./rds.png)

- **Hình 4.3:** SageMaker Notebook `class-scheduler-nb` (`ml.t3.medium`) tự động khởi động theo lịch EventBridge.
  ![Hình 4.3: SageMaker InService](./sagemaker.png)

- **Hình 4.4:** Email báo cáo tự động qua Amazon SNS liệt kê đủ 3 tài nguyên đang chạy vào lúc 17:16 ngày 27/12/2026.
  ![Hình 4.4: Email báo cáo SNS](./gmail.png)

- **Hình 4.5:** Danh sách 3 lịch EventBridge Scheduler sau kiểm thử (đã chuyển `ClassSchedule-Start` sang `Disabled` để bảo toàn ngân sách).
  ![Hình 4.5: EventBridge Schedules](./schedules.png)

- **Hình 4.6:** Kết quả ước tính chi phí **Trước tối ưu (24/7 – $60.52/tháng)** trên AWS Pricing Calculator.
  ![Hình 4.6: AWS Pricing Calculator Before](./estimate.png)

- **Hình 4.7:** Kết quả ước tính chi phí **Sau tối ưu (Lịch học – $21.31/tháng)** trên AWS Pricing Calculator.
  ![Hình 4.7: AWS Pricing Calculator After](./estimate_edit.png)

---

## 6. NHẬT KÝ CÔNG VIỆC (WORKLOG TUẦN 4)

| Ngày | Nội dung công việc thực hiện | Thời lượng (giờ) | Ghi chú / Kết quả |
| :--- | :--- | :---: | :--- |
| 27/12/2026 | Kiểm tra ngân sách Learner Lab, rà soát và tắt tài nguyên chạy ngầm (EC2/RDS/SageMaker), chụp bổ sung ảnh S3 Bucket Tuần 1. | 1,5 | Đã khóa tài nguyên an toàn, bổ sung đủ minh chứng S3. |
| 27/12/2026 | Chạy kiểm thử toàn trình (End-to-End Test) bằng lịch EventBridge Scheduler thật (Start $\rightarrow$ Report $\rightarrow$ Stop) và chụp ảnh minh chứng. | 2,5 | Đủ 3 dịch vụ bật/tắt đúng lịch, nhận email báo cáo SNS đầy đủ. |
| 27/12/2026 | Lập 2 kịch bản ước tính chi phí trước/sau trên AWS Pricing Calculator (`us-east-1`), phân tích và lập bảng so sánh tiết kiệm. | 2,0 | Tiết kiệm $39.21/tháng (64,8%). |
| 28/12/2026 | Quay video demo ($\le 10$ phút), dọn dẹp toàn bộ tài nguyên (Cleanup), hoàn thiện báo cáo Tuần 4 và đẩy mã nguồn lên GitHub. | 2,5 | Hoàn tất sản phẩm nộp và bảo toàn ngân sách. |
| **Tổng cộng** | | **8,5 giờ** | Đạt yêu cầu tối thiểu 8 giờ/tuần. |

---

## 7. KHAI BÁO SỬ DỤNG CÔNG CỤ AI

- **Công cụ sử dụng:** Google Gemini.
- **Phạm vi hỗ trợ:** Hướng dẫn quy trình kiểm thử End-to-End với EventBridge Scheduler, giải thích các thông số cấu hình trên AWS Pricing Calculator (Utilization, loại bỏ RDS Proxy và Database Insights không sử dụng), hỗ trợ trình bày bảng so sánh chi phí và bố cục báo cáo Markdown.
- **Phần sinh viên tự thực hiện:** Trực tiếp cấu hình, chỉnh sửa lịch EventBridge, kiểm thử trên 3 dịch vụ thật trên AWS Academy Learner Lab, tự thao tác nhập liệu và xuất kết quả trên `calculator.aws`, thu thập toàn bộ ảnh minh chứng và chịu trách nhiệm giải trình mọi cấu hình khi vấn đáp.