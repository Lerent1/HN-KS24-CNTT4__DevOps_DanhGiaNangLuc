# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Tuấn Minh
Mã sinh viên: PTIT-HN-166
Lớp:CNTT4
Repository: https://github.com/Lerent1/HN-KS24-CNTT4__DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [X] 4.1.1 Git  - [X] 4.1.2 Nginx  - [X] 4.1.3 PostgreSQL
- [X] 4.2.1 Dockerfile  - [X] 4.2.2 docker-compose  - [X] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up` báo `no such service: api` | Service `web` khai báo `depends_on: - api`, trong khi tên dịch vụ ứng dụng là `shop` | Đổi `depends_on` của `web` sang `shop` (với `condition: service_healthy`) | `docker compose -f junior/docker-compose.yml config` |
| 2 | Container `web` lỗi khi khởi động do mount thư mục đè vào file cấu hình (`not a directory` / `mount` error trong `docker compose logs web`) | `web` mount `./nginx:/etc/nginx/conf.d/default.conf:ro` (gắn thư mục lên đường dẫn file) | Sửa volume thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` |
| 3 | `shop` lỗi kết nối PostgreSQL (`database "shoplite" does not exist` trong `docker compose logs shop`) | `db` đặt `POSTGRES_DB: shop` nhưng `shop` đặt `DB_NAME: shoplite` | Đồng bộ `POSTGRES_DB: shoplite` cho khớp với `DB_NAME` | `curl -i http://localhost:8085/actuator/health` |
| 4 | Gọi qua Nginx `http://localhost:8085` trả về `502 Bad Gateway` | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop:8080;`, trong khi `shop` chạy `SERVER_PORT=9090` | Sửa `proxy_pass http://shop:9090;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8085/api/products` |
| 5 | Trên volume trống, `shop` khởi động trước khi Postgres sẵn sàng gây lỗi kết nối và phải restart; thiếu trạng thái `healthy` | Thiếu `healthcheck` cho `db` và `shop`; `depends_on` chưa chờ `service_healthy` | Thêm `healthcheck` cho `db` (`pg_isready`) và `shop` (`wget` cổng `9090`), dùng `condition: service_healthy`; bổ sung `restart` và `mem_limit` cho `shop` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` |

### Pipeline phát hành (release.yml): lỗi đã sửa

- Đổi trigger từ `on: release: types: [published]` sang `on: push: tags: ['phat-hanh-*']` để chạy khi push tag phát hành.
- Bổ sung `permissions: packages: write` để job có quyền đẩy image lên GitHub Container Registry (`ghcr.io`).
- Sửa bước chạy test trên Ubuntu runner: dùng `setup-java@v4` với `distribution: 'temurin'`, `cache: 'gradle'`, cấp quyền và chạy `./gradlew test` (thay cho `gradlew test`).
- Bật `push: true` ở `docker/build-push-action@v6`, tách job `release` phụ thuộc `needs: test` để chỉ đẩy image khi test xanh, gắn thêm tag `:latest`.
- Chuyển `github.repository_owner` sang chữ thường để tên image `ghcr.io/<tk>/shoplite-shop:<tag>` hợp lệ với GHCR, đồng thời truyền `build-args: APP_VERSION=${{ github.ref_name }}` vào `app/Dockerfile` (`ARG`/`ENV APP_VERSION`) để `/api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Kiểm tra các lỗi còn sót trong `junior/docker-compose.yml`, `junior/nginx/default.conf` và bổ sung healthcheck, phần nâng cao | Thêm `healthcheck` cho `shop` ở cổng `9090`, đặt `depends_on` của `web` chờ `shop` healthy, thêm `restart` cho cả 3 service và `mem_limit: 512m` cho `shop` | Giữ toàn bộ vì `shop` chạy `SERVER_PORT=9090` không được đổi, có `restart` cho cả 3 service và `mem_limit` đạt thêm tiêu chí Junior+ |
| 2 | Sửa `.github/workflows/release.yml` để build & push tag `phat-hanh-*` lên GHCR, kèm phần nâng cao | Đổi trigger sang `push.tags: phat-hanh-*`, thêm `packages: write`, tách job `test` và `release` (`needs: test`), lowercase owner, push kèm tag `latest` và truyền `build-args` `APP_VERSION` | Giữ toàn bộ và tự kiểm chứng bằng cách push tag lên GitHub Actions, kiểm tra log test/push và đổi package visibility sang Public trên GHCR |
