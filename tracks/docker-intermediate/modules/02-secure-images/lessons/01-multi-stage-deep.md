---
uid: 01a23170-108c-77fa-986c-f60de677fab4
slug: multi-stage-deep
title: "Multi-stage cho ứng dụng thực tế"
estimatedMinutes: 40
objectives:
  - "Viết multi-stage cho app front-end Vite: build bằng Node, chạy bằng nginx"
  - "Dùng --target để build riêng một stage, ví dụ stage chạy test"
  - "So sánh các loại image nền: alpine, slim, distroless, scratch"
prerequisites:
  - docker-intermediate/dockerfile-deep/build-cache-tools
authors: [github:TienNHM]
terms: [build target, Vite, distroless, scratch, slim]
---

# Multi-stage cho ứng dụng thực tế

Ở track cơ bản, bài [multi-stage](https://learn.hcmute-dsc.io.vn/tracks/docker-basics) build chương trình Go ở stage 1 rồi chỉ chép file chạy sang stage 2. Bài này dùng cùng ý cho một loại app rất hay gặp ở CLB: trang **front-end** (React, Vue…) build bằng Node nhưng **chạy không cần Node**.

## 1. App front-end cần gì lúc chạy

**Vite** (tiếng Pháp, nghĩa là *nhanh*) là công cụ build front-end mà React, Vue thường dùng. `vite build` biến mã nguồn thành vài file HTML, CSS, JS tĩnh trong thư mục `dist/`. Chạy trang chỉ cần một web server phục vụ file tĩnh, như nginx ở track cơ bản.

| | Lúc build | Lúc chạy |
| --- | --- | --- |
| Cần | Node, `node_modules` (hàng trăm MB) | chỉ `dist/` và nginx |
| Stage | `node:24-alpine` | `nginx:1.30-alpine` |

Ví von **in sách**: nhà in cần máy in, mực, bản thảo. Người đọc chỉ cần cuốn sách đã in.

## 2. Chuẩn bị app

Trong repo `docker-intermediate-labs`, tạo thư mục `hello-vite` (bạn không cần cài Node).

`package.json`:

```json
{
  "name": "hello-vite",
  "private": true,
  "type": "module",
  "scripts": { "build": "vite build", "test": "node --test" },
  "devDependencies": { "vite": "^7.0.0" }
}
```

`index.html`:

```html
<!doctype html>
<html lang="vi">
  <head><meta charset="UTF-8" /><title>Hello Vite</title></head>
  <body>
    <h1 id="app"></h1>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

`src/greet.js` và `src/main.js`:

```js
// src/greet.js
export function greet(name) {
  return `Xin chào ${name} từ Vite!`;
}
```

```js
// src/main.js
import { greet } from './greet.js';
document.querySelector('#app').textContent = greet('Docker');
```

`test/greet.test.js`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { greet } from '../src/greet.js';

test('greet', () => {
  assert.equal(greet('An'), 'Xin chào An từ Vite!');
});
```

**Đọc hiểu:** `greet.js` là hàm cần test; `main.js` gắn lời chào vào trang; `node --test` tự tìm file `*.test.js` và chạy. Tạo file lock và `.dockerignore` như [chương 1](../../01-dockerfile-deep/lessons/03-build-cache-tools.md#2-chuẩn-bị-app-node):

```bash
docker run --rm -v "${PWD}:/app" -w /app node:24-alpine npm install --package-lock-only
```

```text
node_modules
dist
.git
**/.env
```

## 3. Dockerfile bốn stage

```dockerfile
# syntax=docker/dockerfile:1

# ---- Stage 1: cài thư viện ----
FROM node:24-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

# ---- Stage 2: chạy test ----
FROM deps AS test
COPY . .
RUN npm test

# ---- Stage 3: build ra dist/ ----
FROM deps AS build
COPY . .
RUN npm run build

# ---- Stage 4: chạy (chỉ nginx + dist) ----
FROM nginx:1.30-alpine AS runtime
COPY --from=build /app/dist /usr/share/nginx/html
```

**Đọc hiểu:**

- `FROM deps AS test`: stage mới **bắt đầu từ stage `deps`**, nên có sẵn `node_modules`, không cài lại.
- Stage `test` và `build` cùng dựa trên `deps`, độc lập với nhau.
- `COPY --from=build /app/dist …`: chỉ thư mục `dist/` sang image cuối. Node và `node_modules` bị bỏ lại.
- `npm ci` (không `--omit=dev`) vì Vite là thư viện dùng lúc build.

```mermaid
flowchart LR
  D["deps<br/>node + node_modules"] --> T["test<br/>npm test"]
  D --> B["build<br/>npm run build → dist/"]
  B -- "COPY --from=build" --> R["runtime<br/>nginx + dist/"]
```

```bash
docker build -t hello-vite .
docker run --rm -d -p 8080:80 --name hello-vite hello-vite
```

Mở `http://localhost:8080`, thấy "Xin chào Docker từ Vite!".

## 4. --target: build riêng một stage

Để ý: khi build ở trên, stage `test` **không chạy**. BuildKit chỉ build những stage mà stage cuối cần, và `runtime` không cần `test`. Muốn chạy test, chọn **build target** (*đích build*) bằng `--target`:

```bash
docker build --target test -t hello-vite:test .
```

**Đọc hiểu:** `--target test` dừng ở stage `test`: cài thư viện rồi `npm test`. Test sai thì build **thất bại**. Thử sửa `greet.js` thành `Chào ${name}…`, build lại với `--target test`: thấy lỗi `AssertionError`. Sửa về như cũ.

Trong CI, người ta chạy `--target test` trước, qua rồi mới build image để phát hành.

## 5. Chọn image nền

| Image nền | Có gì | Kích thước | Hợp khi |
| --- | --- | --- | --- |
| `alpine` | Linux rất gọn (thư viện C `musl`), có shell `sh`, có `apk` | rất nhỏ | mặc định tốt cho đa số app |
| `slim` (ví dụ `node:24-slim`) | Debian rút gọn (thư viện C `glibc`), có shell | vừa | thư viện cần `glibc`, lỗi lạ trên Alpine |
| **distroless** | chỉ app và thứ app cần: không shell, không trình cài gói | rất nhỏ | image chạy app Go, Java… khi muốn ít thứ để tấn công |
| **scratch** | **trống hoàn toàn** | chỉ bằng file của bạn | file chạy Go tự chứa đủ mọi thứ |

**slim** (*mảnh*) là bản Debian bỏ bớt gói. **distroless** (*không có bản phân phối Linux*) do Google làm. **scratch** (*làm từ đầu*) là image rỗng: không có `/etc/passwd`, không có chứng chỉ HTTPS, nên app gọi HTTPS sẽ lỗi.

Thử với `hello-go` của track cơ bản (`main.go`, `go.mod`). Tạo `Dockerfile.distroless`:

```dockerfile
FROM golang:1.27-alpine AS build
WORKDIR /src
COPY go.mod ./
COPY *.go ./
RUN CGO_ENABLED=0 go build -o /out/hello .

FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=build /out/hello /hello
EXPOSE 8080
ENTRYPOINT ["/hello"]
```

```powershell os=windows
docker build -f Dockerfile.distroless -t hello-go:distroless .
docker run --rm -d -p 8080:8080 --name hello-go hello-go:distroless
curl.exe http://localhost:8080
docker run --rm --entrypoint sh hello-go:distroless
```

```bash os=macos,linux
docker build -f Dockerfile.distroless -t hello-go:distroless .
docker run --rm -d -p 8080:8080 --name hello-go hello-go:distroless
curl http://localhost:8080
docker run --rm --entrypoint sh hello-go:distroless
```

**Đọc hiểu:** tag `nonroot` của distroless chạy bằng user `nonroot` (curl thấy `user: nonroot`). `ENTRYPOINT` **phải** dạng exec: không có shell để chạy dạng shell ([chương 1](../../01-dockerfile-deep/lessons/02-entrypoint-cmd.md#3-dạng-exec-và-dạng-shell)). Lệnh cuối báo `executable file not found`: không có `sh`, kẻ xấu vào được cũng khó làm gì. So sánh kích thước bằng `docker image ls hello-go`.

## 6. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Image cuối dùng `node` và chạy `vite dev` | Build ra `dist/`, chạy bằng nginx |
| Thêm stage `test` rồi nghĩ `docker build` đã chạy test | Phải `--target test` (hoặc stage cuối phụ thuộc stage test) |
| Dùng `scratch` cho app cần gọi HTTPS | Dùng distroless `static` (có sẵn chứng chỉ) |

## 7. Ngoài thực tế

Đội front-end thường có pipeline: `--target test` → build image → deploy. Nhiều công ty dùng distroless hoặc image "hardened" cho môi trường thật, và vẫn giữ một bản có shell để gỡ lỗi. Chọn image nền là quyết định của cả nhóm, ghi vào README.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `"/app/dist": not found` | Build Vite lỗi hoặc sai thư mục; xem log bước `npm run build` |
| Trang trắng | Mở DevTools (F12) → Console; thường do sai đường dẫn `src` trong `index.html` |
| `port is already allocated` | `docker rm -f hello-vite hello-go` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

Dọn dẹp: `docker rm -f hello-vite hello-go`.

## Tóm tắt

- App front-end: build bằng Node, chạy bằng nginx, chỉ chép `dist/`.
- BuildKit chỉ build stage cần thiết; `--target` chọn stage để build, ví dụ chạy test.
- alpine là mặc định tốt; distroless và scratch nhỏ và ít thứ để tấn công, nhưng không có shell.

**Nguồn:** Docker Docs, [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/), [Docker Hub: nginx](https://hub.docker.com/_/nginx); [Vite: Building for production](https://vite.dev/guide/build); [GoogleContainerTools/distroless](https://github.com/GoogleContainerTools/distroless).
