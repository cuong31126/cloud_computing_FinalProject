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
Bài toán đặt ra là làm sao tự động bật máy chủ trước giờ học và tắt máy khi tan học để không bị trừ tiền oan nếu quên tắt. Qua tìm hiểu tài liệu AWS và thư viện `boto3`, vai trò của từng dịch vụ trong đồ án được tóm tắt theo bản chất kỹ thuật như sau:

* **Resource Tags (Nhãn phân loại tài nguyên):** Bản chất là các cặp `Key : Value` dán lên từng máy chủ hoặc cơ sở dữ liệu. Thay vì phải gõ cứng mã ID của từng máy vào trong code (rất khó bảo trì khi thêm máy mới), ta quy ước dán nhãn `Schedule = class-hours` kèm `Project = ClassScheduler` và `Owner = 24110174`. Khi chạy, code chỉ việc quét xem tài nguyên nào có nhãn này thì mới thực hiện bật hoặc tắt.
* **Amazon EventBridge:** Đóng vai trò như bộ hẹn giờ tự động (Cron Job trên đám mây). Khi tới khung giờ quy định (ví dụ 07:00 sáng hoặc 17:30 chiều giờ Việt Nam, quy đổi sang giờ UTC trên AWS), EventBridge tự động phát sự kiện đánh thức hàm Lambda chạy.
* **AWS Lambda (Python `boto3`):** Là nơi chứa logic xử lý chính mà không cần thuê máy chủ chạy 24/7. Qua tìm hiểu thư viện `boto3`, điểm cần lưu ý nhất là 3 loại tài nguyên có tên trạng thái và lệnh gọi API hoàn toàn khác nhau:
  * **Amazon EC2:** Trạng thái chạy là `running`, trạng thái tắt là `stopped`. Dùng hàm `start_instances()` và `stop_instances()`.
  * **Amazon RDS:** Trạng thái chạy là `available`, trạng thái tắt là `stopped`. Dùng hàm `start_db_instance()` và `stop_db_instance()`. Đặc biệt, RDS chỉ cho phép tắt khi đang `available` (nếu đang backup hay vừa tạo sẽ báo lỗi) và tự bật lại sau 7 ngày.
  * **Amazon SageMaker Notebook:** Trạng thái chạy là `InService`, trạng thái tắt là `Stopped`. Dùng hàm `start_notebook_instance()` và `stop_notebook_instance()`. Đây là dịch vụ tốn tiền nhanh nhất (~$0.05/giờ) nên cần kiểm soát rất chặt.
* **IAM `LabRole`:** Môi trường AWS Learner Lab khóa quyền tạo mới User hay Role IAM. Do đó, hàm Lambda bắt buộc phải mượn quyền từ **`LabRole`** có sẵn để được phép đọc Tag và gửi lệnh bật/tắt sang EC2, RDS, SageMaker.
* **Amazon CloudWatch & Amazon SNS:** Đóng vai trò giám sát và báo cáo. Mỗi lần Lambda tắt hoặc bật máy xong sẽ đẩy một chỉ số (Custom Metric) lên CloudWatch và gửi email thống kê qua SNS. Nếu lệnh tắt bị lỗi hoặc có máy chạy quá khung giờ cho phép, CloudWatch Alarm sẽ kích hoạt SNS gửi mail cảnh báo ngay.
* **AWS CloudFormation:** Đóng vai trò đóng gói toàn bộ các dịch vụ trên (Lambda, EventBridge, SNS, CloudWatch Alarm) thành một bản mẫu YAML duy nhất (Infrastructure as Code), giúp triển khai đồng bộ chỉ bằng một lệnh và xóa sạch sẽ sau khi dùng xong.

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
4. **Thử nghiệm gắn Tag trên EC2 `t2.micro`:** Tạo 1 máy chủ EC2 cấu hình nhỏ nhất (`t2.micro`), gắn đủ 3 Tag quy chuẩn, chụp ảnh minh chứng đầy đủ thông tin (Account ID, Region, thời gian) rồi thực hiện **Terminate** ngay lập tức để bảo toàn ngân sách $50.

Danh mục hình ảnh minh chứng Tuần 1 (lưu tại `baocaotuan1/images/`):
* ![Hình 1.1: Kiểm tra quyền hạn LabRole trong IAM Console](images/tuan1_iam_labrole.png)
* ![Hình 1.2: Khởi tạo S3 Bucket và xác nhận SNS Topic ClassScheduleReport](images/tuan1_s3_sns.png)
* ![Hình 1.3: Thử nghiệm gắn 3 Tag chuẩn trên máy chủ EC2 t2.micro](images/tuan1_ec2_tags.png)
* ![Hình 1.4: Trạng thái dọn dẹp tài nguyên và kiểm tra ngân sách Learner Lab](images/tuan1_cleanup_billing.png)

