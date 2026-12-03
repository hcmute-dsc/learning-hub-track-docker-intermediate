---
uid: 01a23170-108c-7ac3-9285-220f2b9a55d5
slug: build-cache-tools
title: "BuildKit, Buildx, builder và cache mount"
estimatedMinutes: 35
objectives:
  - "Gọi đúng tên: Buildx là CLI, BuildKit là bộ build, builder là một phiên bản BuildKit đang chạy"
  - "Dùng RUN --mount=type=cache để cài thư viện nhanh hơn, và phân biệt nó với layer cache"
  - "Đọc lại Dockerfile do docker init sinh ra và sửa chỗ chưa hợp, không chép mù"
prerequisites:
  - docker-intermediate/dockerfile-deep/entrypoint-cmd
authors: [github:TienNHM]
terms: [BuildKit, Buildx, builder, cache mount, docker init]
---

# BuildKit, Buildx, builder và cache mount

Gõ `docker build` thì ai đang build? Tài liệu Docker nhắc ba cái tên: Buildx, BuildKit, builder. Bài này gọi đúng tên từng thứ, rồi dùng một tính năng của BuildKit để cài thư viện Node nhanh hơn.

## 1. Ba cái tên

Ví von **nhà hàng**: bạn đọc món cho **người phục vụ** (Buildx), người phục vụ chuyển vào **bếp** (BuildKit), và nhà hàng có thể có **nhiều bếp** đang mở (mỗi bếp là một builder).

| Tên | Là gì | Bạn thấy nó ở đâu |
| --- | --- | --- |
| **Buildx** | Plugin CLI (*command-line interface*, giao diện dòng lệnh) nhận lệnh build của bạn | `docker buildx …`; `docker build` hiện nay chính là `docker buildx build` |
| **BuildKit** | Bộ build thật sự: đọc Dockerfile, chạy các bước, giữ cache | Dòng `[+] Building …` khi build |
| **builder** | Một phiên bản BuildKit đang chạy, có driver và nền tảng riêng | `docker buildx ls` |

```bash
docker buildx version
docker buildx ls
```

