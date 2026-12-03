---
uid: 01a23170-108d-7a20-978d-af89b8818577
slug: image-scanning
title: "Quét lỗ hổng image"
estimatedMinutes: 30
objectives:
  - "Quét image bằng Trivy chạy trong container (không cần tài khoản) và đọc mức CRITICAL, HIGH"
  - "So sánh số lỗ hổng giữa image một stage và multi-stage"
  - "Sửa bằng cách đổi hoặc nâng image nền, rồi quét lại để kiểm chứng"
prerequisites:
  - docker-intermediate/secure-images/non-root-deep
authors: [github:TienNHM]
terms: [vulnerability, CVE, Trivy, severity, Docker Scout]
---

# Quét lỗ hổng image

Image của bạn chứa cả trăm gói phần mềm bạn không tự viết: thư viện C của Alpine, OpenSSL, thư viện Node, thư viện chuẩn của Go. Mỗi tuần lại có lỗ hổng mới được công bố trong những gói đó. Bài này dùng một công cụ miễn phí để biết image đang mang lỗ hổng nào.

## 1. Lỗ hổng, CVE và mức độ

- **vulnerability** (*lỗ hổng*): lỗi trong phần mềm mà kẻ xấu lợi dụng được.
- **CVE** (*Common Vulnerabilities and Exposures*, danh sách lỗ hổng chung): mã số toàn cầu cho mỗi lỗ hổng đã công bố, dạng `CVE-<năm>-<số>`. Nhờ mã này, mọi công cụ nói về cùng một lỗi.
- **severity** (*mức độ nghiêm trọng*): `CRITICAL` > `HIGH` > `MEDIUM` > `LOW` (và `UNKNOWN`).

Ví von **kiểm tra xe định kỳ**: thợ không chạy thử từng đoạn đường, họ tra số khung với danh sách lỗi hãng đã thu hồi. Máy quét cũng vậy: liệt kê gói và phiên bản trong image, rồi tra với cơ sở dữ liệu CVE.

```mermaid
flowchart LR
  I["Image"] -- "liệt kê gói + phiên bản" --> S["Trivy"]
  DB["Cơ sở dữ liệu CVE<br/>(tải về, cập nhật hằng ngày)"] --> S
  S --> R["Báo cáo: gói nào, CVE nào,<br/>mức độ, bản nào đã sửa"]
```

Quan trọng: máy quét chỉ biết **lỗ hổng đã công bố** trong **gói nó nhận ra**. Không có CVE không có nghĩa là an toàn tuyệt đối.

## 2. Chạy Trivy bằng Docker

**Trivy** (tên riêng, đọc "tri-vi") là máy quét mã nguồn mở của Aqua Security. Không cần cài: chạy bằng image `aquasec/trivy`.

Quét một image trên registry:

```bash
docker run --rm -v trivy-cache:/root/.cache/ aquasec/trivy:0.77.0 image --severity HIGH,CRITICAL nginx:1.30-alpine
```

**Đọc hiểu:**

