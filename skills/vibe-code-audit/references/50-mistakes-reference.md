# 50 Lỗi Vibe Code Thường Gặp & Quy Tắc Phòng Tránh Cho AI Agent (AI Guardrails)

> **Nguồn tham khảo gốc:** Bài viết công khai của **John Nguyen** (*"Nguyên bộ 50 lỗi thường gặp cho ae tập vibecode làm ERP công ty"*, 22/12)
> **Link gốc:** https://www.facebook.com/share/p/1AZfKVrkLh/
> **Mục đích:** Làm tài liệu chuẩn (`AI Guardrails` / checklist rà soát) để nạp trực tiếp cho AI Coding Agent (Antigravity, Cursor, Claude Code, Codex...) trong mọi dự án web/ERP/nội bộ về sau nhằm **ngăn AI lặp lại các lỗi kinh điển**.

---

## Cách dùng nhanh với AI Agent

- **Đính kèm khi khởi tạo dự án / giao task:** Dẫn chiếu file này trong `AGENTS.md`, `SPEC.md` hoặc prompt đầu phiên (xem **Prompt mẫu** ở cuối tài liệu).
- **Dùng cho Agent QA / Code Review:** Yêu cầu Agent đối chiếu `git diff` với 5 nhóm dưới đây trước khi kết luận `PASS` hoặc merge lên nhánh chính.

---

## Nhóm 1: Bảo mật (01/50 – 10/50)

| Mã | Tên lỗi | Kết luận gốc | Triệu chứng / Nguy cơ | Quy tắc bắt buộc cho AI (`MUST` / `MUST NOT`) |
| --- | --- | --- | --- | --- |
| **01/50** | Nhét mật khẩu, API key ở frontend | *F12 một phát là mất* | Hardcode `ADMIN_PASS`, `API_KEY`, `sk-live-...` trong bundle JS/client; ai mở DevTools cũng đọc được. | **MUST NOT** đặt bất kỳ secret, API key riêng tư, mật khẩu hoặc token quản trị nào trong code frontend hay biến `VITE_*`/`NEXT_PUBLIC_*`. **MUST** proxy mọi lời gọi cần secret qua Backend. |
| **02/50** | Phân quyền bằng cách ẩn nút | *Giấu nút không phải khóa cửa* | Chỉ ẩn nút `[Xóa]` trên UI, nhưng gọi thẳng `curl -X DELETE /api/users/7` vẫn trả `200 OK`. | **MUST** kiểm tra xác thực (JWT/Session) và phân quyền (RBAC/Role/Policy) ở **mọi endpoint Backend** theo nguyên tắc *Default Deny*. Ẩn nút UI chỉ là trải nghiệm người dùng. |
| **03/50** | Quên bật RLS, hoặc viết sai | *Database thành của chung* | Bảng `profiles` tắt RLS hoặc policy mở `true`, khiến mọi người dùng/người lạ đọc/sửa chéo dữ liệu. | **MUST** bật Row Level Security (với Supabase/Postgres) hoặc scope bắt buộc theo `user_id`/`tenant_id`/`department_id` trên mọi truy vấn Backend và viết test kiểm tra chéo quyền. |
| **04/50** | Đổi ID trên URL là xem được của người khác | *Gõ thêm 1 số, lộ 1 hồ sơ* | Lỗ hổng **IDOR**: sửa `/ho-so/1041` → `/ho-so/1042` lộ SĐT, lương, CCCD của người khác. | **MUST** luôn kiểm tra quyền sở hữu / phạm vi mục tiêu (`canAccessRecord(authUser, record)`) trên mọi route `GET/PUT/PATCH/DELETE /{id}` — trả `403` hoặc `404` khi ngoài phạm vi. |
| **05/50** | Commit `.env` lên Git | *Tặng key cho cả thế giới* | `git push` dính `.env` chứa `SUPABASE_SERVICE_KEY`, `AI_API_KEY`, mật khẩu DB lên repo. | **MUST** đưa `.env`, `.env.*` (trừ `.env.example`), file key/cert vào `.gitignore` từ ngày đầu; **MUST** kiểm tra `git diff --cached --name-only` trước mỗi lần commit. |
| **06/50** | API không giới hạn lượt gọi | *Ngủ một đêm, dậy thấy hóa đơn* | Thiếu rate limit khiến bot/spam gọi dồn, chi phí AI/SMS/API tăng vọt (`$2` → `$1.480`). | **MUST** cấu hình rate limiting (đặc biệt chặt trên `/login`, `/otp`, `/register`, upload và các endpoint gọi AI/SMS/email/export nặng). |
| **07/50** | Tin mọi thứ người dùng gửi lên | *Form và ô upload thành cửa sau* | Không validate input/XSS (`<script>`), cho upload file thực thi (`CV.pdf.exe`) lưu thẳng vào DB/server. | **MUST** validate schema chặt ở server (Zod / FormRequest), escape output chống XSS, kiểm tra MIME/magic bytes + giới hạn dung lượng file upload, đổi tên file bằng UUID và chặn đường dẫn traversal (`realpath`). |
| **08/50** | Log in ra token, mật khẩu | *Ai đọc được log là vào được nhà* | `DEBUG password="..."`, `token=eyJ...`, `service_key=...` bị ghi thẳng vào `server.log`. | **MUST NOT** log mật khẩu, JWT token, OTP, cookie, Authorization header hay API key; **MUST** che/redact trường nhạy cảm trong logger và error tracker. |
| **09/50** | Báo lỗi lộ logic backend và provider | *Khách thấy hết "bếp", sản phẩm như bản nháp* | Trả stack trace, tên bảng SQL (`salary_private`), đường dẫn file `/srv/api/payroll.ts:88` hoặc lỗi `GeminiError` ra màn hình. | **MUST** tắt `APP_DEBUG`/stack trace ở production; **MUST** log chi tiết ở server và chỉ trả thông báo thân thiện, an toàn cho người dùng (VD: *"Hệ thống đang bận, vui lòng thử lại"*). |
| **10/50** | Webhook không xác thực chữ ký | *Ai cũng giả làm cổng thanh toán được* | Nhận `POST /webhook/payment` với `status: "PAID"` mà không xác thực HMAC/signature. | **MUST** xác thực chữ ký cryptographic (`HMAC` / provider SDK verify) trên raw body + timestamp/replay protection trước khi xử lý bất kỳ webhook thanh toán/đối tác nào. |

