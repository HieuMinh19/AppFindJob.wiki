- App được xây dựng trên nền tảng react-native.
- Việc liên kết cơ sở dữ liệu được thực hiện thông qua PHP.
- Ứng dụng sử dụng thư viện Json-webtoken của PHP để duy trì trạng thái đăng nhập.
  + Điểm mạnh của thư viện là quản lý được các thông tin của người dùng thông qua token. Từ token có thể lấy được các thông tin khác của user đang trong phiên làm việc. Từ đó thực hiện các thao tác gọi api với params linh động theo yêu cầu của từng chức năng.
  + Json Web token là một thư viện đã được sử dụng rộng rãi, có tính ổn định cao. 
  + Thư viện cho phép lập trình viên tùy chỉnh được thời gian tồn tại của một token.