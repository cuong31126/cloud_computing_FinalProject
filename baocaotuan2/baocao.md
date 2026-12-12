
### Chặng 1: Xây dựng phần lõi (Lambda + EC2 + CloudWatch Metric + EventBridge)

Đây là phần ưu tiên hàng đầu giúp bạn nắm chắc luồng hoạt động và ăn điểm phần nâng cao ngay từ Tuần 2^^:

#### Bước 1: Tạo hàm AWS Lambda với quyền `LabRole`

1. Vào **Lambda Console** (đảm bảo góc trên bên phải là  **`us-east-1`** ) **$\rightarrow$** bấm **Create function**^^.
2. Chọn  **Author from scratch** :
   * **Function name:** `ClassScheduleManager`
   * **Runtime:** `Python 3.12` (hoặc bản Python 3.x mới nhất sẵn có)
   * **Permissions (Rất quan trọng):** Mở mục *Change default execution role* **$\rightarrow$** chọn **Use an existing role** **$\rightarrow$** chọn **`LabRole`**^^.
3. Vào tab **Configuration** **$\rightarrow$** **General configuration** **$\rightarrow$** chỉnh **Timeout** từ 3 giây lên **`1 phút` (1 min 0 sec)** (vì khi gọi API quét nhiều dịch vụ hoặc gửi SNS/CloudWatch sẽ mất vài giây).
4. Vào tab **Configuration** **$\rightarrow$** **Environment variables** **$\rightarrow$** thêm 3 biến:
   * `TAG_KEY`: `Schedule`
   * `TAG_VALUE`: `class-hours`
   * `SNS_TOPIC_ARN`: dán ARN của topic `ClassScheduleReport` bạn đã lấy ở bước check^^.

#### Bước 2: Viết code Python (`boto3`) quét Tag, điều khiển & đẩy CloudWatch Metric

Dưới đây là bộ khung code chuẩn đáp ứng trọn vẹn lời dặn của Thầy (quét Tag, bật/tắt, ghi Custom Metric lên CloudWatch sau mỗi lần chạy, và gửi báo cáo SNS)^^:

**Python**