- `-v trivy-cache:/root/.cache/`: volume giữ cơ sở dữ liệu CVE (vài trăm MB), lần sau khỏi tải lại.
- `aquasec/trivy:0.77.0`: ghim phiên bản công cụ quét. Công cụ bảo mật cũng có thể bị tấn công, nên đừng dùng `latest` mù quáng; xem bản mới ở [trang release chính thức](https://github.com/aquasecurity/trivy/releases).
- `image … nginx:1.30-alpine`: quét image này (Trivy tự tải từ registry).
- `--severity HIGH,CRITICAL`: chỉ hiện hai mức cao nhất cho dễ đọc.

Image **chỉ có trên máy bạn** (như `hello-go:single`) thì Trivy cần hỏi Docker trên máy, qua socket của Docker:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.77.0 image --severity HIGH,CRITICAL hello-go:single
```

**Đọc hiểu:** `-v /var/run/docker.sock:/var/run/docker.sock` cho container nói chuyện với Docker daemon của máy bạn (chạy được cả trên Docker Desktop cho Windows). Đây là quyền rất lớn, chỉ cho công cụ bạn tin; bài ["Docker Engine API"](/lessons/01a2316f-3cf0-789f-bf7a-195ea4de921e#5-vì-sao-mở-socket-cho-container-khác-là-nguy-hiểm) ở track tiếp theo giải thích vì sao.

## 3. Đọc báo cáo

Báo cáo có bảng tóm tắt, rồi mỗi **target** (*đối tượng*: hệ điều hành của image, file chạy Go, thư viện Node…) một bảng. Hình dạng (số và mã CVE của bạn sẽ khác, vì cơ sở dữ liệu đổi mỗi ngày):

```text
hello-go:single (alpine 3.24.x)
Total: 1 (HIGH: 1, CRITICAL: 0)

│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │ Title │
│ libxyz  │ CVE-xxxx-xxxxx │ HIGH     │ fixed  │ 1.2.3-r0          │ 1.2.4-r0      │ …     │

usr/local/go/bin/go (gobinary)
Total: …
```

| Cột | Nghĩa |
| --- | --- |
| `Library` | gói có lỗ hổng |
| `Status` | `fixed` = đã có bản sửa; `affected` = chưa có |
| `Installed Version` / `Fixed Version` | bản đang có / bản đã sửa: đây là gợi ý cách sửa |

## 4. So sánh một stage và multi-stage

Quét hai image `hello-go` của track cơ bản, ghi lại số dòng `Total`:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.77.0 image --severity HIGH,CRITICAL hello-go:single
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.77.0 image --severity HIGH,CRITICAL hello-go:multi
```

Thường `hello-go:single` có nhiều hơn hẳn: nó mang cả bộ công cụ Go và mọi gói của image `golang`. Image multi-stage chỉ còn Alpine và một file chạy. **Ít gói hơn = ít lỗ hổng hơn**: đó là lý do bảo mật của multi-stage, không chỉ là cho nhỏ.

## 5. Sửa và quét lại

Ba cách, từ dễ tới khó:

1. **Build lại với image nền mới nhất của cùng tag**: `docker build --pull -t hello-go:multi .` (`--pull` bắt Docker tải lại `alpine:…` thay vì dùng bản cũ trên máy). Nhiều lỗ hổng đã được vá trong bản mới của cùng tag.
2. **Nâng phiên bản**: ví dụ từ bản cũ `golang:1.25-alpine`, `alpine:3.22` lên bản track này dùng, `golang:1.27-alpine`, `alpine:3.24`. File chạy Go mang thư viện chuẩn của Go, nên Go cũ cũng bị báo lỗ hổng.
3. **Đổi image nền**: sang distroless ([bài 1](01-multi-stage-deep.md#5-chọn-image-nền)) để bớt hẳn gói.

Sửa xong thì **quét lại** và so số. Lỗ hổng `affected` (chưa có bản sửa) thì ghi lại, theo dõi, không phải lúc nào cũng xử lý được ngay. Thêm `--ignore-unfixed` để chỉ hiện những lỗ hổng sửa được.

## 6. [Tùy chọn: tài khoản] Docker Scout

**Docker Scout** là máy quét của Docker, có sẵn trong Docker Desktop, cần đăng nhập tài khoản Docker (miễn phí):

```bash
docker login
docker scout quickview hello-go:single
docker scout cves hello-go:single
```

**Đọc hiểu:** `quickview` tóm tắt số lỗ hổng theo mức và gợi ý image nền tốt hơn; `cves` liệt kê chi tiết. Không có tài khoản thì bỏ qua mục này, Trivy là đủ.

## 7. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Quét một lần lúc build rồi thôi | Lỗ hổng mới công bố mỗi ngày: quét lại định kỳ, build lại với `--pull` |
| Thấy 0 CRITICAL là nghĩ "an toàn tuyệt đối" | Máy quét chỉ biết lỗ hổng đã công bố |
| Sợ quá nên dừng hết vì một lỗ hổng `LOW` | Ưu tiên `CRITICAL`, `HIGH` có `Fixed Version` trước |

## 8. Ngoài thực tế

CI thường chạy Trivy sau bước build với `--exit-code 1 --severity CRITICAL`: có lỗ hổng CRITICAL là pipeline đỏ, image không được push. Docker Hub (khi bật Docker Scout cho repo) cũng quét định kỳ và báo khi image cũ có lỗ hổng mới. Ai sửa? Người giữ Dockerfile, thường bằng một PR nâng image nền.

## 9. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `unable to find the specified image "hello-go:single"` | Image chỉ ở máy bạn: thêm `-v /var/run/docker.sock:/var/run/docker.sock`; hoặc build lại `hello-go` |
| Lần đầu chạy lâu, tải nhiều | Đang tải cơ sở dữ liệu CVE; volume `trivy-cache` giữ lại cho lần sau |
| `TOOMANYREQUESTS` khi tải cơ sở dữ liệu | Chờ vài phút rồi chạy lại |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

## Tóm tắt

- CVE là mã số lỗ hổng đã công bố; mức độ từ `LOW` tới `CRITICAL`.
- `docker run … aquasec/trivy:<phiên bản> image <image>` quét không cần cài; image ở máy thì gắn socket Docker.
- Ít gói hơn thì ít lỗ hổng hơn; sửa bằng `--pull`, nâng hoặc đổi image nền, rồi quét lại.

**Nguồn:** [Trivy docs: Container image](https://trivy.dev/latest/docs/target/container_image/), [Trivy: installation bằng Docker](https://trivy.dev/latest/getting-started/installation/); Docker Docs, [Docker Scout quickstart](https://docs.docker.com/scout/quickstart/), [docker build --pull](https://docs.docker.com/reference/cli/docker/buildx/build/#pull).
