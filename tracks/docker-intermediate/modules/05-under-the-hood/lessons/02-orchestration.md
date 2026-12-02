---
uid: 01a2316f-3cf0-7d7a-97d1-a7ee36123371
slug: orchestration
title: "Orchestration là gì"
estimatedMinutes: 20
objectives:
  - "Giải thích vì sao Compose hợp với một máy, còn nhiều máy cần orchestrator"
  - "Nêu ba việc orchestrator làm: tự khởi động lại, scale, cập nhật dần"
  - "Đặt Compose, Swarm và Kubernetes đúng chỗ của chúng (chỉ khái niệm)"
prerequisites:
  - docker-intermediate/under-the-hood/engine-api
authors: [github:TienNHM]
terms: [orchestration, cluster, node, replica, desired state, rolling update]
---

# Orchestration là gì

Đến giờ, mọi thứ bạn chạy đều nằm trên **một máy**: laptop của bạn. Compose rất hợp cho việc đó. Nhưng một ứng dụng có hàng nghìn người dùng thường chạy trên nhiều máy. Bài này chỉ giải thích **khái niệm**, không cài gì nặng, để khi nghe chữ "Kubernetes" bạn biết nó giải quyết vấn đề gì.

## 1. Khi một máy không đủ

Tưởng tượng trang web của CLB chạy bằng Compose trên một máy chủ:

- Máy chủ đó hỏng ổ cứng lúc 2 giờ sáng: trang web chết tới khi có người dậy sửa.
- Ngày mở đơn tuyển thành viên, lượng truy cập gấp 20 lần: một máy không chịu nổi.
- Ra bản mới: `docker compose up -d` thay container, trang web ngắt vài giây.

Muốn giải quyết thì cần **nhiều máy** làm việc như một. Một nhóm máy như vậy gọi là **cluster** (*cụm*); mỗi máy trong cụm là một **node** (*nút*).

## 2. Orchestrator làm gì

**Orchestration** (*điều phối*, nghĩa đen là "phối khí cho dàn nhạc") là việc tự động sắp xếp, theo dõi và điều chỉnh container trên cả cluster. Phần mềm làm việc đó gọi là **orchestrator**.

Ví von: mỗi container là một nhạc công. Compose giống bạn tự chỉ huy một ban nhạc nhỏ trong phòng. Orchestrator là **nhạc trưởng** của dàn nhạc lớn: biết ai đang chơi, ai nghỉ, ai cần thay.

Ý tưởng cốt lõi là **desired state** (*trạng thái mong muốn*). Bạn không ra lệnh "chạy container này", mà khai báo "tôi muốn 3 bản của web, bản 1.4.0". Orchestrator liên tục so sánh với thực tế và sửa cho khớp:

```mermaid
flowchart LR
  Y["Bạn khai báo<br/>web: 3 replica, bản 1.4.0"] --> W["Orchestrator<br/>so sánh mong muốn với thực tế"]
  W -- "thiếu 1 replica" --> A["tạo thêm container<br/>trên node còn khỏe"]
  W -- "bản cũ đang chạy" --> R["thay dần từng container"]
  A --> W
  R --> W
```

Ba việc chính:

| Việc | Nghĩa | Ví dụ |
| --- | --- | --- |
| **Tự khởi động lại** (*self-healing*) | Container chết, hay cả node chết, thì tạo lại ở node khác | Node 2 mất điện, 2 container của nó lên lại ở node 1 và 3 |
| **Scale** (*tăng giảm quy mô*) | Đổi số **replica** (*bản sao*) của một service | Ngày tuyển thành viên: web từ 3 lên 10 replica |
| **Rolling update** (*cập nhật cuốn chiếu*) | Thay từng replica một bằng bản mới, luôn còn replica đang phục vụ | Lên 1.5.0 mà trang không ngắt giây nào; lỗi thì quay về 1.4.0 |

## 3. Compose, Swarm, Kubernetes

| | Docker Compose | Docker Swarm | Kubernetes |
| --- | --- | --- | --- |
| Chạy trên | Một máy | Nhiều máy | Nhiều máy |
| File cấu hình | `compose.yaml` | Gần giống `compose.yaml`, thêm khối `deploy:` | Nhiều file YAML riêng (Deployment, Service…) |
| Tự khởi động lại | Chỉ trên máy đó (`restart:`) | Có, chuyển sang node khác | Có, chuyển sang node khác |
| Rolling update | Không | Có | Có |
| Độ khó | Bạn đã biết | Dễ, có sẵn trong Docker | Khó, nhiều khái niệm mới |
| Dùng ở đâu | Máy dev, máy chủ nhỏ | Nhóm nhỏ, ít phổ biến hơn | Phổ biến nhất ở công ty, có bản dịch vụ trên mọi cloud |

