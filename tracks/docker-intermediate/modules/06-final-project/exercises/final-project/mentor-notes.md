## Khi review bài này

Làm theo thứ tự, ghi điểm cho từng tiêu chí của rubric:

1. **Đọc README như người lạ.** Chỉ dùng những gì README ghi. Thiếu bước tạo `.env`, thiếu lệnh `up --watch` hay cách bật profile là trừ ở tiêu chí README.
2. **Clone mới và chạy:** `cp .env.example .env`, `docker compose config --quiet`, `docker compose up -d --wait`, `docker compose ps`. Mọi service mặc định phải healthy; service trong profile (thường là `adminer`) **không** được chạy.
3. **Lúc code:** `docker compose up --watch`, sửa một chữ trong trang web, F5 thấy ngay. Sửa một chuỗi trong `hello-go/main.go`, chờ build lại, `curl` (Windows: `curl.exe`) thấy chuỗi mới. Thấy `rebuild` cho thư mục trang tĩnh thì vẫn chạy, nhưng góp ý đổi sang `sync` (nhanh hơn).
4. **Tách file:** mở `compose.yaml` tìm `include`; `docker compose --profile <tên> up -d` bật được service phụ.
5. **Image an toàn:** `docker compose exec web whoami` và `docker compose exec hello whoami` không in `root`. Đọc `hello-go/Dockerfile`: có ít nhất hai `FROM`, stage cuối không có bộ công cụ Go. Tự quét lại một image bằng lệnh Trivy của chương 2 (bài ["Quét lỗ hổng image"](../../../02-secure-images/lessons/03-image-scanning.md#2-chạy-trivy-bằng-docker)) với `--severity CRITICAL`. Số lỗ hổng thay đổi theo ngày, nên lệch vài HIGH so với PR là bình thường; CRITICAL mới xuất hiện sau ngày nộp thì **không trừ điểm**, chỉ nhắc.
6. **Phát hành:** `docker logout ghcr.io` rồi `docker pull` hai image trong README. Tag của `my-site` sau khi đổi cổng phải tăng MAJOR (`2.0.0`). Trong `compose.yaml` và `umami/compose.yaml`, mọi `image:` không phải của thành viên có dạng `tên:tag@sha256:…`; chạy `docker buildx imagetools inspect <tên:tag>` cho một image và so dòng `Digest:` trên cùng. Digest khớp một manifest con (một platform) thay vì index thì trừ một phần và giải thích.
7. **PR:** commit theo từng bước, có review của bạn khác với nhận xét cụ thể, thành viên đã trả lời hoặc sửa.
8. Xong thì `docker compose --profile <tên> down -v` và xóa image đã pull.

## Điểm cộng

Image nhiều nền tảng: `docker buildx imagetools inspect ghcr.io/<tên>/hello-go:<tag>` thấy `linux/amd64` và `linux/arm64`. Ghi nhận trong nhận xét, không cộng vào rubric, không trừ điểm nếu thiếu (phần này là [Tùy chọn: máy mạnh]).

## Lỗi hay gặp

- Watch báo `permission denied` khi sync: thư mục đích thuộc `root` trong khi container chạy uid 101. Gợi ý bước 1 của [bài hướng dẫn](../../lessons/01-project-guide.md#3-các-bước-gợi-ý) (`chown` thư mục, `COPY --chown`).
- `web` unhealthy sau khi đổi sang `nginx-unprivileged`: healthcheck và `ports` vẫn dùng cổng 80.
- `docker compose config` báo `variable is not set` hoặc `env file … not found` sau khi tách file: biến không có trong `.env` gốc lẫn `umami/.env`, hoặc `env_file: .env` trong `umami/compose.yaml` đang trỏ tới `umami/.env` (cần `../.env`). Chỉ về mục "Biến `${…}` trong file được include" của bài ["Tách compose.yaml"](../../../03-compose-dev/lessons/02-split-compose.md#1-include-gom-nhiều-file-thành-một-ứng-dụng) ở chương 3.
- Ghim digest của manifest `linux/amd64` thay vì index: chạy được trên Windows nhưng sai trên Mac chip Apple.
- Giữ tag `1.x` cho `my-site` sau khi đổi cổng: nhắc semver, đổi cổng là breaking change.
- Lộ bí mật (token, mật khẩu) trong lịch sử Git hay trong ảnh chụp: góp ý **riêng tư**, hướng dẫn đổi mật khẩu, thu hồi token. Không nêu giá trị bí mật trong nhận xét công khai.

## Góp ý nên tránh

- Đòi Kubernetes, Swarm, deploy lên máy chủ thật, HTTPS hay CI: ngoài phạm vi track ([chương 5](../../../05-under-the-hood/lessons/02-orchestration.md) chỉ dạy khái niệm orchestration).
- Đòi image `scratch` hay distroless cho `web`: nginx unprivileged trên Alpine là đủ.
- Đòi 0 lỗ hổng HIGH: rubric chỉ yêu cầu không còn CRITICAL.
- Chấm thiết kế giao diện.

## Khi nhận xét

Nêu ít nhất một điểm làm tốt và một điểm nên sửa, gắn với tiêu chí cụ thể. Bài chưa đạt: ghi rõ tiêu chí nào, lệnh nào để kiểm tra lại, để thành viên sửa và nộp lại.
