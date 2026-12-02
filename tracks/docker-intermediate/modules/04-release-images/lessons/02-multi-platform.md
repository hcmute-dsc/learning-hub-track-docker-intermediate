---
uid: 01a2316f-3cf0-7663-a8a8-c794278ff07f
slug: multi-platform
title: "Một image cho nhiều loại CPU"
estimatedMinutes: 40
objectives:
  - "Chuẩn bị builder build được nhiều nền tảng: containerd image store hoặc driver docker-container"
  - "Build linux/amd64 và linux/arm64 rồi push trong một lệnh"
  - "So sánh giả lập QEMU với cross-compile dùng BUILDPLATFORM và TARGETARCH trong Dockerfile Go"
prerequisites:
  - docker-intermediate/release-images/digest-and-pinning
authors: [github:TienNHM]
terms: [platform, emulation, cross-compile, BUILDPLATFORM, TARGETARCH, driver]
---

# Một image cho nhiều loại CPU

Ở track cơ bản, người dùng Mac chip Apple phải thêm `--platform linux/amd64` để máy Windows chạy được image. Bài này làm như image `nginx` chính thức: **một tag, chạy đúng trên mọi máy**, nhờ image index ở [bài trước](01-digest-and-pinning.md#2-một-tag-nhiều-image-image-index).

## 1. Platform là gì

**Platform** (*nền tảng*) của image ghi hai thứ: hệ điều hành và kiến trúc CPU, ví dụ `linux/amd64`.

| Platform | Máy hay gặp |
| --- | --- |
| `linux/amd64` | Laptop Windows/Linux chip Intel, AMD; hầu hết máy chủ cloud |
| `linux/arm64` | Mac chip Apple (M1, M2…), Raspberry Pi 4/5, máy chủ ARM như AWS Graviton |

File chương trình build cho amd64 **không chạy được** trên CPU arm64 và ngược lại. Chạy nhầm thì gặp lỗi `exec format error`.

## 2. Hai cách build cho CPU khác máy mình

| | Giả lập (emulation) | Cross-compile |
| --- | --- | --- |
| Ý tưởng | Máy amd64 **giả làm** máy arm64, chạy từng lệnh `RUN` trong vai arm64 | Trình biên dịch chạy **nguyên bản** trên máy bạn, nhưng xuất ra file cho arm64 |
| Công cụ | QEMU, có sẵn trong Docker Desktop | Tùy ngôn ngữ: Go, Rust, .NET hỗ trợ tốt |
| Tốc độ | Chậm, có thể chậm hơn vài chục lần | Gần như build thường |
| Sửa Dockerfile | Không cần | Cần thêm vài dòng ([mục 5](#5-cross-compile-với-buildplatform-và-targetarch)) |

**Emulation** (*giả lập*) giống nhờ một người phiên dịch đọc từng câu: chạy được mọi thứ, nhưng chậm. **Cross-compile** (*biên dịch chéo*) giống viết thẳng bằng tiếng của người nhận: nhanh, nhưng người viết phải biết ngôn ngữ đó.

## 3. Chuẩn bị builder

Nhắc lại từ chương 1 (`dockerfile-deep`, bài ["BuildKit, Buildx, builder và cache mount"](../../01-dockerfile-deep/lessons/03-build-cache-tools.md#1-ba-cái-tên)): **Buildx** là lệnh `docker buildx`, **BuildKit** là bộ máy build, **builder** là một BuildKit đang chạy. Builder mặc định dùng **driver** (*trình điều khiển*, cách builder được chạy) tên `docker`. Driver này chỉ build được nhiều nền tảng khi Docker lưu image bằng **containerd image store**. Kiểm tra:

```bash
docker info -f "{{ .DriverStatus }}"
```

**Đọc hiểu:** thấy `[[driver-type io.containerd.snapshotter.v1]]` là containerd image store đang bật (mặc định với Docker Desktop cài mới). Thấy dòng khác thì chọn **một** trong hai cách:

- **Bật containerd image store:** Docker Desktop → **Settings** → **General** → bật **Use containerd for pulling and storing images** → **Apply**. Lưu ý: image cũ trên máy sẽ "biến mất" khỏi danh sách cho tới khi bạn tắt lại tùy chọn này.
- **Hoặc tạo builder riêng** với driver `docker-container` (chạy BuildKit trong một container):

```bash
docker buildx create --name multi --driver docker-container --use
docker buildx inspect --bootstrap
docker buildx ls
```

**Đọc hiểu:** `create` tạo builder tên `multi`; `--use` chọn nó làm builder mặc định; `inspect --bootstrap` khởi động container BuildKit; `ls` liệt kê builder, cột `PLATFORMS` phải có cả `linux/amd64` và `linux/arm64`. Quay về builder cũ: `docker buildx use default`.

> **Dùng Linux (không phải Docker Desktop)?** Cài QEMU một lần: `docker run --privileged --rm tonistiigi/binfmt --install all`.

## 4. Build và push hai nền tảng trong một lệnh

Dùng lại thư mục `hello-go` của track cơ bản (chương 3, bài "Multi-stage build"). Đăng nhập GHCR như track cơ bản chương 7 (`docker login ghcr.io -u ten-ban`, dán PAT có quyền `write:packages`), rồi:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/ten-ban/hello-go:1.0.0 --push .
```

**Đọc hiểu:**

- `--platform linux/amd64,linux/arm64`: build hai image, cách nhau bằng dấu phẩy, **không có khoảng trắng**.
- `--push`: build xong thì push thẳng lên registry, kèm một image index trỏ tới cả hai. Với driver `docker-container`, image **không** nằm trong `docker image ls` trên máy: nó chỉ ở registry.
- `ten-ban` là tên GitHub của bạn, viết thường.

Kiểm tra bằng lệnh của [bài trước](01-digest-and-pinning.md#2-một-tag-nhiều-image-image-index):

```bash
docker buildx imagetools inspect ghcr.io/ten-ban/hello-go:1.0.0
```

Bạn phải thấy hai khối `Platform: linux/amd64` và `Platform: linux/arm64` (cùng vài khối `unknown/unknown`).

**[Tùy chọn: máy mạnh]** Lệnh trên dùng Dockerfile cũ, nên phần arm64 (bước `go build`) chạy qua giả lập. Trên laptop yếu, bước này có thể mất vài phút và làm máy nóng. Máy yếu thì chỉ đọc mục này, rồi làm [mục 5](#5-cross-compile-với-buildplatform-và-targetarch): nhanh hơn nhiều.

## 5. Cross-compile với BUILDPLATFORM và TARGETARCH

Khi build nhiều nền tảng, BuildKit tự tạo sẵn vài biến `ARG`. Hai biến quan trọng nhất là BUILDPLATFORM (*nền tảng build*: máy đang build) và TARGETARCH (*kiến trúc đích*: CPU của image đang tạo):

| Biến | Nghĩa | Ví dụ (máy Windows build cho Mac) |
| --- | --- | --- |
| `BUILDPLATFORM` | Nền tảng của **máy đang build** | `linux/amd64` |
| `TARGETPLATFORM` | Nền tảng của **image đang tạo** | `linux/arm64` |
| `TARGETOS`, `TARGETARCH` | Hai nửa của `TARGETPLATFORM` | `linux`, `arm64` |

Sửa `Dockerfile` của `hello-go`:

```dockerfile
# ---- Stage 1: build, luôn chạy trên CPU của máy bạn ----
FROM --platform=$BUILDPLATFORM golang:1.27-alpine AS build
ARG TARGETOS
ARG TARGETARCH
WORKDIR /src
COPY go.mod ./
COPY *.go ./
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /out/hello .

# ---- Stage 2: chạy, đúng nền tảng đích ----
FROM alpine:3.24
RUN adduser -D -u 10001 app
COPY --from=build /out/hello /usr/local/bin/hello
USER app
EXPOSE 8080
CMD ["hello"]
```

**Đọc hiểu:**

- `FROM --platform=$BUILDPLATFORM …`: stage `build` dùng image Go **của máy bạn**, nên `go build` chạy nguyên bản, không giả lập. `BUILDPLATFORM` dùng được ngay trong `FROM`, không cần khai báo.
- `ARG TARGETOS` và `ARG TARGETARCH`: **phải** khai báo trong stage thì mới đọc được giá trị (như `ARG` ở [chương 1](../../01-dockerfile-deep/lessons/01-env-arg.md)).
- `GOOS=$TARGETOS GOARCH=$TARGETARCH go build`: bảo trình biên dịch Go xuất file cho hệ điều hành và CPU đích. Đây là cross-compile.
- Stage 2 không có `--platform`, nên nó lấy nền tảng đích. Lệnh `RUN adduser` vẫn chạy qua giả lập, nhưng chỉ mất một hai giây.

Build lại với tag mới (tag cũ không bao giờ ghi đè):

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/ten-ban/hello-go:1.0.1 --push .
```

Lần này nhanh hơn rõ rệt. Thử chạy bản arm64 trên máy amd64 (Docker Desktop tự giả lập khi **chạy**):

```bash
docker run --rm --platform linux/arm64 --entrypoint uname ghcr.io/ten-ban/hello-go:1.0.1 -m
```

**Đọc hiểu:** `--platform linux/arm64` kéo đúng bản arm64; `--entrypoint uname` thay lệnh khởi động ([chương 1](../../01-dockerfile-deep/lessons/02-entrypoint-cmd.md)) bằng `uname -m`, in kiến trúc CPU. Kết quả: `aarch64` (tên khác của arm64); với `linux/amd64` thì in `x86_64`.

```mermaid
flowchart LR
  S["Dockerfile + mã nguồn"] --> B["stage build<br/>--platform=$BUILDPLATFORM<br/>chạy nguyên bản"]
  B -- "GOARCH=amd64" --> A["image linux/amd64"]
  B -- "GOARCH=arm64" --> R["image linux/arm64"]
  A --> I["image index<br/>hello-go:1.0.1"]
  R --> I
  I -- "docker pull trên Mac" --> R
  I -- "docker pull trên Windows" --> A
```

## 6. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Gõ `--platform linux/amd64, linux/arm64` (có khoảng trắng) | Không có khoảng trắng sau dấu phẩy |
| Dùng `$TARGETARCH` mà không khai báo `ARG TARGETARCH` trong stage | Khai báo `ARG` ngay trong stage cần dùng |
| Đặt `--platform=$BUILDPLATFORM` ở stage cuối | Chỉ đặt ở stage build; stage cuối phải là nền tảng đích |

## 7. Ngoài thực tế

Nhóm hiếm khi build nhiều nền tảng trên laptop: CI (ví dụ GitHub Actions, track `actions-docker` chương 7) build mỗi khi merge vào `main`. Cross-compile giúp CI nhanh và rẻ. Nhờ vậy người dùng Mac, người dùng Windows và máy chủ ARM giá rẻ đều chạy cùng một tag.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `Multi-platform build is not supported for the docker driver` | Bật containerd image store, hoặc tạo builder `docker-container` ([mục 3](#3-chuẩn-bị-builder)) |
| `exec format error` khi chạy | Image không có bản cho CPU này: xem `imagetools inspect`, build thêm nền tảng đó |
| `denied` khi push | Chưa `docker login ghcr.io`, hoặc PAT thiếu `write:packages` (track cơ bản, chương 7) |
| Build arm64 treo rất lâu | Đang giả lập; chuyển sang cross-compile ([mục 5](#5-cross-compile-với-buildplatform-và-targetarch)) |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)). **Che token** trước khi gửi |

Nguồn: [Docker docs: Multi-platform builds](https://docs.docker.com/build/building/multi-platform/), [Build drivers](https://docs.docker.com/build/builders/drivers/), [containerd image store](https://docs.docker.com/desktop/features/containerd/).

## Tóm tắt

- Platform = hệ điều hành + CPU; file cho amd64 không chạy trên arm64.
- Builder cần containerd image store hoặc driver `docker-container`; `docker buildx build --platform linux/amd64,linux/arm64 --push` tạo một tag cho hai CPU.
- Giả lập dễ nhưng chậm; cross-compile với `--platform=$BUILDPLATFORM`, `TARGETOS`, `TARGETARCH` nhanh hơn nhiều với Go.
