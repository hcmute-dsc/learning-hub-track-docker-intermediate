---
uid: 01a2316f-3cf0-7979-8f07-aa81e7ed53f3
slug: project-guide
title: "Hướng dẫn dự án cuối khóa"
estimatedMinutes: 20
objectives:
  - "Biết dự án cuối khóa cần những gì: nâng cấp dự án cuối của track Docker cơ bản"
  - "Lập kế hoạch nâng cấp theo từng chương: Compose Watch, tách file, image an toàn, ghim digest"
  - "Tự kiểm tra trên bản clone mới và nộp qua pull request có review"
prerequisites:
  - docker-intermediate/under-the-hood/orchestration
authors: [github:TienNHM]
terms: [breaking change, definition of done]
---

# Hướng dẫn dự án cuối khóa

Dự án cuối khóa **không phải dự án mới**. Bạn lấy repo dự án cuối của track **Docker cơ bản** (trang web + Umami + Postgres, image trên GHCR) và nâng cấp nó bằng những gì đã học ở track này. Kết quả là một repo giống hệt cách một nhóm nhỏ làm việc thật: lúc code thì nhanh, lúc phát hành thì chắc chắn và an toàn.

Chưa xong dự án cuối của track cơ bản? Làm nó trước: mentor chấm bài này bằng cách so với repo đó. Bài tập dự án ở chương này chỉ mở khi bạn đã xong [bài thực hành phát hành `hello-go`](../../04-release-images/exercises/release-lab/statement.md) (chương 4) và [bài đọc hiểu `example-voting-app`](../../05-under-the-hood/exercises/voting-app-reading/statement.md) (chương 5).

## 1. Trước và sau

| | Dự án cuối track cơ bản | Dự án cuối khóa | Học ở chương |
| --- | --- | --- | --- |
| Lúc code | Sửa file rồi `docker compose up -d --build` | `docker compose up --watch`: sửa là thấy | 3 `compose-dev` |
| File Compose | Một `compose.yaml` dài | Umami + Postgres tách bằng `include`; công cụ phụ nằm trong `profiles` | 3 `compose-dev` |
| Image tự build | `web` chạy nginx bằng root; `hello` là điểm cộng | `web` và `hello` đều **không chạy bằng root**; `hello` multi-stage là bắt buộc | 1 `dockerfile-deep`, 2 `secure-images` |
| Lỗ hổng | Chưa kiểm tra | Trivy không còn lỗ hổng **CRITICAL** trong image tự build | 2 `secure-images` |
| Image của người khác | Tag cụ thể (`postgres:18-alpine`) | Tag **và** digest của index | 4 `release-images` |
| Phát hành | `my-site` trên GHCR, tag semver | `my-site` và `hello-go` trên GHCR, tag semver | 4 `release-images` |

## 2. Hình dạng repo sau khi nâng cấp

```text
my-site/
├── compose.yaml          # web, hello, adminer (profile tools) + include
├── umami/
│   └── compose.yaml      # umami + db, tách ra từ file cũ
├── web/
│   ├── Dockerfile
│   └── site/             # index.html, style.css…
├── hello-go/
│   ├── Dockerfile        # multi-stage, cross-compile
│   ├── go.mod
│   └── main.go
├── .env.example
├── .dockerignore
└── README.md
```

Bạn không cần đặt tên y hệt. Cần là người đọc nhìn cây thư mục hiểu ngay cái gì nằm ở đâu.

## 3. Các bước gợi ý

Làm trên nhánh `advanced` và commit sau **mỗi** bước. Bước nào hỏng thì quay lại commit trước, không phải làm lại từ đầu.

