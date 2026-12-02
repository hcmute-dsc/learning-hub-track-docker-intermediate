---
uid: 01a23170-108c-78b2-93d2-7f7a9c55b63e
slug: entrypoint-cmd
title: "ENTRYPOINT và CMD"
estimatedMinutes: 25
objectives:
  - "Phân biệt dạng exec và dạng shell, và biết vì sao nên dùng dạng exec"
  - "Biết khi nào dùng ENTRYPOINT, khi nào dùng CMD, và hai lệnh kết hợp thế nào"
  - "Ghi đè lúc chạy bằng docker run <image> <lệnh> và --entrypoint"
prerequisites:
  - docker-intermediate/dockerfile-deep/env-arg
authors: [github:TienNHM]
terms: [ENTRYPOINT, exec form, shell form, PID 1, signal]
---

# ENTRYPOINT và CMD

Ở track cơ bản bạn đã dùng `CMD`: lệnh mặc định chạy khi container khởi động. Dockerfile còn một lệnh gần giống là `ENTRYPOINT`. Bài này làm rõ hai lệnh, và một chi tiết nhỏ nhưng hay gây lỗi: viết lệnh theo dạng nào.

## 1. ENTRYPOINT và CMD khác nhau thế nào

- **`ENTRYPOINT`** (*điểm vào*): **chương trình chính** của container. Người chạy khó đổi nhầm nó.
- **`CMD`** (*command*, lệnh): **đối số mặc định**. Người chạy gõ thêm gì sau tên image thì phần đó **thay** `CMD`.

Ví von **máy pha cà phê**: `ENTRYPOINT` là cái máy (luôn pha cà phê), `CMD` là món mặc định trên nút bấm ("cà phê sữa"). Khách muốn món khác thì chọn món khác, nhưng máy vẫn là máy pha cà phê.

## 2. Thử: một container biết chào

Tạo thư mục `greet` với `Dockerfile`:

```dockerfile
FROM alpine:3.24
ENTRYPOINT ["echo", "Xin chào"]
CMD ["bạn"]
```

```bash
docker build -t greet .
docker run --rm greet
docker run --rm greet An
```

```text
Xin chào bạn
Xin chào An
```

**Đọc hiểu:** Docker ghép `ENTRYPOINT` + `CMD` thành một lệnh: `echo "Xin chào" "bạn"`. Lần hai, chữ `An` gõ sau tên image **thay** `CMD`, còn `ENTRYPOINT` giữ nguyên.

Muốn đổi cả chương trình chính thì dùng `--entrypoint`:

```bash
docker run --rm --entrypoint date greet
```

**Đọc hiểu:** `--entrypoint date` thay `echo` bằng lệnh `date` (in ngày giờ). Khi dùng `--entrypoint`, `CMD` của image **bị bỏ luôn**, nên chỉ có `date` chạy. Muốn vào shell để xem bên trong: `docker run --rm -it --entrypoint sh greet`.

## 3. Dạng exec và dạng shell

Mỗi lệnh `RUN`, `CMD`, `ENTRYPOINT` viết được theo hai dạng:

| | **Dạng exec** | **Dạng shell** |
| --- | --- | --- |
| Cách viết | `CMD ["node", "server.js"]` (mảng JSON, nháy kép) | `CMD node server.js` |
| Docker chạy | thẳng chương trình `node` | `/bin/sh -c "node server.js"` |
| Tiến trình số 1 | `node` | `sh` |
| Dùng được `$BIEN`, `&&` | không (không có shell) | có |

**exec form** (*dạng thực thi*) chạy thẳng chương trình. **shell form** (*dạng shell*) nhờ `sh` chạy hộ. Khác biệt quan trọng nằm ở **PID 1** (*process ID 1*, tiến trình mang số 1): tiến trình đầu tiên trong container, nhận **signal** (*tín hiệu*) từ Docker.

```mermaid
flowchart LR
  S["docker stop"] -- "gửi SIGTERM tới PID 1" --> P{"PID 1 là ai?"}
  P -- "dạng exec: node" --> A["node nhận tín hiệu,<br/>tắt gọn"]
  P -- "dạng shell: sh" --> B["sh không chuyển tiếp;<br/>Docker chờ 10 giây rồi SIGKILL"]
```

`docker stop` gửi `SIGTERM` (*signal terminate*, xin tắt). App nhận được thì đóng kết nối, ghi nốt dữ liệu rồi thoát. Với dạng shell, tín hiệu đến `sh` chứ không đến app; hết 10 giây Docker gửi `SIGKILL` (giết ngay), app không kịp dọn dẹp. Vì vậy **`CMD` và `ENTRYPOINT` nên viết dạng exec**. Docker cũng cảnh báo `JSONArgsRecommended` khi build nếu bạn dùng dạng shell.

