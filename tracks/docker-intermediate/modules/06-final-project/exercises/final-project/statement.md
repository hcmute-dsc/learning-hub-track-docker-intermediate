Nâng cấp repo dự án cuối của track **Docker cơ bản** (trang web + Umami + Postgres) bằng những gì đã học ở track này, rồi nộp qua pull request. Làm theo bài ["Hướng dẫn dự án cuối khóa"](../../lessons/01-project-guide.md).

## Yêu cầu

Đủ mọi dòng trong bảng ở [mục 1 của bài "Hướng dẫn dự án cuối khóa"](../../lessons/01-project-guide.md#1-trước-và-sau):

- **Lúc code:** `develop.watch` cho `web` (`sync` thư mục trang) và `hello` (`rebuild`); `docker compose up --watch` chạy được.
- **Tách file:** `umami` và `db` nằm trong file riêng, gọi bằng `include`; ít nhất một service (ví dụ `adminer`) nằm trong `profiles`, không chạy mặc định.
- **Image an toàn:** `hello` (ứng dụng `hello-go`) build multi-stage; `web` và `hello` **không chạy bằng root**; Trivy không còn lỗ hổng **CRITICAL** trong image bạn tự build.
- **Phát hành:** `my-site` và `hello-go` trên GHCR, tag semver đúng (đổi cổng `web` từ 80 sang 8080 là `2.0.0`), package public. Mọi image bạn không tự build được ghim dạng `tên:tag@sha256:<digest-index>`.
- Vẫn giữ mọi điều của dự án cũ: chạy từ bản clone mới, `.env` ngoài Git, healthcheck, `umami` chờ `db` healthy.
- **README** có thêm mục **Lúc code** và mục **Image**.

**[Tùy chọn: máy mạnh] Điểm cộng (không bắt buộc, không trừ điểm nếu thiếu):** `hello-go` (hoặc cả `my-site`) được push bản nhiều nền tảng `linux/amd64,linux/arm64`; `docker buildx imagetools inspect` thấy cả hai.

## Nộp bài

1. Làm trên nhánh `advanced`, commit sau mỗi bước ở [mục 3 của bài hướng dẫn](../../lessons/01-project-guide.md#3-các-bước-gợi-ý), mở pull request vào `main` của repo bạn.
2. Nhờ một bạn cùng track review (như bài tập "Review dự án của bạn khác" ở track cơ bản), và trả lời các góp ý.
3. Dán **link pull request** vào ô nộp bài.

Trong mô tả PR, thêm mục **Bằng chứng**, dán dạng text (không cần ảnh):

- output `docker compose ps` trên bản clone mới, mọi service `healthy`;
- output hai lệnh `docker compose exec web whoami` và `docker compose exec hello whoami`;
- tóm tắt kết quả Trivy của mỗi image tự build (dòng `Total: …` theo mức độ);
- link hai package trên GHCR;
- link tới bình luận review của bạn khác.

**Không dán token, mật khẩu hay nội dung `.env`** ở bất kỳ đâu. Ngại để repo public, chưa tìm được người review, hay lỡ commit bí mật: **nhắn riêng** mentor, sẽ có cách khác.

## Tiêu chí chấm

Mentor clone repo, làm đúng theo README, rồi chấm theo rubric 100 điểm:

| Tiêu chí | Điểm | Đạt khi |
| --- | --- | --- |
| Chạy được | 20 | Clone mới, tạo `.env` từ mẫu, `up -d --wait` là mọi service mặc định healthy |
| Lúc code | 15 | Watch đúng action; sửa trang là thấy, sửa Go là build lại |
| Tách file | 10 | `include` cho Umami + Postgres, có profile, `config` không lỗi |
| Image an toàn | 25 | `hello` multi-stage; `web`, `hello` không root; không còn CRITICAL |
| Phát hành | 15 | Hai image trên GHCR, semver đúng; image bên ngoài ghim digest của index |
| README | 10 | Có mục Lúc code và Image, người lạ làm theo được |
| Quy trình nhóm | 5 | PR, commit theo bước, có review và đã phản hồi |