**Kubernetes** (hay viết **K8s**: chữ K, 8 chữ ở giữa, chữ s) là orchestrator phổ biến nhất hiện nay. **Swarm** có sẵn trong Docker Engine, dễ học hơn nhưng ít người dùng hơn. Compose không phải orchestrator đúng nghĩa: nó không biết tới máy thứ hai.

Kiến thức của bạn vẫn dùng được: image, tag, digest, healthcheck, biến môi trường, volume đều có ở Swarm và Kubernetes, chỉ viết bằng cú pháp khác.

## 4. Nhìn thử: scale trên một máy

Compose có một chút "scale" cho một máy. Tạo `compose.yaml`:

```yaml
services:
  web:
    image: nginx:1.30-alpine
```

```bash
docker compose up -d --scale web=3
docker compose ps
```

**Đọc hiểu:** `--scale web=3` chạy 3 container cho service `web`, tên `…-web-1`, `…-web-2`, `…-web-3`. Service này **không** có `ports:`, vì ba container không thể cùng chiếm một cổng trên máy. Đây là giới hạn của một máy; orchestrator giải quyết bằng một bộ cân bằng tải đứng trước các replica. Dọn: `docker compose down`.

Ứng dụng mẫu bạn đọc ở [bài tập tiếp theo](../exercises/voting-app-reading/statement.md) (`example-voting-app`) có sẵn cả file cho Swarm (`docker-stack.yml`, mỗi service có `deploy: replicas:`) và thư mục `k8s-specifications/` cho Kubernetes. Mở ra xem để thấy cùng một ứng dụng được mô tả bằng ba cách.

**[Tùy chọn: máy mạnh]** Docker Desktop có sẵn một cluster Kubernetes một node (Settings → **Kubernetes** → **Enable Kubernetes**). Nó tốn thêm vài GB RAM; track này không cần bật.

## 5. Sai lầm thường gặp

| Sai lầm | Đúng |
| --- | --- |
| Nghĩ phải học Kubernetes trước khi dùng Docker cho nghiêm túc | Dự án nhỏ, một máy chủ: Compose là đủ và dễ bảo trì hơn |
| Nghĩ `restart: always` trong Compose là "self-healing" như Kubernetes | Nó chỉ khởi động lại trên cùng máy; máy chết thì hết |
| Nghĩ Kubernetes thay thế Docker image | Kubernetes chạy chính các image bạn build; Dockerfile vẫn là việc của bạn |

## 6. Ngoài thực tế

Ở công ty, lập trình viên thường viết code, Dockerfile và test bằng Compose trên máy mình. CI build image, gắn tag và digest ([chương 4](../../04-release-images/lessons/01-digest-and-pinning.md)), rồi cập nhật file cấu hình trên Kubernetes. Phần vận hành cluster thường do một nhóm riêng (DevOps, platform) lo. Vì vậy với bạn lúc này, viết image tốt và hiểu desired state quan trọng hơn thuộc lệnh `kubectl`.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `--scale` báo `port is already allocated` | Service có `ports:` cố định; bỏ `ports:` khi scale, như [mục 4](#4-nhìn-thử-scale-trên-một-máy) |
| Bật Kubernetes trong Docker Desktop rồi máy rất chậm | Tắt lại; track này không cần |
| Lỗi khác, hoặc chưa hiểu vì sao | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#6-hỏi-ở-đâu)) |

Nguồn: [Docker docs: Swarm mode overview](https://docs.docker.com/engine/swarm/), [Kubernetes trong Docker Desktop](https://docs.docker.com/desktop/features/kubernetes/), [Kubernetes: Overview](https://kubernetes.io/docs/concepts/overview/).

## Tóm tắt

- Compose chạy trên một máy; nhiều máy (cluster) cần orchestrator.
- Orchestrator giữ desired state: tự khởi động lại, scale số replica, rolling update.
- Kubernetes phổ biến nhất, Swarm dễ hơn; image, tag, digest, healthcheck bạn đã học đều dùng lại được.
