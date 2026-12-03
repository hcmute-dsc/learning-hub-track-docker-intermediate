---
uid: 01a23170-108d-79a3-a770-07c4cff7324c
slug: split-compose
title: "Tách compose.yaml: include, override, profiles"
estimatedMinutes: 35
objectives:
  - "Tách Umami + Postgres ra file riêng và gọi bằng include"
  - "Phân biệt include với nhiều file -f (file sau đè file trước) và compose.override.yaml"
  - "Dùng profiles để chỉ bật một service khi cần, và kiểm tra kết quả gộp bằng docker compose config"
prerequisites:
  - docker-intermediate/compose-dev/compose-watch
authors: [github:TienNHM]
terms: [include, override, merge, profile]
---

# Tách compose.yaml: include, override, profiles

Một `compose.yaml` cho app thật lớn rất nhanh: app, database, công cụ phân tích, công cụ xem database, phần chỉ dùng lúc code… Bài này chia nó thành nhiều file, mỗi file một việc, với ba công cụ có sẵn của Compose.

Ví von **hộp đồ nghề**: `include` là xếp mỗi bộ đồ (điện, nước) vào một hộp riêng rồi gom lại; `override` là dán thêm tờ ghi chú "ở nhà thì làm thế này" lên hướng dẫn chung; `profiles` là ngăn kéo chỉ mở khi cần.

## 1. include: gom nhiều file thành một ứng dụng

Track cơ bản chạy trang web cùng Umami và Postgres trong một file. Giờ tách phần phân tích ra thư mục riêng:

```text
hello-node/
├── compose.yaml
├── compose.override.yaml
└── analytics/
    ├── compose.yaml
    └── .env
```

`analytics/.env` (mật khẩu giả để học; thêm `analytics/.env` vào `.gitignore`):

```text
POSTGRES_DB=umami
POSTGRES_USER=umami
POSTGRES_PASSWORD=matkhau-hoc-tap
DATABASE_URL=postgresql://umami:matkhau-hoc-tap@db:5432/umami
APP_SECRET=chuoi-bi-mat-de-hoc
```

`analytics/compose.yaml`:

```yaml
services:
  umami:
    image: ghcr.io/umami-software/umami:3.5.0
    ports:
      - "3001:3000"
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    restart: on-failure

  db:
    image: postgres:18-alpine
    env_file: .env
    volumes:
      - umami-db:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U umami -d umami"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  umami-db:
```

**Đọc hiểu:** giống track cơ bản, chỉ khác: Umami ra cổng `3001` (cổng 3000 đã dành cho `hello-node`), và mọi biến lấy từ `env_file: .env`. Đường dẫn `.env` tính từ **thư mục của file này** (`analytics/`).

`compose.yaml` chính, giờ chỉ còn app của bạn:

```yaml
include:
  - analytics/compose.yaml

services:
  web:
    build: .
    ports:
      - "3000:3000"
```

**include** (*bao gồm*) nạp file kia như một phần của ứng dụng. Mỗi file giữ thư mục riêng của nó: đường dẫn tương đối trong `analytics/compose.yaml` vẫn tính từ `analytics/`. Nhờ vậy nhóm làm phân tích sửa file của họ mà không đụng file của bạn. Cần Compose 2.20 trở lên.

**Biến `${…}` trong file được include.** Ví dụ trên chỉ dùng `env_file`. Nếu `analytics/compose.yaml` có viết `${POSTGRES_PASSWORD}` (*variable substitution*, thay biến, như track cơ bản), Compose tìm giá trị theo thứ tự:

| Thứ tự | Nơi tìm | Ghi chú |
| --- | --- | --- |
| 1 | Biến của project **chính**: biến môi trường trong terminal, rồi `.env` cạnh `compose.yaml` **chính** | Thắng khi trùng tên, để project chính chỉnh được phần được include |
| 2 | `.env` trong **thư mục của file được include** (`analytics/.env`) | Chỉ là giá trị mặc định |

Không thấy ở cả hai nơi thì `docker compose config` cảnh báo `The "POSTGRES_PASSWORD" variable is not set` và thay bằng chuỗi rỗng. Đừng nhầm với `env_file: .env`: đó là **đường dẫn file**, tính từ thư mục của file được include, nên nó trỏ tới `analytics/.env`, không phải `.env` gốc. Muốn dùng `.env` gốc thì viết `env_file: ../.env`.

## 2. override: thêm phần chỉ dùng lúc code

