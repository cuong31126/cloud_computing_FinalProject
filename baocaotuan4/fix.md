# BÁO CÁO RÀ SOÁT VÀ KHẮC PHỤC CÁC GÓP Ý TỒN ĐỌNG (TUẦN 1 – TUẦN 3)

**Thông tin đồ án:**
- **Đề tài:** Automated start/stop of resources on a class schedule to save budget
- **Sinh viên thực hiện:** Lê Quốc Cường – MSSV: `24110174`
- **Lớp học phần:** `CLCO330179_24_2_04`
- **Giảng viên hướng dẫn:** Thầy Huỳnh Xuân Phụng
- **Ngày hoàn tất rà soát:** `27/12/2026`

---

## 1. Bảng đối chiếu xử lý 4 góp ý tồn đọng từ Tuần 1

| STT | Góp ý cần xử lý | Nội dung đã khắc phục | Vị trí kiểm chứng | Trạng thái |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Bổ sung ảnh minh chứng S3 Bucket | Đã bổ sung ảnh chụp S3 Bucket `doancuoiki-879666178819-artifacts` (`arn:aws:s3:::doancuoiki-879666178819-artifacts`, Region `us-east-1`, Account ID `8796-6617-8819`, thời gian tạo `05/12/2026 16:41:32 UTC+07:00`). Đã liên kết trong bản Markdown và chèn trực tiếp vào bản Word. | [baocaotuan1/s3.png](../baocaotuan1/s3.png), [BaoCao_Tuan_1.md](../baocaotuan1/BaoCao_Tuan_1.md), [BaoCao_Tuan_1.docx](../baocaotuan1/BaoCao_Tuan_1.docx) | Hoàn tất |
| 2 | Thống nhất trạng thái EC2 (`Stopped`) | Đã đồng bộ mô tả trạng thái EC2 `t2.micro` (`i-02c64b760bed3c3d5`, tên `Test-ClassScheduler`) là **`Stopped`** trên cả ảnh chụp AWS Console, báo cáo Markdown và báo cáo Word. | [baocaotuan1/ec2.png](../baocaotuan1/ec2.png), [BaoCao_Tuan_1.md](../baocaotuan1/BaoCao_Tuan_1.md), [BaoCao_Tuan_1.docx](../baocaotuan1/BaoCao_Tuan_1.docx) | Hoàn tất |
| 3 | Xóa file Word tạm `~$...` | Tệp `baocaotuan1/~$oCao_Tuan_1.docx` đã được xóa khỏi nhánh chính tại commit `83b63a1` (`11/12/2026`). Toàn bộ repository hiện không còn tệp tạm nào. Đã bổ sung quy tắc bỏ qua `~$*` và `~WRL*.tmp` vào `.gitignore` để ngăn phát sinh lại. | Commit `83b63a1`, [.gitignore](../.gitignore) | Hoàn tất |
| 4 | Sửa link ảnh và đồng bộ ngày Worklog (`05/12`) | Đã cập nhật toàn bộ đường dẫn ảnh trong `BaoCao_Tuan_1.md` trỏ đúng tệp thực tế tại `baocaotuan1/` (`./labrole.png`, `./s3.png`, `./sns.png`, `./ec2.png`, `./kientruc.png`). Đã đồng bộ ngày thực hành AWS trong Worklog Tuần 1 về **`05/12`** (khớp dấu thời gian trên AWS Console `05/12/2026` và lịch sử commit `8c5b251`, `75e264f`, `78020c7`), giữ tổng **`8.5 giờ`**, đồng thời bổ sung bảng Worklog tương ứng vào `BaoCao_Tuan_1.docx`. | [BaoCao_Tuan_1.md](../baocaotuan1/BaoCao_Tuan_1.md), [BaoCao_Tuan_1.docx](../baocaotuan1/BaoCao_Tuan_1.docx) | Hoàn tất |

---

## 2. Hoàn thiện báo cáo Tuần 2 và Tuần 3

- **Tuần 2 ([baocaotuan2/baocaotuan2.md](../baocaotuan2/baocaotuan2.md)):**
  - Hoàn thiện dòng **Tổng cộng** trong bảng Worklog Tuần 2: **`8.5 giờ`** (`3.0 + 2.5 + 3.0`), đảm bảo yêu cầu tối thiểu `>= 8 giờ/tuần`.
