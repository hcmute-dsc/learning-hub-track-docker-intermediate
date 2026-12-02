---
uid: 01a2316f-3cf0-789f-bf7a-195ea4de921e
slug: engine-api
title: "Docker Engine API"
estimatedMinutes: 30
objectives:
  - "Giải thích CLI, Compose, Docker Desktop đều nói chuyện với daemon qua cùng một REST API"
  - "Đọc phần Client/Server và phiên bản API trong docker version, và nơi CLI gửi yêu cầu trong docker context"
  - "Gọi thử endpoint liệt kê container qua socket bằng curl, chỉ đọc"
  - "Giải thích vì sao mở Docker socket cho container khác là nguy hiểm"
authors: [github:TienNHM]
terms: [Engine API, REST API, endpoint, socket, named pipe, Docker context]
---

# Docker Engine API

Track cơ bản (chương 1) nói: lệnh `docker` chỉ gửi yêu cầu, còn **daemon** (chương trình chạy ngầm `dockerd`) mới làm việc thật. Bài này mở cái "gửi yêu cầu" đó ra xem: nó là gì, đi qua đâu, và vì sao biết điều này giúp bạn dùng Docker an toàn hơn.

## 1. Mọi công cụ đều gọi cùng một API

**API** (*Application Programming Interface*, giao diện lập trình ứng dụng) là "cửa sổ giao dịch" một chương trình mở ra cho chương trình khác gọi. **Docker Engine API** là API của daemon. Nó là một **REST API**: mỗi việc là một yêu cầu HTTP tới một đường dẫn, như `GET /containers/json` để liệt kê container. Mỗi đường dẫn như vậy gọi là một **endpoint** (*điểm cuối*, địa chỉ nhận yêu cầu).

```mermaid
flowchart LR
  CLI["docker CLI"] -- "HTTP" --> S(("socket"))
  C["docker compose"] -- "HTTP" --> S
  D["Docker Desktop<br/>Dashboard"] -- "HTTP" --> S
  V["VS Code<br/>Docker extension"] -- "HTTP" --> S
  S --> E["daemon dockerd<br/>Engine API"]
  E --> K["container, image,<br/>network, volume"]
```

Ví von: daemon là **nhà bếp**, Engine API là **quầy gọi món**. CLI, Compose, Docker Desktop là các nhân viên phục vụ khác nhau, nhưng ai cũng gọi món qua cùng một quầy. Vì vậy container tạo bằng CLI hiện ngay trong Dashboard của Docker Desktop.

## 2. docker version: hai nửa Client và Server

```bash
docker version
```

```text
Client:
 Version:           29.6.2
 API version:       1.55
 OS/Arch:           windows/amd64
 Context:           desktop-linux

Server: Docker Desktop
 Engine:
  Version:          29.6.2
  API version:      1.55 (minimum version …)
  OS/Arch:          linux/amd64
```

**Đọc hiểu** (số của bạn sẽ khác):

- **Client** là lệnh `docker` trên máy bạn; **Server** là daemon. Trên Windows, client là `windows/amd64` còn server là `linux/amd64`: daemon chạy trong một máy ảo Linux nhỏ của Docker Desktop.
- `API version` là phiên bản của "thực đơn". Client mới hơn server vẫn chạy được: nó tự hạ xuống phiên bản server hiểu, miễn không thấp hơn `minimum version`.
- Chỉ thấy phần Client, kèm lỗi `failed to connect to the docker API`: client không tìm thấy daemon. Docker Desktop chưa chạy.

## 3. Yêu cầu đi qua đâu: socket và context

Daemon không mở cổng mạng như web server. Nó nghe trên một **socket** (*ổ cắm*): một "đường ống" giữa hai chương trình trên cùng một máy, có đường dẫn giống file.

| Hệ điều hành | Nơi daemon nghe |
| --- | --- |
| Linux | Unix socket `/var/run/docker.sock` |
| macOS (Docker Desktop) | Unix socket `~/.docker/run/docker.sock`; `/var/run/docker.sock` trỏ tới đó nếu bật trong Settings → Advanced |
| Windows (Docker Desktop) | **Named pipe** (*ống có tên*, kiểu socket của Windows) `//./pipe/dockerDesktopLinuxEngine` |

Xem CLI đang gửi yêu cầu tới đâu:

```bash
docker context ls
```

```text
NAME              DESCRIPTION                               DOCKER ENDPOINT
default           Current DOCKER_HOST based configuration   npipe:////./pipe/docker_engine
desktop-linux *   Docker Desktop                            npipe:////./pipe/dockerDesktopLinuxEngine
```

**Đọc hiểu:** mỗi dòng là một **Docker context** (*ngữ cảnh Docker*): một "địa chỉ daemon" có tên; dấu `*` là context đang dùng. Ví dụ trên là Windows nên endpoint bắt đầu bằng `npipe://`. Trên macOS/Linux bạn sẽ thấy `unix:///…/docker.sock`. Đổi context là cách người ta điều khiển daemon trên máy khác, ví dụ một máy chủ qua SSH.

## 4. Tự gọi API bằng curl (chỉ đọc)

Tạo một container để có gì mà xem:

```bash
docker run -d --name api-demo nginx:1.30-alpine
```

```powershell os=windows
docker run --rm --user root -v /var/run/docker.sock:/var/run/docker.sock curlimages/curl:8.17.0 --unix-socket /var/run/docker.sock http://localhost/containers/json
```

```bash os=macos,linux
curl --unix-socket /var/run/docker.sock http://localhost/containers/json
```

Trên Windows, `curl.exe` không nói chuyện được với named pipe của Docker, nên ta chạy curl **trong một container** có gắn socket. Nếu bạn dùng terminal WSL (Docker Desktop đã bật WSL integration), lệnh ở tab Linux cũng chạy được.

