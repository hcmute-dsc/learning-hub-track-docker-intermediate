---
uid: 01a23170-108d-7f4c-bd01-40cd43157774
slug: compose-watch
title: "Compose Watch: sửa code, container tự cập nhật"
estimatedMinutes: 30
objectives:
  - "Giải thích vì sao up --build sau mỗi lần sửa là chậm, và bind mount có giới hạn gì"
  - "Viết khối develop.watch với sync, rebuild, sync+restart và chạy docker compose up --watch"
  - "Chọn action đúng cho từng loại file, và biết không dùng Watch cho database hay môi trường thật"
prerequisites:
  - docker-intermediate/secure-images/non-root-deep
authors: [github:TienNHM]
terms: [Compose Watch, sync, rebuild, sync+restart, hot reload]
---

# Compose Watch: sửa code, container tự cập nhật

Ở track cơ bản, sửa trang tĩnh thì dùng bind mount: F5 là thấy. Với app cần build hay cần khởi động lại (Node, Go, Python), bạn phải `docker compose up --build` sau **mỗi** lần sửa. Bài này dùng **Compose Watch** để Compose tự làm việc đó.

## 1. Ba cách cập nhật container khi sửa code

| Cách | Nhanh? | Giới hạn |
| --- | --- | --- |
| `docker compose up --build` mỗi lần sửa | chậm: build lại image, tạo lại container | phải nhớ gõ lệnh |
| Bind mount thư mục code | nhanh | trên Windows/macOS, app trong container thường **không nhận được sự kiện "file đổi"**; `node_modules` trên máy đè lên bản trong container; dễ lỗi quyền file |
| **Compose Watch** | nhanh | cần Compose 2.23 trở lên; chỉ dùng lúc code |

**Compose Watch** (*watch* = theo dõi) theo dõi các thư mục bạn chỉ định. Có file đổi thì Compose làm một trong ba **action** (*hành động*):

| Action | Làm gì | Dùng cho |
| --- | --- | --- |
| **`sync`** (*đồng bộ*) | chép file đổi vào container đang chạy | code mà app tự nạp lại (**hot reload**, *nạp lại nóng*: app tự áp dụng code mới, không cần khởi động lại container) |
| **`rebuild`** (*build lại*) | build lại image và thay container | `package.json`, `Dockerfile`: thư viện hay cách build đổi |
| **`sync+restart`** | chép file rồi khởi động lại container | file cấu hình app chỉ đọc lúc khởi động |

Ví von **sửa nhà khi đang ở**: thay bóng đèn (`sync`) thì cứ thay; đổi sơ đồ điện (`sync+restart`) thì phải cúp cầu dao rồi bật lại; đổi móng nhà (`rebuild`) thì phải xây lại.

## 2. Chuẩn bị app

