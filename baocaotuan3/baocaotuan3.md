# BÁO CÁO TIẾN ĐỘ TUẦN 3: ĐỒ ÁN CUỐI KỲ CLOUD COMPUTING

# ĐỀ TÀI: AUTOMATED START/STOP OF RESOURCES ON A CLASS SCHEDULE TO SAVE BUDGET

**Thông tin sinh viên:**

- Sinh viên thực hiện: Lê Quốc Cường
- Mã số sinh viên (MSSV): 24110174
- Lớp học phần: CLCO330179_24_2_04
- Giảng viên hướng dẫn: Thầy Huỳnh Xuân Phụng
- Thời gian thực hiện: Tuần 3 (19/12/2026 – 25/12/2026)
- Link commit GitHub Tuần 3: [github.com/cuong31126/cloud_computing_FinalProject/commit/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01](https://github.com/cuong31126/cloud_computing_FinalProject/commit/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01)

## 1. MỤC TIÊU VÀ PHẠM VI TUẦN 3

Dựa trên nền tảng đã hoàn thiện ở Tuần 2 (hàm Lambda `ClassScheduleManager`, 3 lịch EventBridge Scheduler, gửi báo cáo SNS và ghi Custom Metrics lên CloudWatch), Tuần 3 tập trung vào các yêu cầu tích hợp, giám sát chủ động, đảm bảo độ tin cậy và tự động hóa hạ tầng bằng mã (IaC):

- Thiết lập **CloudWatch Alarm** kết hợp **Amazon SNS** để tự động phát hiện và gửi cảnh báo sự cố qua email khi hàm Lambda gặp lỗi thực thi.
- Xây dựng tài liệu phân tích các kịch bản sự cố (**Failure Mode Analysis**) cho toàn bộ luồng vận hành.
- Đóng gói hạ tầng điều phối vào một tệp mẫu **AWS CloudFormation** duy nhất (`class-scheduler.yaml`) có đầy đủ `Parameters` và `Outputs`, kiểm thử triển khai tự động (`Create Stack`) và dọn dẹp sạch tài nguyên (`Delete Stack`).
- Kiểm tra lại trạng thái **Amazon RDS** (`class-scheduler-db`) tại mốc 7 ngày (19/12/2026) để reset bộ đếm tự động khởi động lại, giữ toàn bộ tài nguyên ở trạng thái dừng nhằm bảo toàn ngân sách Learner Lab.

---

## 2. THIẾT LẬP CẢNH BÁO TỰ ĐỘNG (CLOUDWATCH ALARM + SNS)

### 2.1. Cấu hình cảnh báo

Tạo cảnh báo mới trên Amazon CloudWatch tại Region `us-east-1` với các thông số như sau:

| Tham số cấu hình                       | Giá trị thiết lập                                                             |
| :---------------------------------------- | :-------------------------------------------------------------------------------- |
| Tên cảnh báo (Alarm name)              | `ClassScheduleManager-Error-Alarm`                                              |
| Metric theo dõi                          | `AWS/Lambda` – `Errors` (Hàm `ClassScheduleManager`)                      |
| Thống kê & Chu kỳ (Statistic / Period) | `Sum` trong `5 minutes`                                                       |
| Điều kiện kích hoạt (Condition)      | `Static` – `Errors >= 1` trong `1 datapoint`                               |
| Hành động cảnh báo (Alarm action)    | Gửi thông báo trạng thái `In alarm` tới SNS Topic `ClassScheduleReport` |
| Email nhận cảnh báo                    | `24110174@student.hcmute.edu.vn`                                                |

### 2.2. Kịch bản và kết quả kiểm thử cảnh báo

Để kiểm chứng cơ chế báo động tự động, nhóm thực hiện kịch bản mô phỏng lỗi trên hàm `ClassScheduleManager`:

1. Tạm thời chỉnh sai biến môi trường `SNS_TOPIC_ARN` trong phần cấu hình của Lambda và chạy sự kiện kiểm thử `test-report` để phát sinh lỗi thực thi.
2. Ghi nhận CloudWatch Alarm `ClassScheduleManager-Error-Alarm` chuyển từ trạng thái `OK` sang `In alarm` sau khi phát hiện 1 lỗi (`Errors = 1.0 >= 1.0`) trong khung 5 phút.
3. Hộp thư sinh viên nhận được email cảnh báo tự động từ AWS Notifications với lý do chuyển trạng thái rõ ràng: `Threshold Crossed: 1 out of the last 1 datapoints [1.0 (19/12/26 03:20:00)] was greater than or equal to the threshold (1.0)`.
4. Sau khi thu thập đủ minh chứng, biến môi trường `SNS_TOPIC_ARN` được khôi phục về giá trị ban đầu (`arn:aws:sns:us-east-1:879666178819:ClassScheduleReport`) và chạy lại `test-report` thành công.

---

## 3. PHÂN TÍCH KỊCH BẢN SỰ CỐ (FAILURE MODE ANALYSIS)

Dưới đây là bảng phân tích các tình huống lỗi có thể phát sinh trong quá trình vận hành hệ thống và phương án phòng ngừa, xử lý tương ứng:

| STT | Thành phần / Kịch bản lỗi                      | Nguyên nhân có thể xảy ra                                                                                                 | Tác động đến hệ thống                                                                             | Cơ chế phòng ngừa & Xử lý                                                                                                                                                                                    |
| :-- | :-------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Hàm Lambda `ClassScheduleManager` lỗi thực thi | Sai biến môi trường (`SNS_TOPIC_ARN`), lỗi mã nguồn hoặc `LabRole` thiếu quyền gọi API.                         | Hàm dừng đột ngột, không bật/tắt được tài nguyên hoặc không gửi được email báo cáo. | CloudWatch Alarm (`Errors >= 1` trong 5 phút) tự chuyển sang `In alarm` và gửi email cảnh báo qua SNS để kiểm tra log ngay.                                                                          |
| 2   | Một tài nguyên cụ thể không tắt/bật được | RDS đang bảo trì hoặc sao lưu nên từ chối lệnh `stop_db_instance`; SageMaker đang kẹt trạng thái chuyển tiếp. | Riêng tài nguyên đó bị lệch trạng thái, có nguy cơ phát sinh chi phí chạy ngầm.           | Bọc `try...except` cô lập lỗi theo từng tài nguyên trong vòng lặp để các tài nguyên khác vẫn chạy bình thường; lịch báo cáo 20:00 liệt kê rõ máy còn chạy.                          |
| 3   | EventBridge Scheduler không kích hoạt            | Lịch trình bị vô hiệu hóa (`Disabled`), cấu hình sai múi giờ hoặc dịch vụ gặp throttling.                      | Tài nguyên không tự bật lúc 07:00 hoặc không tự tắt lúc 17:30.                                | Kiểm tra định kỳ trạng thái `Enabled` và múi giờ `Asia/Ho_Chi_Minh` của 3 lịch; dùng lịch báo cáo 20:00 hàng ngày làm chốt chặn kiểm tra sót.                                            |
| 4   | Amazon RDS tự động bật lại sau 7 ngày         | Cơ chế mặc định của AWS chỉ cho phép `Stopped temporarily` đối với RDS tối đa 7 ngày.                          | Database tự chuyển sang `Available` và bắt đầu tính lại phí giờ chạy.                       | Duy trì lịch tắt tự động 17:30 của EventBridge cho tài nguyên gắn tag `Schedule=class-hours`, hoặc thực hiện kiểm tra Start/Stop để reset bộ đếm 7 ngày (đã thực hiện ngày 19/12/2026). |
| 5   | Lambda bị Timeout khi quét nhiều tài nguyên    | Số lượng tài nguyên tăng làm tổng thời gian gọi API vượt quá ngưỡng Timeout mặc định (3 giây).              | Quá trình xử lý bị ngắt giữa chừng, bỏ sót các tài nguyên ở cuối danh sách.              | Tăng Timeout của Lambda lên 60 giây và lọc chính xác theo tag `Schedule=class-hours` để giảm số lượng bản ghi phải duyệt.                                                                       |

---

## 4. ĐÓNG GÓI HẠ TẦNG BẰNG MÃ (AWS CLOUDFORMATION - IaC)

### 4.1. Cấu trúc tệp mẫu `class-scheduler.yaml`

Hệ thống điều phối và giám sát được đóng gói vào tệp `baocaotuan3/class-scheduler.yaml` gồm đầy đủ các thành phần chính:

- **Parameters:** `NotificationEmail`, `LabRoleArn` (tái sử dụng `LabRole` có sẵn trong Learner Lab), `TagKey` (`Schedule`) và `TagValue` (`class-hours`).
- **Resources:**
  - `ClassScheduleSNSTopic` (`AWS::SNS::Topic`) và `ClassScheduleSNSSubscription` (`AWS::SNS::Subscription`).
  - `ClassScheduleLambda` (`AWS::Lambda::Function` – Python 3.12, Timeout 60s).
  - `LambdaErrorAlarm` (`AWS::CloudWatch::Alarm` – ngưỡng `Errors >= 1` trong 300s).
- **Outputs:** Xuất ra `LambdaFunctionArn` và `SNSTopicArn` để dễ dàng tra cứu và tích hợp.

### 4.2. Kết quả triển khai và dọn dẹp Stack

- **Triển khai (`Create Stack`):** Tải tệp `class-scheduler.yaml` lên CloudFormation với tên Stack là `ClassScheduler-Stack` (chế độ `With new resources (standard)`). Sau khoảng 1–2 phút, Stack đạt trạng thái **`CREATE_COMPLETE`**, tự động khởi tạo đủ 4 tài nguyên trong tab **Resources** và xuất đúng 2 giá trị ở tab **Outputs**.
- **Dọn dẹp (`Delete Stack`):** Sau khi kiểm chứng và chụp minh chứng, thực hiện xóa `ClassScheduler-Stack`. Stack chuyển sang trạng thái **`DELETE_COMPLETE`**, dọn dẹp sạch toàn bộ tài nguyên đi kèm mà không ảnh hưởng tới Stack hệ thống của Learner Lab (`c240753a...`).

---

## 5. KIỂM SOÁT NGÂN SÁCH (MỐC RDS 7 NGÀY - 19/12/2026)

- Vào ngày 19/12/2026 (đúng 7 ngày kể từ lần dừng 12/12/2026), đã thực hiện kiểm tra database `class-scheduler-db` trên Amazon RDS Console.
- Thực hiện bật lại và chuyển về trạng thái **`Stopped temporarily`** để reset bộ đếm 7 ngày sang tuần tiếp theo (dự kiến đến ngày 26/12/2026), đồng thời giữ EC2 và SageMaker ở trạng thái dừng nhằm bảo toàn ngân sách Learner Lab.

## 6. DANH MỤC HÌNH ẢNH MINH CHỨNG TUẦN 3

- **Hình 3.1:** Kết quả mô phỏng lỗi trên hàm Lambda `ClassScheduleManager` (`test-report` failed).
  ![Hình 3.1: Mô phỏng lỗi Lambda](https://raw.githubusercontent.com/cuong31126/cloud_computing_FinalProject/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/testerror.png)
  *Nếu ảnh không hiển thị, xem minh chứng tại: [link ảnh](https://github.com/cuong31126/cloud_computing_FinalProject/blob/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/testerror.png) – [link commit](https://github.com/cuong31126/cloud_computing_FinalProject/commit/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01)*
- **Hình 3.2:** CloudWatch Alarm `ClassScheduleManager-Error-Alarm` chuyển sang trạng thái `In alarm` (`Errors >= 1`).
  ![Hình 3.2: CloudWatch Alarm In alarm](https://raw.githubusercontent.com/cuong31126/cloud_computing_FinalProject/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/log_inalarm.png)
  *Nếu ảnh không hiển thị, xem minh chứng tại: [link ảnh](https://github.com/cuong31126/cloud_computing_FinalProject/blob/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/log_inalarm.png) – [link commit](https://github.com/cuong31126/cloud_computing_FinalProject/commit/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01)*
- **Hình 3.3:** Email cảnh báo tự động gửi từ AWS SNS về hộp thư sinh viên.
  ![Hình 3.3: Email cảnh báo từ SNS](https://raw.githubusercontent.com/cuong31126/cloud_computing_FinalProject/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/gmail_alarm.png)
  *Nếu ảnh không hiển thị, xem minh chứng tại: [link ảnh](https://github.com/cuong31126/cloud_computing_FinalProject/blob/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/gmail_alarm.png) – [link commit](https://github.com/cuong31126/cloud_computing_FinalProject/commit/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01)*
- **Hình 3.4:** Kết quả triển khai CloudFormation `ClassScheduler-Stack` đạt `CREATE_COMPLETE` (tab `Resources` – đủ 4 tài nguyên).
  ![Hình 3.4: CloudFormation Stack Resources](https://raw.githubusercontent.com/cuong31126/cloud_computing_FinalProject/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/stack_resources.png)
  *Nếu ảnh không hiển thị, xem minh chứng tại: [link ảnh](https://github.com/cuong31126/cloud_computing_FinalProject/blob/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/stack_resources.png) – [link commit](https://github.com/cuong31126/cloud_computing_FinalProject/commit/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01)*
- **Hình 3.5:** Kết quả đầu ra trên tab `Outputs` của `ClassScheduler-Stack`.
  ![Hình 3.5: CloudFormation Stack Outputs](https://raw.githubusercontent.com/cuong31126/cloud_computing_FinalProject/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/stack_output.png)
  *Nếu ảnh không hiển thị, xem minh chứng tại: [link ảnh](https://github.com/cuong31126/cloud_computing_FinalProject/blob/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/stack_output.png) – [link commit](https://github.com/cuong31126/cloud_computing_FinalProject/commit/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01)*
- **Hình 3.6:** Xác nhận dọn dẹp sạch `ClassScheduler-Stack` (trạng thái `DELETE_COMPLETE`).
  ![Hình 3.6: CloudFormation Delete Stack](https://raw.githubusercontent.com/cuong31126/cloud_computing_FinalProject/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/deleteStack.png)
  *Nếu ảnh không hiển thị, xem minh chứng tại: [link ảnh](https://github.com/cuong31126/cloud_computing_FinalProject/blob/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01/baocaotuan3/deleteStack.png) – [link commit](https://github.com/cuong31126/cloud_computing_FinalProject/commit/a815ee01a8c0c3a05bcee4a51b6b4e4dfbd80c01)*

---



## 7. NHẬT KÝ CÔNG VIỆC TUẦN 3 (WORKLOG)

| Ngày thực hiện     | Nội dung công việc thực hiện                                                                                                                             |       Số giờ       | Kết quả đạt được                                 |
| :-------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------: | :------------------------------------------------------ |
| 19/12/2026            | Tạo CloudWatch Alarm `ClassScheduleManager-Error-Alarm`, mô phỏng lỗi biến `SNS_TOPIC_ARN` trên Lambda và kiểm chứng email cảnh báo SNS.       |        2 giờ        | Alarm chuyển `In alarm`, nhận đủ email cảnh báo |
| 19/12/2026            | Kiểm tra RDS `class-scheduler-db` mốc 7 ngày (reset `Stopped temporarily`), kiểm tra trạng thái dừng của EC2/SageMaker.                           |        2 giờ        | Bảo toàn ngân sách Learner Lab                      |
| 19/12/2026            | Viết template CloudFormation `class-scheduler.yaml`, chạy `Create Stack` kiểm thử 4 tài nguyên + `Outputs`, sau đó `Delete Stack` dọn sạch. |        2 giờ        | Stack đạt `CREATE_COMPLETE` và `DELETE_COMPLETE` |
| 19/12/2026            | Lập bảng Failure Mode Analysis (5 kịch bản lỗi), tổng hợp minh chứng, viết báo cáo Tuần 3 và đẩy lên GitHub.                                  |        2 giờ        | Hoàn thiện `baocaotuan3.md`                         |
| **Tổng cộng** | **Đảm bảo tối thiểu >= 8 giờ/tuần**                                                                                                              | **8.0 giờ** | **Hoàn thành đúng tiến độ Tuần 3**        |

### Kế hoạch Tuần 4 (26/12/2026 – 01/01/2027)

- Chạy kiểm thử tổng thể (end-to-end) toàn bộ luồng từ lịch EventBridge, Lambda, CloudWatch Metrics/Alarms đến email SNS.
- Tính toán chi phí tiết kiệm thực tế bằng AWS Pricing Calculator dựa trên lịch học so với chạy 24/7.
- Dọn dẹp toàn bộ tài nguyên (cleanup) để bảo toàn ngân sách, hoàn thiện báo cáo tổng kết và quay video demo đồ án.
