# BÁO CÁO TIẾN ĐỘ TUẦN 2: ĐỒ ÁN CUỐI KỲ CLOUD COMPUTING

# ĐỀ TÀI: AUTOMATED START/STOP OF RESOURCES ON A CLASS SCHEDULE TO SAVE BUDGET

**Thông tin sinh viên:**

- Sinh viên thực hiện: Lê Quốc Cường
- Mã số sinh viên (MSSV): 24110174
- Lớp học phần: CLCO330179_24_2_04
- Giảng viên hướng dẫn: Thầy Huỳnh Xuân Phụng
- Thời gian thực hiện: Tuần 2 (12/12/2026 – 18/12/2026)

## 1. MỤC TIÊU VÀ PHẠM VI TUẦN 2

Tiếp nối nền tảng hạ tầng và quy ước thiết kế đã chốt ở Tuần 1, mục tiêu trọng tâm của Tuần 2 là hiện thực hóa toàn bộ luồng xử lý lõi trên môi trường AWS Academy Learner Lab (vùng us-east-1) và kiểm thử thực tế trên cả 3 loại tài nguyên mục tiêu. Các đầu việc cụ thể bao gồm:

- Lập trình và triển khai hàm AWS Lambda (ClassScheduleManager) sử dụng thư viện Python boto3 với quyền hạn từ IAM LabRole có sẵn.
- Thiết lập cơ chế quét tài nguyên động dựa trên bộ nhãn quy chuẩn (Schedule = class-hours, Project = ClassScheduler, Owner = 24110174) để thực hiện 3 tác vụ: bật tài nguyên (start), tắt tài nguyên (stop) và quét báo cáo trạng thái (report).
- Tích hợp tính năng gửi thông báo danh sách tài nguyên đang hoạt động qua Amazon SNS tới địa chỉ email sinh viên và ghi nhận chỉ số hoạt động lên Amazon CloudWatch Custom Metrics.
- Cấu hình 3 lịch trình chạy tự động định kỳ trên Amazon EventBridge Scheduler theo múi giờ Việt Nam (Asia/Ho_Chi_Minh).
- Khởi tạo và kiểm thử đồng thời trên đủ 3 loại dịch vụ (Amazon EC2, Amazon RDS và Amazon SageMaker Notebook), sau đó đưa toàn bộ tài nguyên về trạng thái dừng (Stopped) để bảo toàn ngân sách $50.

## 2. XÂY DỰNG HÀM XỬ LÝ TRUNG TÂM AWS LAMBDA (BOTO3)

Hàm xử lý trung tâm được tạo trên dịch vụ AWS Lambda với tên gọi ClassScheduleManager, sử dụng môi trường thực thi Python 3.12 và gắn trực tiếp Execution Role mặc định của Learner Lab là LabRole để tránh vi phạm giới hạn phân quyền của môi trường thực hành.

**Cấu hình thông số và biến môi trường:**

Để mã nguồn tách biệt khỏi các thông số định danh cụ thể và dễ dàng đóng gói vào CloudFormation ở giai đoạn sau, hàm Lambda sử dụng 3 biến môi trường cấu hình như sau:

| Tên biến môi trường | Giá trị cấu hình                                   | Ý nghĩa chức năng                                                                              |
| ------------------------ | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| SNS_TOPIC_ARN            | arn:aws:sns:us-east-1:879666178819:ClassScheduleReport | Đường dẫn định danh của SNS Topic dùng để gửi email báo cáo tổng hợp hằng ngày.   |
| TAG_KEY                  | Schedule                                               | Tên khóa nhãn dùng làm điều kiện lọc các tài nguyên thuộc diện quản lý lịch học. |
| TAG_VALUE                | class-hours                                            | Giá trị nhãn xác nhận tài nguyên áp dụng khung giờ bật/tắt tự động.                 |

**Cơ chế xử lý của mã nguồn Python (boto3):**

Hàm lambda_handler tiếp nhận tham số đầu vào thông qua khóa action (nhận một trong ba giá trị start, stop hoặc report) và điều phối tới từng dịch vụ thông qua các client tương ứng của boto3:

