---
uid: 01a2316f-3cf0-786f-ae05-25561e4429f8
slug: digest-and-pinning
title: "Digest và ghim phiên bản"
estimatedMinutes: 25
objectives:
  - "Phân biệt tag (dời được) và digest (cố định)"
  - "Đọc image index bằng docker buildx imagetools inspect và chọn đúng digest để ghim"
  - "Ghim image bằng digest trong compose.yaml và biết ai cập nhật digest đó"
authors: [github:TienNHM]
terms: [digest, pin, manifest, image index, attestation]
---

# Digest và ghim phiên bản

Ở track **Docker cơ bản** (chương 7, bài "Phiên bản, digest và pull") bạn đã biết: tag phiên bản đầy đủ như `1.1.0` thì nhóm hứa không ghi đè, còn `latest` thì dời mỗi lần phát hành. Nhưng "hứa không ghi đè" chỉ là quy ước của người push. Bài này cho bạn cách **biết chắc** mình đang chạy đúng image nào.

## 1. Tag là nhãn dán, digest là dấu vân tay

**Digest** (*bản tóm tắt*) là mã `sha256:…` tính từ chính nội dung image. Nội dung khác một byte thì digest khác. Tag thì chỉ là một cái tên trỏ tới một digest, và người có quyền push có thể trỏ nó sang chỗ khác bất cứ lúc nào.

| | Tag `nginx:1.30-alpine` | Digest `nginx@sha256:8eb0…` |
| --- | --- | --- |
| Ai đặt | Người push | Tính ra từ nội dung, không ai đặt được |
| Có dời được không | Có: mỗi bản vá `1.30.x` mới, tag `1.30-alpine` trỏ sang image mới | Không bao giờ |
| Dễ đọc | Dễ | Khó: 64 ký tự hex |
| Hợp khi | Thử trên máy, viết tài liệu | Máy chủ, CI, khi cần chạy lại **đúng** bản cũ |

Ví von: tag giống **biển số phòng** "Phòng họp lớn": hôm nay là phòng 301, tháng sau có thể chuyển sang 405. Digest giống **tọa độ GPS** của căn phòng: không bao giờ đổi.

Ngay cả tag "cố định" như `nginx:1.30-alpine` cũng dời: image chính thức được build lại khi Alpine có bản vá bảo mật. Thường đó là điều tốt, nhưng nó nghĩa là hai máy pull cùng tag vào hai ngày khác nhau có thể nhận hai image khác nhau.

## 2. Một tag, nhiều image: image index

Bạn kéo `nginx:1.30-alpine` trên laptop Windows và trên Mac chip Apple: cùng tên, nhưng mỗi máy nhận một bản build cho CPU của nó. Vì sao? Vì tag thật ra trỏ tới một **image index** (*mục lục image*, tên cũ: *manifest list*), và mục lục đó liệt kê nhiều **manifest** (*bản kê khai*), mỗi manifest là một image cho một nền tảng.

```mermaid
flowchart LR
  T["tag nginx:1.30-alpine"] -- "trỏ tới" --> I["image index<br/>sha256:8eb0…"]
  I --> A["manifest linux/amd64<br/>sha256:0616…"]
  I --> B["manifest linux/arm64/v8"]
  I --> C["manifest linux/arm/v7 …"]
  I --> X["attestation<br/>unknown/unknown"]
  A --> L["các layer"]
```

Xem mục lục đó bằng lệnh sau. Lệnh này hỏi thẳng registry, **không cần pull** image về máy:

```bash
docker buildx imagetools inspect nginx:1.30-alpine
```

Kết quả (rút gọn, chạy ngày 01/12/2026, digest của bạn sẽ khác vì image đã được build lại):

```text
Name:      docker.io/library/nginx:1.30-alpine
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3

Manifests:
  Name:        docker.io/library/nginx:1.30-alpine@sha256:0616b208d250...
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    linux/amd64

  Name:        docker.io/library/nginx:1.30-alpine@sha256:22f09559db76...
  Platform:    unknown/unknown
  Annotations:
    vnd.docker.reference.type:  attestation-manifest
  ...
```

**Đọc hiểu:**

- `imagetools` = *image tools*, bộ công cụ làm việc với image **trên registry**; `inspect` = *xem xét*.
- `MediaType: …image.index…`: tag này trỏ tới một image index, không phải một image đơn.
- Dòng `Digest:` ở trên cùng là digest của **cả index**. Đây là digest bạn nên ghim.
- Mỗi khối dưới `Manifests:` là một image cho một `Platform`. Image chính thức của nginx có 8 nền tảng: `linux/amd64`, `linux/arm64/v8`, `linux/arm/v7`…
- Khối `unknown/unknown` không phải image chạy được. Đó là **attestation** (*bản chứng thực*): giấy tờ đi kèm, ghi image được build từ đâu và chứa phần mềm gì. Bỏ qua khi đọc.