## 5. NHẬT KÝ CÔNG VIỆC TUẦN 1 (WORKLOG)

| Thời gian | Nội dung công việc thực hiện | Số giờ | Kết quả đạt được |
| :--- | :--- | :---: | :--- |
| 04/12 – 05/12 | Phân tích yêu cầu đề tài, quy định ngân sách $50 Learner Lab, tạo cấu trúc thư mục `doancuoiki/` và đẩy lên GitHub. | 2.5 giờ | Chốt kế hoạch 4 tuần & GitHub repo |
| 06/12 – 07/12 | Đọc tài liệu `boto3` của EC2, RDS, SageMaker; tìm hiểu cú pháp Cron Expression của EventBridge và chênh lệch múi giờ UTC. | 2.5 giờ | Nắm rõ hàm API bật/tắt & state máy |
| 08/12 – 09/12 | Thiết kế kiến trúc tổng quan, vẽ sơ đồ luồng dữ liệu và thống nhất quy ước gắn Tag (`Project`, `Owner`, `Schedule`). | 2.0 giờ | Hoàn thiện sơ đồ kiến trúc |
| 10/12 | Thực hành trên AWS Learner Lab: kiểm tra `LabRole`, tạo S3 Bucket, tạo SNS `ClassScheduleReport`, gắn thử Tag cho EC2 `t2.micro` và dọn sạch tài nguyên. | 1.5 giờ | Thu thập đủ 4 ảnh minh chứng, chi phí ~$0 |
| **Tổng cộng** | **Đảm bảo tối thiểu >= 8 giờ/tuần** | **8.5 giờ** | **Hoàn thành đúng tiến độ Tuần 1** |

## 6. KHAI BÁO SỬ DỤNG AI VÀ QUÁ TRÌNH CHỈNH SỬA (TRUNG THỰC)
* **Có sử dụng LLM/AI hỗ trợ tuần này không?** Có.
* **Công cụ AI & Phiên bản/Model:** Antigravity AI Assistant (Gemini).
* **Prompt gốc đã dùng:**
  > *"Tôi đang làm đồ án cuối kỳ Cloud Computing: Automated start/stop of resources on a class schedule to save budget trên AWS Learner Lab $50. Hãy giúp tôi tổng hợp kiến thức cốt lõi của các dịch vụ liên quan, thiết kế kiến trúc hệ thống và hướng dẫn các bước thực hành nền tảng Tuần 1 (IAM LabRole, VPC, S3, SNS, gắn Tag) sao cho không bị mất tiền oan."*
* **Phần nào do AI sinh ra:**
  * AI đã hỗ trợ giải thích tổng hợp chức năng của 7 dịch vụ AWS, gợi ý sơ đồ khối kiến trúc dạng Mermaid và đề xuất khung bảng nhật ký công việc (Worklog) cho Tuần 1.
* **Phần sinh viên đã kiểm tra và tự chỉnh sửa lại cho dễ hiểu & đúng thực tế:**
  * AI ban đầu gợi ý viết code tạo mới IAM Role cho Lambda và bật thử luôn cả RDS lẫn SageMaker ngay trong Tuần 1. Tuy nhiên khi đối chiếu lại quy định của thầy và giới hạn Learner Lab, em nhận thấy Learner Lab cấm tự tạo IAM Role (bắt buộc dùng `LabRole`) và việc bật SageMaker sớm sẽ làm hao hụt ngân sách $50 không cần thiết. Vì vậy em đã chỉnh sửa lại phạm vi Tuần 1: chỉ giữ phần kiểm tra `LabRole`, tạo SNS/S3 và thử gắn Tag trên duy nhất 1 EC2 `t2.micro` rồi tắt ngay, dời phần bật test RDS/SageMaker sang Tuần 2.
  * Em cũng tự diễn đạt lại toàn bộ phần giải thích các dịch vụ bằng ngôn ngữ đơn giản theo cách hiểu cá nhân (ví dụ so sánh EventBridge như bộ hẹn giờ, Tag như nhãn dán) và tự đối chiếu múi giờ Việt Nam (GMT+7) sang giờ UTC để chuẩn bị cho việc viết Cron chính xác.
