Phát hành chương trình `hello-go` (track cơ bản, chương 3) thành **một tag chạy được trên cả máy Intel/AMD lẫn Mac chip Apple**, rồi ghim nó bằng digest. Đánh dấu từng mục khi xong.

## Chuẩn bị

- Thư mục `hello-go` từ track cơ bản (chương 3, bài "Multi-stage build"). Chưa có thì tạo lại `go.mod` và `main.go` theo bài đó. Không cần cài Go.
- Đã đăng nhập GHCR (`docker login ghcr.io -u <tên-github>`, dán PAT có quyền `write:packages`), như track cơ bản chương 7.
- Nên đưa `hello-go` lên một repo GitHub riêng, hoặc vào repo dự án cuối của track cơ bản: dự án cuối khóa ở [chương 6](../../../06-final-project/lessons/01-project-guide.md) dùng lại nó.

## Các bước

1. **Đọc index.** Chạy `docker buildx imagetools inspect nginx:1.30-alpine`. Ghi ra: digest của index, digest của bản `linux/arm64/v8`, và một khối `unknown/unknown` (bài "Digest và ghim phiên bản", [mục 2](../../lessons/01-digest-and-pinning.md#2-một-tag-nhiều-image-image-index)).
2. **Ghim digest.** Tạo một thư mục thử với `compose.yaml` chạy `nginx:1.30-alpine@sha256:<digest-index>`, mở cổng 8080. `docker compose up -d`, mở <http://localhost:8080>, rồi `docker image ls --digests nginx`. Dọn bằng `docker compose down`.
3. **Chuẩn bị builder.** Kiểm tra containerd image store; chưa bật thì bật, hoặc tạo builder `docker-container` (bài "Một image cho nhiều loại CPU", [mục 3](../../lessons/02-multi-platform.md#3-chuẩn-bị-builder)).
4. **Cross-compile.** Sửa `Dockerfile` của `hello-go` như [mục 5 của bài đó](../../lessons/02-multi-platform.md#5-cross-compile-với-buildplatform-và-targetarch).
5. **Build và push.** `docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/<tên-github>/hello-go:<tag> --push .`, chọn tag theo semver (ví dụ `1.0.0`; đã có `1.0.0` thì `1.0.1`). Kiểm tra bằng `imagetools inspect`.
6. **Chạy bản arm64.** `docker run --rm --platform linux/arm64 --entrypoint uname ghcr.io/<tên-github>/hello-go:<tag> -m` phải in `aarch64`.
7. **README.** Thêm mục "Chạy image" với lệnh `docker pull ghcr.io/<tên-github>/hello-go@sha256:<digest-index>`. Package còn private thì đổi sang public (track cơ bản, chương 7).
8. **[Tùy chọn: tài khoản]** Tạo access token Docker Hub và push cùng image lên Docker Hub (bài "Docker Hub và GHCR", [mục 2](../../lessons/03-docker-hub-vs-ghcr.md#2-tùy-chọn-tài-khoản-tạo-access-token-docker-hub)–[3](../../lessons/03-docker-hub-vs-ghcr.md#3-tùy-chọn-tài-khoản-push-cùng-một-image-lên-hai-nơi)). So sánh digest của index ở hai nơi.

**[Tùy chọn: máy mạnh]** Trước bước 4, thử build Dockerfile cũ (chưa cross-compile) cho hai nền tảng và để ý thời gian, rồi so với bước 5 để thấy giả lập chậm thế nào. Máy yếu thì bỏ qua.

## An toàn với token

- Không dán PAT hay access token vào README, Discord, ảnh chụp màn hình. `Login Succeeded` thì không lộ gì.
- Lỡ lộ: thu hồi ngay (GitHub: Settings → Developer settings → Personal access tokens; Docker Hub: Account settings → Personal access tokens), rồi tạo token mới. Nhắn riêng mentor nếu cần giúp, không ai trách bạn.

## Tự kiểm tra hiểu bài

Trả lời được bằng lời của bạn:

- Vì sao ghim digest của index chứ không phải digest của manifest `linux/amd64`?
- Trong Dockerfile cross-compile, stage nào chạy bằng CPU của máy bạn, stage nào là CPU đích? Vì sao lệnh `RUN adduser` vẫn phải giả lập?
- Ngày mai bạn push một bản sửa lỗi: digest trong README có đổi không? Tag nào được tạo mới, tag nào không bao giờ dời?

<details>
<summary>Đáp án gợi ý</summary>

- Index trỏ tới mọi nền tảng, mỗi máy tự lấy bản của mình. Ghim manifest amd64 thì máy ARM nhận sai bản.
- Stage `build` (có `--platform=$BUILDPLATFORM`) chạy bằng CPU máy bạn. Stage cuối là CPU đích, nên mọi `RUN` trong đó (như `adduser`) chạy qua giả lập; lệnh nhỏ nên vẫn nhanh.
- Bản mới có nội dung khác nên digest khác; README cần cập nhật digest. Bản mới có tag mới (ví dụ `1.0.2`); `latest` (nếu dùng) dời sang bản mới; tag cũ `1.0.1` không bao giờ dời.

Đọc đáp án vẫn chưa hiểu? Nhắn mentor, đừng chỉ hỏi AI.

</details>

<details>
<summary>Gợi ý nếu bị lỗi</summary>

- `Multi-platform build is not supported for the docker driver`: làm lại bước 3.
- `exec format error`: image thiếu nền tảng đó; xem lại `--platform` ở bước 5.
- `denied` khi push: chưa đăng nhập, hoặc PAT thiếu `write:packages`.
- Vẫn kẹt: nhắn mentor, công khai hay **nhắn riêng** đều được. Che token trước khi gửi.

</details>
