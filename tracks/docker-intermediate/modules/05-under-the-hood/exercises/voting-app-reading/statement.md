Đọc hiểu một ứng dụng thật có năm service, viết bằng ba ngôn ngữ, do chính Docker làm mẫu: [`dockersamples/example-voting-app`](https://github.com/dockersamples/example-voting-app). Bạn không sửa code. Việc của bạn là **chạy nó, rồi đọc file để trả lời câu hỏi**, như khi mới vào một nhóm và nhận một repo lạ.

Cần khoảng **2 GB RAM trống** và vài GB ổ đĩa. Lần đầu build tải khá nhiều image (Python, Node.js, .NET), có thể mất 5–15 phút tùy mạng. Máy yếu: đóng bớt trình duyệt, ứng dụng khác trước khi chạy.

## Các bước

1. **Clone và chạy.**

   ```bash
   git clone https://github.com/dockersamples/example-voting-app.git
   cd example-voting-app
   git switch --detach 63e9150
   docker compose up -d --wait
   docker compose ps
   ```

   **Đọc hiểu:** `git switch --detach 63e9150` đưa repo về **đúng commit** mà đáp án bên dưới dựa vào (*detach* = *tách ra*: không đứng trên nhánh nào, chỉ để đọc, bạn không commit gì nên không sao). Repo gốc vẫn có thể đổi sau này; ghim commit giúp câu hỏi và đáp án luôn khớp. File Compose của repo này tên `docker-compose.yml` (tên cũ, Compose vẫn tự tìm thấy). `--wait` chờ các service có healthcheck chuyển sang `healthy` rồi mới trả lời.

2. **Dùng thử.** Mở <http://localhost:8080>, bình chọn "Cats" hoặc "Dogs". Mở <http://localhost:8081> xem kết quả. Đổi lựa chọn ở trang 8080, kết quả đổi theo. (Mỗi trình duyệt chỉ tính một phiếu.)

3. **Đọc file.** Mở `docker-compose.yml`, `README.md`, các `Dockerfile` trong `vote/`, `result/`, `worker/`. Dùng thêm các lệnh đã học:

   ```bash
   docker compose config --services
   docker network ls
   docker volume ls
   docker compose logs worker
   ```

   **Đọc hiểu:** `config --services` in tên mọi service khai báo trong file; `network ls`, `volume ls` cho thấy Compose đã tạo network và volume nào (tên có tiền tố `example-voting-app_`); `logs worker` cho thấy worker đang xử lý phiếu.

4. **Trả lời câu hỏi** ở mục dưới, viết ra giấy hoặc file của bạn, **trước** khi mở đáp án.

5. **Vẽ sơ đồ** luồng dữ liệu: phiếu đi từ trình duyệt tới trang kết quả qua những service nào. Mermaid, giấy rồi chụp ảnh, hay công cụ nào cũng được.

6. **Dọn:** `docker compose down -v`. Bạn sẽ mất các phiếu đã bầu: câu hỏi 6 giải thích vì sao.

## Câu hỏi

1. Chạy mặc định có mấy service? Mỗi service viết bằng ngôn ngữ gì, hoặc dùng image gì?
2. File khai báo thêm service `seed`. Vì sao nó **không** chạy ở bước 1? Lệnh nào bật nó?
3. Có mấy network? Service nào nằm ở cả hai? Vì sao `worker` chỉ cần một?
4. Service nào có healthcheck, và mỗi healthcheck kiểm tra bằng cách nào?
5. Service nào chờ service nào bằng `condition: service_healthy`?
6. Dữ liệu bình chọn cuối cùng nằm ở đâu? `docker compose down -v` xóa gì?
7. `vote` mở cổng 8080, `result` mở 8081 và `127.0.0.1:9229`. Cổng 9229 để làm gì, và vì sao chỉ mở trên `127.0.0.1`?
8. Tìm một chỗ dùng kiến thức [chương 4](../../../04-release-images/lessons/02-multi-platform.md#5-cross-compile-với-buildplatform-và-targetarch) (`BUILDPLATFORM`, `TARGETARCH`), và một chỗ chọn **build target** (một stage cụ thể của Dockerfile).
9. Nếu đưa ứng dụng này lên nhiều máy, file nào trong repo bạn sẽ đọc tiếp? (bài ["Orchestration là gì"](../../lessons/02-orchestration.md))

<details>
<summary>Đáp án gợi ý</summary>

Đáp án viết theo repo ở commit `63e9150` (tháng 10/2024), đúng commit bạn đã `git switch` ở bước 1. Quên bước đó mà thấy file khác đáp án thì chạy `git switch --detach 63e9150` rồi đọc lại. Commit này còn dùng image `dotnet/sdk:7.0` đã hết hỗ trợ: dùng để đọc hiểu thì được, đừng chép vào dự án thật.

1. **5 service:** `vote` (Python, Flask), `result` (Node.js), `worker` (.NET, C#), `redis` (image `redis:alpine`), `db` (image `postgres:15-alpine`).
2. `seed` có `profiles: ["seed"]`, nên chỉ chạy khi bật profile đó: `docker compose --profile seed up -d`. Nó gửi 3.000 phiếu vào `vote` để thử tải.
3. Hai network: `front-tier` và `back-tier`. `vote` và `result` nằm ở cả hai (nhận người dùng ở phía trước, nói chuyện với Redis, Postgres ở phía sau). `worker` chỉ nói chuyện với `redis` và `db`, không phục vụ trình duyệt, nên chỉ cần `back-tier`.
4. `vote`: `curl -f http://localhost` bên trong container (có `interval`, `timeout`, `retries`, `start_period`). `redis`: script `/healthchecks/redis.sh` gửi `PING`, chờ `PONG`. `db`: script `/healthchecks/postgres.sh` chạy `SELECT 1`. Hai script nằm ở thư mục `healthchecks/`, được gắn vào container bằng bind mount. `result` và `worker` không có healthcheck.
5. `vote` chờ `redis`; `result` chờ `db`; `worker` chờ cả `redis` và `db`; `seed` chờ `vote`.
6. Luồng: `vote` → `redis` (hàng đợi) → `worker` → `db` (Postgres) → `result` đọc và hiển thị. Dữ liệu cuối cùng nằm trong named volume `db-data` gắn vào `/var/lib/postgresql/data`. `down -v` xóa volume đó, nên mất mọi phiếu.
7. 9229 là cổng **debugger** của Node.js (`nodemon --inspect=0.0.0.0`), để gắn trình gỡ lỗi từ VS Code. Mở trên `127.0.0.1` để chỉ chính máy bạn vào được: debugger chạy được code tùy ý, không được để máy khác trong mạng truy cập.
8. `worker/Dockerfile`: `FROM --platform=${BUILDPLATFORM} mcr.microsoft.com/dotnet/sdk:7.0 AS build`, rồi `dotnet restore -a $TARGETARCH`, đúng kiểu cross-compile của [chương 4](../../../04-release-images/lessons/02-multi-platform.md#5-cross-compile-với-buildplatform-và-targetarch). `docker-compose.yml`: service `vote` có `build: target: dev`, chọn stage `dev` (có tự tải lại code) thay vì stage `final` dùng `gunicorn`.
9. `docker-stack.yml` (Swarm, có `deploy: replicas: 2`) và thư mục `k8s-specifications/` (Kubernetes). README hướng dẫn cả hai.

Đọc đáp án vẫn chưa hiểu? Nhắn mentor, đừng chỉ hỏi AI.

</details>

<details>
<summary>Gợi ý nếu bị lỗi</summary>

- `port is already allocated`: cổng 8080 hoặc 8081 đang bị chiếm (thường là bài trước chưa dọn). `docker ps` tìm container đó, `docker rm -f` nó, rồi chạy lại.
- Build rất lâu hoặc máy treo: thiếu RAM. Đóng bớt ứng dụng; trong Docker Desktop, Settings → Resources, cho Docker ít nhất 4 GB.
- `--wait` báo `container … is unhealthy`: xem `docker compose logs <tên-service>`, rồi `docker inspect --format "{{json .State.Health}}" <tên-container>` để đọc lịch sử healthcheck.
- Bình chọn mà trang 8081 không đổi: xem `docker compose logs worker`; worker phải in dòng xử lý phiếu.
- Vẫn kẹt: nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../../docs/setup.md#6-hỏi-ở-đâu)).

</details>