- Đối với Amazon EC2: Sử dụng bộ lọc Filters theo thẻ tag:Schedule = class-hours kết hợp trạng thái hiện tại của máy ảo (stopped khi cần bật, running khi cần tắt) để gọi hàm start_instances hoặc stop_instances.
- Đối với Amazon RDS: Gọi describe_db_instances và kiểm tra danh sách thẻ thông qua list_tags_for_resource. Hàm chỉ gửi lệnh start_db_instance khi database đang ở trạng thái stopped, và chỉ gửi lệnh stop_db_instance khi database đang ở trạng thái available nhằm tránh lỗi xung đột tiến trình sao lưu hoặc khởi tạo.
- Đối với Amazon SageMaker Notebook: Duyệt danh sách qua list_notebook_instances, đối chiếu thẻ bằng list_tags và điều khiển bật/tắt thông qua start_notebook_instance (khi trạng thái là Stopped) hoặc stop_notebook_instance (khi trạng thái là InService).
- Cơ chế cô lập lỗi và giám sát: Từng dịch vụ và từng tài nguyên được bọc trong khối xử lý ngoại lệ độc lập để đảm bảo một tài nguyên gặp lỗi trạng thái không làm gián đoạn vòng lặp của các tài nguyên còn lại. Sau mỗi lượt thực thi, hàm đẩy dữ liệu thống kê (StartCount, StopCount, ReportCount) lên không gian tên ClassScheduler/Metrics trên Amazon CloudWatch và gửi email chi tiết qua SNS.

## 3. CẤU HÌNH LỊCH TRÌNH TỰ ĐỘNG TRÊN AMAZON EVENTBRIDGE

Thay vì phải quy đổi thủ công sang giờ quốc tế UTC như quy tắc cũ, hệ thống sử dụng tính năng Amazon EventBridge Scheduler cho phép chọn trực tiếp múi giờ địa phương Asia/Ho_Chi_Minh (GMT+7) và tắt cửa sổ linh hoạt (Flexible time window: Off) để đảm bảo lệnh kích hoạt đúng phút quy định.

Cả 3 lịch trình đều được trỏ mục tiêu (Target API) tới hàm AWS Lambda ClassScheduleManager với quyền thực thi LabRole:

| Tên lịch trình (Schedule Name) | Biểu thức Cron (Giờ Việt Nam) | Thời điểm thực thi          | Dữ liệu đầu vào (JSON Payload) | Mục đích vận hành                                           |
| --------------------------------- | --------------------------------- | ------------------------------- | ----------------------------------- | ---------------------------------------------------------------- |
| ClassSchedule-Start               | 0 7 ? * MON-FRI *                 | 07:00 sáng (Thứ 2 – Thứ 6)  | {"action": "start"}                 | Tự động khởi động các tài nguyên phục vụ buổi học.  |
| ClassSchedule-Stop                | 30 17 ? * MON-FRI *               | 17:30 chiều (Thứ 2 – Thứ 6) | {"action": "stop"}                  | Tự động tắt toàn bộ tài nguyên khi kết thúc giờ học. |
| ClassSchedule-Report              | 0 20 ? * * *                      | 20:00 tối (Hàng ngày)        | {"action": "report"}                | Quét và gửi email danh sách các máy còn đang chạy sót. |

## 4. KẾT QUẢ TRIỂN KHAI VÀ KIỂM THỬ THỰC TẾ TRÊN AWS

Quá trình kiểm thử được chia làm 2 giai đoạn: kiểm thử đơn lẻ với máy ảo EC2 để hiệu chỉnh mã nguồn và kiểm thử tích hợp đồng thời trên đủ 3 loại tài nguyên theo yêu cầu đề tài.

**Giai đoạn 1: Kiểm thử đơn lẻ trên EC2 và ghi nhận CloudWatch Custom Metrics**

