# Stage 1: Build ứng dụng bằng Gradle và JDK 17
FROM gradle:8.5-jdk17-alpine AS builder
WORKDIR /workspace

COPY build.gradle settings.gradle ./
COPY gradle ./gradle
COPY src ./src

# Build file jar (bỏ qua test để tối ưu tốc độ đóng gói image)
RUN gradle clean bootJar -x test --no-daemon

# Stage 2: Runtime chỉ chứa JRE 17 và file jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tạo user thường (không chạy bằng root)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy file jar từ stage build sang (loại bỏ *-plain.jar nếu có)
COPY --from=builder /workspace/build/libs/*.jar app.jar
RUN chown -R appuser:appgroup /app

USER appuser

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080

HEALTHCHECK --interval=15s --timeout=5s --start-period=20s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:${SERVER_PORT:-8080}/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "app.jar"]