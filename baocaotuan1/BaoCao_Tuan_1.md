# BÁO CÁO TIẾN ĐỘ TUẦN 1: ĐỒ ÁN CUỐI KỲ CLOUD COMPUTING

# ĐỀ TÀI: AUTOMATED START/STOP OF RESOURCES ON A CLASS SCHEDULE TO SAVE BUDGET

**Thông tin sinh viên:**

* Sinh viên thực hiện: Lê Quốc Cường
* Mã số sinh viên (MSSV): 24110174
* Lớp học phần: CLCO330179_24_2_04
* Giảng viên hướng dẫn: Thầy Huỳnh Xuân Phụng
* Thời gian thực hiện: Tuần 1 (04/12/2026 – 11/12/2026)

## 1. MỤC TIÊU VÀ PHẠM VI TUẦN 1

Trong tuần đầu tiên, công việc tập trung vào 2 mảng chính: nghiên cứu lý thuyết các dịch vụ AWS và thiết kế bản vẽ kiến trúc (chiếm khoảng 70% khối lượng), kết hợp thực hành dựng hạ tầng nền tảng cơ bản trên AWS Learner Lab để kiểm chứng quyền hạn và cách gắn nhãn tài nguyên (chiếm 30% khối lượng). Mọi thao tác thực hành đều tuân thủ giới hạn ngân sách $50 của Learner Lab.

## 2. TÌM HIỂU CÁC DỊCH VỤ AWS VÀ CƠ CHẾ HOẠT ĐỘNG (THEO Ý HIỂU)

Ý tưởng của đồ án giống như hệ thống **công tắc hẹn giờ tự động**: tới giờ học thì tự bật máy lên dùng, hết giờ học thì tự tắt hết để không bị trừ tiền oan trong tài khoản Learner Lab $50. Toàn bộ hệ thống chia thành 4 nhóm chức năng chính:

**a) Nhóm phân loại và hẹn giờ tự động**

* **Resource Tags (Nhãn dán tài nguyên):** Giống như tờ giấy nhớ dán lên từng máy để đánh dấu máy nào thuộc diện tự động bật/tắt. Thay vì viết cứng mã ID của từng máy vào code (rất bất tiện khi tạo thêm máy mới), ta dán chung bộ nhãn `Schedule = class-hours`, `Project = ClassScheduler`, `Owner = 24110174`. Khi chạy, hệ thống chỉ quét đúng những máy có nhãn này để thao tác, tránh tắt nhầm máy khác.
* **Amazon EventBridge (Bộ hẹn giờ):** Đóng vai trò như đồng hồ báo thức trên AWS. Khi tới đúng khung giờ quy định (ví dụ 07:00 sáng bật máy, 17:30 chiều tắt máy theo giờ Việt Nam, được quy đổi sang giờ UTC trên AWS), EventBridge tự động gửi tín hiệu gọi hàm Lambda thức dậy làm việc.

**b) Nhóm xử lý trung tâm và tài nguyên mục tiêu**

* **AWS Lambda (Bộ não xử lý):** Là nơi chạy đoạn code Python (`boto3`) thực hiện việc quét Tag và ra lệnh bật/tắt. Lợi thế của Lambda là chỉ tốn tiền trong vài giây code chạy rồi tự nghỉ, không cần thuê một máy chủ chạy 24/7 chỉ để canh giờ.
* **3 loại tài nguyên cần điều khiển:** Khi tìm hiểu thư viện `boto3`, điểm dễ nhầm lẫn nhất là mỗi dịch vụ có tên trạng thái và tên hàm API gọi khác nhau:

| Dịch vụ                       | Trạng thái đang chạy | Trạng thái đã tắt | Hàm Boto3 dùng để Bật / Tắt                            | Lưu ý thực tế                                                                               |
| :------------------------------ | :----------------------- | :--------------------- | :----------------------------------------------------------- | :---------------------------------------------------------------------------------------------- |
| **Amazon EC2** (Máy ảo) | `running`              | `stopped`            | `start_instances()` / `stop_instances()`                 | Tắt xong không tính phí CPU, chỉ tốn ít phí ổ cứng EBS.                               |
| **Amazon RDS** (Database) | `available`            | `stopped`            | `start_db_instance()` / `stop_db_instance()`             | Chỉ tắt được khi đang `available` (không đang backup); AWS tự bật lại sau 7 ngày. |
| **SageMaker Notebook**    | `InService`            | `Stopped`            | `start_notebook_instance()` / `stop_notebook_instance()` | Ngốn tiền nhanh nhất (~$0.05/giờ), phải kiểm tra tắt kỹ sau khi test.                   |

**c) Nhóm phân quyền và giám sát sự cố**

