Ghép cả chương 3 thành một môi trường code hoàn chỉnh cho `hello-node`: một lệnh là chạy, sửa code là thấy, công cụ phụ chỉ bật khi cần. Đánh dấu từng mục khi xong.

## Việc cần làm

1. Trong `docker-intermediate-labs/hello-node`, làm theo bài "Compose Watch" ([mục 2](../../lessons/01-compose-watch.md#2-chuẩn-bị-app)): thêm `config/greeting.txt`, sửa `src/server.js` và `COPY --chown` trong `Dockerfile`.
2. Tạo cấu trúc file như bài ["Tách compose.yaml"](../../lessons/02-split-compose.md) (mục 1–3): `compose.yaml` chính có `include`, `compose.override.yaml` có `develop.watch`, `analytics/compose.yaml` có Umami, Postgres và `adminer` với `profiles: [tools]`.
3. Bí mật: thêm `analytics/.env` vào `.gitignore`. Tạo `analytics/.env.example` cùng tên biến nhưng giá trị mẫu (`POSTGRES_PASSWORD=doi-mat-khau-nay`), để người clone biết cần biến gì.
4. Chạy và thử cả ba action:

   ```bash
   docker compose up --build --watch
   ```

   Sửa `src/server.js`, `config/greeting.txt`, rồi thêm một thư viện. Mỗi lần, gọi app để thấy thay đổi:

   ```powershell os=windows
   curl.exe http://localhost:3000
   ```

   ```bash os=macos,linux
   curl http://localhost:3000
   ```

   Mở Umami ở `http://localhost:3001`.
5. Ở terminal khác, bật công cụ phụ: `docker compose --profile tools up -d`, mở `http://localhost:8090`, đăng nhập Postgres.
6. Kiểm tra kết quả gộp: `docker compose config`, rồi `docker compose -f compose.yaml config`, so phần `command` của `web`.
7. Thêm healthcheck cho `web` (bài "Gỡ lỗi Compose nâng cao", [mục 1](../../lessons/03-compose-debugging-deep.md#1-healthcheck-kiểm-tra-từ-đâu)). Tự tạo **một** trong hai ca: sai cổng hoặc `HOST: 127.0.0.1`. Gỡ theo thứ tự `ps` → `logs` → `exec` → `curl`, sửa lại, rồi đọc `.State.Health` bằng `docker inspect`.
8. Viết `hello-node/README.md` ngắn: lệnh chạy lúc code, lệnh chạy như thật (`-f compose.yaml`), lệnh bật công cụ phụ, và cần tạo `analytics/.env` từ file mẫu.
9. `docker compose --profile tools down`. Commit và push (kiểm tra `git status` không có `analytics/.env`).

## Tự kiểm tra hiểu bài

Trả lời được ba câu này bằng lời của bạn là đạt:

- Vì sao `config/greeting.txt` dùng `sync+restart` còn `src/` chỉ cần `sync`?
- `include` khác `compose.override.yaml` ở điểm nào?
- Vì sao container `healthy` mà người dùng vẫn có thể không vào được?

<details>
<summary>Gợi ý đáp án</summary>

- App chỉ đọc `greeting.txt` một lần lúc khởi động, nên chép vào thôi chưa đủ, phải khởi động lại. File `.js` trong `src/` thì `node --watch` tự nạp lại.
- `include` ghép các phần **khác nhau** (app của bạn và phần phân tích), mỗi file giữ thư mục riêng, trùng tên là lỗi. Override chỉnh **cùng một service** (thêm Watch lúc code), file sau đè file trước.
- Healthcheck chạy bên trong container. Người dùng đi từ ngoài qua cổng publish: sai cổng hoặc app chỉ nghe `127.0.0.1` thì bên trong vẫn ổn mà bên ngoài không vào được.

Đọc đáp án vẫn chưa hiểu? Nhắn mentor, đừng chỉ hỏi AI.

</details>

<details>
<summary>Gợi ý nếu bị lỗi</summary>

- `unknown flag: --watch`: cập nhật Docker Desktop (Compose 2.23 trở lên).
- Umami khởi động lâu, `db` chưa healthy: chờ thêm, xem `docker compose logs db`.
- `port is already allocated`: còn container của bài trước; `docker ps` rồi `docker rm -f <tên>`.
- [Tùy chọn: máy mạnh] Chạy Umami + Postgres + Watch cùng lúc cần khoảng 2 GB RAM trống. Máy yếu thì chỉ chạy `docker compose up --build --watch web` khi thử Watch, rồi tắt và chạy phần phân tích riêng.
- Vẫn kẹt: nhắn mentor, công khai hay **nhắn riêng** đều được.

</details>