- **Tuần 3 ([baocaotuan3/baocaotuan3.md](../baocaotuan3/baocaotuan3.md)):**
  - Xác nhận đầy đủ bảng **Worklog Tuần 3** theo ngày với tổng **`8.0 giờ`** (`2 + 2 + 2 + 2`), khớp mốc thực hiện **`19/12/2026`** của commit `a815ee0`.
  - Đồng bộ mô tả trạng thái dừng của các tài nguyên ở Mục 5 (`EC2 và SageMaker ở trạng thái dừng`).
  - Liên kết đầy đủ 6 ảnh minh chứng (`testerror.png`, `log_inalarm.png`, `gmail_alarm.png`, `stack_resources.png`, `stack_output.png`, `deleteStack.png`) gắn với commit `a815ee0`.
- **Cập nhật mã nguồn Lambda `ClassScheduleManager` (bổ sung cô lập lỗi):**
  - Bọc `try...except Exception as e` độc lập quanh từng lời gọi `handle_ec2(action)`, `handle_rds(action)` và `handle_sagemaker(action)` trong `lambda_handler` nhằm đảm bảo lỗi ở một dịch vụ không làm gián đoạn hai dịch vụ còn lại.
  - Thu thập thông báo lỗi vào danh sách `errors`, đính kèm mục *"Cảnh báo lỗi quét dịch vụ"* vào nội dung email báo cáo SNS (khi `action == 'report'`) và trả về trường `'errors'` trong kết quả JSON của hàm Lambda.

---

## 3. Tổng hợp tệp cập nhật trong đợt rà soát

| Tệp | Nội dung cập nhật |
| :--- | :--- |
| `.gitignore` | Bổ sung quy tắc loại trừ tệp khóa tạm của Microsoft Office (`~$*`, `~WRL*.tmp`). |
| `baocaotuan1/s3.png` | Bổ sung ảnh minh chứng S3 Bucket `doancuoiki-879666178819-artifacts`. |
| `baocaotuan1/BaoCao_Tuan_1.md` | Thống nhất EC2 `Stopped`, sửa 5 liên kết ảnh minh chứng, đồng bộ ngày Worklog `05/12` (`8.5 giờ`). |
| `baocaotuan1/BaoCao_Tuan_1.docx` | Chuẩn hóa nội dung mục thực hành, chèn ảnh `s3.png`, đánh lại số thứ tự hình `1.1–1.4` và bổ sung bảng Worklog Tuần 1 (`8.5 giờ`). |
| `baocaotuan2/baocaotuan2.md` | Hoàn thiện dòng tổng hợp số giờ Worklog Tuần 2 (`8.5 giờ`). |
| `baocaotuan3/baocaotuan3.md` | Chuẩn hóa câu chữ Mục 5, hoàn thiện ngày `19/12/2026` trong bảng Worklog Tuần 3 (`8.0 giờ`) và cập nhật liên kết minh chứng. |
| Lambda `ClassScheduleManager` (AWS Console) | Bổ sung `try...except` cô lập lỗi theo từng dịch vụ (EC2, RDS, SageMaker), đưa danh sách `errors` vào email báo cáo SNS và JSON trả về. |

---

## 4. Kết luận kiểm tra

- **Worklog Tuần 1 – Tuần 3:** Tuần 1 **`8.5 giờ`**, Tuần 2 **`8.5 giờ`**, Tuần 3 **`8.0 giờ`** — đều đạt yêu cầu tối thiểu `8 giờ/tuần`.
- **Tính nhất quán minh chứng:** Toàn bộ hình ảnh liên kết trong báo cáo đều tồn tại đúng đường dẫn, thể hiện đầy đủ Account ID `8796-6617-8819`, Region `us-east-1` và dấu thời gian thực tế.
- **Trạng thái tài nguyên:** Thống nhất EC2 ở trạng thái **`Stopped`** xuyên suốt báo cáo và ảnh chụp minh chứng.
- **Tính nhất quán mã nguồn và báo cáo:** Hàm `lambda_handler` của `ClassScheduleManager` đã triển khai `try...except` cô lập lỗi theo từng dịch vụ, khớp với nội dung phân tích Resilience / Failure Mode Analysis.
- **Vệ sinh repository:** Không còn tệp Word tạm (`~$...`) hoặc tệp ảnh rỗng dư thừa trong thư mục dự án.
