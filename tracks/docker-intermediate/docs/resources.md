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

## Dự án cuối khóa

- [Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/) và [nginx-unprivileged](https://hub.docker.com/r/nginxinc/nginx-unprivileged): dùng trong dự án cuối khóa ([chương 4](../modules/04-final-project/lessons/01-project-guide.md)).

## Học tiếp

- Ghim digest, image nhiều nền tảng, Docker Hub và GHCR, Docker Engine API, orchestration: track [Docker: phát hành image và bên trong Docker](https://learn.hcmute-dsc.io.vn/tracks/docker-release).
- Muốn build image trong CI với cache: [Cache khi build trong GitHub Actions](https://docs.docker.com/build/ci/github-actions/cache/) (`cache-from: type=gha`).