```python
import os
import boto3
from datetime import datetime, timezone

ec2 = boto3.client('ec2')
rds = boto3.client('rds')
sagemaker = boto3.client('sagemaker')
cloudwatch = boto3.client('cloudwatch')
sns = boto3.client('sns')

TAG_KEY = os.environ.get('TAG_KEY', 'Schedule')
TAG_VALUE = os.environ.get('TAG_VALUE', 'class-hours')
SNS_TOPIC_ARN = os.environ.get('SNS_TOPIC_ARN', '')

def put_custom_metric(action, resource_type, count, status='Success'):
    """Đẩy chỉ số Custom Metric lên CloudWatch sau mỗi lần chạy"""
    cloudwatch.put_metric_data(
        Namespace='ClassScheduler/Metrics',
        MetricData=[
            {
                'MetricName': f'{action.capitalize()}Count',
                'Dimensions': [
                    {'Name': 'ResourceType', 'Value': resource_type},
                    {'Name': 'Status', 'Value': status}
                ],
                'Value': count,
                'Unit': 'Count'
            }
        ]
    )

def handle_ec2(action):
    filters = [{'Name': f'tag:{TAG_KEY}', 'Values': [TAG_VALUE]}]
    resp = ec2.describe_instances(Filters=filters)
    target_ids = []
    running_list = []

    for res in resp['Reservations']:
        for inst in res['Instances']:
            state = inst['State']['Name']
            inst_id = inst['InstanceId']
            if state == 'running':
                running_list.append(f"EC2: {inst_id} ({inst['InstanceType']})")
            if action == 'start' and state == 'stopped':
                target_ids.append(inst_id)
            elif action == 'stop' and state == 'running':
                target_ids.append(inst_id)

    if target_ids:
        if action == 'start':
            ec2.start_instances(InstanceIds=target_ids)
        elif action == 'stop':
            ec2.stop_instances(InstanceIds=target_ids)
        put_custom_metric(action, 'EC2', len(target_ids), 'Success')
    else:
        put_custom_metric(action, 'EC2', 0, 'NoAction')

    return target_ids, running_list

def handle_rds(action):
    resp = rds.describe_db_instances()
    target_ids = []
    running_list = []

    for db in resp['DBInstances']:
        arn = db['DBInstanceArn']
        db_id = db['DBInstanceIdentifier']
        status = db['DBInstanceStatus']
        tags = rds.list_tags_for_resource(ResourceName=arn)['TagList']
      
        has_tag = any(t['Key'] == TAG_KEY and t['Value'] == TAG_VALUE for t in tags)
        if not has_tag:
            continue

        if status == 'available':
            running_list.append(f"RDS: {db_id} ({db['DBInstanceClass']})")
        if action == 'start' and status == 'stopped':
            rds.start_db_instance(DBInstanceIdentifier=db_id)
            target_ids.append(db_id)
        elif action == 'stop' and status == 'available':
            rds.stop_db_instance(DBInstanceIdentifier=db_id)
            target_ids.append(db_id)

    put_custom_metric(action, 'RDS', len(target_ids), 'Success' if target_ids else 'NoAction')
    return target_ids, running_list

def handle_sagemaker(action):
    resp = sagemaker.list_notebook_instances()
    target_names = []
    running_list = []

    for nb in resp['NotebookInstances']:
        arn = nb['NotebookInstanceArn']
        name = nb['NotebookInstanceName']
        status = nb['NotebookInstanceStatus']
        tags = sagemaker.list_tags(ResourceArn=arn)['Tags']

        has_tag = any(t['Key'] == TAG_KEY and t['Value'] == TAG_VALUE for t in tags)
        if not has_tag:
            continue

        if status == 'InService':
            running_list.append(f"SageMaker: {name} ({nb['InstanceType']})")
        if action == 'start' and status == 'Stopped':
            sagemaker.start_notebook_instance(NotebookInstanceName=name)
            target_names.append(name)
        elif action == 'stop' and status == 'InService':
            sagemaker.stop_notebook_instance(NotebookInstanceName=name)
            target_names.append(name)

    put_custom_metric(action, 'SageMaker', len(target_names), 'Success' if target_names else 'NoAction')
    return target_names, running_list

def lambda_handler(event, context):
    action = event.get('action', 'report').lower()
    now_utc = datetime.now(timezone.utc).strftime('%Y-%m-%d %H:%M:%S UTC')
  
    ec2_acted, ec2_running = handle_ec2(action)
    rds_acted, rds_running = handle_rds(action)
    sm_acted, sm_running = handle_sagemaker(action)

    all_running = ec2_running + rds_running + sm_running

    if action == 'report' and SNS_TOPIC_ARN:
        body = f"Báo cáo trạng thái tài nguyên ({now_utc}):\n\n"
        if all_running:
            body += "Các tài nguyên đang chạy:\n- " + "\n- ".join(all_running)
        else:
            body += "Không có tài nguyên nào gắn nhãn class-hours đang chạy."
      
        sns.publish(
            TopicArn=SNS_TOPIC_ARN,
            Subject=f"[ClassScheduler] Báo cáo tài nguyên ngày {now_utc[:10]}",
            Message=body
        )

    return {
        'statusCode': 200,
        'action': action,
        'affected': {'EC2': ec2_acted, 'RDS': rds_acted, 'SageMaker': sm_acted},
        'currently_running': all_running
    }
```

*(Dán code vào tab **Code** của Lambda **$\rightarrow$** bấm  **Deploy** ).*

#### Bước 3: Test thủ công với EC2 & Kiểm tra CloudWatch Metric

1. Đảm bảo con EC2 `t2.micro` của bạn đang ở trạng thái **Stopped** và có đủ 3 Tag (`Project=ClassScheduler`, `Owner=24110174`, `Schedule=class-hours`)^^.
2. Trong Lambda Console, bấm nút **Test** **$\rightarrow$** tạo 3 Test Events lần lượt:
   * Event `test-start`: `{"action": "start"}` **$\rightarrow$** Chạy thử và qua EC2 Console xem máy chuyển sang `Pending` **$\rightarrow$** `Running`.
   * Event `test-report`: `{"action": "report"}` **$\rightarrow$** Kiểm tra hộp thư sinh viên xem SNS có gửi danh sách máy đang chạy không^^.
   * Event `test-stop`: `{"action": "stop"}` **$\rightarrow$** Xem máy chuyển sang `Stopping` **$\rightarrow$** `Stopped`^^.