Lưu ý thêm: Linux đối xử đặc biệt với PID 1, tín hiệu mà chương trình **không tự xử lý** sẽ bị bỏ qua. nginx, postgres đã xử lý sẵn. App Node tự viết thì thêm `process.on('SIGTERM', …)` ([bài tập cuối chương](../exercises/node-image-lab/statement.md) có mẫu), hoặc chạy `docker run --init` (Compose: `init: true`) để Docker đặt một chương trình nhỏ làm PID 1 chuyển tiếp tín hiệu.

Dạng shell còn một bẫy: `ENTRYPOINT` dạng shell **bỏ qua `CMD` và mọi thứ gõ sau tên image**. Thử đổi dòng `ENTRYPOINT` của `greet` thành `ENTRYPOINT echo "Xin chào"`, build lại và chạy `docker run --rm greet An`: chỉ còn `Xin chào`.

Cần biến môi trường trong lệnh (như [bài trước](01-env-arg.md)) thì gọi shell **một cách rõ ràng** bằng dạng exec: `CMD ["sh", "-c", "echo $GREETING"]`.

## 4. Kết hợp thế nào

| Bạn viết | Docker chạy | Hợp khi |
| --- | --- | --- |
| Chỉ `CMD ["node", "server.js"]` | `node server.js`; gõ thêm thì thay cả lệnh | app thường, dễ thay lệnh để gỡ lỗi |
| `ENTRYPOINT ["echo", "Xin chào"]` + `CMD ["bạn"]` | `echo Xin chào bạn` | image là **một công cụ**, người dùng chỉ đổi đối số |
| `ENTRYPOINT ["docker-entrypoint.sh"]` + `CMD ["node", "server.js"]` | script chuẩn bị, rồi chạy `CMD` | cần làm vài việc trước khi chạy app |

Cách thứ ba có ở nhiều image chính thức (ví dụ `postgres`). Script kết thúc bằng `exec "$@"`:

```sh
#!/bin/sh
set -e
echo "Chuẩn bị trước khi chạy…"
exec "$@"
```

**Đọc hiểu:** `set -e` dừng script khi một lệnh lỗi. `"$@"` là mọi đối số script nhận được, tức chính `CMD`. `exec` **thay** tiến trình shell bằng app, nên app trở thành PID 1 và nhận được tín hiệu. Trong Dockerfile: `COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/` (`--chmod=755` cho phép chạy file).

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| `CMD node server.js`: `docker stop` mất 10 giây | `CMD ["node", "server.js"]` |
| Dùng nháy đơn trong mảng: `CMD ['node', 'server.js']` | Mảng JSON bắt buộc nháy kép; nháy đơn bị hiểu thành dạng shell |
| Script entrypoint thiếu `exec "$@"`: `CMD` không bao giờ chạy | Kết thúc script bằng `exec "$@"` |

## 6. Ngoài thực tế

Khi review Dockerfile, người ta hay hỏi hai câu: "`CMD` đã dạng exec chưa?" và "app có tắt gọn khi nhận `SIGTERM` không?". Lý do: khi deploy bản mới, hệ thống gửi `SIGTERM` tới container cũ. App tắt gọn thì người dùng không bị đứt request giữa chừng.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `exec /usr/local/bin/docker-entrypoint.sh: no such file or directory` dù file có | Script lưu kiểu dòng Windows (CRLF). Trong VS Code, góc dưới phải bấm `CRLF` → chọn `LF`, lưu, build lại |
| `permission denied` khi chạy script | Thiếu `--chmod=755` trong `COPY` |
| `executable file not found in $PATH` | Sai tên chương trình trong mảng, hoặc image không có chương trình đó |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

## Tóm tắt

- `ENTRYPOINT` là chương trình chính; `CMD` là đối số mặc định, bị thay bởi phần gõ sau tên image.
- `--entrypoint` thay chương trình chính và bỏ `CMD`.
- Viết `CMD`/`ENTRYPOINT` dạng exec để app là PID 1 và tắt gọn; script entrypoint kết thúc bằng `exec "$@"`.

**Nguồn:** Docker Docs, [Dockerfile reference: ENTRYPOINT](https://docs.docker.com/reference/dockerfile/#entrypoint), [CMD](https://docs.docker.com/reference/dockerfile/#cmd), [Shell and exec form](https://docs.docker.com/reference/dockerfile/#shell-and-exec-form), [Build checks](https://docs.docker.com/reference/build-checks/).