## 3. Ghim digest trong compose.yaml

**Pin** (*ghim*) một image nghĩa là viết digest vào file cấu hình, để mọi lần chạy đều dùng đúng image đó. Docker cho viết cả tag lẫn digest:

```yaml
services:
  web:
    image: nginx:1.30-alpine@sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3
    ports:
      - "8080:80"
```

**Đọc hiểu:**

- Khi có `@sha256:…`, Docker **chỉ dùng digest** để tải image; phần `:1.30-alpine` chỉ để người đọc biết đây là bản nào.
- Đây là digest của **index**, nên máy Intel/AMD và máy ARM vẫn mỗi máy nhận đúng bản của mình.
- Ai sửa tag `1.30-alpine` trên Docker Hub thì file này vẫn chạy đúng image cũ.

Chạy và kiểm tra:

```bash
docker compose up -d
docker compose images
docker image ls --digests nginx
```

**Đọc hiểu:** `compose images` liệt kê image mà mỗi service đang dùng. `image ls --digests` thêm cột `DIGEST`: bạn sẽ thấy đúng `sha256:8eb0…` đã ghim. Dọn: `docker compose down`.

> **Không ghim digest của một manifest con** (ví dụ `sha256:0616…` của `linux/amd64`). Ghim như vậy thì máy Mac chip Apple sẽ phải chạy bản amd64 qua giả lập, hoặc báo lỗi. Luôn lấy dòng `Digest:` trên cùng.

## 4. Lấy digest của image đã có trên máy

Image đã pull về rồi thì đọc digest bằng:

```bash
docker inspect --format "{{index .RepoDigests 0}}" nginx:1.30-alpine
```

**Đọc hiểu:** `RepoDigests` là danh sách "tên@digest" mà image này có trên registry; `index … 0` lấy phần tử đầu tiên. Kết quả dạng `nginx@sha256:8eb0…`. Dòng `--format` dùng ngoặc kép nên chạy được cả trong PowerShell lẫn bash.

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Ghim digest rồi không bao giờ cập nhật: image cũ dần, tích lỗ hổng | Ghim **và** có người (hoặc bot) cập nhật đều đặn, xem [mục 6](#6-ngoài-thực-tế) |
| Ghim digest của manifest `linux/amd64` | Ghim digest của index (dòng `Digest:` trên cùng) |
| Chép digest từ bài này vào file của bạn | Digest đổi khi image được build lại: tự chạy `imagetools inspect` |
| Chỉ ghi `nginx@sha256:…`, không ghi tag | Ghi cả `nginx:1.30-alpine@sha256:…` để người đọc biết bản nào |

## 6. Ngoài thực tế

Ở công ty, file `compose.yaml` hay manifest Kubernetes của môi trường thật thường ghim digest. Không ai sửa tay: một bot như **Renovate** hoặc **Dependabot** theo dõi registry, khi `nginx:1.30-alpine` có bản build mới thì tự mở pull request đổi digest. CI chạy test, người review đọc changelog, rồi merge. Nhờ vậy nhóm vừa nhận bản vá bảo mật, vừa biết chính xác bản vá vào lúc nào và quay lại được nếu có lỗi.

Bỏ bước ghim thì một ngày đẹp trời, máy chủ khởi động lại, pull tag về một image mới chưa ai thử, và không ai biết vì sao hôm qua chạy, hôm nay hỏng.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `manifest unknown` khi pull theo digest | Digest gõ sai, hoặc image đã bị xóa khỏi registry; chạy lại `imagetools inspect` |
| `ERROR: … unauthorized` khi `imagetools inspect` image riêng tư | `docker login` registry đó trước (như track cơ bản, chương 7) |
| `RepoDigests` rỗng (`[]`) | Image build trên máy, chưa từng push hay pull, nên chưa có digest trên registry |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

Nguồn: [Docker docs: Image digests](https://docs.docker.com/dhi/core-concepts/digests/), [Multi-platform images](https://docs.docker.com/build/building/multi-platform/), [docker buildx imagetools inspect](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/).

## Tóm tắt

- Tag dời được, digest thì không: muốn chắc chắn thì ghim digest.
- Một tag thường trỏ tới image index, liệt kê một manifest cho mỗi nền tảng; `docker buildx imagetools inspect` đọc nó mà không cần pull.
- Ghim digest của index trong `compose.yaml` dạng `tên:tag@sha256:…`, và để bot cập nhật digest qua pull request.
