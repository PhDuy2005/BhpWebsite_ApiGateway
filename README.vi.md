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

Lệnh build chạy các bước kiểm tra đã cấu hình trong Gradle.

## Định tuyến, giới hạn và bảo mật

Các predicate trong `src/main/resources/application.yaml` là danh sách route: Management phụ trách định danh và vận hành học tập, Exam phụ trách đề thi, bài làm, OMR và dashboard. Request OpenAPI được chuyển đến đặc tả tương ứng. Health của gateway tại `/actuator/health`; mặc định Actuator công bố `health,info,gateway`, cần giới hạn khi triển khai.

CORS mặc định cho phép hai origin local ở trên, credentials và các method GET, POST, PUT, PATCH, DELETE, OPTIONS. Thiết lập danh sách origin tin cậy theo môi trường. CORS là chính sách của trình duyệt, không phải phân quyền; dịch vụ phía sau phải kiểm soát truy cập.

`app.rate-limit` khai báo enabled, capacity 60, refill 60 và chu kỳ 60000 ms, nhưng source hiện tại không có limiter sử dụng các thuộc tính này. Chưa xác lập cách nhận diện request, thực thi giới hạn hay trả 429. Cần triển khai và kiểm thử limiter riêng trước khi dựa vào tính năng này.

Giới hạn multipart mặc định ở gateway là 100 MB mỗi file và 110 MB mỗi request; cả hai dịch vụ phía sau đều là 50 MB mỗi file và 50 MB mỗi request. Request phải thỏa mọi giới hạn trên đường đi; phần overhead multipart khiến file gần 50 MB vẫn có thể vượt giới hạn request phía sau. Điều này ảnh hưởng upload PDF/OMR của Exam và upload của Management. Kiểm thử toàn luồng và điều chỉnh riêng các cấu hình nếu cần file lớn hơn.

Các mặc định phục vụ phát triển. Trước khi công khai, giới hạn port và actuator, dùng TLS và reverse proxy, rà soát phân quyền downstream, log và secret. Gateway không tự tạo thành ranh giới bảo mật.
