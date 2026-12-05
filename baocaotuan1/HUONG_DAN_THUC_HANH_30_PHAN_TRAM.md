# HƯỚNG DẪN THỰC HÀNH 30% LAB TUẦN 1 TRÊN AWS LEARNER LAB
*(Mục tiêu: Lấy đủ 4 ảnh minh chứng có Account ID, Region `us-east-1` và thời gian, tốn ~ $0)*

---

## BƯỚC 1: CHẠY NHANH BẰNG CLOUDSHELL (HOẶC XEM TRÊN CONSOLE)
Khi anh bật **AWS Learner Lab** lên và bấm vào chữ **AWS** (chấm xanh) để vào AWS Console, anh mở **`>_ CloudShell`** ở góc dưới bên trái màn hình Console và chạy đúng 1 đoạn lệnh này (nó tự lấy `LabRole`, tạo `S3 Bucket`, tạo `SNS Topic`, tạo thử `EC2 t2.micro` gắn đủ 3 Tag rồi in thông tin ra cho anh chụp ảnh!):

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "=== 1. KIEM TRA LABROLE ==="
aws iam get-role --role-name LabRole --query 'Role.{RoleName:RoleName,Arn:Arn}' --output table

echo "=== 2. TAO S3 BUCKET & SNS TOPIC ==="
BUCKET_NAME="doancuoiki-${ACCOUNT_ID}-artifacts"
aws s3 mb "s3://${BUCKET_NAME}" --region us-east-1
TOPIC_ARN=$(aws sns create-topic --name ClassScheduleReport --query 'TopicArn' --output text --region us-east-1)
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email --notification-endpoint "24110174@student.hcmute.edu.vn" --region us-east-1
echo "SNS Topic: $TOPIC_ARN"

echo "=== 3. TAO THU EC2 t2.micro GAN 3 TAG ==="
AMI_ID=$(aws ssm get-parameters --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query 'Parameters[0].Value' --output text --region us-east-1)
INST_ID=$(aws ec2 run-instances --image-id "$AMI_ID" --instance-type t2.micro --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Test-ClassScheduler},{Key=Project,Value=ClassScheduler},{Key=Owner,Value=24110174},{Key=Schedule,Value=class-hours}]' --query 'Instances[0].InstanceId' --output text --region us-east-1)
echo "Da tao EC2: $INST_ID (Hay chup anh tren Console roi chay lenh xoa ngay ben duoi!)"
```

---

## BƯỚC 2: CHỤP 4 ẢNH MINH CHỨNG TRÊN AWS CONSOLE (ĐẢM BẢO RÕ ACCOUNT ID & REGION)
*(Lưu cả 4 ảnh vào thư mục `d:\HK5\cloud_computing\doancuoiki\baocaotuan1\images\` đúng tên sau để khớp với file `BaoCao_Tuan_1.md`)*

1. **`tuan1_iam_labrole.png`:** Vào **IAM -> Roles -> `LabRole`**, chụp màn hình thấy rõ tên `LabRole`, ARN và các quyền gắn sẵn (và góc trên bên phải hiện Account ID).
2. **`tuan1_s3_sns.png`:** Mở hộp thư `24110174@student.hcmute.edu.vn` bấm **`Confirm subscription`** cho SNS -> vào **SNS -> Topics -> `ClassScheduleReport`** thấy trạng thái `Confirmed` màu xanh (chụp ảnh lại).
3. **`tuan1_ec2_tags.png`:** Vào **EC2 -> Instances -> chọn `Test-ClassScheduler` -> bấm tab `Tags`** ở bên dưới -> chụp ảnh thấy rõ đủ 3 Tag (`Project`, `Owner`, `Schedule`) + Region `us-east-1` + Account ID.

---

## BƯỚC 3: XÓA NGAY EC2 THỬ NGHIỆM & CHỤP ẢNH BẢO TOÀN NGÂN SÁCH
*(Quan trọng: Chụp xong ảnh 3 là phải chạy lệnh xóa ngay trên CloudShell để không mất tiền oan)*

```bash
aws ec2 terminate-instances --instance-ids "$INST_ID" --region us-east-1
```
4. **`tuan1_cleanup_billing.png`:** Đợi 10 giây thấy EC2 chuyển sang `Terminated`, chụp ảnh lại (hoặc chụp màn hình mục số dư $50 của Learner Lab) để chứng minh không để sót tài nguyên chạy ngầm.