---

## Nhóm 2: Database (11/50 – 20/50)

| Mã | Tên lỗi | Kết luận gốc | Triệu chứng / Nguy cơ | Quy tắc bắt buộc cho AI (`MUST` / `MUST NOT`) |
| --- | --- | --- | --- | --- |
| **11/50** | Migration áp không đồng nhất | *Thiếu 1 cột, sập cả thao tác* | DB local có cột mới (`salary_type`), DB production thiếu cột gây crash ngay khi lưu. | **MUST** quản lý mọi thay đổi schema qua file migration idempotent/tuần tự và luôn ghi rõ bước chạy migration trong checklist deploy (kiểm chứng trên DB sạch & DB có sẵn dữ liệu). |
| **12/50** | Sửa tay DB production | *Chạy được, nhưng không ai dựng lại được* | Chạy `ALTER TABLE` / `UPDATE` trực tiếp trên SQL Editor production mà không có file migration. | **MUST NOT** sửa schema bằng tay trên production mà không có file migration tương ứng trong repo Git. Mọi môi trường mới phải dựng lại được 100% từ repo. |
| **13/50** | Dev và production chung database | *Test một phát, bay dữ liệu thật* | Máy dev chạy `DELETE FROM ...` hoặc seeder test làm mất sạch dữ liệu khách hàng thật. | **MUST** tách riêng hoàn toàn DB dev/staging (`*-dev`) và DB production; **MUST** kiểm tra tên DB trước mọi lệnh phá hủy, migration hay seeder. |
| **14/50** | Quên đánh index | *100 dòng thì mượt, 100.000 dòng thì đứng* | `Seq Scan` toàn bảng khi lọc theo `email`, `user_id`, `status`, `created_at` → truy vấn chậm `12,8s`. | **MUST** đánh index (và composite index đúng thứ tự) cho mọi cột khóa ngoại, cột hay `WHERE`/`JOIN`/`ORDER BY` và kiểm tra query plan khi bảng lớn. |
| **15/50** | Query N+1 | *Mở 1 trang, gọi 500 query* | Vòng lặp gọi `SELECT * FROM clients WHERE id = ?` cho từng dòng thay vì eager load/JOIN. | **MUST** dùng eager loading (`with(...)`), `JOIN` hoặc batch query (`WHERE id IN (...)`) trong list API và export Excel; không query DB bên trong vòng lặp. |
| **16/50** | Giới hạn mặc định cắt dữ liệu im lặng | *UI hiện sai mà không hề báo lỗi* | VD: Supabase mặc định cắt còn `1.000` dòng (`data.length === 1000`, `error === null`) dù DB có `3.482` dòng. | **MUST** luôn phân trang rõ ràng (`.range()` / `LIMIT OFFSET` / cursor) kèm `total` count và không giả định 1 query `select('*')` trả về toàn bộ dữ liệu. |
| **17/50** | Thiếu unique, foreign key | *Dữ liệu trùng và mồ côi* | Trùng email/mã đơn/UUID hoặc bản ghi con trỏ tới `job_id` không tồn tại. | **MUST** đặt ràng buộc `UNIQUE` (cho email, mã nghiệp vụ, `client_uuid` idempotency) và `FOREIGN KEY` / `CHECK` phù hợp ở tầng DB (không chỉ kiểm tra bằng `if` ở code). |
| **18/50** | Không dùng transaction | *Lưu một nửa, lệch cả sổ* | Bước 1 trừ tiền thành công, bước 2 đứt mạng → bước 3 ghi sổ thất bại gây lệch dữ liệu. | **MUST** bọc mọi nghiệp vụ ghi nhiều bảng/bước liên quan trong `DB Transaction` để đảm bảo *all-or-nothing* (tất cả thành công hoặc rollback sạch). |
| **19/50** | Không cấu hình backup database | *Mất một lần là mất luôn* | Xóa nhầm hoặc lỗi ổ đĩa mà mục Backups có `0 bản sao lưu`. | **MUST** thiết lập backup tự động định kỳ (hàng ngày + lưu ngoài ổ DB chính) và định kỳ **kiểm thử restore** trên môi trường dev/staging. |
| **20/50** | Xử lý sai múi giờ | *Báo cáo lệch nguyên một ngày* | Giờ VN `01/01 06:30` bị lưu/đọc UTC thành `31/12 23:30` → doanh thu/ca trực rơi sai tháng/năm. | **MUST** chốt một múi giờ nghiệp vụ duy nhất (VD: `Asia/Ho_Chi_Minh`, UTC+7) xuyên suốt DB/Backend/Frontend/Cronjob; cẩn thận với ca qua nửa đêm và viết test biên `23:59` / `00:01`. |