**Đọc hiểu:** `docker buildx ls` (*list*) liệt kê các builder. Trên Docker Desktop thường thấy builder `desktop-linux` (hoặc `default`) dùng driver `docker`, và dấu `*` đánh dấu builder đang dùng. Track tiếp theo, [Docker: phát hành image](/lessons/01a2316f-3cf0-7663-a8a8-c794278ff07f#3-chuẩn-bị-builder), sẽ tạo builder riêng để build nhiều nền tảng.

## 2. Chuẩn bị app Node

Tạo thư mục `hello-node`. Bạn **không cần cài Node**: mọi thứ chạy trong container.

`package.json`:

```json
{
  "name": "hello-node",
  "version": "1.0.0",
  "private": true,
  "scripts": { "start": "node src/server.js" },
  "dependencies": { "express": "^5.1.0" }
}
```

`src/server.js`:

```js
const express = require('express');

const app = express();
const port = Number(process.env.PORT || 3000);
const host = process.env.HOST || '0.0.0.0';
const version = process.env.APP_VERSION || 'dev';

app.get('/', (req, res) => res.send(`Xin chào từ Node! Phiên bản ${version}\n`));
app.get('/health', (req, res) => res.send('ok\n'));

const server = app.listen(port, host, () => console.log(`Đang lắng nghe ở ${host}:${port}`));
process.on('SIGTERM', () => server.close(() => process.exit(0)));
```

**Đọc hiểu:** web server nhỏ dùng thư viện `express`. Cổng và địa chỉ nghe đọc từ biến môi trường `PORT`, `HOST` (không có thì dùng `3000` và `0.0.0.0`), nên đổi được lúc chạy bằng `docker run -e PORT=4000`. Đường `/health` để healthcheck ([chương 3](../../03-compose-dev/lessons/03-compose-debugging-deep.md)). Dòng cuối tắt gọn khi nhận `SIGTERM` ([bài trước](02-entrypoint-cmd.md#3-dạng-exec-và-dạng-shell)).

Tạo file khóa phiên bản `package-lock.json` bằng một container Node:

```bash
docker run --rm -v "${PWD}:/app" -w /app node:24-alpine npm install --package-lock-only
```

**Đọc hiểu:** bind mount thư mục hiện tại (`${PWD}`, chạy được cả PowerShell lẫn bash) vào `/app`, `-w` (*workdir*) đứng ở `/app`, rồi `npm install --package-lock-only` chỉ ghi `package-lock.json`, không tải thư viện về máy bạn.

Thêm `.dockerignore`:

```text
node_modules
.git
**/.env
```

## 3. Cache mount

Ở track cơ bản bạn đã biết **layer cache**: bước nào không đổi thì dùng lại. Nhưng khi `package.json` đổi (thêm một thư viện), bước `npm ci` chạy lại **từ đầu** và tải lại **mọi** thư viện.

**cache mount** (*gắn thư mục cache*) giữ một thư mục cache **giữa các lần build**, nằm ngoài image. npm lưu gói đã tải ở `/root/.npm`; gắn cache vào đó thì lần sau chỉ tải gói mới.

`Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-alpine
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION NODE_ENV=production
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY src ./src
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

**Đọc hiểu:**

- `# syntax=docker/dockerfile:1`: dòng đặc biệt ở **đầu file**, bảo BuildKit dùng bản cú pháp Dockerfile 1.x mới nhất, có đủ `--mount`.
- `ARG`/`ENV` như [bài 1](01-env-arg.md): ghi phiên bản vào image.
- `COPY package.json package-lock.json ./` trước, `COPY src` sau: sửa code không làm cài lại thư viện (layer cache).
- `RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev`: `ci` (*clean install*) cài đúng phiên bản trong file lock; `--omit=dev` bỏ thư viện chỉ dùng lúc phát triển. Thư mục `/root/.npm` là cache mount: **không** vào image.
- `USER node`: image Node có sẵn user `node`, không cần tạo.
- `CMD` dạng exec ([bài 2](02-entrypoint-cmd.md#3-dạng-exec-và-dạng-shell)).

```powershell os=windows
docker build --build-arg APP_VERSION=1.0.0 -t hello-node:1.0.0 .
docker run --rm -d -p 3000:3000 --name hello-node hello-node:1.0.0
curl.exe http://localhost:3000
```

```bash os=macos,linux
docker build --build-arg APP_VERSION=1.0.0 -t hello-node:1.0.0 .
docker run --rm -d -p 3000:3000 --name hello-node hello-node:1.0.0
curl http://localhost:3000
```

```text
Xin chào từ Node! Phiên bản 1.0.0
```

Giờ thêm một thư viện rồi build lại:

```bash
docker run --rm -v "${PWD}:/app" -w /app node:24-alpine npm install --package-lock-only dayjs
docker build --build-arg APP_VERSION=1.0.1 -t hello-node:1.0.1 .
```

Bước `npm ci` chạy lại (file lock đã đổi), nhưng `express` và các gói phụ lấy từ cache, chỉ `dayjs` phải tải. App càng nhiều thư viện, khác biệt càng lớn.

| | Layer cache | Cache mount |
| --- | --- | --- |
| Lưu gì | kết quả **cả một bước** | **một thư mục** (gói đã tải) |
| Mất khi | bước đó hoặc bước trước đổi | xóa build cache (`docker builder prune`) |
| Vào image | có (là layer) | **không** |

Thư mục cache của các công cụ khác: pip `/root/.cache/pip`, Go `/go/pkg/mod` và `/root/.cache/go-build`.

## 4. docker init: đọc, đừng chép mù

`docker init` (*init* = *initialize*, khởi tạo) hỏi vài câu (ngôn ngữ, phiên bản, cổng, lệnh chạy) rồi sinh `Dockerfile`, `.dockerignore`, `compose.yaml` và `README.Docker.md`. Lệnh này có trong Docker Desktop; Linux chỉ cài Docker Engine thì đọc phần dưới là đủ.

Chép `package.json`, `package-lock.json` và `src/` sang thư mục mới `hello-node-init`, đứng trong đó và chạy `docker init`. Chọn **Node**, cổng **3000**, lệnh chạy `node src/server.js`. Rồi đọc Dockerfile sinh ra với bốn câu hỏi:

1. Image nền đúng phiên bản bạn muốn chưa?
2. `CMD` dạng exec chưa? Nếu là `CMD npm start` thì đổi thành `CMD ["node", "src/server.js"]` ([bài 2](02-entrypoint-cmd.md#3-dạng-exec-và-dạng-shell)).
3. `.dockerignore` có bỏ `.env` và `node_modules` chưa?
4. Có `USER` không phải root chưa?

File sinh ra là **bản nháp tốt**: thường đã có cache mount và `USER node`. Nhưng bạn là người chịu trách nhiệm, nên hiểu từng dòng trước khi commit.

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Đặt `# syntax=…` ở dòng 2, sau một comment khác | Phải là **dòng đầu tiên** của file |
| Cache mount `target` sai thư mục (npm chạy bằng `USER node` thì cache ở `/home/node/.npm`) | Đặt `RUN npm ci` trước `USER node`, giữ `target=/root/.npm` |
| Nghĩ cache mount làm image nhỏ đi | Nó làm **build nhanh** hơn; nó không vào image |

## 6. Ngoài thực tế

Trong CI, mỗi lần build thường chạy trên máy mới nên cache mount mất. Người ta dùng thêm cache ngoài (ví dụ `cache-from: type=gha` trong GitHub Actions, track `actions-docker` chương 7). Trên máy dev, cache mount giúp mỗi lần đổi thư viện chỉ mất vài giây thay vì vài phút.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `npm ci` báo thiếu `package-lock.json` | Chạy lại lệnh tạo file lock ở [mục 2](#2-chuẩn-bị-app-node), trong đúng thư mục |
| `the --mount option requires BuildKit` | Docker quá cũ; cập nhật theo tab [**Chuẩn bị máy**](../../../docs/setup.md#2-cài-hoặc-cập-nhật-docker) |
| Git Bash báo đường dẫn lạ khi `-v "${PWD}:/app"` | Dùng PowerShell (tab [**Chuẩn bị máy**](../../../docs/setup.md#1-chuẩn-bị-chung)) |
| Linux: không sửa được `package-lock.json` (`Permission denied`) | File do container tạo thuộc root: `sudo chown $USER package.json package-lock.json` |
| `docker: 'init' is not a docker command` | Máy không có Docker Desktop; bỏ qua [mục 4](#4-docker-init-đọc-đừng-chép-mù) |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

Dọn dẹp: `docker rm -f hello-node`.

## Tóm tắt

- Buildx nhận lệnh, BuildKit build, builder là một phiên bản BuildKit đang chạy.
- `RUN --mount=type=cache,target=…` giữ thư mục cache giữa các lần build, không vào image.
- `docker init` cho bản nháp; đọc lại từng dòng trước khi dùng.

**Nguồn:** Docker Docs, [Build overview (Buildx, BuildKit)](https://docs.docker.com/build/concepts/overview/), [Builders](https://docs.docker.com/build/builders/), [Optimize cache usage](https://docs.docker.com/build/cache/optimize/), [docker init](https://docs.docker.com/reference/cli/docker/init/).