Dùng `hello-node` của [chương 1](../../01-dockerfile-deep/lessons/03-build-cache-tools.md#2-chuẩn-bị-app-node). Thêm file `config/greeting.txt` với một dòng `Xin chào`, và sửa `src/server.js` để đọc file đó **một lần lúc khởi động**:

```js
const fs = require('node:fs');
const express = require('express');

const app = express();
const port = Number(process.env.PORT || 3000);
const host = process.env.HOST || '0.0.0.0';
const version = process.env.APP_VERSION || 'dev';
const greeting = fs.readFileSync('config/greeting.txt', 'utf8').trim();

app.get('/', (req, res) => res.send(`${greeting} từ Node! Phiên bản ${version}\n`));
app.get('/health', (req, res) => res.send('ok\n'));

const server = app.listen(port, host, () => console.log(`Đang lắng nghe ở ${host}:${port}`));
process.on('SIGTERM', () => server.close(() => process.exit(0)));
```

Trong `Dockerfile`, thay dòng `COPY src ./src` bằng:

```dockerfile
COPY --chown=node:node src ./src
COPY --chown=node:node config ./config
```

**Đọc hiểu:** `sync` chép file **bằng user của container** (`node`). Thư mục thuộc root thì chép không được. Đây đúng là bẫy quyền file của [chương 2](../../02-secure-images/lessons/02-non-root-deep.md#3-bẫy-quyền-file), và tài liệu Docker cũng dặn dùng `COPY --chown`.

## 3. Viết khối develop.watch

Tạo `hello-node/compose.yaml`:

```yaml
services:
  web:
    build: .
    ports:
      - "3000:3000"
    command: ["node", "--watch", "src/server.js"]
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: sync+restart
          path: ./config
          target: /app/config
        - action: rebuild
          path: package.json
```

**Đọc hiểu:**

- `command`: chỉ lúc code, chạy `node --watch`: Node tự khởi động lại tiến trình khi file `.js` đổi. `CMD` trong image vẫn là `node src/server.js` cho lúc chạy thật.
- `develop.watch`: danh sách luật. Mỗi luật có `action`, `path` (trên máy bạn, tính từ thư mục `compose.yaml`) và `target` (trong container, cho `sync`).
- `./src` → `sync`: code đổi thì chép vào, `node --watch` lo phần còn lại.
- `./config` → `sync+restart`: `greeting.txt` chỉ được đọc lúc khởi động, nên phải khởi động lại container.
- `package.json` → `rebuild`: thư viện đổi thì phải build lại image.

## 4. Chạy và thử từng action

```bash
docker compose up --build --watch
```

Compose build, chạy, rồi in dòng báo Watch đã bật. Mở terminal thứ hai. Sau mỗi lần sửa, gọi app:

```powershell os=windows
curl.exe http://localhost:3000
```

```bash os=macos,linux
curl http://localhost:3000
```

| Bạn sửa | Terminal 1 thấy | Gọi app thấy |
| --- | --- | --- |
| Chữ `từ Node!` trong `src/server.js` thành `từ Watch!` | `Syncing … after changes were detected`, rồi Node báo restart | thấy `từ Watch!` sau 1–2 giây |
| `config/greeting.txt` thành `Hello` | sync rồi container khởi động lại | thấy `Hello từ Watch!` |
| Thêm thư viện (lệnh `npm install --package-lock-only dayjs` của [chương 1](../../01-dockerfile-deep/lessons/03-build-cache-tools.md#3-cache-mount)) | `Rebuilding service(s) …` | app chạy lại với image mới |

Dừng bằng `Ctrl+C`, rồi `docker compose down`. Chỉ muốn xem log Watch, không xem log app: `docker compose watch`.

Theo dõi cả thư mục gốc (`path: .`) thì thêm `ignore: [node_modules/]` vào luật để Compose không đụng tới `node_modules`.

```mermaid
flowchart LR
  F["Bạn lưu file"] --> W{"Luật nào khớp?"}
  W -- "src/*.js" --> S["sync: chép vào container<br/>node --watch tự restart app"]
  W -- "config/*" --> R["sync+restart:<br/>chép rồi restart container"]
  W -- "package.json" --> B["rebuild:<br/>build image, thay container"]
```

## 5. Khi nào không dùng Watch

- **Database**: dữ liệu đã nằm trong volume, không có code để đồng bộ.
- **Môi trường thật** (server, production): image phải được build và kiểm tra một lần, không ai sửa file trực tiếp trong container đang chạy. `develop` chỉ có tác dụng khi bạn bật `--watch`.

## 6. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Dùng `sync` cho `package.json` | `rebuild`: thư viện được cài lúc build |
| Dùng `sync` cho file chỉ đọc lúc khởi động | `sync+restart` |
| `COPY src ./src` (thuộc root) rồi bật `sync` | `COPY --chown=node:node …` |

## 7. Ngoài thực tế

Nhóm thường commit sẵn khối `develop.watch` để thành viên mới chỉ cần `git clone` rồi `docker compose up --watch`, không phải cài Node đúng phiên bản trên máy. [Bài sau](02-split-compose.md) tách phần chỉ dùng lúc code ra file riêng, để `compose.yaml` chính gọn gàng.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `unknown flag: --watch` | Compose quá cũ; cần 2.23 trở lên (tab [**Chuẩn bị máy**](../../../docs/setup.md#2-cài-hoặc-cập-nhật-docker)) |
| Sync báo `permission denied` | Thiếu `--chown=node:node` khi `COPY` |
| Sửa file mà không có gì xảy ra | `path` sai (tính từ thư mục `compose.yaml`), hoặc chưa chạy với `--watch` |
| `ENOENT … config/greeting.txt` | Quên tạo file hoặc quên `COPY … config ./config` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

## Tóm tắt

- Compose Watch theo dõi file và tự cập nhật container: `sync`, `rebuild`, `sync+restart`.
- Code có hot reload → `sync`; cấu hình đọc lúc khởi động → `sync+restart`; thư viện, Dockerfile → `rebuild`.
- File trong image phải thuộc user của container; chỉ dùng Watch lúc code.

**Nguồn:** Docker Docs, [Use Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/), [Compose Develop Specification](https://docs.docker.com/reference/compose-file/develop/), [docker compose watch](https://docs.docker.com/reference/cli/docker/compose/watch/).
