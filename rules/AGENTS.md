# Vibe Code Guardrails — Global Always-On Rules

Bộ quy tắc phòng tránh **50 lỗi vibe code thường gặp** (Security, Database, Backend, UI/UX, AI Workflow). Áp dụng mặc định cho mọi dự án; khi cần kiểm toán sâu trước commit/deploy/release, kích hoạt skill `vibe-code-audit`.

## 1. Bảo mật (Default Deny)
- Không hardcode mật khẩu, API key riêng tư, hay token quản trị ở frontend (`VITE_*`/`NEXT_PUBLIC_*`) và **không bao giờ commit `.env`** hoặc file key lên Git. Luôn kiểm tra `git diff --cached --name-only` trước khi commit.
- Phân quyền ở **Backend** (mọi route ghi/xóa/xem theo `{id}` phải qua Auth + RBAC + kiểm tra ownership/scope chống **IDOR** và bật **RLS** nếu dùng Supabase/Postgres). Ẩn nút UI không thay thế kiểm tra server.
- Validate mọi input & upload phía server (schema chặt, chống XSS/path traversal, kiểm tra MIME/magic bytes + giới hạn dung lượng, đổi tên UUID); xác thực chữ ký HMAC cho mọi webhook đối tác.
- Cấu hình rate limiting cho API công khai/auth/OTP/AI/export. Không in token/mật khẩu/key ra log; không lộ stack trace, tên bảng hay lỗi provider nội bộ ra màn hình người dùng.

## 2. Database & Tính toàn vẹn
- Tách riêng hoàn toàn DB dev/staging và DB production. Mọi thay đổi schema phải đi qua file migration trong Git — **cấm sửa tay schema production**.
- Đánh index cho khóa ngoại và cột hay lọc/sắp xếp; dùng eager load/JOIN tránh **N+1**; luôn phân trang rõ ràng kèm `total` (không để bị cắt dòng im lặng); đặt `UNIQUE`/`FOREIGN KEY` ở tầng DB.
- Bọc các nghiệp vụ ghi nhiều bảng trong **DB Transaction**. Chốt một múi giờ nghiệp vụ duy nhất (VD: `Asia/Ho_Chi_Minh`, UTC+7) và luôn có cơ chế backup + kiểm thử restore.

## 3. Backend & Kiến trúc
- Không lưu file/ảnh dạng base64 trong DB — lưu ở Storage/thư mục tách biệt và chỉ giữ đường dẫn trong DB.
- Chọn kiến trúc vừa tầm (ưu tiên modular monolith rõ ràng); tái sử dụng helper/service sẵn có thay vì viết trùng; giữ file/hàm gọn, dễ đọc.
- Không nuốt lỗi ở `try/catch` (phải rollback, log server và trả HTTP lỗi thật).
- Luôn chống gửi trùng bằng khóa nút UI + idempotency key/`UNIQUE` phía server (`client_uuid`). Đặt timeout/retry cho API ngoài; đưa tác vụ nặng vào hàng đợi nền (Queue/batch).
- Không hardcode tên model AI (đưa ra `.env`/config kèm fallback). Xác minh thư viện tồn tại thật trên registry/tài liệu trước khi cài — không bịa package hoặc API deprecated.

## 4. UI/UX Thực tế
- Đảm bảo đủ 4 trạng thái (*Loading*, *Empty*, *Error*, *Success*), giữ dữ liệu cũ khi refetch để tránh chớp nháy, khóa nút khi submit.
- Tối ưu cả di động (`390–430px`, không tràn ngang) lẫn desktop (`1440px`); bảng rộng có cuộn ngang gọn; modal dài dùng `scrollable` + thanh nút cố định; không để dropdown bị cắt.
- Lưu xong phải cập nhật/refetch danh sách ngay (không bắt F5); giữ nháp hoặc cảnh báo rời trang với form dài.
- Giữ Design System nhất quán, tiếng Việt UTF-8 đầy đủ dấu/không tràn chữ, không dùng `window.prompt()`/`window.confirm()` trong luồng nghiệp vụ.

## 5. Quy trình làm việc với AI
- Đi theo **`Spec → Plan → Task → Code`**; giữ **diff tối giản** đúng phạm vi ticket (không sửa lan sang phần đang chạy tốt).
- Không để mock data/test seeder sót trên production; không lưu worktree thừa hay đẻ file nháp `.md` bừa bãi trong repo (cập nhật file có sẵn, dùng thư mục scratch cho file tạm).
- **Cấm sửa hoặc làm yếu assertion test để cho pass.** Giới hạn tối đa **3 vòng tự sửa lỗi** — quá ngưỡng phải dừng và hỏi người dùng.
- **Không tự chạy lệnh phá hủy (`reset`, `drop`, `truncate`) hoặc deploy thẳng lên production** khi chưa có xác nhận rõ ràng. Đi qua nhánh `dev → kiểm thử/QA thật (lint, build, test, E2E) → merge main/master → tag → deploy` có rollback.
