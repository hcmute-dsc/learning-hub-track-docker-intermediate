---
uid: 01a23170-108c-734e-992c-42ad05f40816
slug: env-arg
title: "ENV và ARG: biến lúc build, biến lúc chạy"
estimatedMinutes: 35
objectives:
  - "Phân biệt ARG (chỉ có lúc build) và ENV (nằm lại trong image, có lúc chạy)"
  - "Truyền giá trị bằng --build-arg và -e, rồi đọc lại bằng docker inspect"
  - "Giải thích vì sao không đưa mật khẩu vào ARG hay ENV, và biết cách dùng secret mount thay thế"
authors: [github:TienNHM]
terms: [ARG, ENV, build arg, inspect, secret mount]
---

# ENV và ARG: biến lúc build, biến lúc chạy

Chào mừng bạn tới track nâng cao. Track này coi như bạn đã xong [Docker và Compose cơ bản](https://learn.hcmute-dsc.io.vn/tracks/docker-basics): biết `docker build`, `docker run`, multi-stage, `.dockerignore`, Compose, `.env` và healthcheck. Chỗ nào cần nhớ lại, bài sẽ nhắc ngắn và trỏ về bài cũ. Trước khi bắt đầu, mở tab [**Chuẩn bị máy**](../../../docs/setup.md#3-tự-kiểm-tra) để kiểm tra phiên bản Docker.

Bài đầu tiên trả lời một câu hay bị hỏi: Dockerfile có hai loại biến, `ARG` và `ENV`, khác nhau chỗ nào?

## 1. Hai loại biến, hai thời điểm

- **`ARG`** (*argument*, đối số): biến **chỉ có lúc build**. Bạn truyền giá trị bằng cờ `--build-arg`. Build xong, container không thấy nó nữa.
- **`ENV`** (*environment*, môi trường): **biến môi trường** được ghi vào image. Lúc build có, và **mỗi container chạy từ image cũng có**. Lúc chạy có thể đè bằng `docker run -e`.

Ví von **đặt bánh sinh nhật**: `ARG` là lời dặn thợ làm bánh ("cốt socola, 2 tầng"), dùng xong thì thôi, người ăn không thấy lời dặn. `ENV` là dòng chữ viết lên mặt bánh: ai cầm bánh cũng đọc được.

```mermaid
flowchart LR
  A["docker build<br/>--build-arg APP_VERSION=1.2.0"] -- "ARG chỉ sống ở đây" --> I["Image<br/>(ENV được ghi vào)"]
  I -- "docker run -e GREETING=Hello" --> C["Container<br/>đọc được ENV"]
```

| | `ARG` | `ENV` |
| --- | --- | --- |
| Có lúc build (`RUN`) | Có | Có |
| Có trong container lúc chạy | **Không** | **Có** |
| Đặt giá trị | `docker build --build-arg X=…` | trong Dockerfile, hoặc `docker run -e X=…` |
| Dùng để | phiên bản, tùy chọn build | cấu hình app: cổng, chế độ chạy |

## 2. Thử tận mắt

Tạo thư mục `hello-env` với một file `Dockerfile`:

```dockerfile
FROM alpine:3.24
ARG APP_VERSION=dev
ENV GREETING="Xin chào"
RUN echo "$APP_VERSION" > /version.txt
CMD ["sh", "-c", "echo \"$GREETING, phiên bản $(cat /version.txt), APP_VERSION=[$APP_VERSION]\""]
```

**Đọc hiểu:**

- `ARG APP_VERSION=dev`: khai báo đối số build, giá trị mặc định `dev` nếu không truyền.
- `ENV GREETING="Xin chào"`: biến môi trường, sẽ nằm trong image.
- `RUN echo "$APP_VERSION" > /version.txt`: lúc build, ghi giá trị `ARG` vào một file. File thì ở lại trong image, biến thì không.
- `CMD ["sh", "-c", "…"]`: lúc chạy, nhờ shell `sh` in ra lời chào, nội dung file và giá trị `$APP_VERSION` (trong ngoặc vuông để thấy nó rỗng). [Bài sau](02-entrypoint-cmd.md) nói kỹ về `CMD`.

Build với một **build arg** (*đối số build*) rồi chạy:

```bash
docker build --build-arg APP_VERSION=1.2.0 -t hello-env:1.2.0 .
docker run --rm hello-env:1.2.0
```

```text
Xin chào, phiên bản 1.2.0, APP_VERSION=[]
```

`APP_VERSION` rỗng lúc chạy: `ARG` đã biến mất sau khi build. Giá trị chỉ còn vì `RUN` đã ghi nó vào file.

Giờ đè `ENV` lúc chạy:

```bash
docker run --rm -e GREETING="Hello" hello-env:1.2.0
```

```text
Hello, phiên bản 1.2.0, APP_VERSION=[]
```

**Đọc hiểu:** `-e` (*env*) đặt biến môi trường cho container này, đè giá trị `ENV` trong image. Image không đổi.

## 3. Đưa ARG thành ENV

Muốn app đọc được phiên bản lúc chạy, chép `ARG` sang `ENV`. Thêm một dòng ngay dưới `ARG`:

```dockerfile
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
```

Build lại và chạy như trên. Giờ dòng cuối là `APP_VERSION=[1.2.0]`. Đây là cách hay dùng để ghi phiên bản hoặc commit vào image.

## 4. Đọc lại bằng docker inspect

`inspect` (*xem xét kỹ*) in mọi thông tin của một image hay container dạng JSON. `--format` lọc lấy một phần:

```bash
docker image inspect --format '{{json .Config.Env}}' hello-env:1.2.0
```

```text
["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","APP_VERSION=1.2.0","GREETING=Xin chào"]
```

**Đọc hiểu:** `.Config.Env` là danh sách `ENV` của image, theo thứ tự các dòng `ENV` trong Dockerfile (`APP_VERSION` đứng trước vì bạn vừa thêm nó ngay dưới `ARG`). `{{json …}}` in dạng JSON. Lệnh chạy được cả PowerShell lẫn bash vì cả chuỗi nằm trong dấu nháy đơn. Mọi `ENV` đều ở đây, ai có image là đọc được.

## 5. Vì sao không đưa mật khẩu vào ARG hay ENV

- `ENV` nằm trong image: `docker inspect` như trên là thấy.
- `ARG` cũng không an toàn: giá trị dùng trong `RUN` được ghi vào **lịch sử image**. Thử với một token giả:

```bash
docker build --build-arg APP_VERSION=token-gia-123 -t hello-env:leak .
docker history --no-trunc hello-env:leak
```

Trong cột `CREATED BY` có dòng dạng `RUN |1 APP_VERSION=token-gia-123 /bin/sh -c echo …`. Ai pull image là đọc được. Docker cũng tự cảnh báo khi tên biến giống bí mật (`PASSWORD`, `TOKEN`…): build in ra `SecretsUsedInArgOrEnv`.

Cách đúng cho bí mật **lúc build** (ví dụ token để tải thư viện riêng) là **secret mount** (*gắn bí mật*): Docker đưa file bí mật vào **một lệnh `RUN` duy nhất**, không ghi vào layer nào. Thử trong một thư mục mới `hello-secret`, với `Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1
FROM alpine:3.24
RUN --mount=type=secret,id=api_token \
    echo "Token dài $(wc -c < /run/secrets/api_token) ký tự"
```

Tạo file `token.txt` chứa token giả. Trên Windows **không** dùng `echo "…" > token.txt`: PowerShell 5.1 ghi file dạng UTF-16, nên số ký tự sai và token thật sẽ hỏng. Lệnh dưới ghi UTF-8, không BOM, không xuống dòng:

```powershell os=windows
[IO.File]::WriteAllText((Join-Path $PWD "token.txt"), "token-gia-123")
docker build --no-cache --progress=plain --secret id=api_token,src=token.txt -t hello-secret .
```

```bash os=macos,linux
printf 'token-gia-123' > token.txt
docker build --no-cache --progress=plain --secret id=api_token,src=token.txt -t hello-secret .
```

Trong log build có dòng:

```text
#5 0.215 Token dài 13 ký tự
```

**Đọc hiểu:**

- `[IO.File]::WriteAllText(…)` (PowerShell) và `printf` (bash): ghi đúng 13 ký tự `token-gia-123` vào file, không thêm gì khác. `Join-Path $PWD "token.txt"` ghép thư mục đang đứng (`$PWD`) với tên file, vì lệnh .NET `WriteAllText` cần đường dẫn đầy đủ.
- `--mount=type=secret,id=api_token` gắn file bí mật vào `/run/secrets/api_token` chỉ trong lúc `RUN` này chạy.
- `--secret id=…,src=token.txt` nói file nào trên máy bạn là bí mật đó.
- `--progress=plain` (*tiến trình dạng chữ thường*): in đầy đủ log của từng bước. Thiếu cờ này, Docker thu gọn log nên bạn không thấy dòng `Token dài …`.
- `--no-cache`: chạy lại mọi bước. Nếu bước `RUN` lấy từ cache (`CACHED`), nó không chạy nên không in gì. Số `#5` và thời gian trên máy bạn có thể khác.

Dòng `# syntax=…` đầu file [bài 3](03-build-cache-tools.md#3-cache-mount) giải thích. Nhớ thêm `token.txt` vào `.gitignore` và `.dockerignore`.

Còn bí mật **lúc chạy** (mật khẩu database) thì truyền khi chạy, như file `.env` của Compose ở track cơ bản, không đóng vào image.

## 6. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Dùng `ARG` rồi mong app đọc được lúc chạy | Chép sang `ENV APP_VERSION=$APP_VERSION` |
| Đặt `ARG` **trước** `FROM` rồi dùng trong `RUN`: giá trị rỗng | `ARG` trước `FROM` chỉ dùng cho dòng `FROM`; khai báo lại `ARG` sau `FROM` |
| `ENV DB_PASSWORD=…` trong Dockerfile | Truyền lúc chạy bằng `-e` hoặc `.env`, không đóng vào image |

## 7. Ngoài thực tế

Ở công ty, pipeline CI thường build bằng `--build-arg GIT_SHA=<mã commit>` rồi ghi vào `ENV` hoặc label, để khi có lỗi biết ngay image đang chạy là commit nào. Người review Dockerfile luôn hỏi: "có biến nào chứa bí mật không?". Mật khẩu lỡ vào image đã push thì coi như đã lộ, phải đổi.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| Dòng cuối vẫn là `phiên bản dev` | Quên `--build-arg`, hoặc gõ sai tên biến (phân biệt hoa thường) |
| PowerShell in chữ tiếng Việt bị lỗi font | Chỉ là hiển thị; chạy `chcp 65001` hoặc dùng Windows Terminal |
| `--secret` báo `not found` | Kiểm tra `src=` trỏ đúng file và đang đứng đúng thư mục |
| Không thấy dòng `Token dài …` | Thêm `--progress=plain`; nếu bước đó hiện `CACHED` thì thêm `--no-cache` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

## Tóm tắt

- `ARG` chỉ có lúc build, truyền bằng `--build-arg`. `ENV` nằm trong image, có lúc chạy, đè bằng `-e`.
- `docker image inspect` và `docker history` cho ai cũng thấy `ENV` và `ARG` đã dùng.
- Bí mật lúc build dùng secret mount; bí mật lúc chạy truyền khi chạy.

**Nguồn:** Docker Docs, [Dockerfile reference: ARG, ENV](https://docs.docker.com/reference/dockerfile/#arg), [Build variables](https://docs.docker.com/build/building/variables/), [Build secrets](https://docs.docker.com/build/building/secrets/).
