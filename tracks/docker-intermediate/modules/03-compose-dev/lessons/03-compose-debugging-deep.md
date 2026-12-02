---
uid: 01a23170-108d-757c-bffa-143a20be21f1
slug: compose-debugging-deep
title: "Gỡ lỗi Compose nâng cao"
estimatedMinutes: 25
objectives:
  - "Gỡ ca container healthy mà không vào được: sai cổng, app chỉ nghe 127.0.0.1"
  - "Chỉnh interval, timeout, retries, start_period, start_interval của healthcheck"
  - "Đọc lịch sử Health bằng docker inspect để biết vì sao container unhealthy"
prerequisites:
  - docker-intermediate/compose-dev/split-compose
authors: [github:TienNHM]
terms: [start_period, loopback, bind address]
---

# Gỡ lỗi Compose nâng cao

Track cơ bản đã đi qua trùng cổng, sai biến, crash loop. Bài này là các ca khó hơn: mọi thứ trông **ổn** (`healthy`) mà trình duyệt vẫn không vào được, và container `unhealthy` mà log app không báo gì.

## 1. Healthcheck kiểm tra từ đâu

Healthcheck chạy **bên trong container**. Trình duyệt của bạn đi **từ ngoài vào**, qua cổng đã publish. Hai đường này khác nhau, nên `healthy` chỉ chứng minh app trả lời **bên trong**.

Ví von **chuông cửa**: bạn đứng trong nhà gọi điện thoại bàn thấy có tín hiệu (healthy), nhưng chuông cửa ngoài cổng bị nối nhầm dây, khách bấm mãi không ai nghe.

```mermaid
flowchart LR
  H["Healthcheck<br/>(trong container)"] -- "127.0.0.1:3000" --> A["App"]
  B["Trình duyệt<br/>(máy bạn)"] -- "localhost:3000" --> P["Cổng publish<br/>3000 → ?"] -- "IP của container" --> A
```

Chuẩn bị: thêm healthcheck vào service `web` trong `hello-node/compose.yaml`:

```yaml
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:3000/health"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 20s
      start_interval: 2s
```

