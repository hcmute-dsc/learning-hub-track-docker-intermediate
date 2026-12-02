---
uid: 01a2316f-3cf0-79b1-81c2-5eb06b450416
slug: docker-hub-vs-ghcr
title: "Docker Hub và GHCR"
estimatedMinutes: 25
objectives:
  - "So sánh Docker Hub và GHCR: tài khoản, mặc định public/private, giới hạn pull, quyền theo tổ chức"
  - "Tạo access token Docker Hub quyền tối thiểu và push cùng một image lên cả hai registry"
  - "Phân biệt image chính thức, image của nhà phát hành đã xác minh và image của người lạ khi chọn image nền"
prerequisites:
  - docker-intermediate/release-images/multi-platform
authors: [github:TienNHM]
terms: [access token, rate limit, namespace, Docker Official Image, Verified Publisher, typosquatting]
---

# Docker Hub và GHCR

Track cơ bản đưa image lên **GHCR** (GitHub Container Registry) và chỉ nhắc Docker Hub trong ba câu. Bài này so sánh hai registry, và chỉ cách chọn image nền đáng tin trên Docker Hub.

## 1. So sánh nhanh

| | Docker Hub (`docker.io`) | GHCR (`ghcr.io`) |
| --- | --- | --- |
| Tài khoản | Docker ID, đăng ký riêng | Tài khoản GitHub bạn đã có |
| Tên image | `ten-ban/hello-go` (không ghi registry cũng được) | `ghcr.io/ten-ban/hello-go` (phải ghi `ghcr.io/`) |
| Repo mới tạo bằng `push` | **Public** (mặc định, đổi được trong cài đặt tài khoản) | **Private**, phải tự đổi sang public |
| Đăng nhập dòng lệnh | Personal access token của Docker | PAT của GitHub, quyền `write:packages` |
| Giới hạn pull | Có **rate limit**, chặt hơn khi chưa đăng nhập | Image public pull thoải mái |
| Quyền theo tổ chức | Organization và team của Docker (gói trả phí) | Theo organization, team và repo của GitHub |
| Hợp khi | Phát hành image công khai cho mọi người, như image chính thức | Image gắn với một repo GitHub, nhóm đã làm việc trên GitHub |

**Namespace** (*không gian tên*) là phần trước dấu `/`: tên tài khoản hoặc tổ chức sở hữu image. `ten-ban/hello-go` thuộc namespace `ten-ban`. Image chính thức như `nginx` thật ra nằm ở namespace đặc biệt `library`: `docker.io/library/nginx`.

