# Ex05 - Triển khai API Gateway cho Hệ thống Ngân hàng

Tiếp nối Ex04. Thêm project [api-gateway/](api-gateway/) (Spring Cloud Gateway 2026.0 trên WebFlux, Spring Boot 4.2, Dockerfile multi-stage) và khai báo trong [docker-compose.yml](docker-compose.yml), cùng mạng `banking-network`.

## Định tuyến

[api-gateway/src/main/resources/application.yml](api-gateway/src/main/resources/application.yml):

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: account-service
              uri: http://account-service:8080
              predicates:
                - Path=/api/v1/accounts/**
            - id: transaction-service
              uri: http://transaction-service:8080
              predicates:
                - Path=/api/v1/transactions/**
```

| Đường dẫn | Đích |
|---|---|
| `/api/v1/accounts/**` | `account-service:8080` |
| `/api/v1/transactions/**` | `transaction-service:8080` |
| đường dẫn khác | Gateway trả `404` |

- Path được chuyển nguyên vẹn (không `StripPrefix`), vì các service đã tự phục vụ đúng prefix `/api/v1/...`.
- Từ Spring Cloud 2025.0, routes khai báo dưới `spring.cloud.gateway.server.webflux.routes`.
- URI dùng tên container, được phân giải bằng DNS của `banking-network`.

## Compose

```yaml
  api-gateway:
    build: ./api-gateway
    ports:
      - "80:8080"
    networks:
      - banking-network
```

Gateway nghe 8080 trong container, được map ra cổng `80` của host (HTTP chuẩn), nên client chỉ cần gọi `http://localhost/api/v1/...`.

```mermaid
flowchart LR
  C["Client / Mobile Banking"] -- "localhost:80/api/v1/..." --> G
  subgraph net["banking-network"]
    G["api-gateway :8080"]
    A["account-service :8080"]
    T["transaction-service :8080"]
    D[("core-db :5432")]
    G -- "/api/v1/accounts/**" --> A
    G -- "/api/v1/transactions/**" --> T
    T -- "http://account-service:8080" --> A
    A & T --> D
  end
  classDef g fill:#f1f5f9,stroke:#475569,color:#0f172a
  class C,G,A,T,D g
  style net fill:#e2e8f0,stroke:#475569,color:#0f172a
```

Ở bài này `account-service` (8080) và `transaction-service` (8081) vẫn còn map cổng ra host như Ex04. Ex06 sẽ đóng các cổng này để chỉ còn Gateway.

## Postman collection

[banking-gateway.postman_collection.json](banking-gateway.postman_collection.json) (Postman Collection v2.1, import trực tiếp vào Postman). Mọi request đi qua Gateway: biến `baseUrl` và `txUrl` đều là `http://localhost`.

| Thư mục | Request |
|---|---|
| 1. Create accounts | `POST /api/v1/accounts` (A, B) |
| 2. Query accounts | `GET /api/v1/accounts/1001001001`, `GET /api/v1/accounts` |
| 3. Transfers | `POST /api/v1/transactions/transfer` (hợp lệ: 201; nguồn không tồn tại: 404), `GET` số dư A sau chuyển (kiểm tra `3500000`), `GET /api/v1/transactions` |

Mỗi request có test kiểm tra mã HTTP và in body response.

## Chạy

```bash
docker compose up -d --build
docker run --rm --network host -v "$PWD":/etc/newman postman/newman:alpine run banking-gateway.postman_collection.json
```

## Kết quả

Chạy trong container Ubuntu 24.04 (Docker 29), collection chạy bằng Newman (Postman CLI). Log: [run-output.txt](run-output.txt).

### Toàn bộ collection qua Gateway (port 80)

![postman_gateway](postman_gateway.png)

8 request tới `http://localhost/api/v1/...`, 9/9 assertion đạt: tạo/truy vấn tài khoản qua account-service, chuyển tiền và lịch sử giao dịch qua transaction-service.

### Định tuyến tới đúng container

![gateway_routing](gateway_routing.png)

- `api-gateway` publish `0.0.0.0:80->8080/tcp`.
- `/api/v1/accounts/2002002002` trả dữ liệu tài khoản (số dư `2500000` sau chuyển khoản), `/api/v1/transactions` trả lịch sử giao dịch.
- Path không khớp route trả `404`.
- Log của account-service và transaction-service cho thấy request đến từ Gateway đã vào đúng service.
