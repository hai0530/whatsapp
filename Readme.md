# Whatsapp Clone

Đây là một ứng dụng clone WhatsApp gồm frontend React và backend Spring Boot. Ứng dụng hỗ trợ đăng ký/đăng nhập, nhắn tin riêng tư, tạo nhóm chat, cập nhật trạng thái, và giao tiếp thời gian thực qua WebSocket.

## Công nghệ chính

- Backend:
  - Java 17
  - Spring Boot 3.3.1
  - Spring Data JPA
  - Spring Security
  - Spring WebSocket (STOMP + SockJS)
  - MySQL
  - JWT Authentication

- Frontend:
  - React 18
  - React Router DOM
  - Redux + Redux Thunk
  - MUI
  - Tailwind CSS
  - SockJS + STOMP

## Tính năng chính

- Đăng ký tài khoản mới
- Đăng nhập và lưu token JWT
- Tạo chat 1-1 với người dùng khác
- Tạo nhóm chat và thêm/xóa thành viên
- Gửi/nhận tin nhắn
- Nhắn tin thời gian thực qua WebSocket
- Xem lịch sử tin nhắn của từng chat
- Quản lý người dùng và nhóm chat

## Cấu trúc dự án

- `backend/` - mã nguồn Spring Boot
- `frontend/` - mã nguồn React

## Cài đặt và chạy dự án

### Backend

1. Mở terminal ở thư mục `backend`
2. Chạy dịch vụ MySQL và backend bằng Docker Compose:

```bash
cd backend
docker-compose up --build
```

3. Backend sẽ chạy mặc định trên `http://localhost:8080`

### Frontend

1. Mở terminal ở thư mục `frontend`
2. Cài đặt phụ thuộc:

```bash
cd frontend
npm install
```

3. Chạy frontend:

```bash
npm start
```

4. Truy cập ứng dụng frontend tại `http://localhost:3000`

## Cấu hình cơ sở dữ liệu

Backend sử dụng MySQL với cấu hình mặc định trong `backend/docker-compose.yml` và `backend/src/main/resources/application.properties`:

- Host: `dbservice`
- Port: `3306` (mapped tới `3308` trên máy host)
- Database: `whatsapp_db`
- Username: `root`
- Password: `deukhuri@123`

> Lưu ý: đây là mật khẩu mẫu trong cấu hình. Nếu cần bảo mật, hãy thay đổi trước khi triển khai thực tế.

## WebSocket

WebSocket được cấu hình tại backend với endpoint `/ws` và sử dụng STOMP.

Frontend kết nối WebSocket với địa chỉ `http://localhost:8080/ws` và gửi tin nhắn đến `/app/message`.

## API chính

- `POST /auth/signup` - đăng ký người dùng mới
- `POST /auth/signin` - đăng nhập lấy JWT
- `POST /api/chats/single` - tạo chat riêng tư
- `POST /api/chats/group` - tạo nhóm chat
- `GET /api/chats/user` - lấy danh sách chat của người dùng
- `GET /api/chats/{chatId}` - lấy thông tin chat
- `PUT /api/chats/{chatId}/add/{userId}` - thêm thành viên vào nhóm
- `PUT /api/chats/{chatId}/remove/{userId}` - xóa thành viên khỏi nhóm
- `DELETE /api/chats/delete/{chatId}` - xóa chat
- `POST /api/messages/create` - gửi tin nhắn
- `GET /api/messages/{chatId}` - lấy tin nhắn của chat
- `DELETE /api/messages/{messageId}` - xóa tin nhắn

## Ghi chú

- Frontend đang sử dụng `http://localhost:8080` làm `BASE_API_URL` trong `frontend/src/config/api.js`
- Backend dùng cơ chế bảo mật JWT và mã hóa mật khẩu với `PasswordEncoder`
- Nếu chạy Docker, có thể cần xóa volume MySQL cũ nếu thay đổi cấu hình database

## Hướng dẫn nhanh

1. Chạy Docker Compose ở `backend`
2. Cài và chạy frontend ở `frontend`
3. Mở trình duyệt vào `http://localhost:3000`
4. Đăng ký tài khoản, đăng nhập và sử dụng chat