**Rate limit** (*giới hạn tần suất*) là số lần pull tối đa trong một khoảng thời gian. Theo tài liệu Docker Hub (đọc ngày 01/12/2026), người chưa đăng nhập được 100 lần pull mỗi 6 giờ cho mỗi địa chỉ IP; tài khoản miễn phí (Personal) đã đăng nhập được 200. Cả phòng lab dùng chung một IP thì hết rất nhanh. Số liệu có thể đổi: xem [trang Usage and limits](https://docs.docker.com/docker-hub/usage/).

## 2. [Tùy chọn: tài khoản] Tạo access token Docker Hub

Phần này cần tài khoản Docker Hub (miễn phí). Không muốn tạo tài khoản thì đọc để biết, rồi qua [mục 4](#4-chọn-image-nền-tin-ai).

**Access token** (*mã truy cập*) là chuỗi bí mật dùng thay mật khẩu khi đăng nhập từ dòng lệnh, giống PAT của GitHub: có quyền giới hạn, có hạn dùng, lộ thì thu hồi.

1. Đăng nhập [Docker Hub](https://hub.docker.com), bấm ảnh đại diện → **Account settings** → **Personal access tokens** → **Generate new token**.
2. **Description**: ghi việc dùng token, ví dụ `laptop-hoc-docker`. **Expiration date**: 30 ngày.
3. **Access permissions**: chọn quyền đọc và ghi (**Read & Write**). Không chọn quyền xóa (**Delete**) khi chưa cần. Tên nút trên web có thể đổi theo thời gian, ý chính là: quyền vừa đủ, có hạn dùng.
4. Bấm **Generate**, chép token. Trang này chỉ hiện token **một lần**.

Đăng nhập:

```bash
docker login -u ten-ban
```

**Đọc hiểu:** không ghi registry thì Docker hiểu là Docker Hub. `-u` = *username*. Khi được hỏi `Password:`, dán **token**, không dán mật khẩu tài khoản. Thấy `Login Succeeded` là xong.

## 3. [Tùy chọn: tài khoản] Push cùng một image lên hai nơi

Cách gọn nhất: thêm tag thứ hai ngay lúc build nhiều nền tảng ở [bài trước](02-multi-platform.md#4-build-và-push-hai-nền-tảng-trong-một-lệnh).

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/ten-ban/hello-go:1.0.1 -t ten-ban/hello-go:1.0.1 --push .
```

**Đọc hiểu:** `-t` lặp lại được: một lần build, push lên **hai** registry. Đã đăng nhập cả hai thì cả hai nhận đủ hai nền tảng. Build lại từ cache nên rất nhanh.

Image đã có trên GHCR và không muốn build lại? Chép thẳng giữa hai registry, không cần pull về máy:

```bash
docker buildx imagetools create -t ten-ban/hello-go:1.0.1 ghcr.io/ten-ban/hello-go:1.0.1
```

**Đọc hiểu:** `imagetools create` tạo image index mới ở tên đích (`-t`) từ image nguồn, chép cả các nền tảng. Kiểm tra bằng `docker buildx imagetools inspect ten-ban/hello-go:1.0.1`: phải thấy đủ các nền tảng như bản trên GHCR. Digest của index **thường giống** bản trên GHCR, vì danh sách manifest giống nhau, nhưng không phải lúc nào cũng vậy: `imagetools create` viết lại index, và có thể thêm hoặc bớt chú thích (*annotation*) hay đổi kiểu (*media type*), làm digest của index khác đi. Digest của từng manifest nền tảng (`linux/amd64`, `linux/arm64`) thì giữ nguyên. Lúc ghim, lấy digest từ đúng registry bạn sẽ pull.

Xong thì `docker logout` (Docker Hub) để máy không giữ token lâu hơn cần.

## 4. Chọn image nền: tin ai?

Trên Docker Hub, ai cũng push được image. Gõ tìm `nginx` sẽ ra hàng trăm kết quả. Nhìn **huy hiệu** cạnh tên:

| Loại | Nhận biết | Ai làm | Tin được đến đâu |
| --- | --- | --- | --- |
| **Docker Official Image** | Huy hiệu "Docker Official Image", tên không có `/` (`nginx`, `postgres`) | Docker cùng nhóm phát triển phần mềm, Dockerfile công khai | Cao: được vá thường xuyên, có tài liệu |
| **Verified Publisher** | Huy hiệu "Verified Publisher" (ví dụ `grafana/grafana`) | Công ty đã được Docker xác minh | Cao: đúng là hãng đó phát hành |
| Docker-Sponsored Open Source | Huy hiệu tương ứng | Dự án mã nguồn mở được Docker tài trợ | Khá: xem thêm repo nguồn |
| Image của người lạ | Không huy hiệu, `ten-ai-do/nginx-xin` | Bất kỳ ai | Thấp: có thể cũ, có thể chứa mã độc |

Trước khi dùng image không có huy hiệu, kiểm tra ít nhất:

- có link tới **mã nguồn và Dockerfile** không, và Dockerfile làm gì;
- lần cập nhật cuối: hai năm chưa cập nhật nghĩa là hai năm chưa vá lỗ hổng;
- quét bằng Trivy như chương 2 (`secure-images`, bài ["Quét lỗ hổng image"](../../02-secure-images/lessons/03-image-scanning.md)).

Cẩn thận **typosquatting** (*chiếm tên gõ nhầm*): kẻ xấu đặt tên image gần giống image nổi tiếng, như `ngnix` thay vì `nginx`, chờ người gõ nhầm. Chép tên image từ trang chính thức, đừng gõ theo trí nhớ.

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Push lên Docker Hub mà tưởng mặc định private như GHCR | Repo Docker Hub mới tạo thường là public; kiểm tra không có `.env` trong image trước khi push |
| Đăng nhập Docker Hub bằng mật khẩu tài khoản | Dùng access token quyền tối thiểu |
| Chọn image nền nhiều sao nhất | Ưu tiên Official Image và Verified Publisher, rồi mới xét sao |

## 6. Ngoài thực tế

Dự án mã nguồn mở hay phát hành **cả hai** nơi; CI push bằng token lưu trong secret, không dùng token cá nhân của một thành viên. Nhóm ở công ty thường chọn registry gắn với nơi lưu code (GHCR khi dùng GitHub) hoặc của cloud đang dùng, và chỉ cho dùng image nền chính thức hoặc từ danh sách đã duyệt.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `unauthorized: incorrect username or password` | Dán token chưa đủ hoặc token hết hạn; tạo token mới |
| `denied: requested access to the resource is denied` | Namespace sai (`ten-ban` phải là Docker ID của bạn), hoặc token chỉ có quyền Read |
| `toomanyrequests: You have reached your pull rate limit` | Đăng nhập Docker Hub rồi pull lại, hoặc chờ vài giờ |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)). **Che token** trước khi gửi |

Nguồn: [Docker docs: Personal access tokens](https://docs.docker.com/security/access-tokens/), [Docker Hub usage and limits](https://docs.docker.com/docker-hub/usage/), [Trusted content](https://docs.docker.com/docker-hub/image-library/trusted-content/), [GitHub: Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

## Tóm tắt

- Docker Hub hợp phát hành công khai, có rate limit; GHCR gắn với GitHub, mặc định private.
- Đăng nhập dòng lệnh bằng token quyền tối thiểu; một lệnh `buildx build` có thể push lên cả hai nơi.
- Image nền: ưu tiên Docker Official Image và Verified Publisher, kiểm tra nguồn và quét lỗ hổng với image của người lạ.
