# BHP Website — Cổng API

[English](README.md) · **Tiếng Việt**



Cổng truy cập Spring Cloud Gateway MVC của BHP Website. Gateway định tuyến request từ frontend đến hai dịch vụ nghiệp vụ và tập trung tài liệu OpenAPI qua một Swagger UI.

[Kiến trúc hệ thống và tài liệu tích hợp](https://github.com/PhDuy2005/DoAn1_BhpWebsite/blob/main/README.vi.md)

## Chức năng

- Định tuyến API xác thực, quản lý học sinh, lịch học, học liệu và vận hành đến Management Service.
- Định tuyến API đề thi, câu hỏi, bài làm, OMR và dashboard đến Exam Service.
- Cấu hình danh sách origin CORS, giới hạn upload và loại bỏ header CORS trùng lặp.
- Tập trung OpenAPI và cung cấp endpoint Actuator theo cấu hình.

## Công nghệ

Java 17 · Spring Boot 4.0.6 · Spring Cloud 2025.1.1 · Gateway Server Web MVC · Gradle · Springdoc OpenAPI

## Triển khai tích hợp

Sử dụng [DoAn1_BhpWebsite](https://github.com/PhDuy2005/DoAn1_BhpWebsite) để chạy toàn bộ hệ thống cùng cấu hình Docker Compose dùng chung.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Chỉnh cấu hình phát triển trước khi chạy.
docker compose up --build -d
```

## Phát triển local

Khuyến nghị chạy cùng toàn hệ thống, hoặc khởi động Management Service và Exam Service trước rồi chạy `./gradlew bootRun` tại repository này. Trên Windows dùng `./gradlew.bat bootRun`.

## Cấu hình

| Biến môi trường | Mặc định local / hướng dẫn |
| --- | --- |
| `API_GATEWAY_SERVER_PORT` | 8084 |
| `MANAGEMENT_SERVICE_URI` | http://localhost:8081 |
| `EXAM_SERVICE_URI` | http://localhost:8080 |
| `APP_CORS_ALLOWED_ORIGINS` | http://localhost:3000,http://localhost:5173 |
| `API_GATEWAY_MULTIPART_MAX_FILE_SIZE` | 100MB |
| `API_GATEWAY_MULTIPART_MAX_REQUEST_SIZE` | 110MB |

Thiết lập biến trong môi trường tiến trình hoặc cấu hình chạy của IDE. Docker Compose đọc `.env` ở root; khi chạy độc lập, runtime có thể không tự đọc file này.

## Tài liệu API

- Swagger UI: `http://localhost:8084/swagger-ui.html`
- Đặc tả Management: `/docs/management-service/v3/api-docs`
- Đặc tả Exam: `/docs/exam-service/v3/api-docs`
- Health: `/actuator/health`

Định tuyến được khai báo tại `src/main/resources/application.yaml`; `CorsConfig` cấu hình CORS. Xác thực và phân quyền nghiệp vụ thuộc các dịch vụ phía sau; Gateway không phải identity provider. Rà soát danh sách route khi endpoint downstream thay đổi.

## Build và kiểm tra

```bash
./gradlew clean build
```

Các lệnh dựa trên cấu hình build/CI của dự án; chưa được thực thi trong lượt soạn tài liệu này.
