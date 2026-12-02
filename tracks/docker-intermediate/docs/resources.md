## Ôn lại phần cơ bản

- Track [Docker và Compose cơ bản](https://learn.hcmute-dsc.io.vn/tracks/docker-basics) trên Learning Hub: image, container, Dockerfile, multi-stage, Compose, `.env`, healthcheck, GHCR. Track nâng cao này xây tiếp trên đó.

## Chương 1: Viết Dockerfile chuyên nghiệp

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/): mọi lệnh, gồm `ARG`, `ENV`, `ENTRYPOINT`, `CMD`, dạng exec và dạng shell.
- [Build variables](https://docs.docker.com/build/building/variables/): `ARG` và `ENV`, phạm vi của chúng.
- [Build secrets](https://docs.docker.com/build/building/secrets/): `RUN --mount=type=secret` thay cho `ARG` chứa mật khẩu.
- [Build checks](https://docs.docker.com/reference/build-checks/): các cảnh báo như `JSONArgsRecommended`, `SecretsUsedInArgOrEnv`.
- [Build overview](https://docs.docker.com/build/concepts/overview/) và [Builders](https://docs.docker.com/build/builders/): Buildx, BuildKit, builder.
- [Optimize cache usage](https://docs.docker.com/build/cache/optimize/): cache mount và các cách giữ cache khác.
- [docker init](https://docs.docker.com/reference/cli/docker/init/): sinh Dockerfile và compose.yaml mẫu.

## Chương 2: Tối ưu và bảo mật image

- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/): `--target`, stage dựa trên stage khác.
- [Building best practices](https://docs.docker.com/build/building/best-practices/): chọn image nền, `USER`, ghim phiên bản.
- [nginxinc/docker-nginx-unprivileged](https://github.com/nginxinc/docker-nginx-unprivileged): nginx chạy không cần root.
- [GoogleContainerTools/distroless](https://github.com/GoogleContainerTools/distroless): danh sách image distroless và tag `nonroot`.
- [Trivy docs](https://trivy.dev/latest/docs/): quét image, lọc theo mức, dùng trong CI.
- [Docker Scout](https://docs.docker.com/scout/): máy quét của Docker (cần tài khoản).

## Chương 3: Compose cho môi trường phát triển

- [Use Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/) và [Compose Develop Specification](https://docs.docker.com/reference/compose-file/develop/): `develop.watch`, các action, `ignore`.
- [Working with multiple Compose files](https://docs.docker.com/compose/how-tos/multiple-compose-files/): `include`, merge, override.
- [Using profiles](https://docs.docker.com/compose/how-tos/profiles/): bật service theo nhu cầu.
- [Compose services: healthcheck](https://docs.docker.com/reference/compose-file/services/#healthcheck): `interval`, `timeout`, `retries`, `start_period`, `start_interval`.
- [Port publishing](https://docs.docker.com/engine/network/port-publishing/): cổng publish đi vào container thế nào.

## Image dùng trong track

- [node](https://hub.docker.com/_/node), [nginx](https://hub.docker.com/_/nginx), [nginx-unprivileged](https://hub.docker.com/r/nginxinc/nginx-unprivileged), [alpine](https://hub.docker.com/_/alpine), [golang](https://hub.docker.com/_/golang), [postgres](https://hub.docker.com/_/postgres), [adminer](https://hub.docker.com/_/adminer), [aquasec/trivy](https://hub.docker.com/r/aquasec/trivy).
- [Vite: Getting started](https://vite.dev/guide/): công cụ build front-end ở [chương 2](../modules/02-secure-images/lessons/01-multi-stage-deep.md).

## Chương 4–6: phát hành và phân phối image, bên trong Docker, dự án cuối khóa

- [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/): build một image cho nhiều CPU, giả lập và cross-compile ([chương 4](../modules/04-release-images/lessons/02-multi-platform.md)).
- [Build drivers](https://docs.docker.com/build/builders/drivers/) và [containerd image store](https://docs.docker.com/desktop/features/containerd/): chuẩn bị builder build được nhiều nền tảng (chương 4).
- [docker buildx imagetools](https://docs.docker.com/reference/cli/docker/buildx/imagetools/): đọc và chép image index trên registry (chương 4).
- [Docker Hub: personal access tokens](https://docs.docker.com/security/access-tokens/), [Usage and limits](https://docs.docker.com/docker-hub/usage/) và [Trusted content](https://docs.docker.com/docker-hub/image-library/trusted-content/): token, rate limit, Official Image và Verified Publisher (chương 4).
- [Docker Engine API](https://docs.docker.com/reference/api/engine/) và [Protect the Docker daemon socket](https://docs.docker.com/engine/security/protect-access/): API của daemon và vì sao phải giữ socket cẩn thận ([chương 5](../modules/05-under-the-hood/lessons/01-engine-api.md)).
- [Swarm mode overview](https://docs.docker.com/engine/swarm/) và [Kubernetes: Overview](https://kubernetes.io/docs/concepts/overview/): orchestration, đọc thêm sau [chương 5](../modules/05-under-the-hood/lessons/02-orchestration.md).
- [dockersamples/example-voting-app](https://github.com/dockersamples/example-voting-app): ứng dụng mẫu năm service của Docker, có sẵn file cho Compose, Swarm và Kubernetes (chương 5).
- [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/) và [nginx-unprivileged](https://hub.docker.com/r/nginxinc/nginx-unprivileged): dùng trong dự án cuối khóa ([chương 6](../modules/06-final-project/lessons/01-project-guide.md)).

## Học tiếp

- Muốn build image trong CI với cache: track **GitHub Actions và Docker** (`actions-docker`) chương 7 (`cache-from: type=gha`).
