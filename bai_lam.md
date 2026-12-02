# Bài làm DevOps – ShopLite

Họ tên: Đoàn Mạnh Duy
Mã sinh viên: 101009
Lớp: K24-CNTT4
Repository: https://github.com/Duy18ND/K24-lop4-DevOps_DanhGiaNangLuc.git

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [X] 4.1.1 Git  - [X] 4.1.2 Nginx  - [X] 4.1.3 PostgreSQL
- [X] 4.2.1 Dockerfile  - [X] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `path "./app" not found` khi chạy `docker compose up --build` | `api` đặt `build: ./app`, trong khi `app/` nằm ở `../app` | Đổi `context: ../app`, `dockerfile: Dockerfile` | `cd junior && docker compose config` |
| 2 | `postgres` thoát lỗi 1 (`superuser password is not specified` trong `logs postgres`) | Chưa có `junior/.env` nên `${DB_PASSWORD}` rỗng | Tạo `junior/.env` từ `.env.example`, thêm fallback `${DB_PASSWORD:-shoplite}` | `cd junior && docker compose logs postgres` |
| 3 | `api` lỗi `UnknownHostException: postgres` (`logs api`) | `postgres` ở mạng `data`, `api` chỉ ở mạng `backend` | Gắn `api` vào cả `data` và `backend` | `cd junior && docker compose exec api getent hosts postgres` |
| 4 | `api` bị `Connection refused` tới `postgres:5433` (`logs api`) | PostgreSQL mặc định nghe cổng `5432`, không phải `5433` | Đổi `DB_PORT: "5432"` | `curl -fsS http://localhost:8090/actuator/health` |
| 5 | `api` lỗi DB lúc mới khởi động / `gateway` trả `502` (`compose ps/logs`) | Thiếu `healthcheck` và `depends_on` kiểu `service_healthy` | Thêm `healthcheck` cho `postgres`, `api`; đặt `condition: service_healthy` và `restart: unless-stopped` | `cd junior && docker compose ps` |
| 6 | `curl http://localhost:8090` bị `Empty reply from server` | Nginx nghe cổng `80` (`default.conf`), nhưng compose map `8090:8080` | Đổi `ports` của `gateway` thành `"8090:80"` | `curl -fsS http://localhost:8090/api/version` |

### Pipeline phát hành (release.yml): lỗi đã sửa

- `runs-on: ubuntu-lastest` → `ubuntu-latest` (sai chính tả runner).
- Thiếu `permissions` → thêm `contents: read`, `packages: write` để push GHCR.
- `./gradlew test` chạy sai thư mục → thêm `working-directory: ./app`, xử lý CRLF + `chmod +x gradlew`.
- `registry: ghcr.com` → `ghcr.io` (sai địa chỉ GHCR).
- Bổ sung `docker/setup-buildx-action@v3` trước bước build/push.
- `file: Dockerfile` → `file: ./app/Dockerfile` (`file` tính từ gốc repo).
- `github.repository_owner` (`Duy18ND`) có chữ hoa vi phạm chuẩn OCI → chuyển sang chữ thường (`tr`) và truyền `APP_VERSION=${{ github.ref_name }}`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Rà soát lỗi hệ thống `junior/` | Chỉ ra 6 lỗi: build context, `.env`, network `data`/`backend`, `DB_PORT`, `healthcheck`/`depends_on`, port `8090:80` | **Giữ**, khớp log và cấu hình `application.properties`, `default.conf` |
| 2 | Sửa `release.yml` và bổ sung CI | Sửa 7 lỗi `release.yml` (runner, permissions, working-dir, `ghcr.io`, Buildx, `file`, lowercase owner) và tạo `ci.yml` | **Giữ**, đảm bảo push GHCR đúng chuẩn và giữ nguyên dấu tick Pha 1 |
| 3 | Kiểm tra thiếu sót còn lại của repo | Bổ sung `docker-compose.yml` gốc, `.env.example`, `.dockerignore`, chuẩn hóa LF cho `*.sh` và `gradlew` | **Giữ**, tránh lỗi CRLF trên Linux/CI và khớp file `.env` ở gốc |