* **IAM `LabRole` (Chìa khóa cấp quyền):** Vì AWS Learner Lab khóa tính năng tự tạo User hoặc Role mới, hàm Lambda bắt buộc phải dùng **`LabRole`** có sẵn để xin phép đọc Tag và gửi lệnh bật/tắt sang EC2, RDS, SageMaker.
* **Amazon CloudWatch & Amazon SNS (Giám sát & Gửi mail):** Mỗi lần Lambda chạy xong sẽ ghi lại một chỉ số (Custom Metric) lên CloudWatch và gửi email báo cáo qua SNS để biết máy nào đang chạy. Nếu lỡ có máy nào tắt bị lỗi hoặc chạy lố giờ học, CloudWatch Alarm sẽ báo động để SNS gửi mail cảnh báo ngay.

**d) Nhóm đóng gói triển khai**

* **AWS CloudFormation (Bản thiết kế tự động):** Gom toàn bộ cấu hình của Lambda, EventBridge, SNS và CloudWatch vào một file YAML duy nhất. Nhờ vậy, khi triển khai hay lúc nộp xong muốn dọn sạch tài nguyên chỉ cần chạy 1 thao tác tạo/xóa Stack là xong, không sợ sót rác gây tốn tiền.

## 3. THIẾT KẾ KIẾN TRÚC TỔNG THỂ VÀ QUY TẮC VẬN HÀNH

Sơ đồ kiến trúc tổng quát của hệ thống được thiết kế theo 2 luồng (luồng chạy theo lịch và luồng cảnh báo sự cố):

```mermaid
flowchart LR
    EB["Amazon EventBridge\n(Cron Bật / Tắt / Kiểm tra quá giờ)"] --> L["AWS Lambda (Python boto3)\nDùng quyền LabRole\nQuét Tag: Schedule=class-hours"]
    L -->|Start / Stop| EC2["Amazon EC2"]
    L -->|Start / Stop| RDS["Amazon RDS"]
    L -->|Start / Stop| SM["SageMaker Notebook"]
    L -->|Đẩy Custom Metric| CW["Amazon CloudWatch\n(Metrics & Alarms)"]
    L -->|Báo cáo hàng ngày| SNS["Amazon SNS\n(Gửi Email thông báo)"]
    CW -->|Báo động lỗi Stop\nhoặc chạy quá giờ| SNS
```

Quy ước chuẩn cho đồ án được thống nhất ngay từ Tuần 1:

* **Region triển khai:** Cố định tại `us-east-1` (N. Virginia).
* **Bộ Tag chuẩn:** `Project = ClassScheduler`, `Owner = 24110174`, `Schedule = class-hours`.
* **Khung giờ lịch học dự kiến (GMT+7):** Bật tài nguyên lúc 07:00 sáng (tức `00:00 UTC`), tắt tài nguyên lúc 17:30 chiều (tức `10:30 UTC`), và chạy quét kiểm tra máy chạy sót lúc 20:00 tối (tức `13:00 UTC`).

## 4. KẾT QUẢ THỰC HÀNH NỀN TẢNG TRÊN AWS LEARNER LAB (30%)

Trong tuần 1, em đã tiến hành kiểm tra và dựng các thành phần nền tảng ban đầu trên tài khoản Learner Lab:

1. **Kiểm tra IAM `LabRole`:** Xác nhận `LabRole` tồn tại sẵn trong tài khoản và kiểm tra danh sách chính sách gắn kèm, đảm bảo có quyền thao tác với EC2, RDS, SageMaker, CloudWatch và SNS.
2. **Kiểm tra VPC mặc định & Khởi tạo S3 Bucket:** Kiểm tra thông số VPC mặc định ở `us-east-1` và tạo 1 S3 Bucket dùng để lưu trữ tệp mã nguồn và mẫu CloudFormation cho các tuần tiếp theo.
3. **Thiết lập SNS Topic báo cáo:** Tạo Topic tên `ClassScheduleReport` và đăng ký nhận thông báo qua email sinh viên (`24110174@student.hcmute.edu.vn`), đã xác nhận `Confirm subscription`.
4. **Thử nghiệm gắn Tag trên EC2 `t2.micro`:** Tạo 1 máy chủ EC2 cấu hình nhỏ nhất (`t2.micro`), gắn đủ 3 Tag quy chuẩn, chụp ảnh minh chứng đầy đủ thông tin (Account ID, Region, thời gian) rồi chuyển máy về trạng thái **`Stopped`** để bảo toàn ngân sách $50.

* Danh mục hình ảnh minh chứng Tuần 1 (lưu tại `baocaotuan1/`):
* ![Hình 1.1: Kiểm tra quyền hạn LabRole trong IAM Console](./labrole.png)
* ![Hình 1.2: Khởi tạo S3 Bucket doancuoiki-879666178819-artifacts (tạo ngày 05/12/2026)](./s3.png)
* ![Hình 1.3: Xác nhận SNS Topic ClassScheduleReport trạng thái Confirmed](./sns.png)
* ![Hình 1.4: Thử nghiệm gắn Tag và dừng máy chủ EC2 t2.micro về trạng thái Stopped](./ec2.png)
* ![Hình 1.5: Sơ đồ kiến trúc tổng quan hệ thống](./kientruc.png)