Khối `develop.watch` của [bài trước](01-compose-watch.md#3-viết-khối-developwatch) chỉ dùng lúc code. Chuyển nó sang `compose.override.yaml`:

```yaml
services:
  web:
    command: ["node", "--watch", "src/server.js"]
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: sync+restart
          path: ./config
          target: /app/config
        - action: rebuild
          path: package.json
```

**override** (*ghi đè*): nếu có `compose.override.yaml` cạnh `compose.yaml`, Compose **tự đọc cả hai** và **merge** (*gộp*) chúng. Quy tắc gộp:

| Loại trường | Khi cả hai file có | Ví dụ |
| --- | --- | --- |
| Giá trị đơn | file sau **thay** file trước | `command`, `image` |
| Danh sách `ports`, `expose`, `dns` | **cộng** cả hai | `ports` của cả hai file đều có hiệu lực |
| Bảng `environment`, `labels` | gộp theo tên, file sau thắng khi trùng | `NODE_ENV` |

Muốn chọn file cụ thể thì dùng `-f` (*file*), file sau đè file trước, và Compose **không** tự đọc `compose.override.yaml` nữa:

```bash
docker compose -f compose.yaml up -d
```

**Đọc hiểu:** chỉ dùng `compose.yaml`, tức là chạy như thật, không có `node --watch`. Nhóm hay có thêm `compose.prod.yaml` và chạy `docker compose -f compose.yaml -f compose.prod.yaml up -d` trên server.

| | `include` | override / nhiều `-f` |
| --- | --- | --- |
| Mục đích | ghép **các phần khác nhau** thành một ứng dụng | chỉnh **cùng một service** cho từng môi trường |
| Đường dẫn tương đối | tính từ file được include | tính từ file **đầu tiên** |
| Trùng tên service | báo lỗi | gộp, file sau thắng |

## 3. profiles: service chỉ bật khi cần

Bạn muốn một công cụ xem database trên trình duyệt, nhưng không phải lúc nào cũng cần. Thêm vào `analytics/compose.yaml`, dưới `services:`:

```yaml
  adminer:
    image: adminer:5.5.1
    profiles: [tools]
    ports:
      - "8090:8080"
    depends_on: [db]
```

**profile** (*hồ sơ, chế độ*): service có `profiles` **không chạy** khi `docker compose up` bình thường, chỉ chạy khi bạn bật profile đó:

```bash
docker compose up -d
docker compose --profile tools up -d
```

**Đọc hiểu:** lệnh đầu chạy `web`, `umami`, `db`. Lệnh hai bật thêm `adminer`. Adminer nghe cổng 8080 bên trong; trên máy ta mở ra **8090** vì 8080 và 8081 đã dành cho `web` và `hello` ở dự án cuối của track cơ bản, và bạn sẽ thêm adminer vào chính dự án đó ở [chương 6](../../04-final-project/lessons/01-project-guide.md). Mở `http://localhost:8090`, chọn hệ thống **PostgreSQL**, máy chủ `db`, user và mật khẩu trong `analytics/.env`. Tắt hết, kể cả service của profile: `docker compose --profile tools down`.

## 4. Kiểm tra kết quả gộp

Nhiều file thì khó đoán Compose thật sự chạy gì. Hỏi thẳng nó:

```bash
docker compose config
docker compose config --services
docker compose config --profiles
```

**Đọc hiểu:** `config` in **một file đã gộp đủ** (include, override, biến `.env` đã thay giá trị). `--services` chỉ in tên service, `--profiles` in tên các profile. Lỗi gõ sai YAML cũng hiện ở đây, trước khi chạy gì cả. Cẩn thận: `config` in cả mật khẩu đã thay vào, đừng dán nguyên kết quả lên kênh chung.

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Đặt `env_file: analytics/.env` trong `analytics/compose.yaml` | Đường dẫn tính từ thư mục của file đó: `env_file: .env` |
| Ngạc nhiên vì `node --watch` chạy cả khi "chạy thật" | `compose.override.yaml` được đọc tự động; chạy thật thì `-f compose.yaml` |
| `docker compose down` mà adminer vẫn chạy | Thêm `--profile tools` vào lệnh `down` |
| `env_file: .env` trong `analytics/compose.yaml` mà mong đọc `.env` gốc | `env_file` tính từ thư mục file được include; dùng `../.env`, hoặc để biến trong `analytics/.env` |

## 6. Ngoài thực tế

Repo nhiều người làm thường có: `compose.yaml` (phần chung, ai cũng dùng), `compose.override.yaml` (lúc code, có Watch), một file cho server, và profiles cho công cụ phụ (adminer, mailpit, công cụ seed dữ liệu). Khi review PR sửa Compose, người ta chạy `docker compose config` để xem kết quả gộp thay vì đọc từng file.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `include` báo không tìm thấy file | Đường dẫn tính từ thư mục `compose.yaml` chính; kiểm tra tên thư mục |
| Compose báo trùng (*conflict*) tên service khi `include` | Hai file cùng định nghĩa một service; đổi tên một bên |
| `Bind for 0.0.0.0:3000 failed: port is already allocated` | Umami và `web` cùng cổng 3000 trên máy; Umami dùng `3001:3000` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

## Tóm tắt

- `include` ghép nhiều phần thành một ứng dụng; mỗi file giữ thư mục riêng.
- `compose.override.yaml` tự được gộp; `-f` chọn file cụ thể, file sau đè file trước.
- `profiles` cho service chỉ bật khi cần; `docker compose config` xem kết quả gộp.

**Nguồn:** Docker Docs, [Include](https://docs.docker.com/compose/how-tos/multiple-compose-files/include/), [Merge Compose files](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/), [Using profiles](https://docs.docker.com/compose/how-tos/profiles/), [docker compose config](https://docs.docker.com/reference/cli/docker/compose/config/).
