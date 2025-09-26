
# Token Auth

## 1. Cài đặt và chạy server
- Mở cmd, chuyển đến thư mục `token_auth`.
- Cài đặt package:
    ```bash
    npm install
    ```
![alt text](public/image/image1.png)
- Khởi động server:
    ```bash
    node app.js
    ```
    Server running on `http://localhost:3000`
![alt text](public/image/image2.png)
## 2. Test API với POSTMAN


### a. Go to profile (no login)
- **Method:** GET
- **URL:** `http://localhost:3000/api/auth/profile`
- **Kết quả:**
    - Nếu chưa đăng nhập hoặc không có token:
      ```json
      { "error": "Access denied" }
   ```
![alt text](public/image/image3.png)
### b. Đăng ký tài khoản
- **Method:** POST
- **URL:** `http://localhost:3000/api/auth/register`
- **Body (JSON):**
    ```json
    {
      "username": "admin",
      "password": "12345",
      "email": "abc@email.abc"
    }
    ```
- **Kết quả thành công:**
    ```json
    { "message": "User registered successfully!" }
    ```
![alt text](public/image/image4.png)
- **Kiểm tra trong MongoDB:**
  - Mở MongoDB Compass
  - Truy cập database `tokenAuthApp`, collection `users`
  - Xác nhận user mới đã được tạo
![alt text](public/image/image5.png)
- **Trường hợp lỗi:**
    - Trùng email/username hoặc thiếu trường: `{ "error": "..." }`
![alt text](public/image/image6.png)
### c. Đăng nhập
- **Method:** POST
- **URL:** `http://localhost:3000/api/auth/login`
- **Body (JSON):**
    ```json
    {
        "password": "12345",
        "email": "abc@email.abc"
    }
    ```
- **Kết quả thành công:**
![alt text](public/image/image7.png)
- **Trường hợp lỗi:**
    - Sai email/password: `{ "error": "User not found" }` 
![alt text](public/image/image9.png)
    - Sai password: `{ "error": "Invalid credentials" }`
![alt text](public/image/image8.png)
### d. Truy cập profile với token
- **Method:** GET
- **URL:** `http://localhost:3000/api/auth/profile`
- **Headers:**
    - `Authorization: Bearer token` (dùng token nhận được khi login)
- **Kết quả thành công:**
    ```json
    {
      "_id": "...",
      "username": "admin",
      "email": "abc@email.abc",
      "__v": 0
    }
    ```
![alt text](public/image/image10.png)
- **Trường hợp lỗi:**
    - Không có token `{ "error": "Access denied" }`
![alt text](public/image/image11.png)
    - Token sai: `{ "error": "Invalid token" }`
![alt text](public/image/image12.png)
- **Modify code to make token expried:**
    - Generate token with short expiration (60s)
![alt text](public/image/image14.png)
    - Middleware to verify token
![alt text](public/image/image15.png)
    - Kết quả khi token expried:
![alt text](public/image/image13.png)


