Áp dụng cả chương 2 lên app `hello-vite`: multi-stage có stage test, chạy không phải root, rồi quét lỗ hổng và ghi lại. Đánh dấu từng mục khi xong.

## Việc cần làm

1. Trong repo `docker-intermediate-labs`, tạo `hello-vite` theo bài ["Multi-stage cho ứng dụng thực tế"](../../lessons/01-multi-stage-deep.md) ([mục 2](../../lessons/01-multi-stage-deep.md#2-chuẩn-bị-app) và [3](../../lessons/01-multi-stage-deep.md#3-dockerfile-bốn-stage)).
2. Chạy test bằng `docker build --target test -t hello-vite:test .`. Làm test sai một lần (sửa chữ trong `greet.js`), thấy build thất bại, rồi sửa lại.
3. Đổi stage cuối sang `nginxinc/nginx-unprivileged:1.30-alpine` như bài "Chạy container không cần quyền root" ([mục 4](../../lessons/02-non-root-deep.md#4-web-server-không-cần-root)). Build và chạy:

   ```bash
   docker build -t hello-vite:secure .
   docker run -d -p 8080:8080 --name hello-vite hello-vite:secure
   docker exec hello-vite id
   ```

   Mở `http://localhost:8080`.
4. Quét `hello-vite:secure` bằng Trivy (mức `HIGH,CRITICAL`, gắn socket Docker vì image chỉ ở máy bạn).
5. Quét `hello-go:single` và `hello-go:multi` (cần thư mục `hello-go` của track cơ bản; chưa có thì chép `main.go`, `go.mod` và hai Dockerfile từ bài multi-stage của track đó).
6. Thử một cách sửa ở [mục 5 của bài "Quét lỗ hổng image"](../../lessons/03-image-scanning.md#5-sửa-và-quét-lại), quét lại.
7. Tạo `hello-vite/SECURITY.md` ghi bảng kết quả, ví dụ:

   ```text
   | Image              | HIGH | CRITICAL | Ghi chú                    |
   | ------------------ | ---- | -------- | -------------------------- |
   | hello-go:single    |      |          | có bộ công cụ Go           |
   | hello-go:multi     |      |          | chỉ alpine + file chạy     |
   | hello-vite:secure  |      |          | nginx unprivileged         |
   | sau khi sửa        |      |          | đã làm gì                  |
   ```

   Ghi thêm ngày quét: số liệu đổi theo thời gian. Commit và push.
8. Dọn dẹp: `docker rm -f hello-vite`.

## Tự kiểm tra hiểu bài

Trả lời được hai câu này bằng lời của bạn là đạt:

- Vì sao `docker build -t hello-vite .` không chạy test, và làm sao để CI chắc chắn test được chạy?
- Vì sao image multi-stage thường ít lỗ hổng hơn image một stage?

<details>
<summary>Gợi ý đáp án</summary>

- BuildKit chỉ build các stage mà stage cuối cần; `runtime` không cần `test`. CI chạy `docker build --target test .` trước, qua rồi mới build image phát hành.
- Image cuối chỉ có image nền nhỏ và sản phẩm build. Bộ công cụ build và hàng trăm gói đi kèm bị bỏ lại, nên máy quét có ít gói để tìm lỗ hổng.

Đọc đáp án vẫn chưa hiểu? Nhắn mentor, đừng chỉ hỏi AI.

</details>

<details>
<summary>Gợi ý nếu bị lỗi</summary>

- Trang không mở: chạy với `-p 8080:8080` (bản unprivileged nghe 8080).
- Trivy báo không tìm thấy image: thiếu `-v /var/run/docker.sock:/var/run/docker.sock`.
- `npm ci` lỗi: tạo lại `package-lock.json` bằng lệnh ở [mục 2 của bài học](../../lessons/01-multi-stage-deep.md#2-chuẩn-bị-app).
- Vẫn kẹt: nhắn mentor, công khai hay **nhắn riêng** đều được.

</details>
