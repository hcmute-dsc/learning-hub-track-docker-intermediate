---
uid: 01a23170-108c-7d28-acd4-bda407c8fc02
slug: non-root-deep
title: "Chạy container không cần quyền root"
estimatedMinutes: 35
objectives:
  - "Giải thích attack surface và vì sao container mặc định chạy bằng root"
  - "Xử lý quyền file khi đổi USER bằng COPY --chown"
  - "Chạy web server không cần root bằng image nginx unprivileged ở cổng 8080"
prerequisites:
  - docker-intermediate/secure-images/multi-stage-deep
authors: [github:TienNHM]
terms: [attack surface, UID, chown, unprivileged]
---

# Chạy container không cần quyền root

Ở track cơ bản bạn đã có thói quen `RUN adduser …` + `USER app`. Bài này trả lời các câu tiếp theo: vì sao quan trọng, vì sao đổi `USER` hay làm app lỗi "Permission denied", và làm sao chạy nginx mà không cần root.

## 1. Attack surface và vì sao mặc định là root

**attack surface** (*bề mặt tấn công*) là tổng những chỗ kẻ xấu có thể lợi dụng: phần mềm cài trong image, cổng mở, và **quyền** của tiến trình. Root làm được mọi thứ trong container: sửa file hệ thống, cài thêm công cụ. Nếu có thêm một lỗ hổng của Docker hay kernel, root trong container dễ "thoát" ra máy thật hơn.

Ví von **chìa khóa khách sạn**: nhân viên dọn phòng chỉ cần thẻ mở tầng mình phụ trách. Đưa họ chìa khóa vạn năng thì lỡ mất thẻ, kẻ trộm vào được mọi phòng.

Mặc định là root vì image nền phải cài gói, tạo thư mục, việc cần quyền root. Docker không biết app của bạn cần quyền gì, nên **bạn** phải hạ quyền bằng `USER`.

## 2. UID là thứ thật sự được kiểm tra

Linux không kiểm tra tên user, mà kiểm tra **UID** (*user identifier*, số hiệu người dùng). Root có UID `0`. Lệnh `id` in ra cả số lẫn tên:

```bash
docker run --rm node:24-alpine id
docker run --rm --user node node:24-alpine id
```

```text
uid=0(root) gid=0(root) groups=0(root),…
uid=1000(node) gid=1000(node) groups=1000(node)
```

**Đọc hiểu:** `--user` (*người dùng*) đổi user lúc chạy, giống `USER` trong Dockerfile. `gid` là số hiệu nhóm. Nhiều nền tảng (ví dụ Kubernetes với `runAsNonRoot`) chỉ chấp nhận khi `USER` là một **số** khác 0, nên nhiều nhóm viết `USER 10001` thay vì `USER app`.

## 3. Bẫy quyền file

Tạo thư mục `perm-demo` với `notes.txt` (một dòng bất kỳ) và `Dockerfile`:

```dockerfile
FROM alpine:3.24
RUN adduser -D -u 10001 app
WORKDIR /data
COPY notes.txt .
USER app
CMD ["sh", "-c", "echo 'dòng mới' >> notes.txt && cat notes.txt"]
```

```bash
docker build -t perm-demo .
docker run --rm perm-demo
```

```text
sh: can't create notes.txt: Permission denied
```

**Đọc hiểu:** `COPY` mặc định tạo file thuộc **root**. Tiến trình chạy bằng `app` nên không được ghi. Xem chủ file:

```bash
docker run --rm perm-demo ls -l /data
```

Cột thứ ba là `root`. Sửa bằng **chown** (*change owner*, đổi chủ) ngay lúc chép:

```dockerfile
COPY --chown=app:app notes.txt .
```

Build lại, chạy lại: thấy nội dung cũ và `dòng mới`. `--chown=app:app` nghĩa là chủ `app`, nhóm `app`.

| Cách | Kết quả |
| --- | --- |
| `COPY --chown=app:app …` | Đúng: file có chủ đúng ngay trong một layer |
| `COPY …` rồi `RUN chown -R app:app /data` | Chạy được, nhưng file bị **chép thêm một lần** vào layer mới, image to gấp đôi phần đó |
| `RUN chmod -R 777 /data` | Ai cũng ghi được: mở toang, đừng làm |

