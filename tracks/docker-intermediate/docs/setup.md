Làm các bước dưới đây **một lần**, trước bài học đầu tiên. Nếu đã cài Docker cho track [Docker và Compose cơ bản](https://learn.hcmute-dsc.io.vn/tracks/docker-basics), bạn chỉ cần kiểm tra phiên bản ở [mục 3](#3-tự-kiểm-tra), mất khoảng 10 phút.

Track này coi như bạn đã xong track cơ bản: biết `docker build`, `docker run`, Dockerfile, multi-stage, `.dockerignore`, Compose, `.env` và healthcheck.

## 1. Chuẩn bị chung

**Terminal.** Trên Windows, track này dùng **PowerShell** (mở Start, gõ "PowerShell"; Windows Terminal hiển thị tiếng Việt tốt hơn). macOS và Linux dùng **Terminal**. Lệnh nào khác nhau giữa hai loại, bài học hiện thành các tab **Windows / macOS / Linux**: chọn tab đúng máy bạn rồi chép lệnh.

Trên Windows, **đừng dùng Git Bash** để gõ lệnh Docker: Git Bash tự đổi đường dẫn bắt đầu bằng `/` thành đường dẫn Windows, làm lệnh `-v` và `-w` báo lỗi lạ.

**Git.**

- **Windows**: tải [Git for Windows](https://git-scm.com/download/win), giữ các lựa chọn mặc định.
- **macOS**: chạy `xcode-select --install` trong Terminal.
- **Ubuntu**: `sudo apt install git`.

Rồi khai báo tên và email. Git ghi chúng vào mỗi commit; thiếu thì commit báo lỗi `Author identity unknown`. Dùng email của tài khoản GitHub:

```bash
git config --global user.name "Tên của bạn"
git config --global user.email "email-github-cua-ban@example.com"
```

**Tài khoản GitHub** ([đăng ký](https://github.com/signup)): bài thực hành lưu trong repo `docker-intermediate-labs` của bạn. Tham gia **Discord của CLB** để hỏi bài.

**Trình soạn thảo:** [VS Code](https://code.visualstudio.com/). Khi tạo file script `.sh` trên Windows, để kiểu xuống dòng là **LF** (góc dưới bên phải VS Code), không phải `CRLF`.

**Không cần cài Node hay Go.** Mọi lệnh `npm`, `go` trong track đều chạy trong container.

**Mấy lệnh khác nhau trên Windows** (gặp trong bài thì quay lại đây):

| Việc | macOS / Linux | Windows PowerShell |
| --- | --- | --- |
| gọi HTTP | `curl` | `curl.exe` (gõ `curl` sẽ ra một lệnh khác của PowerShell) |
| thư mục hiện tại trong `-v` | `"${PWD}:/app"` | `"${PWD}:/app"` (giống nhau) |
| đặt biến môi trường | `export X=1` | `$env:X = "1"` |
| đo thời gian một lệnh | `time docker stop web` | `Measure-Command { docker stop web }` |

## 2. Cài hoặc cập nhật Docker

**Máy cần:** RAM 8 GB trở lên, ổ đĩa trống ít nhất 15 GB (track dùng thêm image Node, Trivy và cơ sở dữ liệu lỗ hổng). [Chương 3](../modules/03-compose-dev/lessons/01-compose-watch.md) chạy app, Umami và Postgres cùng lúc, cần khoảng 2 GB RAM trống.

- **Windows, macOS:** dùng [Docker Desktop](https://docs.docker.com/desktop/) **bản mới** (đã cài thì mở Docker Desktop → **Check for updates**). Cách cài từ đầu (WSL2, chip Apple) xem tab **Chuẩn bị máy** của [track cơ bản](https://learn.hcmute-dsc.io.vn/tracks/docker-basics).
- **Linux:** [Docker Engine](https://docs.docker.com/engine/install/) bản mới cùng gói `docker-buildx-plugin` và `docker-compose-plugin`. Lệnh `docker init` và Docker Scout ([chương 1](../modules/01-dockerfile-deep/lessons/03-build-cache-tools.md#4-docker-init-đọc-đừng-chép-mù), [chương 2](../modules/02-secure-images/lessons/03-image-scanning.md#6-tùy-chọn-tài-khoản-docker-scout)) chỉ có trong Docker Desktop; các mục đó có ghi chú cách bỏ qua.

Track cần:

| Thành phần | Tối thiểu | Vì sao |
| --- | --- | --- |
| Docker Compose | **2.23** | Compose Watch (`develop.watch`, `up --watch`) ở [chương 3](../modules/03-compose-dev/lessons/01-compose-watch.md), kể cả `action: sync+restart` (có từ 2.23.0); `include` cần 2.20 |
| Docker Engine | 25 | `start_interval` của healthcheck ở chương 3 |
| Buildx | có sẵn trong Docker Desktop | `RUN --mount`, `--target`, builder ở [chương 1](../modules/01-dockerfile-deep/lessons/03-build-cache-tools.md)–[2](../modules/02-secure-images/lessons/01-multi-stage-deep.md) |

## 3. Tự kiểm tra

```bash
docker version --format '{{.Server.Version}}'
docker compose version
docker buildx version
docker run --rm hello-world
```

Kết quả mong đợi:

- dòng đầu là số phiên bản Engine từ `25` trở lên;
- `Docker Compose version v2.23` trở lên (máy mới có thể hiện `v5.x`, cũng được);
- `github.com/docker/buildx v0.x …`;
- `Hello from Docker!`.

**Đọc hiểu:** `docker version` in phiên bản của client (lệnh `docker`) và server (Docker Engine); `--format` chỉ lấy phiên bản server. Hai lệnh `version` sau kiểm tra plugin Compose và Buildx. `hello-world` kiểm tra cả chuỗi từ lệnh tới kernel.

## 4. Tài khoản (tùy chọn)

Phần đánh dấu **[Tùy chọn: tài khoản]** trong bài cần thêm tài khoản Docker (miễn phí, [đăng ký](https://app.docker.com/signup)), ví dụ Docker Scout ở [chương 2](../modules/02-secure-images/lessons/03-image-scanning.md#6-tùy-chọn-tài-khoản-docker-scout). Không có tài khoản vẫn hoàn thành được track.

Phần đánh dấu **[Tùy chọn: máy mạnh]** cần nhiều RAM hoặc CPU. Máy yếu thì đọc và làm phần nhẹ hơn mà bài gợi ý, hoặc dùng GitHub Codespaces như ghi ở tab **Chuẩn bị máy** của [track cơ bản](https://learn.hcmute-dsc.io.vn/tracks/docker-basics).

**GHCR ([chương 4](../modules/04-release-images/lessons/01-digest-and-pinning.md) và [dự án cuối](../modules/06-final-project/lessons/01-project-guide.md)).** Dùng lại Personal Access Token (classic) quyền `write:packages` như chương 7 của track cơ bản, đăng nhập bằng `docker login ghcr.io`. Không dán token vào bài nộp hay Discord.

**Build nhiều nền tảng trên Linux ([chương 4](../modules/04-release-images/lessons/02-multi-platform.md)).** Docker Desktop có sẵn giả lập QEMU. Docker Engine trên Linux cần cài một lần:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

## 5. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `unknown flag: --watch` | Compose cũ hơn 2.23: cập nhật Docker Desktop (hoặc gói `docker-compose-plugin` trên Linux) |
| `Cannot connect to the Docker daemon` | Docker Desktop chưa chạy: mở nó, chờ **Engine running** |
| Chữ tiếng Việt trong PowerShell bị lỗi | Dùng Windows Terminal, hoặc chạy `chcp 65001` |

## 6. Hỏi ở đâu

**Không có câu hỏi nào là ngớ ngẩn.** Mentor viết track này vì muốn bạn hỏi. Câu bạn đang thắc mắc, chắc chắn có người khác cũng đang thắc mắc.

- **Hỏi chung:** kênh Discord của track Docker trên server CLB. Hỏi ở đây thì người khác cũng học được từ câu trả lời.
- **Hỏi riêng:** ngại hỏi trước mọi người thì nhắn riêng (DM) cho mentor trên Discord: **@TienNHM**. Hỏi riêng cũng hoàn toàn bình thường.
- **Sau khi nộp bài:** trả lời ngay trong mục "Trao đổi với mentor" dưới nhận xét của bài.

Mọi người trong CLB theo [Quy tắc ứng xử](https://github.com/hcmute-dsc/.github/blob/master/CODE_OF_CONDUCT.md): không ai được chê câu hỏi của bạn, và câu hỏi riêng được giữ kín. Bị đối xử không đúng thì nhắn riêng Ban chủ nhiệm trên Discord.

Khi hỏi, gửi kèm: bạn đang ở bài nào, lệnh đã chạy, và ảnh chụp lỗi. Nếu lỗi có mật khẩu, token hay nội dung file `.env` (kể cả kết quả của `docker compose config`, vì nó in cả mật khẩu) thì **che phần đó** trước khi gửi.