---

## Nhóm 3: Backend & Kiến trúc (21/50 – 30/50)

| Mã | Tên lỗi | Kết luận gốc | Triệu chứng / Nguy cơ | Quy tắc bắt buộc cho AI (`MUST` / `MUST NOT`) |
| --- | --- | --- | --- | --- |
| **21/50** | Lưu file bằng base64 trong DB | *Database béo phì, API lê lết* | Ảnh `3 MB` biến thành `~4 MB` chuỗi base64 nhét thẳng vào cột DB làm chậm backup & API. | **MUST** lưu file/ảnh vào object storage hoặc thư mục lưu trữ tách biệt (nén kích thước hợp lý) và chỉ lưu **đường dẫn (`path`/`url`)** trong DB. |
| **22/50** | Chọn sai micro hoặc mono | *Dao mổ trâu giết gà, hoặc ngược lại* | Dựng 12 microservices cho app 3 trang, hoặc dồn mọi thứ thành 1 khối khó sửa/deploy. | **MUST** chọn kiến trúc vừa tầm với quy mô thực tế (ưu tiên *modular monolith* gọn gàng, tách rõ router/controller/service/repository thay vì tách service quá sớm). |
| **23/50** | Viết trùng hàm đã có | *Sửa 1 chỗ, lỗi còn 3 chỗ* | Cùng 1 logic định dạng tiền có 4 hàm (`formatMoney`, `formatVND`, `toCurrency`, `fmtTien`). | **MUST** tìm kiếm và **tái sử dụng** helper/service/component sẵn có trong repo trước khi tạo mới (*Single Source of Truth*). |
| **24/50** | File vài nghìn dòng ôm mọi việc | *AI đọc tốn token, sửa là trật* | `App.tsx` dài `4.812` dòng chứa cả UI, API, state, validation. | **MUST** tách mô-đun theo trách nhiệm (mục tiêu giữ file logic/service/component ngắn gọn, dễ đọc, độ phức tạp thấp). |
| **25/50** | `try/catch` nuốt lỗi | *Báo "thành công", thực tế không có gì xảy ra* | `catch (e) {}` bỏ qua lỗi rồi vẫn toast *"Lưu thành công!"* trong khi DB trống. | **MUST NOT** nuốt lỗi âm thầm ở luồng ghi dữ liệu chính. **MUST** log lỗi server, rollback transaction và trả HTTP error rõ ràng để UI báo đúng cho người dùng. |
| **26/50** | Bấm 2 lần, tạo 2 bản ghi | *UI im lặng, người dùng bấm tiếp* | Thiếu loading/khóa nút & thiếu idempotency khiến bấm 2 lần sinh 2 đơn hàng/2 email. | **MUST** khóa nút + hiện trạng thái loading phía UI **VÀ** kiểm tra idempotency (`client_uuid` / `X-Idempotency-Key` + `UNIQUE INDEX`) phía Backend cho mọi thao tác tạo mới/thanh toán/sync offline. |
| **27/50** | Gọi API ngoài không timeout, retry | *Đối tác đơ, mình đơ theo* | Treo request vô thời hạn (`4:59`) làm nghẽn toàn bộ worker/pool. | **MUST** đặt timeout rõ ràng (VD: `5–15s`), retry có backoff giới hạn cho lỗi tạm thời và xử lý fallback an toàn khi dịch vụ bên thứ 3 lỗi. |
| **28/50** | Nhồi tác vụ nặng vào một request | *Chạy nửa chừng thì hết giờ* | Gửi 5.000 email hoặc xuất hàng chục nghìn dòng trong 1 HTTP request → `504 Timeout`. | **MUST** đưa tác vụ nặng (gửi email hàng loạt, đồng bộ lớn, xử lý ảnh/file lớn) vào hàng đợi nền (Queue/Job), chia lô (*batching*) và giới hạn khoảng ngày/số dòng khi export đồng bộ. |
| **29/50** | Hardcode model AI trong code *(Lưu ý đặc biệt)* | *Model mới ra, model cũ bị khóa: app tạch* | Ghim cứng tên model trong mã nguồn; khi provider ngừng hỗ trợ model cũ thì tính năng chết ngay. | **MUST** đưa tên model AI, endpoint và model dự phòng (`AI_MODEL`, `AI_MODEL_FALLBACK`) ra `.env` hoặc bảng cấu hình để đổi nóng không cần sửa code/build lại. |
| **30/50** | AI bịa thư viện, dùng API cũ | *Code rất tự tin, chạy thì không* | Đề xuất package không tồn tại (`404 Not Found`, nguy cơ typosquatting/mã độc) hoặc dùng hàm deprecated. | **MUST** kiểm tra package thật trên registry/tài liệu chính thức (hoặc `package.json`/`composer.json` hiện có) và build/test thực tế sau khi cài; **MUST NOT** cài package lạ không rõ nguồn gốc. |