- Tạo 2 sự kiện kiểm thử trong Lambda Console là test-report và test-stop. Khi kích hoạt với máy ảo EC2 t2.micro (Test-ClassScheduler) gắn đủ 3 Tag quy chuẩn, hàm thực thi thành công với mã phản hồi HTTP 200 và tự động chuyển máy ảo từ trạng thái Running sang Stopped.
- Kiểm tra trên giao diện Amazon CloudWatch (mục All metrics -> Custom namespaces -> ClassScheduler/Metrics), hệ thống ghi nhận chính xác điểm dữ liệu thống kê số lượng tài nguyên đã xử lý theo từng loại dịch vụ và trạng thái thực thi.

**Giai đoạn 2: Kiểm thử tổng hợp trên đủ 3 loại tài nguyên (EC2, RDS, SageMaker)**

Để kiểm chứng khả năng tương thích đa dịch vụ, hệ thống tiến hành khởi tạo đồng thời 3 tài nguyên cấu hình tiết kiệm nhất tại vùng us-east-1 với đầy đủ 3 thẻ quy chuẩn (Project = ClassScheduler, Owner = 24110174, Schedule = class-hours):

- Máy chủ ảo Amazon EC2: loại t2.micro (trạng thái Running).
- Cơ sở dữ liệu Amazon RDS: MySQL loại db.t3.micro, triển khai Single-AZ (trạng thái Available).
- Môi trường học máy Amazon SageMaker Notebook: loại ml.t3.medium (trạng thái InService).

Kết quả chạy các kịch bản kiểm thử tổng hợp:

- Kịch bản 1 – Báo cáo trạng thái (action: report): Hàm Lambda quét thành công và gửi email tiêu đề [ClassScheduler] Báo cáo tài nguyên đang chạy qua Amazon SNS tới hộp thư 24110174@student.hcmute.edu.vn, liệt kê đầy đủ mã định danh và cấu hình của cả 3 tài nguyên đang hoạt động.
- Kịch bản 2 – Khởi động và Tắt tự động (action: start và action: stop): Hàm gửi lệnh điều khiển chính xác tới từng dịch vụ. Ghi nhận thực tế cho thấy EC2 phản hồi chuyển trạng thái nhanh nhất (khoảng 20 giây), trong khi SageMaker Notebook và RDS cần từ 2 đến 5 phút để hoàn tất tiến trình nạp hoặc dừng máy chủ.
- Quản lý ngân sách sau kiểm thử: Ngay sau khi hoàn tất ghi nhận minh chứng, toàn bộ 3 tài nguyên (EC2, RDS và SageMaker Notebook) đều được đưa về trạng thái dừng (Stopped) trước khi kết thúc phiên làm việc (End Lab) nhằm ngừng phát sinh phí tính toán theo giờ và bảo toàn quỹ $50 cho Tuần 3 và Tuần 4.

## 5. DANH MỤC HÌNH ẢNH MINH CHỨNG TUẦN 2

Toàn bộ ảnh chụp màn hình đều thể hiện đầy đủ thông tin tài khoản AWS (Account ID: 8796-6617-8819), vùng triển khai (us-east-1) và dấu thời gian thực tế, được lưu trữ đồng bộ trên kho mã nguồn GitHub của dự án:

- Hình 2.1 – Cấu hình biến môi trường Lambda và kiểm thử đơn lẻ với EC2: https://github.com/cuong31126/cloud_computing_FinalProject/tree/main/baocaotuan2/test
- Hình 2.2 – Biểu đồ ghi nhận chỉ số hoạt động trên Amazon CloudWatch Metrics (ClassScheduler/Metrics): https://github.com/cuong31126/cloud_computing_FinalProject/blob/main/baocaotuan2/cloudwatch/image.png
- Hình 2.3 – Danh sách 3 lịch trình tự động trạng thái Enabled trên Amazon EventBridge Scheduler: https://github.com/cuong31126/cloud_computing_FinalProject/blob/main/baocaotuan2/eventBridge/image.png
- Hình 2.4 – Email báo cáo tổng hợp qua Amazon SNS liệt kê đủ 3 tài nguyên (EC2, RDS, SageMaker) đang chạy: https://github.com/cuong31126/cloud_computing_FinalProject/blob/main/baocaotuan2/test_baocaotonghop/report.png
- Hình 2.5 – Trạng thái kiểm thử kích hoạt đồng thời trên EC2, RDS và SageMaker: https://github.com/cuong31126/cloud_computing_FinalProject/blob/main/baocaotuan2/test_baocaotonghop/start.png
- Hình 2.6 – Trạng thái dừng (Stopped) của cả 3 tài nguyên sau khi chạy lệnh tắt tự động: https://github.com/cuong31126/cloud_computing_FinalProject/blob/main/baocaotuan2/test_baocaotonghop/stop.png