3. Vào **CloudWatch Console** **$\rightarrow$** **Metrics** **$\rightarrow$** **All metrics** **$\rightarrow$** tìm mục **`ClassScheduler/Metrics`** để xác nhận các điểm dữ liệu (`StartCount`, `StopCount`) đã được ghi nhận sau mỗi lần chạy^^.

#### Bước 4: Cấu hình lịch tự động bằng Amazon EventBridge

Vào **Amazon EventBridge** **$\rightarrow$** **Rules** **$\rightarrow$** **Create rule** (chọn *Schedule* **$\rightarrow$** *Continue to create rule* **$\rightarrow$** *A schedule that runs at a regular rate...* **$\rightarrow$** chọn  **Cron-based schedule** ), tạo 3 Rule trỏ tới hàm `ClassScheduleManager` (trong phần Target chọn  *Constant (JSON text)* )^^:

| **Tên Rule**      | **Biểu thức Cron (UTC)** | **Giờ Việt Nam (GMT+7)** | **Payload JSON truyền vào** |
| ------------------------ | -------------------------------- | -------------------------------- | ----------------------------------- |
| `ClassSchedule-Start`  | `0 0 ? * MON-FRI *`            | 07:00 sáng (Thứ 2 – Thứ 6)   | `{"action": "start"}`             |
| `ClassSchedule-Stop`   | `30 10 ? * MON-FRI *`          | 17:30 chiều (Thứ 2 – Thứ 6)  | `{"action": "stop"}`              |
| `ClassSchedule-Report` | `0 13 ? * * *`                 | 20:00 tối (Hàng ngày)         | `{"action": "report"}`            |

*(Mẹo test lịch thật: Bạn có thể tạo tạm 1 Rule test đặt giờ trước thời điểm hiện tại khoảng 3–5 phút theo giờ UTC để chụp ảnh minh chứng EventBridge tự kích hoạt Lambda thành công, sau đó xóa Rule test đó đi)*^^.

### Chặng 2: Mở rộng kiểm thử đủ 3 dịch vụ (RDS & SageMaker)

Sau khi Chặng 1 đã chạy mượt trên EC2, bạn chỉ cần bật thêm 2 dịch vụ còn lại để chạy một lượt test tổng hợp lấy ảnh minh chứng cho Tuần 2^^:

1. **Tạo RDS (`db.t3.micro`):** Vào RDS Console tạo 1 database (MySQL hoặc PostgreSQL, chọn mẫu **Free tier** /  **Single-AZ** , tắt backup tự động), gắn đủ 3 Tag chuẩn^^.
2. **Tạo SageMaker Notebook (`ml.t3.medium` hoặc `ml.t2.medium`):** Tạo 1 Notebook Instance nhỏ nhất, gắn đủ 3 Tag chuẩn^^.
3. **Chạy test `stop` và `report`:** Đợi cả RDS (`available`) và SageMaker (`InService`) khởi tạo xong **$\rightarrow$** kích hoạt Lambda với `{"action": "report"}` (chụp ảnh email báo đủ cả 3 dịch vụ đang chạy) **$\rightarrow$** kích hoạt `{"action": "stop"}` (chụp ảnh cả 3 dịch vụ cùng chuyển trạng thái tắt và CloudWatch Metric ghi nhận)^^.
4. **Dọn dẹp ngay:** Xóa SageMaker Notebook và Stop (hoặc xóa) RDS ngay sau khi chụp ảnh xong để bảo toàn quỹ $50^^.

Bạn bắt đầu tạo hàm `ClassScheduleManager` ở **Chặng 1** trước nhé — nếu gặp lỗi quyền hay lỗi cú pháp lúc Deploy/Test thì dán thông báo lỗi lên đây mình xử lý ngay cho bạn.