---

## Nhóm 4: UI/UX (31/50 – 40/50)

| Mã | Tên lỗi | Kết luận gốc | Triệu chứng / Nguy cơ | Quy tắc bắt buộc cho AI (`MUST` / `MUST NOT`) |
| --- | --- | --- | --- | --- |
| **31/50** | Thanh trượt ngang không cố định | *Cuộn xuống đáy mới kéo ngang được* | Bảng rộng nhiều cột phải cuộn qua 200 dòng mới thấy thanh cuộn ngang. | **MUST** bọc bảng trong vùng cuộn gọn (`overflow-x: auto` có `max-height` hợp lý), cố định header/cột hành động hoặc rút gọn cột phù hợp độ phân giải chuẩn (`1440px`). |
| **32/50** | UI chớp nháy | *Giật như app sắp sập* | Dữ liệu cũ biến mất trắng xóa rồi mới hiện lại mỗi lần filter/refetch. | **MUST** giữ dữ liệu cũ với overlay loading nhẹ (*keepPreviousData*) hoặc skeleton ổn định chiều cao thay vì xóa trắng DOM. |
| **33/50** | Không có loading | *Người dùng tưởng đơ, bấm liên hồi* | Nút `Xác nhận` không có spinner và không `disabled` khi đang gửi request. | **MUST** hiển thị loading rõ ràng và vô hiệu hóa (`disabled`) nút gửi trong suốt thời gian request đang chạy. |
| **34/50** | Không có trạng thái rỗng và lỗi | *Màn hình trắng, tự đoán đi* | API lỗi hoặc không có dữ liệu nhưng trang để trắng trơn. | **MUST** thiết kế đủ 4 trạng thái cho mọi view dữ liệu: *Loading*, *Empty* (kèm hướng dẫn), *Error* (kèm nút *Thử lại*), và *Success*. |
| **35/50** | Vỡ giao diện mobile | *Nút "Lưu" trốn ngoài màn hình* | Chỉ kiểm thử trên laptop; trên điện thoại tràn ngang, cắt chữ, mất nút hành động. | **MUST** kiểm thử cả viewport di động (VD: `390–430px` Android/iOS Safari) lẫn desktop (`1440px`), đảm bảo `scrollWidth <= clientWidth` và vùng bấm ngón tay đủ rộng. |
| **36/50** | Modal, dropdown bị che hoặc cắt | *Thấy mà không bấm được* | `overflow: hidden` hoặc sai `z-index` làm dropdown/nút đáy modal bị khuất. | **MUST** dùng portal/teleport cho modal & dropdown, bật `scrollable` + thanh nút hành động cố định (`VCardActions` / sticky footer) với modal dài. |
| **37/50** | Lưu xong phải F5 mới thấy | *Tưởng mất, nhập lại lần nữa* | Toast báo đã lưu nhưng danh sách không refetch/cập nhật → người dùng nhập trùng 2 lần. | **MUST** cập nhật state cục bộ hoặc refetch danh sách ngay sau mọi thao tác tạo/sửa/xóa/duyệt thành công. |
| **38/50** | F5 hoặc Back là mất dữ liệu đang nhập | *10 phút gõ form đổ sông* | Reload hoặc bấm Back vô tình làm mất toàn bộ form dài/bản nháp. | **MUST** lưu nháp tự động (`localStorage`/`sessionStorage`/IndexedDB) cho form dài hoặc cảnh báo rời trang (`beforeunload` / route guard) khi còn dữ liệu chưa lưu. |
| **39/50** | Mỗi trang một kiểu | *Một app, năm ông thiết kế* | Nút hành động lẫn lộn (`Lưu`, `SAVE`, `lưu lại`, `Submit →`, `Ok nhé`), màu sắc/typography không đồng nhất. | **MUST** tuân thủ một Design System chung (bảng màu, component, ngôn ngữ tiếng Việt, vị trí nút, cách dùng modal/toast — không dùng `window.prompt()`/`window.confirm()`). |
| **40/50** | Lỗi font tiếng Việt, chữ tràn khung | *Nhìn là mất niềm tin* | Font thiếu dấu tiếng Việt (`H□ s□ ứng vi□n`), nút/header tràn khung hoặc gãy dòng xấu. | **MUST** dùng font hỗ trợ đầy đủ tiếng Việt (`UTF-8`), kiểm tra trực quan bằng ảnh chụp trình duyệt thực tế cho nhãn dài, tiêu đề bảng và nút trên cả mobile lẫn desktop. |