## 6. NHẬT KÝ CÔNG VIỆC TUẦN 2 (WORKLOG)

| Ngày thực hiện | Nội dung công việc thực tế                                                                                                            | Thời gian (Giờ) | Kết quả đầu ra                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- | ------------------------------------------------------------------------------------------ |
| 12/12/2026        | Lập trình hàm Lambda ClassScheduleManager (Python boto3), cấu hình biến môi trường và gán quyền LabRole.                       | 3.0 giờ          | Hoàn thiện mã nguồn Lambda hỗ trợ đủ 3 dịch vụ và xuất metric CloudWatch.      |
| 12/12/2026        | Thiết lập 3 lịch chạy định kỳ trên EventBridge Scheduler theo múi giờ Asia/Ho_Chi_Minh và kiểm thử đơn lẻ trên EC2.       | 2.5 giờ          | 3 lịch trình ở trạng thái Enabled; CloudWatch ghi nhận dữ liệu thành công.       |
| 12/12/2026        | Khởi tạo RDS db.t3.micro và SageMaker ml.t3.medium, chạy kiểm thử tổng hợp (report, start, stop) và dừng toàn bộ tài nguyên. | 3.0 giờ          | Email SNS báo đủ 3 dịch vụ; cả 3 tài nguyên chuyển trạng thái Stopped an toàn. |
|                   |                                                                                                                                            |                   |                                                                                            |

## 7. KHÓ KHĂN GẶP PHẢI VÀ KẾ HOẠCH TUẦN 3

**Vấn đề kỹ thuật ghi nhận trong quá trình thực hành:**

- Sự chênh lệch độ trễ chuyển trạng thái giữa các dịch vụ: Khi gọi API bật hoặc tắt đồng loạt, EC2 phản hồi chỉ trong vài chục giây, trong khi RDS và SageMaker mất từ 2 đến 5 phút để hoàn tất tiến trình. Nếu gọi lệnh bật ngay trong lúc RDS chưa dừng hẳn (đang ở trạng thái Stopping), AWS sẽ bỏ qua hoặc báo lỗi xung đột trạng thái.
- Chính sách tự khởi động lại của Amazon RDS: Dịch vụ RDS chỉ cho phép tạm dừng tối đa 7 ngày và sẽ tự động bật lại vào ngày 19/12/2026 nếu không bị xóa hẳn, do đó cần duy trì lịch EventBridge tắt tự động hoặc kiểm tra trước mốc thời gian này.

**Kế hoạch triển khai Tuần 3 (19/12/2026 – 25/12/2026):**

- Thiết lập hệ thống cảnh báo sự cố tự động (CloudWatch Alarms kết hợp SNS) khi lệnh tắt tài nguyên gặp lỗi hoặc phát hiện máy vẫn chạy vượt quá khung giờ học quy định.
- Hoàn thiện cơ chế chịu lỗi (Resilience) và tài liệu phân tích các kịch bản sự cố (Failure Mode Analysis) nếu EventBridge hoặc Lambda gặp gián đoạn.
- Đóng gói toàn bộ kiến trúc (Lambda, EventBridge Scheduler, SNS Topic, CloudWatch Alarm) vào một tệp mẫu AWS CloudFormation duy nhất (YAML) có tham số đầu vào (Parameters) và đầu ra (Outputs) để triển khai và dọn dẹp tự động.
