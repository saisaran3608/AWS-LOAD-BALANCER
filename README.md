# AWS-LOAD-BALANCER

## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
### Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

### Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

### Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

### Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

### Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.

### Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT

<img width="960" height="504" alt="Screenshot 2026-11-26 155246" src="https://github.com/user-attachments/assets/aff435d4-55d7-46b1-8073-b2ed4555ea33" />
<img width="960" height="504" alt="Screenshot 2026-11-26 160620" src="https://github.com/user-attachments/assets/71856889-8f4b-48e3-b1c8-5c7c19b1fc72" />
<img width="960" height="504" alt="Screenshot 2026-11-26 161105" src="https://github.com/user-attachments/assets/9261b505-ab57-4c8b-a47f-0d37d1ef7688" />
<img width="960" height="504" alt="Screenshot 2026-11-26 161154" src="https://github.com/user-attachments/assets/25ee62c6-1559-456b-8e9c-e0a304f37bef" />
<img width="960" height="504" alt="Screenshot 2026-11-26 161242" src="https://github.com/user-attachments/assets/714d7b35-0d34-4a38-9738-ab0cc399fd58" />
<img width="960" height="504" alt="Screenshot 2026-11-26 152513" src="https://github.com/user-attachments/assets/7a448856-35ac-4592-9125-89a9c88be0af" />
<img width="960" height="540" alt="Screenshot 2026-11-26 152741" src="https://github.com/user-attachments/assets/a8db58cc-dd13-4d51-95e3-941638d44bbd" />
<img width="960" height="504" alt="Screenshot 2026-11-26 153037" src="https://github.com/user-attachments/assets/62dcb553-298b-479a-a4b1-d04a13629ca0" />
<img width="960" height="504" alt="Screenshot 2026-11-26 153238" src="https://github.com/user-attachments/assets/f6279de9-ba88-4a4c-923f-ca2af57f6e83" />
<img width="960" height="504" alt="Screenshot 2026-11-26 153652" src="https://github.com/user-attachments/assets/b6bd072f-24ec-459e-a8d5-7ae9f11acfa4" />
<img width="960" height="504" alt="Screenshot 2026-11-26 153927" src="https://github.com/user-attachments/assets/aecb6251-c594-4b12-9fe0-5362b4575d8c" />
<img width="960" height="504" alt="Screenshot 2026-11-26 154034" src="https://github.com/user-attachments/assets/d10558b8-b8a8-4509-84c8-249d0c4f84c6" />
<img width="960" height="504" alt="Screenshot 2026-11-26 154734" src="https://github.com/user-attachments/assets/26e7c9f4-9f89-4026-821c-2f66c0dac00a" />
<img width="960" height="504" alt="Screenshot 2026-11-26 154807" src="https://github.com/user-attachments/assets/27c37bea-4466-4e89-9ae9-a1798c24ef77" />
<img width="960" height="504" alt="Screenshot 2026-11-26 154819" src="https://github.com/user-attachments/assets/1dd67c53-befd-494b-bf00-b2dd16d2c7e2" />
<img width="960" height="504" alt="Screenshot 2026-11-26 155111" src="https://github.com/user-attachments/assets/7b35f661-c978-458f-b635-8ec2ab84b262" />
<img width="960" height="504" alt="Screenshot 2026-11-26 155211" src="https://github.com/user-attachments/assets/38acf225-5593-473a-877a-4a742664d24e" />





## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