---

## Nhóm 5: Quy trình làm việc với AI (41/50 – 50/50)

| Mã | Tên lỗi | Kết luận gốc | Triệu chứng / Nguy cơ | Quy tắc bắt buộc cho AI (`MUST` / `MUST NOT`) |
| --- | --- | --- | --- | --- |
| **41/50** | Worktree thừa không dọn | *Ổ đĩa đầy, sửa nhầm chỗ* | Tích trữ nhiều `worktree-fix-login-2`, `worktree-final-v2` làm đầy ổ đĩa & sửa nhầm nhánh. | **MUST** làm việc trên nhánh rõ ràng (`dev`, `fix/*`, `feat/*`), dọn sạch worktree/nhánh tạm ngay sau khi merge xong. |
| **42/50** | Đẻ file nháp `.md`, docs vô tội vạ | *Repo thành bãi rác* | Sinh đầy `PLAN_v2.md`, `FINAL_fix.md`, `NOTES.md`, `test_tmp.js` làm nhiễu context của AI về sau. | **MUST** cập nhật vào tài liệu hiện có thay vì đẻ file mới trùng lặp; đặt script/file tạm vào thư mục scratch ngoài repo và dọn sạch sau khi hoàn tất. |
| **43/50** | Để AI loop sửa lỗi không điểm dừng | *Token cháy, lỗi còn nguyên* | Sửa → lỗi → sửa tới vòng 27, đốt cạn token mà không giải quyết được gốc rễ. | **MUST** giới hạn số vòng lặp tự sửa (VD: tối đa **3 vòng/ticket**); quá ngưỡng phải dừng lại, tổng hợp nguyên nhân và xin quyết định từ người dùng. |
| **44/50** | Code ngay, không spec, không plan | *Làm rất nhanh một thứ sai* | Bảo làm "chiếc xe máy", AI làm ra "máy cày" — nhanh 5 phút nhưng mất 5 ngày sửa lại. | **MUST** đi đúng thứ tự **`Spec → Plan → Task → Code`**; xác nhận phạm vi, yêu cầu bảo mật & tiêu chí nghiệm thu trước khi sửa code không tầm thường. |
| **45/50** | Data giả còn sót trên production | *Dashboard đẹp long lanh, không số nào là thật* | Hardcode `MOCK_DATA`, `"John Doe"`, `"test123"` còn sót trên dashboard production. | **MUST NOT** để mock data, fallback số liệu giả hay seeder test chạy trên production. Kiểm tra tách biệt môi trường trước khi release. |
| **46/50** | Cho AI cầm chìa khóa production | *Một lệnh reset, bay cả database* | AI agent có full quyền chạy `db reset` thẳng lên production làm bay sạch bảng và dữ liệu. | **MUST NOT** cấp quyền tự thực thi lệnh phá hủy/deploy production không qua duyệt cho AI. Mọi lệnh `reset`, `drop`, `truncate`, đẩy production bắt buộc có xác nhận rõ ràng của người dùng. |
| **47/50** | Sửa 1 lỗi, AI đổi cả phần đang tốt | *Vá một lỗ, thủng ba lỗ* | Yêu cầu sửa 1 nút bị lệch nhưng `git diff` chạm cả `auth.ts`, `payment.ts`, `database.types.ts`. | **MUST** giữ thay đổi tối giản, đúng phạm vi ticket (*surgical diff*); **MUST** xem lại `git diff --stat` trước khi commit để đảm bảo không đụng file ngoài phạm vi. |
| **48/50** | Tin câu "đã xong" của AI | *Người test đầu tiên là khách* | AI báo *"Hoàn thành 100% ✅"* nhưng deploy lên thì bấm Đăng nhập không chạy. | **MUST** kiểm chứng bằng bằng chứng thật: `lint`, `build`, unit test, API test và E2E trình duyệt thực tế (nếu UI) qua một bước QA độc lập trước khi báo xong. |
| **49/50** | AI sửa test cho pass | *Test xanh, app đỏ* | AI đổi `expect(luong).toBe(15_000_000)` thành `expect(luong).toBe(0)` chỉ để test báo xanh. | **MUST NOT** làm yếu hoặc sửa assertion test để che giấu bug. Chỉ được cập nhật fixture test khi nghiệp vụ thực sự thay đổi và đã được người dùng xác nhận rõ. |
| **50/50** | Deploy thẳng production | *Sập là không có nút quay lại* | Đẩy thẳng từ máy dev lên production, bỏ qua staging/preview/test và không có rollback. | **MUST** đi theo luồng **`dev → kiểm thử/QA PASS → staging/preview → merge main/master → gắn tag phiên bản → deploy`**, kèm backup DB và phương án rollback rõ ràng. |

