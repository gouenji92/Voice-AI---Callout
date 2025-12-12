Developer Setup & Run (Vietnamese)

Mục tiêu: hướng dẫn nhanh để một developer mới có thể clone repo, chuẩn bị môi trường và chạy server local.

Yêu cầu trước:
- Python 3.11+
- Git
- (Tùy chọn) Docker nếu muốn chạy Postgres local
- Truy cập để tải các file model và credentials (những file này không có trong repo public)

1) Clone repository

```
git clone https://github.com/gouenji92/Voice-AI---Callout.git
cd Voice-AI---Callout
```

2) Tạo virtual environment và cài dependencies

PowerShell:

```
python -m venv .venv
& .venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
```

3) Thiết lập biến môi trường

- Tạo file `.env` ở thư mục gốc (copy từ `.env.example` nếu có).
- Bắt buộc phải thêm các giá trị sau (ví dụ):
  - `DATABASE_URL` — chuỗi kết nối Postgres hoặc Supabase
  - `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` (nếu dùng Supabase)
  - `GOOGLE_APPLICATION_CREDENTIALS` — đường dẫn tới file JSON credential của Google (tải riêng và đặt cục bộ)
  - `APP_PORT`, `APP_ENV` tùy chỉnh theo nhu cầu

Lưu ý: file credentials **không** được commit vào repo.

4) Tải models và dữ liệu lớn (nếu cần)

- Repo public đã loại bỏ các model lớn (`models/*.safetensors`). Nếu bạn cần chạy tính năng embedding / RAG local, tải các file model phù hợp và đặt vào:

```
models/embeddings/ft-emb/model.safetensors
models/embeddings/ft-emb-100e/model.safetensors
models/embeddings/ft-emb-labeled/model.safetensors
```

- Nếu muốn lưu model trong GitHub, cấu hình `git lfs` và push file qua LFS — xem mục LFS bên dưới.

5) Database / Migrations

- Nếu dùng Postgres local, khởi container (ví dụ docker-compose) hoặc đảm bảo `DATABASE_URL` trỏ tới DB đúng.
- Chạy migration (nếu repo cung cấp script):

```
python scripts/run_migrations.py
```

Hoặc thực hiện SQL trong `db/migrations` bằng tool bạn dùng.

6) Chạy server (development)

PowerShell:

```
& .venv\\Scripts\\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Mở `http://127.0.0.1:8000/voice_ai` (hoặc endpoint tương ứng) để kiểm tra.

7) Test audio / STT

- Frontend `frontend/voice_ai.html` dùng MediaRecorder để gửi audio qua WebSocket tới `/ws/call/audio`.
- Nếu muốn tự động kiểm tra server behavior khi không gửi audio, có script `scripts/test_ws_no_audio.py` (kiểm tra và chỉnh theo môi trường).

8) Git LFS (nếu muốn lưu model trên GitHub)

- Cài Git LFS: https://git-lfs.github.com/
- Trong repo local:

```
git lfs install
git lfs track "models/**"
git add .gitattributes
git commit -m "Track models with Git LFS"
```

- Lưu ý: nếu model đã từng được commit trước đó, bạn phải xóa lịch sử (git-filter-repo / BFG) để loại file lớn khỏi lịch sử, hoặc push vào repo mới.

9) Bảo mật & Rotating keys

- Nếu các key/credentials đã từng lộ, bạn PHẢI rotate / revoke chúng ngay (Supabase service role, Google service account). Việc này không thể thay thế bằng code — phải làm trên dashboard tương ứng.

10) Troubleshooting nhanh

- Lỗi bind port 8000: kiểm tra tiến trình đang chiếm port `netstat -ano | findstr ":8000"` rồi dừng `taskkill /PID <pid> /F`.
- Lỗi Google STT Audio Timeout: client phải gửi chunk audio sớm; server đã áp dụng retry & treat-timeout-as-end-of-utterance logic. Nếu vẫn gặp lỗi, kiểm tra timestamp/stutter ở client.
- Lỗi DB (FK / RLS): xem logs `rag_logs.csv` và config `DATABASE_URL`/RLS trong Supabase.

Nếu muốn, tôi có thể tạo thêm một `setup.ps1` (PowerShell) để tự động tạo venv, cài deps, và tạo `.env` mẫu.
