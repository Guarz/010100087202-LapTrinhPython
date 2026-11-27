# Giải thích mã nguồn StudyPlanner

Tài liệu này đi qua **từng chức năng** của hệ thống và chỉ ra **code nằm ở đâu, chạy thế nào**.
Đọc kèm `README.md` (cài đặt, deploy) và `docs/erd.md` (sơ đồ ERD).

> Số dòng trong liên kết (VD `views.py:102`) đúng với commit hiện tại; sau khi sửa code có thể lệch vài dòng.

## Mục lục

1. [Kiến trúc tổng thể](#1-kiến-trúc-tổng-thể)
2. [Cấu trúc thư mục](#2-cấu-trúc-thư-mục)
3. [Cấu hình hệ thống (`core/`)](#3-cấu-hình-hệ-thống-core)
4. [Mô hình dữ liệu](#4-mô-hình-dữ-liệu-plannermodelspy)
5. [Tài khoản: đăng ký, xác thực email, đăng nhập, quên mật khẩu](#5-tài-khoản-đăng-ký-xác-thực-email-đăng-nhập-quên-mật-khẩu)
6. [Phân quyền và quản lý người dùng](#6-phân-quyền-và-quản-lý-người-dùng)
7. [Hồ sơ cá nhân và bộ màu giao diện](#7-hồ-sơ-cá-nhân-và-bộ-màu-giao-diện)
8. [Môn học, deadline, tài liệu ôn tập](#8-môn-học-deadline-tài-liệu-ôn-tập)
9. [Lịch học: sự kiện, kéo thả, lịch bận](#9-lịch-học-sự-kiện-kéo-thả-lịch-bận)
10. [Thuật toán sinh kế hoạch tuần](#10-thuật-toán-sinh-kế-hoạch-tuần-plannerschedulerpy)
11. [Điểm rủi ro trễ hạn](#11-điểm-rủi-ro-trễ-hạn-plannerriskpy)
12. [Trợ lý AI](#12-trợ-lý-ai-plannerai_assistantpy)
13. [Đồng bộ lịch .ics](#13-đồng-bộ-lịch-ics-plannericalendarpy)
14. [Nhắc deadline](#14-nhắc-deadline)
15. [Lời mời lịch qua email](#15-lời-mời-lịch-qua-email)
16. [Gửi email qua Brevo](#16-gửi-email-qua-brevo-planneremail_backendspy)
17. [Pomodoro](#17-pomodoro)
18. [API phụ trợ FastAPI](#18-api-phụ-trợ-fastapi-plannerfastapi_apppy)
19. [Background jobs: Celery + Redis](#19-background-jobs-celery--redis)
20. [Giao diện (templates)](#20-giao-diện-templates)
21. [Deploy](#21-deploy)
22. [Kiểm thử](#22-kiểm-thử-plannertestspy)
23. [Bảng URL đầy đủ](#23-bảng-url-đầy-đủ)

---

## 1. Kiến trúc tổng thể

```
 Trình duyệt (Django Templates + Tailwind, FullCalendar, Pomodoro JS)
        │  HTTP
        ▼
 uvicorn ── core/asgi.py ──┬── /api/v2/*  → FastAPI (planner/fastapi_app.py)
                           └── /*         → Django (core/urls.py → planner/urls.py → planner/views.py)
                                               │
          ┌────────────────────────────────────┼──────────────────────────────┐
          ▼                                    ▼                              ▼
   Logic nghiệp vụ (hàm thuần)          Django ORM (models.py)        Dịch vụ ngoài
   scheduler.py  risk.py                       │                      • Brevo API (email)
   icalendar.py  calendar_invites.py           ▼                      • Gemini / Ollama / OpenAI (AI)
   ai_assistant.py  pomodoro_*.py       PostgreSQL (Supabase)
                                        hoặc SQLite khi chạy local
          ▲
          │ job nền
   Celery worker + beat ◄── Redis (hàng đợi) ◄── signals.py / views.py đẩy job
```

Nguyên tắc chung trong code:

- **Logic tính toán là hàm thuần** (không truy cập DB): `plan_sessions`, `compute_free_slots`,
  `calculate_risk`, `build_invite_ics`… Nhờ vậy viết unit test dễ và FastAPI dùng lại được.
- **View chỉ điều phối**: đọc request → kiểm tra quyền → gọi form/logic → trả template hoặc JSON.
- **Mọi truy vấn đều lọc theo `user=request.user`**, nên người dùng không xem/sửa được dữ liệu của người khác.
- **Dịch vụ ngoài có phương án dự phòng**: thiếu AI key thì dùng phân tích tự động, thiếu Brevo key thì in email ra console,
  thiếu Redis thì Celery chạy ngay trong tiến trình web.

---

## 2. Cấu trúc thư mục

| Đường dẫn | Vai trò |
|---|---|
| `core/settings.py` | Cấu hình Django: database, email, Celery, AI, bảo mật |
| `core/asgi.py` | Gộp FastAPI (`/api/v2`) và Django vào một ứng dụng ASGI |
| `core/celery.py` | Khởi tạo Celery app |
| `planner/models.py` | 7 model: UserProfile, Course, Task, ScheduleBlock, RecurringSchedule, PomodoroLog (+ User của Django) |
| `planner/views.py` | Toàn bộ view (trang HTML và API JSON) |
| `planner/urls.py` | Bảng định tuyến URL |
| `planner/forms.py` | Form nhập liệu và kiểm tra dữ liệu |
| `planner/scheduler.py` | Thuật toán sinh kế hoạch tuần |
| `planner/risk.py` | Điểm rủi ro trễ hạn 0–100 |
| `planner/ai_assistant.py` | Trợ lý AI (tóm tắt ngày, cảnh báo, lời khuyên) |
| `planner/icalendar.py` | Xuất / nhập file `.ics` |
| `planner/calendar_invites.py` | Lời mời lịch qua email (iTIP) |
| `planner/accounts.py` | Token và email xác thực tài khoản |
| `planner/email_backends.py` | Backend gửi email qua Brevo API |
| `planner/signals.py` | Tự đẩy job lời mời lịch khi Task/ScheduleBlock thay đổi |
| `planner/tasks.py` | Celery task |
| `planner/themes.py` | 5 bộ màu giao diện |
| `planner/context_processors.py` | Biến dùng chung cho mọi template (chuông nhắc việc, theme) |
| `planner/pomodoro_services.py` | Kiểm tra và lưu phiên Pomodoro |
| `planner/pomodoro_statistics.py` | Thống kê Pomodoro, chuỗi ngày (streak), heatmap |
| `planner/fastapi_app.py` | API phụ trợ FastAPI |
| `planner/management/commands/` | Lệnh `seed_demo_data`, `send_deadline_reminders` |
| `planner/templatetags/planner_extras.py` | Filter `countdown` ("còn 1 ngày 3 giờ") |
| `templates/` | Giao diện HTML (Django Templates) |
| `static/planner/pomodoro/` | CSS + JS của trang Pomodoro |
| `build.sh`, `start.sh`, `render.yaml`, `Procfile` | Cấu hình build/chạy khi deploy |

---

## 3. Cấu hình hệ thống (`core/`)

### 3.1. `core/settings.py`

Mọi giá trị bí mật đọc từ biến môi trường (file `.env` khi chạy local, mục Environment khi deploy):

| Nhóm | Biến | Ý nghĩa |
|---|---|---|
| Bảo mật | `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` | Khi `DEBUG=false`: bật cookie Secure, chuyển HTTPS, HSTS |
| Database | `DATABASE_URL` | Có → PostgreSQL (Supabase). Không có → SQLite `db.sqlite3` |
| Celery | `REDIS_URL` | Có → Celery dùng Redis. Không có → chạy eager (ngay trong web) |
| Email | `BREVO_API_KEY`, `MAIL_FROM`, `MAIL_FROM_NAME` | Có key → gửi qua Brevo. Không có → in email ra console |
| AI | `LLM_PROVIDER`, `OLLAMA_URL`/`AI_BASE_URL`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `AI_MODEL` | Xem mục 12 |
| Nhắc việc | `REMINDER_HOURS_BEFORE`, `CRON_SECRET` | Nhắc trước bao nhiêu giờ; bí mật cho endpoint cron |

Database được đọc bằng `dj-database-url`:

```python
DATABASE_URL = os.getenv('DATABASE_URL', f"sqlite:///{BASE_DIR / 'db.sqlite3'}")
DATABASES = {'default': dj_database_url.parse(DATABASE_URL, conn_max_age=600,
                                              ssl_require=DATABASE_URL.startswith('postgres'))}
```

Khi chạy `manage.py test`, settings **tự chuyển sang SQLite và Celery eager**, để test không đụng tới
Supabase thật và không cần Redis.

### 3.2. `core/asgi.py` – Django + FastAPI trong một server

```python
app = FastAPI()
app.mount('/api/v2', api)                 # FastAPI phụ trợ
app.mount('/', django_application)        # mọi URL còn lại → Django
```

Nhờ vậy chỉ cần một lệnh `uvicorn core.asgi:application` là chạy cả hai.

### 3.3. `core/celery.py`

Tạo Celery app, đọc mọi cấu hình có tiền tố `CELERY_` trong settings và tự tìm các task trong `planner/tasks.py`.
Lịch chạy định kỳ (`CELERY_BEAT_SCHEDULE`) gọi task nhắc deadline mỗi 15 phút.

---

## 4. Mô hình dữ liệu (`planner/models.py`)

```
User (Django) ─1──1─ UserProfile        (giờ ngủ, token lịch, xác thực email, theme, bật lời mời lịch)
     │
     ├─1──n─ Course ─1──n─ Task         (deadline, ưu tiên, thời lượng, tài liệu)
     ├─1──n─ Task ─1──n─ ScheduleBlock  (phiên học / sự kiện trên lịch)
     ├─1──n─ RecurringSchedule          (lịch bận lặp hằng tuần: đi học, đi làm thêm)
     └─1──n─ PomodoroLog ──n──1─ Task   (phiên tập trung)
```

| Model | Trường quan trọng | Ghi chú |
|---|---|---|
| `UserProfile` | `sleep_hours`, `preferred_study_hours`, `calendar_token` (UUID), `email_verified`, `pending_email`, `calendar_invites_enabled`, `theme` | Tạo tự động khi cần (`get_or_create`) |
| `Course` | `code`, `name` | Mã môn không trùng trong cùng tài khoản |
| `Task` | `deadline`, `estimated_minutes`, `priority` (1 cao – 3 thấp), `status` (todo / in_progress / completed), `material_url`, `material_file`, `reminder_sent_for` | `reminder_sent_for` chống gửi nhắc trùng |
| `ScheduleBlock` | `start_time`, `end_time`, `is_fixed`, `status` (suggested / confirmed), `task` | `is_fixed=True` là lịch bận; `suggested` là gợi ý của thuật toán |
| `RecurringSchedule` | `day_of_week`, `start_time`, `end_time`, `category` | Được "trải" ra thành ScheduleBlock cố định khi lập lịch |
| `PomodoroLog` | `session_uuid` (unique), `actual_seconds`, `status`, `resumed_from`, `quick_goal_title` | `session_uuid` chống lưu trùng một phiên |

**`InviteStateMixin`** ([models.py:39](planner/models.py:39)) – dùng cho Task và ScheduleBlock. Hai trường
`invite_sequence` / `invite_hash` chỉ được Celery cập nhật bằng `queryset.update()`. Mixin ghi đè `save()` để
**bỏ qua hai trường này** khi form/view lưu, tránh việc object cũ trong bộ nhớ ghi đè giá trị mới hơn.

---

## 5. Tài khoản: đăng ký, xác thực email, đăng nhập, quên mật khẩu

**File:** [forms.py](planner/forms.py), [accounts.py](planner/accounts.py), [views.py](planner/views.py), templates `register.html`, `login.html`, `verify_email_sent.html`, `password_reset_*.html`, `emails/`.

### 5.1. Đăng ký – `register_view` ([views.py:1096](planner/views.py:1096))

1. `RegisterForm` ([forms.py:149](planner/forms.py:149)) chỉ có **3 trường**: email, tên đăng nhập, mật khẩu.
   - Tên đăng nhập là duy nhất; email **được trùng** (một email nhiều tài khoản).
   - Mật khẩu kiểm tra bằng `validate_password` của Django (≥ 8 ký tự, không quá giống tên, không chỉ gồm số).
   - Mật khẩu được băm bằng `set_password` (PBKDF2-SHA256), DB không lưu mật khẩu gốc.
2. Tạo `UserProfile` với `email_verified=False`.
3. Gửi email xác thực (`send_verification_email`) rồi chuyển tới trang "Kiểm tra hộp thư". **Chưa đăng nhập.**

### 5.2. Xác thực email – `accounts.py`

```python
class EmailVerificationTokenGenerator(PasswordResetTokenGenerator):
    def _make_hash_value(self, user, timestamp):
        return f'{user.pk}{user.email}{pending}{verified}{timestamp}'
```

- Token **ký bằng `SECRET_KEY`**, không lưu trong DB, hết hạn sau `PASSWORD_RESET_TIMEOUT` (3 ngày).
- Hash chứa trạng thái `email_verified` nên **link chỉ dùng được một lần**: xác thực xong, hash đổi, token cũ hết hiệu lực.
- `verify_email` ([views.py:1156](planner/views.py:1156)) giải mã `uidb64`, kiểm tra token, đặt `email_verified=True`
  (hoặc đổi sang `pending_email` nếu đang đổi email).
- `resend_verification_email` cho gửi lại, giới hạn **60 giây** giữa 2 lần (lưu thời điểm trong session).

### 5.3. Đăng nhập – `login_view` ([views.py:1191](planner/views.py:1191))

- `LoginForm` ([forms.py:205](planner/forms.py:205)) kế thừa `AuthenticationForm` của Django, thêm
  `confirm_login_allowed` để **chặn tài khoản chưa xác thực email**.
- Đúng mật khẩu nhưng chưa xác thực → chuyển tới trang gửi lại email.
- Sau đăng nhập chuyển về `?next=` nếu là URL nội bộ (`_safe_next_url` dùng `url_has_allowed_host_and_scheme`, chống open redirect).
- Phiên đăng nhập lưu ở bảng `django_session`, trình duyệt giữ cookie `sessionid` (HttpOnly).
- **Đăng xuất chỉ nhận POST** (`@require_POST`) để trang khác không thể đăng xuất người dùng bằng một link.

### 5.4. Quên mật khẩu

Dùng view có sẵn của Django, chỉ thay template và form:

- `PasswordResetRequestView` ([views.py:1492](planner/views.py:1492)): `PasswordResetForm` gửi **một email cho mỗi tài khoản**
  dùng địa chỉ đó; email ghi rõ **tên đăng nhập** (`templates/planner/emails/password_reset.txt`).
- Email không tồn tại vẫn báo "đã gửi" → không lộ email nào đã đăng ký.
- `PasswordResetConfirmView` ([views.py:1501](planner/views.py:1501)): đặt mật khẩu mới xong thì đánh dấu luôn
  `email_verified=True` (mở được link trong hộp thư = đã chứng minh sở hữu email).

---

## 6. Phân quyền và quản lý người dùng

**File:** [views.py:1386](planner/views.py:1386) trở đi, template `user_admin_list.html`, `403.html`.

| Vai trò | Cách xác định | Quyền |
|---|---|---|
| **Sinh viên** | `is_staff=False` | Chỉ dữ liệu của mình |
| **Quản trị viên** | `is_staff=True` | Thêm trang Quản lý người dùng |
| **Superuser** | `is_superuser=True` | Thêm `/admin/` của Django; quản trị viên thường không sửa được superuser |

```python
def admin_required(view_func):
    @wraps(view_func)
    @login_required
    def wrapper(request, *args, **kwargs):
        if not request.user.is_staff:
            raise PermissionDenied('Chỉ quản trị viên mới truy cập được trang này.')
        return view_func(request, *args, **kwargs)
    return wrapper
```

- Chưa đăng nhập → chuyển tới `/login/?next=...`; sinh viên → **lỗi 403** (trang `templates/403.html`).
- `user_admin_list`: tìm theo tên/email, lọc theo vai trò/trạng thái khóa, phân trang 20, thống kê
  (`annotate(Count('tasks'))` đếm số nhiệm vụ mỗi người trong **một câu truy vấn**).
- `user_admin_toggle_active`: khóa/mở khóa (`is_active`). Django tự chặn đăng nhập tài khoản bị khóa.
- `user_admin_toggle_staff`: cấp/gỡ quyền quản trị.
- `_managed_user` chặn: tự khóa / tự hạ quyền chính mình, quản trị viên thường sửa superuser.
- Mọi thao tác thay đổi dữ liệu chỉ nhận **POST** + CSRF token.

---

## 7. Hồ sơ cá nhân và bộ màu giao diện

**`profile_view`** ([views.py:1274](planner/views.py:1274)) xử lý nhiều form trên một trang, phân biệt bằng
trường ẩn `form`:

| `form=` | Việc làm |
|---|---|
| `profile` | Đổi họ tên. **Tên đăng nhập không đổi được.** Đổi email → lưu vào `pending_email`, gửi link xác nhận tới email mới; email chỉ đổi khi bấm link |
| `cancel_email` | Hủy đổi email (link đã gửi tự mất hiệu lực vì hash thay đổi) |
| `password` | Đổi mật khẩu; `update_session_auth_hash` giữ phiên đăng nhập hiện tại |
| `invites` | Bật/tắt lời mời lịch qua email (mục 15) |
| `theme` | Chọn bộ màu |

**Bộ màu** – [themes.py](planner/themes.py):

- 5 theme (Chàm, Tím học tập, Xanh ngọc, Xanh dương, Cam năng lượng), mỗi theme có thang `brand` 50–900 và `accent`.
- `theme_css_variables()` sinh biến CSS, VD `--brand-600: 79 70 229;`.
- Context processor `theme` ([context_processors.py:33](planner/context_processors.py:33)) đọc `UserProfile.theme`
  và đưa vào mọi trang; `base.html` khai báo Tailwind `brand-*` bằng `rgb(var(--brand-600) / <alpha-value>)`.
  Đổi theme chỉ đổi biến CSS, không phải sửa template.
- `contrast_ratio()` tính tỉ lệ tương phản WCAG; test bắt buộc mọi theme đạt ≥ 4.5:1.

---

## 8. Môn học, deadline, tài liệu ôn tập

| Chức năng | View | Form |
|---|---|---|
| Danh sách + thêm deadline (trang Tổng quan) | `task_list` [views.py:102](planner/views.py:102) | `TaskForm` |
| Sửa | `edit_task` [views.py:208](planner/views.py:208) | `TaskForm` |
| Đánh dấu xong / làm lại | `toggle_task_status` | – |
| Xóa (POST) | `delete_task` | – |
| Tải tài liệu đính kèm | `download_study_material` | – |
| Môn học | `course_list`, `delete_course` | `CourseForm` |

Luồng lưu deadline (mẫu chung cho mọi form):

```python
form = TaskForm(request.POST, request.FILES, user=request.user)
if form.is_valid():
    task = form.save(commit=False)   # tạo object, chưa ghi DB
    task.user = request.user         # chủ sở hữu gán ở server, không tin dữ liệu gửi lên
    task.save()                      # INSERT
    return redirect('task_list')     # PRG: F5 không gửi lại form
```

- `TaskForm(user=...)` chỉ liệt kê **môn học của chính người dùng**.
- File tài liệu: chỉ nhận pdf/doc/docx/ppt/pptx/txt, giới hạn dung lượng; lưu trong `media/`, **không phục vụ trực tiếp**
  mà qua `download_study_material` có kiểm tra chủ sở hữu.
- Trang Tổng quan tính điểm rủi ro cho từng task (`assess_task`), thống kê và lịch hôm nay.

---

## 9. Lịch học: sự kiện, kéo thả, lịch bận

| Chức năng | Code |
|---|---|
| Trang lịch (FullCalendar) | `calendar_view`, `templates/planner/calendar.html` |
| Dữ liệu sự kiện JSON | `calendar_events_api` [views.py:341](planner/views.py:341) |
| Tạo / sửa / xóa sự kiện | `create_schedule_block`, `edit_schedule_block`, `delete_schedule_block` (`ScheduleBlockForm`) |
| Kéo thả / kéo giãn | `update_block_time_api` [views.py:666](planner/views.py:666) |
| Lịch bận lặp hằng tuần + giờ ngủ/học | `recurring_schedule_list`, `delete_recurring` (`RecurringScheduleForm`, `StudyHoursForm`) |

- `calendar_events_api` trả về deadline (đỏ: ưu tiên cao, cam: khác, xanh lá: đã xong) và ScheduleBlock
  (xám: lịch cố định, **nền nhạt: gợi ý của AI**, màu theme: đã xác nhận).
- Kéo thả trong FullCalendar gửi `fetch` POST JSON `{id, start, end}` kèm CSRF token. Server kiểm tra dữ liệu,
  chủ sở hữu, không cho sửa lịch cố định, rồi đặt `status='confirmed'`:
  ```python
  block.status = 'confirmed'
  block.save(update_fields=['start_time', 'end_time', 'status'])   # chỉ UPDATE 3 cột
  ```
  Phiên đã xác nhận được **giữ lại** khi sinh lịch tuần lần sau.

---

## 10. Thuật toán sinh kế hoạch tuần (`planner/scheduler.py`)

Gọi khi bấm **"Lập lịch tuần"** → `trigger_auto_schedule` → `generate_weekly_plan(user)` ([scheduler.py:185](planner/scheduler.py:185)).

**Hằng số:** phiên tối đa 90 phút, tối thiểu 25 phút, nghỉ 10 phút, tối đa 240 phút/ngày, lập cho 7 ngày.

**Các bước:**

1. **Xóa gợi ý cũ** (`status='suggested'`) trong tương lai; giữ nguyên phiên đã xác nhận.
2. **Trải lịch bận lặp lại** (`RecurringSchedule`) thành `ScheduleBlock(is_fixed=True)` cho 7 ngày.
3. **`compute_free_slots`** ([scheduler.py:71](planner/scheduler.py:71)) – tìm khoảng trống:
   với mỗi ngày, lấy khung giờ thức (từ giờ dậy tới giờ ngủ, hỗ trợ ngủ sau nửa đêm), trừ đi các khối bận
   (đã sắp xếp), bỏ khoảng < 30 phút. Ngày hôm nay bắt đầu từ "bây giờ + 15 phút".
4. **Trừ thời lượng đã có phiên xác nhận** cho từng task.
5. **`plan_sessions`** ([scheduler.py:114](planner/scheduler.py:114)) – xếp phiên (hàm thuần):
   ```
   sắp task theo (ưu tiên cao → thấp, deadline gần → xa, thời lượng dài → ngắn)
   với mỗi task:
       duyệt các khoảng trống theo thời gian (first-fit):
           có thể dùng = min(phần còn lại của khoảng trống tới deadline, quota còn lại của ngày)
           phiên = min(còn lại, 90, có thể dùng)
           nếu phần dư < 25 phút → rút ngắn phiên để không để lại mẩu lẻ (VD 100' → 75' + 25')
           nếu phiên < 25 phút → bỏ khoảng này
           ghi phiên, cộng quota ngày, dời đầu khoảng trống thêm 10 phút nghỉ
       phần không xếp được → trả về trong "unscheduled"
   ```
6. **`bulk_create`** các phiên thành `ScheduleBlock(status='suggested')` – một câu INSERT cho nhiều dòng.
7. View báo số phiên đã tạo và task nào chưa xếp đủ.

Ràng buộc được đảm bảo: **không chồng lịch bận, không vượt deadline, không phiên lẻ < 25 phút, ≤ 4 giờ/ngày.**
Unit test: `PlanSessionsUnitTests`, `WeeklyPlanIntegrationTests`.

---

## 11. Điểm rủi ro trễ hạn (`planner/risk.py`)

`calculate_risk(...)` ([risk.py:60](planner/risk.py:60)) là hàm thuần, trả về `RiskResult(score, level, remaining_minutes, hours_left, reasons)`.

```
remaining = thời lượng ước tính − phút Pomodoro đã tập trung
capacity  = min(phút còn lại tới hạn, max(240, giờ_còn_lại/24 × 240))   # năng lực học còn lại
điểm = 50 × min(remaining / capacity, 1)        # 1. áp lực thời gian
     + 20 (≤24h) | 12 (≤72h) | 6 (≤7 ngày)       # 2. độ gấp
     + 10 (ưu tiên cao) | 5 (trung bình)         # 3. ưu tiên
     + 10 nếu chưa học phiên nào và còn ≤ 72h    # 4. chưa bắt đầu
     + 10 × tỉ lệ khối lượng chưa được xếp lịch  # 5. chưa có lịch
Đã xong = 0 · Quá hạn = 100 · ≥70: Cao · ≥40: Trung bình · còn lại: Thấp
```

- Mỗi thành phần đóng góp thêm **lý do** bằng tiếng Việt (VD "Cần 180 phút nhưng chỉ còn khoảng 120 phút học khả dụng").
- `assess_task` ([risk.py:137](planner/risk.py:137)) lấy dữ liệu từ DB (tổng `actual_seconds` Pomodoro, phút đã xếp lịch trước deadline) rồi gọi `calculate_risk`.
- Hiển thị: thanh rủi ro ở Tổng quan, bảng ở Trợ lý AI, API `GET /api/risk/` và `POST /api/v2/risk`.

---

## 12. Trợ lý AI (`planner/ai_assistant.py`)

1. **`build_context`** gom dữ liệu: task + điểm rủi ro, lịch hôm nay, Pomodoro 7 ngày.
2. **`_fallback_insights`** luôn tạo sẵn kết quả "tự động" (không cần AI) – dùng khi không có AI hoặc AI lỗi.
3. **`get_ai_provider`** ([ai_assistant.py:99](planner/ai_assistant.py:99)) chọn nhà cung cấp, tất cả gọi qua **SDK `openai` theo chuẩn OpenAI-compatible**:

   | Ưu tiên | Điều kiện | Gọi tới |
   |---|---|---|
   | 1 | `AI_BASE_URL`/`OLLAMA_URL` hoặc `LLM_PROVIDER=ollama` | Ollama (máy cá nhân hoặc Colab qua tunnel) |
   | 2 | `GEMINI_API_KEY` | Gemini qua endpoint tương thích OpenAI |
   | 3 | `OPENAI_API_KEY` | OpenAI |

4. **`analyze_schedule_with_ai`** ([ai_assistant.py:166](planner/ai_assistant.py:166)) gửi prompt (system: cố vấn học tập, chỉ dựa trên dữ liệu, trả JSON),
   yêu cầu `response_format={'type': 'json_object'}` với 3 khóa `daily_summary`, `risk_warnings`, `habit_advice`.
   `_parse_json` bóc khối ```` ```json ```` mà model nhỏ hay chèn. Lỗi mạng/timeout → trả phân tích dự phòng kèm `ai_error`,
   trang ghi "Không kết nối được AI".
5. `docs/ollama_colab.ipynb`: notebook chạy Ollama trên Colab và mở API bằng Cloudflare Tunnel.

---

## 13. Đồng bộ lịch .ics (`planner/icalendar.py`)

Chuẩn iCalendar (RFC 5545), tự viết bằng Python, không dùng thư viện ngoài.

| Chức năng | Code | Ghi chú |
|---|---|---|
| Tạo nội dung `.ics` | `build_user_calendar` [icalendar.py:42](planner/icalendar.py:42) | Mỗi Task/ScheduleBlock là một `VEVENT` có `UID` cố định |
| Tải file | `/calendar/export.ics` | Cần đăng nhập |
| Link đăng ký (Google Calendar "Từ URL") | `/calendar/feed/<token>.ics` | Không cần đăng nhập, bảo vệ bằng `calendar_token` (UUID); đổi token bằng `/calendar/feed/reset/` |
| Nhập file `.ics` | `parse_ics_events` + `import_ics_for_user` | Thành lịch bận cố định; bỏ qua sự kiện đã qua và trùng |

Hàm phụ: `_escape_text` (escape `, ; \ xuống dòng`), `_fold_line` (ngắt dòng 75 byte), `_format_datetime` (giờ UTC `...Z`),
`_unfold`/`_unescape_text`/`_parse_ics_datetime` (đọc 3 kiểu giờ: UTC, `TZID=`, `VALUE=DATE`).

---

## 14. Nhắc deadline

Ba lớp nhắc:

1. **Trong ứng dụng** – context processor `upcoming_deadlines` ([context_processors.py:11](planner/context_processors.py:11)):
   mọi trang có chuông hiển thị deadline trong `REMINDER_HOURS_BEFORE` giờ tới và số task quá hạn;
   `base.html` hiện thông báo trình duyệt (mỗi task 1 lần/ngày).
2. **Email** – lệnh `python manage.py send_deadline_reminders`:
   lọc task chưa xong, hạn trong N giờ tới, và `reminder_sent_for` khác `deadline` → gửi email → ghi `reminder_sent_for = deadline`.
   Nhờ vậy **mỗi deadline chỉ nhắc một lần**; đổi deadline thì được nhắc lại.
3. **Tự động định kỳ** – Celery beat gọi `send_deadline_reminders_task` mỗi 15 phút (mục 19).
   Dự phòng: endpoint `POST /internal/cron/reminders/` (header `X-Cron-Secret`, so sánh bằng `hmac.compare_digest`).

---

## 15. Lời mời lịch qua email

**File:** [calendar_invites.py](planner/calendar_invites.py), [signals.py](planner/signals.py), [tasks.py](planner/tasks.py).

```
Lưu/xóa Task hoặc ScheduleBlock
   → signals.py (post_save / pre_delete)
   → transaction.on_commit → Celery: sync_calendar_invite_task / cancel_calendar_invite_task
   → calendar_invites.sync_invite → build_invite_ics → email qua Brevo
```

- Chỉ chạy khi người dùng **bật trong Hồ sơ** và **email đã xác thực**.
- Chỉ gửi cho deadline và phiên học **đã xác nhận** (không gửi lịch bận cố định, không gửi gợi ý của thuật toán; `bulk_create` không phát signal).
- `build_invite_ics` ([calendar_invites.py:109](planner/calendar_invites.py:109)) tạo iCalendar `METHOD:REQUEST` với `ORGANIZER`, `ATTENDEE`, `VALARM` nhắc trước 1 giờ.
- **Cập nhật đúng sự kiện cũ:** cùng `UID`, `SEQUENCE` tăng dần. Xóa / hoàn thành → `METHOD:CANCEL`, `STATUS:CANCELLED`.
- **Chỉ gửi lại khi nội dung đổi:** `invite_hash` = SHA-256 của (tiêu đề, giờ, mô tả).
- Email gồm phần `text/calendar; method=REQUEST` và tệp đính kèm `invite.ics`.

---

## 16. Gửi email qua Brevo (`planner/email_backends.py`)

`BrevoApiBackend` là một **email backend của Django**, nên mọi chỗ gọi `send_mail` / `EmailMessage` (xác thực,
quên mật khẩu, nhắc deadline, lời mời lịch) tự đi qua Brevo khi có `BREVO_API_KEY`.

- `build_payload` ([email_backends.py:41](planner/email_backends.py:41)) chuyển `EmailMessage` → JSON của Brevo:
  `sender`, `to` (giữ tên hiển thị), `subject`, `textContent`, `htmlContent`, `attachment` (base64).
- Gửi `POST https://api.brevo.com/v3/smtp/email` (header `api-key`) bằng `urllib` của thư viện chuẩn.
- Dùng **API HTTPS** thay vì SMTP vì nhiều nền tảng deploy gói free chặn cổng SMTP.

---

## 17. Pomodoro

**Backend:**

| File | Nội dung |
|---|---|
| `pomodoro_view` | Trang Pomodoro, truyền danh sách task đã lên lịch |
| `save_pomodoro_api` → `pomodoro_services.save_pomodoro_session` | Kiểm tra (`validate_*`), tìm task, phiên tiếp nối (`resumed_from`), rồi lưu trong `transaction.atomic()`. Gửi trùng cùng `session_uuid` → trả bản ghi cũ (idempotent); cùng UUID khác dữ liệu → từ chối |
| `pomodoro_statistics.get_pomodoro_statistics` | Tổng phút, số phiên, **chuỗi ngày (streak)** |
| `calculate_current_streak` | Đếm ngược các ngày liên tiếp có phiên hoàn thành (tính từ hôm nay, hoặc hôm qua nếu hôm nay chưa học) |
| `pomodoro_heatmap_api` | Dữ liệu heatmap theo ngày (múi giờ Việt Nam) |

**Frontend** (`static/planner/pomodoro/js/`, ES modules):

| File | Vai trò |
|---|---|
| `app.js` | Điểm vào, khởi tạo các module |
| `task-selector.js` | Chọn task / mục tiêu nhanh |
| `focus-timer.js` | Đồng hồ đếm ngược, tạm dừng, gác lại |
| `session-recorder.js` | Gửi phiên lên `api/save-pomodoro/` |
| `session-summary.js` | Màn hình chúc mừng sau phiên |
| `statistics.js`, `heatmap.js`, `heatmap-controller.js` | Thống kê, heatmap |
| `music-player.js`, `background-picker.js`, `background-data.js` | Nhạc nền, ảnh nền |
| `layout-height-sync.js` | Căn chiều cao các khung |

Khi hết phiên, trang phát sự kiện `pomodoro:focus-complete`; `base.html` bắt sự kiện này để hiện thông báo trình duyệt.

---

## 18. API phụ trợ FastAPI (`planner/fastapi_app.py`)

Gắn tại `/api/v2` (tài liệu Swagger: `/api/v2/docs`). Dùng **Pydantic** kiểm tra dữ liệu vào/ra và
**dùng lại hàm thuần** của hệ thống:

| Endpoint | Gọi | Mục đích |
|---|---|---|
| `GET /api/v2/health` | – | Health check cho Render |
| `POST /api/v2/risk` | `calculate_risk` | Tính điểm rủi ro từ dữ liệu gửi lên |
| `POST /api/v2/plan` | `plan_sessions` | Xếp lịch thử với danh sách task + khoảng trống |

---

## 19. Background jobs: Celery + Redis

| Thành phần | Vai trò |
|---|---|
| **Redis** | Hàng đợi job (broker) và nơi lưu kết quả |
| **Celery worker** | Lấy job ra chạy: gửi email nhắc, lời mời lịch |
| **Celery beat** | Đồng hồ hẹn giờ: 15 phút đẩy job nhắc deadline một lần |

Task trong [tasks.py](planner/tasks.py):

- `send_deadline_reminders_task` – gọi lệnh `send_deadline_reminders`.
- `sync_calendar_invite_task`, `cancel_calendar_invite_task` – tự thử lại khi lỗi mạng (`autoretry_for=(OSError,)`).
- `send_all_calendar_invites_task` – gửi lời mời cho mọi mục sắp tới khi vừa bật tính năng.

Không có `REDIS_URL` → `CELERY_TASK_ALWAYS_EAGER=True`: `.delay()` chạy ngay trong web, app vẫn đủ chức năng
(trừ beat định kỳ). Trên Render, `start.sh` chạy worker + beat nền cùng uvicorn.

---

## 20. Giao diện (templates)

- `templates/base.html`: khung chung – thanh menu (đánh dấu trang đang mở), chuông nhắc việc, menu tài khoản
  (có mục Quản lý người dùng nếu là quản trị viên), thông báo (Django messages), skip link, hỗ trợ bàn phím,
  `prefers-reduced-motion`, nút hiện/ẩn mật khẩu, biến màu theme.
- Tailwind CSS (CDN) với các lớp dùng chung: `.card`, `.btn-primary`, `.field`, `.badge`, `.nav-link`…
- `templatetags/planner_extras.py`: filter `countdown` hiển thị "còn 1 ngày 3 giờ" bằng tiếng Việt.
- Trang chính: `task_list.html` (Tổng quan), `calendar.html`, `ai_assistant.html`, `pomodoro/index.html`,
  `course_list.html`, `recurring_list.html`, `profile.html`, `user_admin_list.html`, trang đăng nhập/đăng ký.

---

## 21. Deploy

| File | Vai trò |
|---|---|
| `render.yaml` | Blueprint Render: Key Value (Redis, free) + web service (free), DB là Supabase |
| `build.sh` | `pip install` → `collectstatic` → `migrate` |
| `start.sh` | Có `REDIS_URL` thì chạy Celery worker + beat nền, rồi `uvicorn` |
| `Procfile` | Cho Railway/Heroku: tiến trình `web`, `worker`, `release` |

Khi `DEBUG=false`: cookie Secure, chuyển HTTPS (`SECURE_SSL_REDIRECT`), HSTS, nhận diện HTTPS sau proxy
(`SECURE_PROXY_SSL_HEADER`), host Render tự thêm vào `ALLOWED_HOSTS`/`CSRF_TRUSTED_ORIGINS`.

---

## 22. Kiểm thử (`planner/tests.py`)

Chạy: `python manage.py test planner` (luôn dùng SQLite + Celery eager).

| Nhóm test | Kiểm tra |
|---|---|
| `CourseTaskTests`, `DeadlineAndCalendarCrudTests` | CRUD deadline/sự kiện, quyền sở hữu |
| `StudyMaterialUploadTests` | Upload/tải tài liệu, giới hạn định dạng |
| `DeadlineReminderCommandTests`, `CronReminderEndpointTests` | Nhắc deadline, không gửi trùng, endpoint cron |
| `CalendarIcsExportTests`, `IcsSyncAndReminderTests` | Xuất/đăng ký/nhập `.ics` |
| `PlanSessionsUnitTests`, `WeeklyPlanIntegrationTests` | Thuật toán lập lịch |
| `RiskScoreTests` | Điểm rủi ro |
| `RecurringOwnershipTests` | Không xóa được lịch bận của người khác |
| `FastApiAuxiliaryTests` | API FastAPI |
| `UserRoleAndProfileTests` | Phân quyền, 403, khóa tài khoản, hồ sơ, đổi mật khẩu, chống open redirect |
| `EmailVerificationAndPasswordResetTests` | Đăng ký 3 trường, xác thực email, quên mật khẩu nhiều tài khoản, đổi email |
| `BrevoBackendTests` | Định dạng request Brevo (mock mạng) |
| `CalendarInviteTests` | REQUEST/SEQUENCE/CANCEL, chỉ gửi khi đổi nội dung |
| `AiProviderTests` | Chọn nhà cung cấp AI, xử lý JSON, dự phòng khi AI tắt |
| `ThemeTests` | Bộ màu, tương phản WCAG |
| `AuthenticationAndSeedTests` | Đăng nhập, lệnh seed |

---

## 23. Bảng URL đầy đủ

| URL | View | Ghi chú |
|---|---|---|
| `/` | `task_list` | Tổng quan + thêm deadline |
| `/task/<id>/edit/`, `/toggle/`, `/delete/`, `/material/` | `edit_task`, `toggle_task_status`, `delete_task`, `download_study_material` | |
| `/courses/`, `/courses/<id>/delete/` | `course_list`, `delete_course` | |
| `/calendar/` | `calendar_view` | |
| `/calendar/events/new/`, `<id>/edit/`, `<id>/delete/` | CRUD ScheduleBlock | |
| `/api/calendar-events/` | `calendar_events_api` | JSON cho FullCalendar |
| `/api/update-block-time/` | `update_block_time_api` | Kéo thả |
| `/calendar/export.ics`, `/calendar/feed/<token>.ics` | xuất, link đăng ký | |
| `/calendar/import/`, `/calendar/feed/reset/` | nhập `.ics`, đổi token | |
| `/recurring/`, `/recurring/<id>/delete/` | lịch bận, giờ ngủ/học | |
| `/auto-schedule/` | `trigger_auto_schedule` | Lập lịch tuần (POST) |
| `/pomodoro/`, `/api/save-pomodoro/`, `/api/pomodoro-statistics/`, `/api/pomodoro-heatmap/` | Pomodoro | |
| `/ai-assistant/`, `/api/risk/` | Trợ lý AI, điểm rủi ro | |
| `/register/`, `/login/`, `/logout/` | Tài khoản | Đăng xuất chỉ POST |
| `/verify-email/sent/`, `/verify-email/resend/`, `/verify-email/<uid>/<token>/` | Xác thực email | |
| `/password-reset/`, `/password-reset/sent/`, `/reset/<uid>/<token>/`, `/reset/done/` | Quên mật khẩu | |
| `/profile/` | `profile_view` | Hồ sơ, mật khẩu, email, lời mời lịch, bộ màu |
| `/manage/users/`, `/<id>/toggle-active/`, `/<id>/toggle-staff/` | Quản lý người dùng | Chỉ quản trị viên |
| `/internal/cron/reminders/` | `cron_send_reminders` | Dự phòng khi không có Celery |
| `/api/v2/health`, `/api/v2/risk`, `/api/v2/plan`, `/api/v2/docs` | FastAPI | |
| `/admin/` | Django admin | Chỉ superuser |