**Đọc hiểu:** `wget --spider` (*nhện*: chỉ "bò" tới kiểm tra, không tải về) gọi `/health`; trả lời được thì thành công. Image `node:24-alpine` có sẵn `wget`. Ý nghĩa từng số ở [mục 4](#4-chỉnh-thông-số-healthcheck).

Để nhanh, bài này chỉ chạy `web`: `docker compose up -d --build web`.

## 2. Ca 1: sai cổng trong ports

Sửa `ports` thành `"3000:8080"` (nhầm cổng bên trong), chạy lại.

```powershell os=windows
docker compose up -d web
docker compose ps
curl.exe http://localhost:3000
```

```bash os=macos,linux
docker compose up -d web
docker compose ps
curl http://localhost:3000
```

`ps` báo `(healthy)`, nhưng `curl` lỗi, thường là `Empty reply from server` hoặc `Connection reset by peer`.

**Cách tìm:** so hai con số.

- Cột `PORTS` của `docker compose ps`: `0.0.0.0:3000->8080/tcp`, tức máy chuyển vào cổng **8080** của container.
- `docker compose logs web`: `Đang lắng nghe ở 0.0.0.0:3000`, tức app nghe **3000**.

Không khớp. Sửa về `"3000:3000"`. Quy tắc: số **bên phải** dấu `:` phải bằng cổng app nghe.

## 3. Ca 2: app chỉ nghe 127.0.0.1

Trả `ports` về `"3000:3000"`, thêm vào `web`:

```yaml
    environment:
      HOST: 127.0.0.1
```

Chạy lại: vẫn `healthy`, vẫn `curl` lỗi. Lần này cổng khớp. Thử gọi **từ bên trong**:

```bash
docker compose exec web wget -qO- http://127.0.0.1:3000
```

Trả lời bình thường. Vậy app chạy, chỉ là không nhận kết nối từ ngoài.

**Đọc hiểu:** `127.0.0.1` là địa chỉ **loopback** (*vòng lặp lại*): chỉ nhận kết nối từ **chính nơi đó**. Trong container, "chính nơi đó" là container, không phải máy bạn. Kết nối từ cổng publish đi vào qua địa chỉ IP của container, mà app không nghe ở đó. **bind address** (*địa chỉ gắn*) của server trong container phải là `0.0.0.0` (*mọi địa chỉ*).

| App nghe ở | Healthcheck bên trong | Từ máy bạn qua cổng publish |
| --- | --- | --- |
| `127.0.0.1` | được | **không** |
| `0.0.0.0` | được | được |

Xóa `HOST: 127.0.0.1`. Nhiều framework mặc định nghe `127.0.0.1` cho an toàn khi chạy trên máy (ví dụ Vite dev server, Flask): chạy trong container thì phải chỉnh (`--host 0.0.0.0`).

## 4. Chỉnh thông số healthcheck

| Trường | Nghĩa | Đặt bao nhiêu |
| --- | --- | --- |
| `interval` | chờ bao lâu giữa hai lần kiểm tra | 10–30s |
| `timeout` | một lần kiểm tra quá thời gian này là thất bại | vài giây |
| `retries` | thất bại **liên tiếp** bao nhiêu lần thì `unhealthy` | 3 |
| **`start_period`** (*thời gian khởi động*) | lúc mới chạy, lỗi **không bị tính**; thành công thì `healthy` ngay | lâu hơn thời gian app khởi động |
| `start_interval` | khoảng cách giữa các lần kiểm tra **trong** `start_period` | 1–2s |

```mermaid
flowchart LR
  S["starting"] -- "kiểm tra mỗi start_interval;<br/>thành công" --> H["healthy"]
  S -- "hết start_period<br/>mà chưa lần nào thành công" --> C["kiểm tra mỗi interval"]
  H -- "thất bại retries lần liên tiếp" --> U["unhealthy"]
  C -- "thất bại retries lần liên tiếp" --> U
  U -- "một lần thành công" --> H
```

App khởi động chậm (Umami chạy migration database mất cả chục giây) mà `start_period` quá ngắn thì nó bị báo `unhealthy`, và service `depends_on: condition: service_healthy` không bao giờ chạy. `start_interval` cần Docker Engine 25 trở lên (Docker Desktop bản mới đã có).

## 5. Ca 3: unhealthy mà log app không có gì

Đổi `test` thành `["CMD", "curl", "-f", "http://127.0.0.1:3000/health"]`, chạy lại, chờ khoảng 30 giây. `docker compose ps` báo `(unhealthy)`, còn `docker compose logs web` chỉ có `Đang lắng nghe…`. Lỗi nằm ở **lệnh kiểm tra**, không phải app, nên phải xem lịch sử Health:

```bash
docker inspect --format '{{json .State.Health}}' $(docker compose ps -q web)
```

```text
{"Status":"unhealthy","FailingStreak":3,"Log":[{…,"ExitCode":-1,"Output":"… exec: \"curl\": executable file not found in $PATH …"}]}
```

**Đọc hiểu:** `docker compose ps -q web` (*quiet*) in mã container; `$(…)` đưa nó vào lệnh (chạy được cả PowerShell lẫn bash). `.State.Health` giữ 5 lần kiểm tra gần nhất: `ExitCode` (0 là thành công) và `Output`. Ở đây image Alpine không có `curl`. Sửa về `wget`.

## 6. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Thấy `healthy` là nghĩ người dùng vào được | Thử thêm từ ngoài: `curl` qua cổng publish |
| Healthcheck dùng `curl` trên image Alpine | Dùng `wget` có sẵn, hoặc cài thêm `curl` |
| Healthcheck gọi `localhost` trên Alpine, app chỉ nghe IPv4 | Gọi thẳng `127.0.0.1` (`localhost` có thể thành `::1`, IPv6) |

## 7. Ngoài thực tế

Khi có sự cố, người trực theo đúng thứ tự: `ps` (trạng thái) → `logs` (app nói gì) → `inspect` (Health, cổng, biến) → thử gọi **từ trong** rồi **từ ngoài** để khoanh vùng. Hệ thống lớn (load balancer, Kubernetes) cũng dựa vào healthcheck để quyết định gửi người dùng tới container nào, nên healthcheck đúng quan trọng như chính app.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `docker inspect` báo `requires at least 1 argument` | Container chưa chạy; `docker compose up -d web` trước |
| PowerShell báo lỗi ở `{{json …}}` | Giữ cả chuỗi trong **nháy đơn** như mẫu |
| `start_interval` báo không hỗ trợ | Docker Engine cũ; xóa dòng đó hoặc cập nhật Docker |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

Dọn dẹp: trả `compose.yaml` về bản đúng (cổng `3000:3000`, không có `HOST`, healthcheck dùng `wget`), rồi `docker compose down`.

## Tóm tắt

- Healthcheck chạy bên trong; `healthy` không chứng minh vào được từ ngoài.
- Cổng bên phải trong `ports` phải bằng cổng app nghe; app trong container phải nghe `0.0.0.0`.
- `start_period` cho app thời gian khởi động; `docker inspect … .State.Health` cho biết vì sao `unhealthy`.

**Nguồn:** Docker Docs, [Dockerfile reference: HEALTHCHECK](https://docs.docker.com/reference/dockerfile/#healthcheck), [Compose services: healthcheck](https://docs.docker.com/reference/compose-file/services/#healthcheck), [Port publishing](https://docs.docker.com/engine/network/port-publishing/).