---

## Checklist Kiểm Duyệt Nhanh 10 Điểm (Trước khi Commit / Deploy)

- [ ] **1. Secrets & `.env`:** Không có key/mật khẩu ở frontend, không dính `.env` hoặc file cấu hình cục bộ trong `git diff --cached`.
- [ ] **2. Backend Auth & IDOR:** Mọi endpoint ghi/xóa/xem theo `{id}` đều có middleware xác thực, kiểm tra role và scope mục tiêu/chủ sở hữu.
- [ ] **3. Input & Upload:** Có validation chặt phía server, chống XSS/path traversal, giới hạn loại/kích thước file và không lưu base64 vào DB.
- [ ] **4. DB Safety:** Đã tách DB dev vs prod, có migration tái lập được, có index/unique/FK, dùng transaction cho nghiệp vụ nhiều bảng và có lịch backup.
- [ ] **5. Múi giờ & Idempotency:** Dùng thống nhất 1 múi giờ (UTC+7); nút submit có loading/lock + `client_uuid` / idempotency key.
- [ ] **6. Error Handling & Logging:** Không nuốt lỗi ở `try/catch`, không lộ stack trace/provider ra client, không in token/mật khẩu ra log.
- [ ] **7. Performance:** Không còn query N+1, không bị cắt dòng im lặng, tác vụ nặng đưa vào queue/giới hạn batch, API có rate limit & timeout.
- [ ] **8. UI/UX Thực tế:** Đủ 4 trạng thái (loading/empty/error/success), không lỗi font tiếng Việt, không tràn mobile (`390–430px`), modal scrollable/nút cố định, lưu xong tự cập nhật danh sách.
- [ ] **9. Scope & File Hygiene:** `git diff --stat` tối giản đúng yêu cầu, không sửa test cho pass, không để mock data hay file rác `.md` trong repo.
- [ ] **10. Kiểm chứng & Rollback:** Đã chạy lint/build/test/E2E thật (không tin báo miệng), tách nhánh `dev → main/master`, gắn tag và có đường rollback.

---

## Prompt Mẫu Nạp Cho AI Ở Các Dự Án Sau

```text
Trước khi lập kế hoạch hoặc viết code, hãy đọc file `docs/50_LOI_VIBE_CODE_AI_GUARDRAILS.md` và tuân thủ toàn bộ 50 quy tắc (đặc biệt: Default Deny RBAC & chống IDOR ở Backend, không lộ secret/.env, không tin dữ liệu client, DB transaction + migration + tách dev/prod, chống N+1/rate-limit/timeout, giữ diff tối giản không sửa test cho pass, kiểm chứng bằng lint/build/test/browser thật, không tự chạy lệnh phá hủy lên production, và dừng hỏi sau tối đa 3 vòng sửa lỗi).

Trong báo cáo cuối, hãy xác nhận ngắn gọn các mục trong "Checklist Kiểm Duyệt Nhanh 10 Điểm" đã được kiểm tra và mục nào còn lưu ý.
```