**Bước 1. `web` không chạy bằng root.** Đổi image nền sang bản nginx chạy bằng user thường (chương 2, bài ["Chạy container không cần quyền root"](../../02-secure-images/lessons/02-non-root-deep.md#4-web-server-không-cần-root)). Bản này nghe cổng **8080** bên trong thay vì 80:

```dockerfile
FROM nginxinc/nginx-unprivileged:1.30-alpine
USER root
RUN chown 101:101 /usr/share/nginx/html
USER 101
COPY --chown=101:101 site/ /usr/share/nginx/html/
```

**Đọc hiểu:** image gốc chạy bằng user `nginx` (uid 101). Compose Watch (bước 2) cần user trong container **ghi được** vào thư mục đích, nên ta tạm đổi sang `root` đúng một lệnh để giao **riêng thư mục** trang web (không `-R`) cho uid 101, trả về `USER 101`, rồi chép file bằng `COPY --chown` như [chương 2](../../02-secure-images/lessons/02-non-root-deep.md#3-bẫy-quyền-file). Nhớ sửa `ports` thành `"8080:8080"` và healthcheck thành `http://127.0.0.1:8080/`. Dùng `127.0.0.1` thay cho `localhost`: trên Alpine, `localhost` có thể thành `::1` (IPv6), và nếu app chỉ nghe IPv4 thì healthcheck báo lỗi dù app vẫn chạy; gọi thẳng `127.0.0.1` thì khỏi phải đoán (chương 3, bài ["Gỡ lỗi Compose nâng cao"](../../03-compose-dev/lessons/03-compose-debugging-deep.md#3-ca-2-app-chỉ-nghe-127001)).

Đổi cổng bên trong làm hỏng cách chạy cũ (`docker run -p 8080:80 …` không còn chạy). Đó là một **breaking change** (*thay đổi phá vỡ*), nên theo semver, bản phát hành tiếp theo là **`2.0.0`**, không phải `1.x`.

**Bước 2. Compose Watch.** Thêm khối `develop.watch` (chương 3, bài ["Compose Watch"](../../03-compose-dev/lessons/01-compose-watch.md#3-viết-khối-developwatch)):

```yaml
services:
  web:
    build: ./web
    develop:
      watch:
        - action: sync
          path: ./web/site
          target: /usr/share/nginx/html
  hello:
    build: ./hello-go
    develop:
      watch:
        - action: rebuild
          path: ./hello-go
```

**Đọc hiểu:** trang tĩnh chỉ cần chép file mới vào (`sync`); chương trình Go phải biên dịch lại nên dùng `rebuild`. Chạy `docker compose up --watch`, sửa `index.html`, F5 là thấy.

**Bước 3. Tách file.** Chuyển `umami` và `db` sang `umami/compose.yaml`, gọi bằng `include`; thêm một công cụ xem database (ví dụ `adminer`) với `profiles: [tools]` và cổng `"8090:8080"` (chương 3, bài ["Tách compose.yaml"](../../03-compose-dev/lessons/02-split-compose.md); 8080 và 8081 đã dành cho `web` và `hello`). Nếu `umami/compose.yaml` vẫn dùng `${POSTGRES_PASSWORD}` và `env_file: .env`, đọc lại mục ["Biến `${…}` trong file được include"](../../03-compose-dev/lessons/02-split-compose.md#1-include-gom-nhiều-file-thành-một-ứng-dụng) của bài đó: `${…}` vẫn lấy được từ `.env` gốc, còn `env_file: .env` phải đổi thành `../.env`. Kiểm tra bằng `docker compose config`: không có cảnh báo biến chưa đặt.

**Bước 4. `hello` an toàn.** Dockerfile multi-stage, `USER` không phải root, cross-compile như [chương 4](../../04-release-images/lessons/02-multi-platform.md#5-cross-compile-với-buildplatform-và-targetarch). Kiểm tra: `docker compose exec hello whoami` **không** in `root`.

**Bước 5. Quét.** Quét **mọi image bạn tự build** bằng Trivy, đúng lệnh của chương 2 (bài ["Quét lỗ hổng image"](../../02-secure-images/lessons/03-image-scanning.md#2-chạy-trivy-bằng-docker)), chỉ đổi tên image cuối lệnh, ví dụ `… aquasec/trivy:0.77.0 image --severity HIGH,CRITICAL my-site-web`. Compose tự đặt tên image là `<tên project>-<tên service>`, và tên project mặc định là **tên thư mục** chứa `compose.yaml`: repo ở thư mục `my-site` thì ra `my-site-web`, `my-site-hello`; bản clone ở thư mục `kiem-tra` ([mục 4](#4-tự-kiểm-tra-trước-khi-nộp)) thì ra `kiem-tra-web`. Xem đúng tên trên máy bạn bằng `docker compose images`. Còn CRITICAL thì đổi image nền hoặc nâng phiên bản, rồi quét lại. Dán phần tóm tắt kết quả vào mô tả PR.

**Bước 6. Ghim digest.** Với mọi image bạn **không** tự build (`umami`, `postgres`, `adminer`), đọc digest của index bằng `docker buildx imagetools inspect` và ghi dạng `tên:tag@sha256:…` (chương 4, bài ["Digest và ghim phiên bản"](../../04-release-images/lessons/01-digest-and-pinning.md#2-một-tag-nhiều-image-image-index)).

**Bước 7. Phát hành.** Push `my-site:2.0.0` và `hello-go` (tag semver) lên GHCR, package public. **[Tùy chọn: máy mạnh]** Push bản nhiều nền tảng `linux/amd64,linux/arm64` (chương 4, bài ["Một image cho nhiều loại CPU"](../../04-release-images/lessons/02-multi-platform.md#4-build-và-push-hai-nền-tảng-trong-một-lệnh)); với `hello-go` cross-compile thì máy thường cũng nhanh.

**Bước 8. README.** Thêm hai mục: **Lúc code** (lệnh `up --watch`, sửa file nào thì thấy gì, cách bật profile `tools`) và **Image** (bảng image, tag, digest đã ghim, kết quả Trivy ngắn gọn).

```mermaid
flowchart LR
  R["repo dự án cuối<br/>track cơ bản"] --> W["web không root<br/>+ Compose Watch"]
  W --> S["tách file:<br/>include + profiles"]
  S --> H["hello multi-stage,<br/>không root"]
  H --> T["Trivy:<br/>không CRITICAL"]
  T --> P["ghim digest,<br/>push GHCR"]
  P --> PR["pull request<br/>+ review"]
```

## 4. Tự kiểm tra trước khi nộp

**Definition of done** (*định nghĩa "xong"*) là danh sách điều kiện mà nhóm thống nhất: chưa đủ thì chưa gọi là xong. Của dự án này:

```powershell os=windows
git clone https://github.com/ten-ban/my-site.git kiem-tra
cd kiem-tra
Copy-Item .env.example .env
docker compose config --quiet
docker compose up -d --wait
docker compose ps
docker compose exec web whoami
docker compose exec hello whoami
docker compose --profile tools up -d
docker compose --profile tools down -v
```

```bash os=macos,linux
git clone https://github.com/ten-ban/my-site.git kiem-tra
cd kiem-tra
cp .env.example .env
docker compose config --quiet
docker compose up -d --wait
docker compose ps
docker compose exec web whoami
docker compose exec hello whoami
docker compose --profile tools up -d
docker compose --profile tools down -v
```

**Đọc hiểu:** `Copy-Item` (PowerShell) và `cp` (bash, *copy*) cùng chép file mẫu thành `.env`. `config --quiet` chỉ in gì đó khi file lỗi. `up -d --wait` phải xong không lỗi, `ps` thấy mọi service `healthy` và **không** thấy `adminer` (profile chưa bật). Hai lệnh `whoami` không được in `root`. Bật profile `tools` thì `adminer` mới chạy. Cuối cùng dọn sạch, kể cả volume.

Thêm: `docker logout ghcr.io` rồi `docker pull` hai image của bạn vẫn được.

## 5. Nộp qua pull request

Như track cơ bản (chương 8, bài "Nộp qua pull request"): mở PR từ nhánh `advanced` vào `main` của repo bạn, nhờ một bạn cùng track review, trả lời góp ý, rồi dán link PR vào ô nộp bài. Mentor chấm theo **rubric** trong bài tập ["Dự án cuối khóa"](../exercises/final-project/statement.md): đọc nó **trước** khi làm.

## 6. Ngoài thực tế

Ở công ty, nâng cấp kiểu này hiếm khi làm trong một PR khổng lồ. Mỗi bước ở [mục 3](#3-các-bước-gợi-ý) thường là một PR riêng, nhỏ, dễ review: "đổi nginx sang unprivileged", "thêm Compose Watch", "ghim digest". Bạn được phép nộp một PR, nhưng commit theo từng bước giúp người review đọc từng phần, và giúp chính bạn tìm lại chỗ làm hỏng.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| Watch báo `permission denied` khi sync | User trong container không ghi được vào `target`: xem lại bước 1 (`chown`, `--chown`) |
| `web` mãi `unhealthy` sau khi đổi image | Healthcheck vẫn gọi cổng 80; đổi sang `http://127.0.0.1:8080/` |
| `docker compose config` báo `variable is not set` | Biến không có trong `.env` gốc lẫn `.env` cạnh file được include. Xem mục "Biến `${…}` trong file được include" của bài "Tách compose.yaml" ở chương 3 |
| `env file … umami/.env not found` | `env_file: .env` trong `umami/compose.yaml` tính từ thư mục `umami/`; đổi thành `../.env` |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)). **Che token và mật khẩu** trước khi gửi |

Nguồn: [Docker docs: Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/), [Compose include](https://docs.docker.com/compose/how-tos/multiple-compose-files/include/), [nginx-unprivileged](https://hub.docker.com/r/nginxinc/nginx-unprivileged).

## Tóm tắt

- Dự án cuối khóa = dự án cuối track cơ bản, nâng cấp theo từng chương: Watch, tách file, image không root, Trivy, digest.
- Đổi cổng bên trong là breaking change: phát hành `2.0.0`.
- Tự kiểm tra trên bản clone mới theo definition of done, commit theo từng bước, nộp qua PR có review.
