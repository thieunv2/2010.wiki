# Biểu đồ cơ sở hạ tầng hôn nhân
![image](https://cacoo.com/diagrams/77btVQV35NAipvRl-ED4C3.png)
- Nhìn nhận theo góc độ ECS
- stg cũng có cấu hình tương tự trong cùng một VPC. Nhưng có một sự khác biệt nhỏ.
- [liên kết cacoo](https://cacoo.com/diagrams/77btVQV35NAipvRl/ED4C3)

Công nghệ được sử dụng
- ECS (Fargate)
 - Thay thế cho EC2 truyền thống.
 - Nginx, app đang chạy ở đây
- Cơ sở dữ liệu
 - Aurora (tương thích với MySQL 5.7)
 - r5.large x2
 - Cấu hình 2 đơn vị dự phòng
- ElasticCache
 - Redis
 - t2.medium x3
 - Hệ thống 3 đơn vị dự phòng
- S3
 - Để lấy hình ảnh?
 - Để quản lý .env
 - Cuối cùng tôi muốn bỏ cuộc
- SNS
 - Để gửi email
## Mạng lưới
Đây là mạng đầu tiên có khả năng bảo mật được cải thiện trong lịch sử Basic.
### Tổng quan
- Vùng khả dụng bao gồm a và c.
 - Tôi muốn điền d nhưng không được vì lý do chi phí.
- \*-kekkon-public-\*
 - prod là /19, stg là /20
 - Đây là mạng công cộng.
 - Một mạng lưới chỉ cài đặt những thứ cần phải phơi bày ra bên ngoài
 - Nếu cần IP công cộng hoặc EIP, hãy ghi vào đây.
 - ví dụ:
 - Máy chủ Springboard
 - ALB
 - NAT-Gateway (giải thích bên dưới)
 - Lộ trình hiện đã được chuyển thẳng đến IGW.
- \*-kekkon-private-\*
 - prod là /19, stg là /20
 - Đây là mạng riêng.
 - Một mạng lưới chứa đựng những thứ không cần phải phơi bày ra thế giới bên ngoài
 - ví dụ:
 - ECS (Fargate)
 - RDS
 - ElasticCache (Redis)
 - Không được phép chỉ định địa chỉ IP công cộng ở đây.
 - Mọi giao tiếp khác ngoài giao tiếp từ ALB đều được thực hiện qua NAT-Gateway (NAT).
 - NAT có vai trò kết nối nhiều thiết bị với nhau với thế giới bên ngoài, giống như bộ định tuyến gia đình.
 - Có hợp lý không khi chuyển đổi nhiều địa chỉ IP riêng thành một địa chỉ IP toàn cầu?
 - NAT được cấu hình với hai đơn vị cho sản xuất để dự phòng và một đơn vị cho giai đoạn.
 - Nhìn từ bên ngoài, trông giống như bạn đang truy cập thông qua NAT.
 - Mọi truy cập bên ngoài đều bị NAT chặn.
 - Vì EIP được gán cho NAT, nếu có hạn chế IP cho API bên ngoài, vui lòng đăng ký EIP của NAT.
    - Thông tin EIP
      - production
        - ap-northeast-1a: `18.179.240.104`
        - ap-northeast-1c: `13.112.79.231`
      - staging
        - ap-northeast-1a: `54.95.34.55`
 - Ví dụ, dữ liệu Sentry được gửi qua ECS → NAT.
 - Định tuyến được thiết lập để đi qua NAT đến IGW
 - Chúng tôi cũng cung cấp nhiều điểm cuối khác nhau để cho phép truy cập vào nhiều dịch vụ khác nhau.
    - s3
    - ECR
    - logs(Cloudwatch)
    - ec2messages(SSM)
 - Tôi muốn tách biệt staging và product, nhưng thông số kỹ thuật của VPC khiến tôi không thể làm gì được, do đó giai đoạn dàn dựng cũng truy cập vào điểm cuối của giai đoạn sản xuất.


## Nhấp vào đây để xem nhật ký xây dựng máy chủ cơ sở
https://basicinc.kibe.la/notes/5081

## Về Nhóm bảo mật (=SG)
Cách này cũng an toàn.
Sơ đồ trên cũng sử dụng các màu khác nhau cho mỗi SG.
Nó được chia thành ALB, Private và DB.
- \*-kekkon-(ecs)-alb
 - SG cho ALB
 - Đây là 0.0.0.0/80,443 và mọi thông tin liên lạc đều được chấp nhận ở đây.
 - Outbound chỉ là chuyến bay riêng tư và không bay đến các khu vực khác.
- \*-kekkon-(ecs)-private
 - SG cho mạng riêng
 - Máy chủ Fargate và bastion cũng được gắn vào đây.
 - Chỉ chấp nhận ALB và DB cho hành trình đến.
 - Outbound là 0.0.0.0/0, cho phép tất cả lưu lượng thoát ra
- \*-kekkon-(ecs)-db
 - SG cho DB
 - RDS và ElasticCache được đính kèm ở đây.
 - Việc liên lạc chỉ giới hạn ở tài khoản cá nhân. Không thể giao tiếp bên ngoài
 - Để giao tiếp với thế giới bên ngoài, bạn cần giao tiếp thông qua một điểm khởi đầu
 - Chỉ chấp nhận khách du lịch tư nhân đến
 - Cuộc gọi đi chỉ được phép dành cho người dùng cá nhân.

## Mô tả tuyến đường khi người dùng truy cập
Người dùng truy cập → chuyển qua ALB → yêu cầu được WAF kiểm tra → nếu không có vấn đề gì, nó sẽ chuyển từ WAF sang ECS ​​→ ECS hoạt động chăm chỉ → ECS truy cập DB → DB trả về kết quả cho ECS → ECS trả về kết quả cho ALB

## Sự khác biệt giữa product và staging
- Có những dịch vụ yêu cầu bạn phải chọn hai vùng khả dụng, vì vậy chúng tôi cũng đã tạo a và c trong STG, nhưng c không khả dụng để liên lạc, vì vậy vui lòng sử dụng a.
- Tôi đặt NAT trên a trong stg, nhưng tôi không đặt NAT trên c và liên kết nó với Nat của Production.

## Tổng quan
![image](https://cacoo.com/diagrams/77btVQV35NAipvRl-A747B.png)














# Lệnh để chơi trò chơi trực tiếp và STG
## thành phần
Máy chủ Bastion: Chỉ là một phiên bản EC2 có thể truy cập thông qua SSH.
Máy chủ ECS: Chỉ có thể truy cập từ máy chủ cơ sở.
Truy cập vào từng máy chủ được thực hiện bằng lệnh docker.

## Quy trình làm việc
**1. Đăng nhập vào máy chủ bastion (EC2)**
```
sshubuntu@54.249.81.181
```

**2. Đăng nhập vào ECS thông qua máy chủ nhảy**
```
ssh ec2-user@172.31.36.177
```

**3. Đăng nhập vào vùng chứa ứng dụng**
- Kiểm tra ID container của container ứng dụng
```
docker ps
```

Các container STG và container sản xuất sẽ được hiển thị ở đây, vì vậy hãy chọn bất kỳ container nào.

- Đăng nhập vào container
```
docker exec -it <ID container> sh
```



# Giải thích về AmazonECS
## Cụm
Nó được quản lý theo môi trường, chẳng hạn như STG hoặc sản xuất.
Tuy nhiên, hiện tại tất cả chúng đều được đặt ở chế độ mặc định.

ECS không được nâng cấp tự động, vì vậy nếu bạn muốn nâng cấp ECS hỗ trợ SSH, bạn sẽ cần phải tạo lại theo cách thủ công.
Nhấp vào ID của ECS đang chạy và chọn Tạo tương tự ở góc trên bên phải.

Đến nhóm bảo mật
Cơ bản: Bạn cần chỉ định những gì bạn muốn cho phép truy cập từ bên trong công ty và các nhóm cho các môi trường khác nhau, chẳng hạn như kekkon-stg-group.
Nếu không có phần trước, bạn sẽ không thể SSH và nếu không có phần sau, phiên bản được tạo sẽ không thể kết nối với DB trong môi trường STG và sẽ chết.


## Định nghĩa nhiệm vụ
Đây là nơi định hình hình ảnh của STG và trò chơi thực tế.
Khi tôi chạy một tác vụ mới trên cụm, tôi tạo tác vụ đó dựa trên hình ảnh ở đây.

Vì vậy, việc tạo lại một tác vụ là vô ích trừ khi định nghĩa tác vụ này (tương tự như Docker image) được cập nhật!



# Quy trình thực hiện ECS CLI

Chạy tập lệnh tạo khóa truy cập AWS do Nobu tạo ra để lấy các biến môi trường.

Bài viết gốc
https://basicinc.kibe.la/notes/3573

```
ROLES='{
    "sys-manager": "378195071561",
    "sys-developer": "378195071561",
    "fo-manager": "106161620298",
    "fo-developer": "106161620298",
    "ferretseo-manager": "941552017510",
    "ferretseo-developer": "941552017510",
    "ferretplus-manager": "685922352011",
    "ferretplus-developer": "685922352011",
    "fc-manager": "200375829342",
    "fc-developer": "200375829342",
    "fclawson-manager": "603260267512",
    "fclawson-developer": "603260267512",
    "lm-manager": "843937369309",
    "lm-developer": "843937369309",
    "formrun-manager": "098741310024",
    "formrun-developer": "098741310024",
    "pops-manager": "357287712961",
    "pops-developer": "357287712961",
    "br-manager": "694758256911",
    "br-developer": "694758256911"
}'

echo "Vui lòng nhập tên người dùng AWS của bạn":
đọc NGƯỜI DÙNG
echo "Nhập vai trò của bạn":
đọc VAI TRÒ
TÀI KHOẢN=`echo $ROLES | jq -r ".[\""$ROLE"\"]"`
nếu [ -z "$ACCOUNTID" ]; thì
 echo "Không có vai trò nào được đăng ký."
 ra;
có
echo "Vui lòng nhập mã thông báo MFA của bạn":
đọc TOKEN
GIẤY CHỨNG NHẬN="$(aws sts assume-role --role-arn arn:aws:iam::$ACCOUNTID:role/$ROLE --role-session-name $USER_$ROLE --serial-number arn:aws:iam::756379627307:mfa/$USER --token-code $TOKEN)"
ROLE_AWS_ACCESS_KEY_ID="$(echo $CREDENTIAL | jq -r .Credentials.AccessKeyId)"
ROLE_AWS_SECRET_ACCESS_KEY="$(echo $CREDENTIAL | jq -r .Credentials.SecretAccessKey)"
R