# Backend — Hướng dẫn thiết lập và chạy (VoiceAI)

Tài liệu này mô tả chính xác các bước để thiết lập, chạy và kiểm tra `backend` sau khi clone repository.

## Yêu cầu
- Python 3.11
- `ffmpeg` (nếu cần decode audio/VAD)
- Kết nối mạng để truy cập Supabase (REST + DB)

## Thiết lập nhanh (Windows / PowerShell)

1. Tạo virtualenv và kích hoạt:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Cài dependencies:

```powershell
pip install -r requirements.txt
# Nếu muốn tính năng tuỳ chọn
pip install -r requirements-optional.txt
```

3. Chuẩn bị file cấu hình `.env` ở thư mục gốc (xem mục sau).

### Tạo `.env` từ mẫu (chính xác cho PowerShell)

1. Copy file mẫu sang `.env`:

```powershell
Copy-Item .env.example .env
```

2. Mở và chỉnh `.env` bằng editor (ví dụ PowerShell + Notepad):

```powershell
notepad .env
# hoặc dùng VS Code nếu có
code .env
```

3. Sau khi sửa xong, lưu và chạy kiểm tra kết nối (xem phần "Kiểm tra kết nối DB & REST").

## `.env` — biến môi trường (bắt buộc/quan trọng)

Tạo `./.env` với các biến sau (ví dụ):

```
DATABASE_URL=postgresql://<db_user>:<db_password>@db.<project>.supabase.co:5432/postgres?sslmode=require
SUPABASE_URL=https://<project>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service_role_key>
SUPABASE_ANON_KEY=<anon_key>
APP_ENV=development
APP_PORT=8000
GOOGLE_APPLICATION_CREDENTIALS=path\to\google-credentials.json
```

Lưu ý:
- `DATABASE_URL` phải là host DB đúng — Supabase thường dùng host dạng `db.<project>.supabase.co` hoặc `db.<project>.<region>.supabase.co`.
- Không commit `.env` lên Git.

## Kiểm tra kết nối DB & REST (PowerShell)

1) Kiểm tra DNS & port của DB host:

```powershell
Resolve-DnsName db.<project>.supabase.co
Test-NetConnection -ComputerName db.<project>.supabase.co -Port 5432
```

2) Kiểm tra REST Supabase với `SERVICE_ROLE_KEY`:

```powershell
$headers = @{ 'apikey' = '<SERVICE_ROLE_KEY>'; 'Authorization' = 'Bearer <SERVICE_ROLE_KEY>' }
Invoke-RestMethod -Uri 'https://<project>.supabase.co/rest/v1/calls?select=id&limit=1' -Method Get -Headers $headers
```

3) Kiểm tra kết nối Postgres bằng script Python có sẵn:

```powershell
python scripts\test_db_connect.py
```

Nếu lệnh `Resolve-DnsName` không phân giải được host DB, hãy kiểm tra:
- Tên host trong `DATABASE_URL` có đúng không (đối chiếu với Supabase dashboard).
- DNS cục bộ / VPN / WARP / firewall có chặn không.

## Chạy server (dev)

```powershell
.\.venv\Scripts\Activate.ps1
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Mở `http://127.0.0.1:8000/voice_ai` hoặc trang frontend tương ứng để test WebSocket streaming.

## Migrations / Schema

- Schema gốc nằm ở `db/voiceai_schema_and_rls.sql`.
- Nếu dùng Supabase, áp SQL trong dashboard SQL editor hoặc dùng CLI để chạy migrations.

## Debug & lỗi phổ biến (chính xác)

- socket.gaierror / getaddrinfo failed: tên host trong `DATABASE_URL` không phân giải; kiểm tra host và DNS. Nếu host là `db.us-east-1.supabase.co` thì thường SAI — phải là `db.<project>.supabase.co` hoặc tương tự.
- Nếu direct Postgres không kết nối nhưng REST reachable: backend hỗ trợ REST fallback (dùng `SUPABASE_SERVICE_ROLE_KEY`) — code sẽ cố tạo `calls` trước khi chèn `conversation_logs` để tránh lỗi FK.
- Nếu vẫn gặp lỗi 23503 (FK): REST tạo `calls` có thể bị block do RLS; đảm bảo `SUPABASE_SERVICE_ROLE_KEY` đúng và có quyền.
- STT timeout (`400 Audio Timeout Error`): client phải gửi audio liên tục, tránh khoảng ngắt quá dài trước khi bắt đầu gửi.
- Fallback logs: khi DB không ghi được, backend sẽ append dòng vào `rag_logs.csv` ở root để debug.

## Chạy test

```powershell
.\.venv\Scripts\Activate.ps1
pip install pytest
pytest -q
```

## Bảo mật

- Không commit `SUPABASE_SERVICE_ROLE_KEY` hoặc `DATABASE_URL` chứa mật khẩu.
- Sử dụng `.env` và `.gitignore` để giữ secrets ngoài repo.

## Ghi chú phát triển

- WebSocket chính: `backend/voice_stream.py`.
- Nếu muốn hiện thông báo lỗi lưu DB ở frontend: lắng nghe message `type: "db_error"` qua WebSocket.
- File fallback log: `rag_logs.csv` (root project).

---

Nếu muốn, mình có thể tiếp tục và:
- Thêm `/.env.example` với placeholders (mình có thể tạo file này),
- Hoặc chạy server và thực hiện 1 cuộc thử nghiệm để xác minh logging hoạt động.