Trên macOS mà báo không tìm thấy file thì dùng `--unix-socket "$HOME/.docker/run/docker.sock"`. Trên Linux mà báo `Permission denied` thì thêm `sudo` ở đầu.

**Đọc hiểu:**

- `--unix-socket <đường dẫn>`: curl gửi yêu cầu HTTP qua socket thay vì qua mạng. `http://localhost` chỉ để đủ cú pháp URL, không có web server nào ở `localhost`.
- `/containers/json` là endpoint "liệt kê container đang chạy", giống `docker ps`. Thêm `?all=true` để giống `docker ps -a`.
- Bản Windows: `-v /var/run/docker.sock:/var/run/docker.sock` gắn socket của daemon (bên trong máy ảo Linux của Docker Desktop) vào container curl; `--user root` vì socket chỉ cho root dùng. Hãy nhớ hai cờ này: [mục 5](#5-vì-sao-mở-socket-cho-container-khác-là-nguy-hiểm) nói vì sao chúng nguy hiểm.

Kết quả là **JSON** (một dòng dài, rút gọn ở đây):

```json
[{"Id":"3f1c…","Names":["/api-demo"],"Image":"nginx:1.30-alpine","State":"running","Status":"Up 12 seconds","Ports":[{"PrivatePort":80,"Type":"tcp"}]}]
```

Đây chính là dữ liệu `docker ps` nhận về rồi in thành bảng. Thử thêm hai endpoint chỉ đọc khác: `http://localhost/version` (giống `docker version`) và `http://localhost/images/json` (giống `docker image ls`).

Dọn: `docker rm -f api-demo`.

> Bài này **chỉ gọi `GET`** (đọc). API cũng nhận `POST`, `DELETE` để tạo, xóa container. Đừng thử chúng trên máy đang có dữ liệu quan trọng.

## 5. Vì sao mở socket cho container khác là nguy hiểm

Ở [mục 4](#4-tự-gọi-api-bằng-curl-chỉ-đọc), container curl được gắn socket, và nó làm được **mọi thứ** CLI làm được. Kể cả tạo container mới gắn cả ổ đĩa của máy chủ vào, rồi đọc, sửa bất kỳ file nào với quyền root. Vì vậy: **ai dùng được Docker socket thì coi như có quyền root trên máy đó.**

| Hiểu lầm | Sự thật |
| --- | --- |
| "Gắn `:ro` (read-only) thì an toàn" | `:ro` chỉ chặn xóa, sửa **file socket**; gửi yêu cầu qua socket vẫn được, kể cả lệnh xóa |
| "Container chạy user thường thì không sao" | Chỉ cần đọc, ghi được socket là ra lệnh được cho daemon |
| "Mở cổng `tcp://localhost:2375` cho tiện" | API không cần mật khẩu: chương trình nào trên máy (hoặc trên mạng, nếu mở ra ngoài) cũng điều khiển được Docker |

Một số công cụ thật sự cần socket: Trivy ở [chương 2](../../02-secure-images/lessons/03-image-scanning.md#2-chạy-trivy-bằng-docker) (để quét image trên máy), Traefik (đọc container để tự định tuyến), Portainer (giao diện quản lý). Dùng chúng thì chọn image chính thức, ghim phiên bản ([chương 4](../../04-release-images/lessons/01-digest-and-pinning.md)), và cân nhắc một **socket proxy** chỉ cho phép vài endpoint chỉ đọc.

## 6. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Gõ `curl` trong PowerShell 5.1 | Gõ `curl.exe`; nhưng với Docker API trên Windows thì dùng cách container ở [mục 4](#4-tự-gọi-api-bằng-curl-chỉ-đọc) |
| Chép `-v /var/run/docker.sock:…` từ README lạ mà không nghĩ | Hỏi: công cụ này có thật cần điều khiển Docker không? Nó từ đâu? |
| Bật "Expose daemon on tcp://localhost:2375 without TLS" trong Docker Desktop | Để tắt; dùng context hoặc SSH nếu cần điều khiển từ xa |

## 7. Ngoài thực tế

Ở công ty, quyền dùng Docker trên máy chủ được xem như quyền root: chỉ vài người có, và được ghi log. Khi review một `compose.yaml` có dòng gắn `docker.sock`, người review luôn hỏi "vì sao cần?". Bỏ qua câu hỏi đó thì một image bị chèn mã độc có thể chiếm cả máy chủ.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `curl: (7) Couldn't connect to server` | Sai đường dẫn socket: xem `docker context ls`; macOS thử `~/.docker/run/docker.sock` |
| `Permission denied` trên Linux | Thêm `sudo`, hoặc thêm user vào nhóm `docker` (nhớ: nhóm này tương đương root) |
| `failed to connect to the docker API` | Docker Desktop chưa chạy: mở Docker Desktop, chờ biểu tượng chuyển sang "running" |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

Nguồn: [Docker docs: Engine API](https://docs.docker.com/reference/api/engine/), [Develop with Docker Engine SDKs](https://docs.docker.com/reference/api/engine/sdk/), [Docker contexts](https://docs.docker.com/engine/manage-resources/contexts/), [Protect the Docker daemon socket](https://docs.docker.com/engine/security/protect-access/).

## Tóm tắt

- CLI, Compose, Docker Desktop đều gọi cùng một REST API của daemon, qua socket (Linux, macOS) hoặc named pipe (Windows).
- `docker version` cho thấy hai nửa Client và Server; `docker context ls` cho thấy CLI đang gửi yêu cầu tới đâu.
- Ai dùng được Docker socket là có quyền root trên máy; `:ro` không bảo vệ được gì.
