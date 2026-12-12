# BHP Website — API Gateway

**English** · [Tiếng Việt](README.vi.md)



Spring Cloud Gateway MVC entry point for the BHP Website frontend. It routes public application requests to the two business services and exposes their OpenAPI documents through a single Swagger UI.

[System architecture and integration documentation](https://github.com/PhDuy2005/DoAn1_BhpWebsite)

## Features

- Route management/authentication, student, scheduling, learning-resource and operational APIs to Management Service.
- Route exam, question, attempt, OMR and dashboard APIs to Exam Service.
- Configure CORS allowlist, upload limits and response-header deduplication.
- Aggregate OpenAPI specifications and expose Actuator endpoints according to configuration.

## Technology stack

Java 17 · Spring Boot 4.0.6 · Spring Cloud 2025.1.1 · Gateway Server Web MVC · Gradle · Springdoc OpenAPI

## Integrated deployment

Use the [DoAn1_BhpWebsite](https://github.com/PhDuy2005/DoAn1_BhpWebsite) repository for the complete system and shared Docker Compose configuration.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# Edit development settings before running.
docker compose up --build -d
```

## Local development

Run with the full stack (recommended), or start Management Service and Exam Service first, then run `./gradlew bootRun` from this repository. On Windows use `./gradlew.bat bootRun`.

## Configuration

| Variable | Local default / guidance |
| --- | --- |
| `API_GATEWAY_SERVER_PORT` | 8084 |
| `MANAGEMENT_SERVICE_URI` | http://localhost:8081 |
| `EXAM_SERVICE_URI` | http://localhost:8080 |
| `APP_CORS_ALLOWED_ORIGINS` | http://localhost:3000,http://localhost:5173 |
| `API_GATEWAY_MULTIPART_MAX_FILE_SIZE` | 100MB |
| `API_GATEWAY_MULTIPART_MAX_REQUEST_SIZE` | 110MB |

Set variables in the process environment or your IDE run configuration. Docker Compose reads the root `.env` file; standalone runtimes may not automatically load it.

## API documentation

- Swagger UI: `http://localhost:8084/swagger-ui.html`
- Management specification: `/docs/management-service/v3/api-docs`
- Exam specification: `/docs/exam-service/v3/api-docs`
- Health: `/actuator/health`

Routing is defined in `src/main/resources/application.yaml`; CORS is configured by `CorsConfig`. Authentication and domain authorization belong to the downstream services; the gateway is not an identity provider. Review the routing allowlist whenever downstream endpoints change.

## Build and checks

```bash
./gradlew clean build
```

The build runs the configured Gradle checks.

## Routing, limits and security

The configured path predicates in `src/main/resources/application.yaml` are the route allowlist: management owns identity and learning operations, while exam owns examinations, attempts, OMR and dashboard routes. OpenAPI requests are rewritten to the respective downstream specification. Gateway health is available at `/actuator/health`; exposure defaults to `health,info,gateway` and should be restricted for deployment.

CORS defaults to the two local origins listed above, allows credentials and GET, POST, PUT, PATCH, DELETE and OPTIONS. Set an explicit trusted origin list for each environment. CORS is a browser policy, not authorization; downstream services must enforce access controls.

`app.rate-limit` declares enabled, capacity 60, refill 60 and period 60000 ms, but the current source contains no limiter consuming these properties. No request identity, enforcement or 429 behavior is established. Add and test an actual limiter separately before relying on it.

The default multipart limits are 100 MB per file and 110 MB per request at the gateway, versus 50 MB per file and 50 MB per request in both downstream services. A request must satisfy every applicable limit; multipart overhead means a file near 50 MB may exceed the downstream request limit. This affects exam PDF/OMR uploads as well as management uploads. Verify behavior end to end before changing limits and align the services separately if larger uploads are required.

These defaults are for development. Restrict published ports and actuator endpoints, use TLS and a reverse proxy, and review downstream authorization, logs and secrets before exposure. The gateway alone is not a security boundary.
