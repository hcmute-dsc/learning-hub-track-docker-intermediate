Làm lại app `hello-node` của bài ["BuildKit, Buildx, builder và cache mount"](../../lessons/03-build-cache-tools.md), rồi kiểm tra từng điều chương 1 đã dạy. Đánh dấu từng mục khi xong.

Repo `docker-intermediate-labs` bạn tạo ở bài này sẽ dùng tiếp ở [chương 2](../../../02-secure-images/lessons/01-multi-stage-deep.md), [chương 3](../../../03-compose-dev/lessons/01-compose-watch.md) và [dự án cuối track](../../../04-final-project/lessons/01-project-guide.md).

## Việc cần làm

1. Tạo repo **public** hoặc **private** tên `docker-intermediate-labs` trên GitHub, clone về máy. Tạo thư mục `hello-node` với đủ file như [mục 2](../../lessons/03-build-cache-tools.md#2-chuẩn-bị-app-node) và [3](../../lessons/03-build-cache-tools.md#3-cache-mount) của bài học. Thêm `.gitignore` có dòng `node_modules` và `.env`.
2. Build và chạy:

   ```powershell os=windows
   docker build --build-arg APP_VERSION=1.0.0 -t hello-node:1.0.0 .
   docker run -d -p 3000:3000 --name hello-node hello-node:1.0.0
   curl.exe http://localhost:3000
   ```

   ```bash os=macos,linux
   docker build --build-arg APP_VERSION=1.0.0 -t hello-node:1.0.0 .
   docker run -d -p 3000:3000 --name hello-node hello-node:1.0.0
   curl http://localhost:3000
   ```
3. Đọc lại `ENV` của image bằng `docker image inspect --format '{{json .Config.Env}}' hello-node:1.0.0`.
4. Chạy thêm một container ở cổng khác, **không build lại**:

   ```powershell os=windows
   docker run -d -e PORT=4000 -p 4000:4000 --name hello-node-4000 hello-node:1.0.0
   curl.exe http://localhost:4000
   ```

   ```bash os=macos,linux
   docker run -d -e PORT=4000 -p 4000:4000 --name hello-node-4000 hello-node:1.0.0
   curl http://localhost:4000
   ```

5. Xem PID 1 và thử tắt:

   ```bash
   docker exec hello-node ps
   docker stop hello-node
   ```

   `ps` (*process status*, trạng thái tiến trình) liệt kê các tiến trình đang chạy trong container. Dòng có `PID` bằng `1` phải là `node src/server.js`. `docker stop` xong trong 1–2 giây nhờ dạng exec và dòng `process.on('SIGTERM', …)`.
6. Thêm thư viện `dayjs` (lệnh ở [mục 3 bài học](../../lessons/03-build-cache-tools.md#3-cache-mount)), build lại với `APP_VERSION=1.0.1`. Trong log build, tìm bước `npm ci`: nó chạy lại, không có chữ `CACHED`.
7. Dọn dẹp: `docker rm -f hello-node hello-node-4000`. Commit và push thư mục `hello-node`.

## Tự kiểm tra hiểu bài

Trả lời được hai câu này bằng lời của bạn là đạt:

- Vì sao bước 4 đổi được cổng mà không build lại, còn muốn đổi `APP_VERSION` mặc định trong image thì phải build lại?
- Ở bước 6, layer cache và cache mount, cái nào bị mất, cái nào giúp build nhanh?

<details>
<summary>Gợi ý đáp án</summary>

- `PORT` là biến môi trường đọc **lúc chạy**, `-e` đè được. `APP_VERSION` mặc định được ghi vào image **lúc build** qua `ARG` → `ENV`, nên muốn đổi giá trị trong image phải build lại (vẫn có thể đè lúc chạy bằng `-e APP_VERSION=…`).
- Layer cache của bước `npm ci` mất vì `package-lock.json` đổi. Cache mount `/root/.npm` vẫn còn gói `express` đã tải, nên chỉ tải `dayjs`.

Đọc đáp án vẫn chưa hiểu? Nhắn mentor, đừng chỉ hỏi AI.

</details>

<details>
<summary>Gợi ý nếu bị lỗi</summary>

- `port is already allocated`: container cũ còn chạy; `docker rm -f hello-node`.
- `npm ci` báo lỗi file lock: chạy lại lệnh tạo `package-lock.json` sau khi sửa `package.json`.
- `docker exec … ps` báo `No such container`: container đã dừng; xem lỗi bằng `docker logs hello-node`.
- Vẫn kẹt: nhắn mentor, công khai hay **nhắn riêng** đều được.

</details>