## 5. NHẬT KÝ CÔNG VIỆC TUẦN 1 (WORKLOG)

| Thời gian            | Nội dung công việc thực hiện                                                                                                                                                                                                 |      Số giờ      | Kết quả đạt được                                                                  |
| :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------: | :--------------------------------------------------------------------------------------- |
| 04/12 – 05/12        | Phân tích yêu cầu đề tài, quy định ngân sách $50 Learner Lab, tạo cấu trúc thư mục `doancuoiki/` và đẩy lên GitHub.                                                                                         |      2.5 giờ      | Chốt kế hoạch 4 tuần & GitHub repo                                                   |
| 05/12                 | Thực hành trên AWS Learner Lab: kiểm tra `LabRole`, tạo S3 Bucket `doancuoiki-879666178819-artifacts`, tạo SNS `ClassScheduleReport`, gắn thử Tag cho EC2 `t2.micro` và dừng máy về trạng thái `Stopped`. |      1.5 giờ      | Thu thập đủ ảnh minh chứng (khớp ngày `05/12/2026` trên AWS/Git), chi phí ~$0 |
| 06/12 – 07/12        | Đọc tài liệu `boto3` của EC2, RDS, SageMaker; tìm hiểu cú pháp Cron Expression của EventBridge và chênh lệch múi giờ UTC.                                                                                        |      2.5 giờ      | Nắm rõ hàm API bật/tắt & state máy                                                 |
| 08/12 – 09/12        | Thiết kế kiến trúc tổng quan, vẽ sơ đồ luồng dữ liệu và thống nhất quy ước gắn Tag (`Project`, `Owner`, `Schedule`).                                                                                      |      2.0 giờ      | Hoàn thiện sơ đồ kiến trúc                                                        |
| **Tổng cộng** | **Đảm bảo tối thiểu >= 8 giờ/tuần**                                                                                                                                                                                  | **8.5 giờ** | **Hoàn thành đúng tiến độ Tuần 1**                                         |

## 6. KHAI BÁO SỬ DỤNG AI VÀ QUÁ TRÌNH CHỈNH SỬA (TRUNG THỰC)

* **Có sử dụng LLM/AI hỗ trợ tuần này không?** Có.
* **Công cụ AI & Phiên bản/Model:** Antigravity AI Assistant (Gemini).
* **Prompt gốc đã dùng:**
  > *"Tôi đang làm đồ án cuối kỳ Cloud Computing: Automated start/stop of resources on a class schedule to save budget trên AWS Learner Lab $50. Hãy giúp tôi tổng hợp kiến thức cốt lõi của các dịch vụ liên quan, thiết kế kiến trúc hệ thống và hướng dẫn các bước thực hành nền tảng Tuần 1 (IAM LabRole, VPC, S3, SNS, gắn Tag) sao cho không bị mất tiền oan."*
  >
* **Phần nào do AI sinh ra:**
  * AI đã hỗ trợ giải thích tổng hợp chức năng của 7 dịch vụ AWS, gợi ý sơ đồ khối kiến trúc dạng Mermaid và đề xuất khung bảng nhật ký công việc (Worklog) cho Tuần 1.
* **Phần sinh viên đã kiểm tra và tự chỉnh sửa lại cho dễ hiểu & đúng thực tế:**
  * AI ban đầu gợi ý viết code tạo mới IAM Role cho Lambda và bật thử luôn cả RDS lẫn SageMaker ngay trong Tuần 1. Tuy nhiên khi đối chiếu lại quy định của thầy và giới hạn Learner Lab, em nhận thấy Learner Lab cấm tự tạo IAM Role (bắt buộc dùng `LabRole`) và việc bật SageMaker sớm sẽ làm hao hụt ngân sách $50 không cần thiết. Vì vậy em đã chỉnh sửa lại phạm vi Tuần 1: chỉ giữ phần kiểm tra `LabRole`, tạo SNS/S3 và thử gắn Tag trên duy nhất 1 EC2 `t2.micro` rồi tắt ngay, dời phần bật test RDS/SageMaker sang Tuần 2.
  * Em cũng tự diễn đạt lại toàn bộ phần giải thích các dịch vụ bằng ngôn ngữ đơn giản theo cách hiểu cá nhân (ví dụ so sánh EventBridge như bộ hẹn giờ, Tag như nhãn dán) và tự đối chiếu múi giờ Việt Nam (GMT+7) sang giờ UTC để chuẩn bị cho việc viết Cron chính xác.