Nguyên tắc: app chỉ cần **đọc** code, chỉ cần **ghi** vài thư mục (dữ liệu, upload). Chỉ `--chown` những thư mục cần ghi; code để root sở hữu thì app có bị chiếm cũng không sửa được code.

## 4. Web server không cần root

Thử chạy nginx chính thức bằng user thường:

```bash
docker run --rm --user 101 nginx:1.30-alpine
```

```text
… mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)
```

Image `nginx` chính thức **khởi động bằng root** (để tạo thư mục, ghi file PID) rồi mới chuyển tiến trình con sang user `nginx`. Ép chạy bằng user thường thì hỏng.

Thêm một lý do lịch sử: trên Linux, cổng **dưới 1024** (như 80) cần quyền đặc biệt. Docker bản mới nới điều này bên trong container, nhưng không phải nền tảng nào cũng vậy. Vì thế quy ước chung là app không phải root nghe cổng **8080**.

Bản **unprivileged** (*không có đặc quyền*) do đội nginx làm sẵn mọi thứ đó: chạy bằng user `nginx` (UID 101) từ đầu, nghe cổng 8080.

```powershell os=windows
docker run --rm -d -p 8080:8080 --name web nginxinc/nginx-unprivileged:1.30-alpine
docker exec web id
curl.exe http://localhost:8080
```

```bash os=macos,linux
docker run --rm -d -p 8080:8080 --name web nginxinc/nginx-unprivileged:1.30-alpine
docker exec web id
curl http://localhost:8080
```

```text
uid=101(nginx) gid=101(nginx) groups=101(nginx)
```

Áp vào `hello-vite`: đổi stage cuối thành

```dockerfile
FROM nginxinc/nginx-unprivileged:1.30-alpine AS runtime
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```

và chạy với `-p 8080:8080` thay vì `-p 8080:80`. File trong `dist/` thuộc root nhưng ai cũng đọc được, nên nginx phục vụ bình thường.

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Gặp `Permission denied` liền thêm `chmod 777` hoặc bỏ `USER` | Tìm thư mục app cần ghi, `COPY --chown` đúng chỗ đó |
| Đổi sang nginx unprivileged nhưng vẫn `-p 8080:80` | Container giờ nghe 8080: `-p 8080:8080` |
| `RUN chown -R` cả thư mục lớn | `COPY --chown` khi chép |

## 6. Ngoài thực tế

Nhiều công ty có quy định: image lên môi trường thật **phải** không phải root, và công cụ kiểm tra tự chặn nếu vi phạm (ví dụ chính sách `runAsNonRoot` của Kubernetes). Khi review, người ta chạy `docker run --rm <image> id` hoặc `docker image inspect --format '{{.Config.User}}' <image>`: kết quả rỗng nghĩa là đang chạy bằng root.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `Permission denied` khi app ghi file | `ls -l` xem chủ file; `COPY --chown` cho thư mục cần ghi |
| `unable to find user app` | Tạo user trước dòng `USER` |
| Trang không mở được sau khi đổi sang unprivileged | Kiểm tra `-p 8080:8080` (cổng trong container là 8080) |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

Dọn dẹp: `docker rm -f web`.

## Tóm tắt

- Root làm attack surface lớn hơn; mặc định là root nên bạn phải tự hạ quyền.
- Linux kiểm tra UID; `id` để xem. `COPY --chown` cho file app cần ghi.
- Web server: dùng bản unprivileged nghe 8080 thay vì ép image chạy root sang user thường.

**Nguồn:** Docker Docs, [Dockerfile reference: USER](https://docs.docker.com/reference/dockerfile/#user), [COPY --chown](https://docs.docker.com/reference/dockerfile/#copy---chown---chmod), [Building best practices](https://docs.docker.com/build/building/best-practices/#user); [nginxinc/docker-nginx-unprivileged](https://github.com/nginxinc/docker-nginx-unprivileged).
