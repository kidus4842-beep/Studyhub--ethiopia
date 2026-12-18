# StudyHub Ethiopia — Native Android (Flutter) + Secure FastAPI Backend

Complete, production-structured codebase featuring:
- **Permanent Owner/Admin Free Access** (`role = 'owner_admin'`, seeded strictly via server `.env` — ordinary users cannot self-promote).
- **12 Real PDF Indexing & OCR Pipeline** (`backend/app/pdf_processor.py` using `pypdf` + `pytesseract` OCR fallback for scanned PDFs).
- **Grounded AI Question Generator** (`backend/app/ai_generator.py` calling Gemini REST API strictly from the backend with zero API keys inside Flutter; refuses fake fallback questions with HTTP 503 if `GEMINI_API_KEY` is unset).
- **All 7 Question Types**: `multiple_choice`, `true_false`, `matching`, `fill_blank`, `short_answer`, `definition`, `date_history`.
- **Practice Test Mode** (grade/subject/unit/topic filters, difficulty, question count, timed/untimed countdown, hidden answer key until submission, auto-scoring, explanations, page references, incorrect review, retry with new questions).
- **Protected Android Viewing** (`FLAG_SECURE` enforced in `MainActivity.kt`, dynamic repeating watermark overlay, short-lived signed viewer tokens, zero public PDF storage URLs).
- **Pricing & Manual Payment Verification**: 300 ETB one-time bundle, Telebirr `0921586593`, configurable CBE Birr, manual admin verification required before unlocking.

## Required Pre-Launch Configuration
1. Copy `backend/.env.example` to `backend/.env` and set:
   - `STUDYHUB_JWT_SECRET` (64-char random secret)
   - `STUDYHUB_OWNER_EMAIL` & `STUDYHUB_OWNER_PASSWORD` (strong owner credentials)
   - `GEMINI_API_KEY` (backend only — never put in Flutter)
   - `STUDYHUB_TELEBIRR_OWNER_NAME` (confirm display name before public launch)
   - Optional `STUDYHUB_CBE_BIRR_NUMBER` / `STUDYHUB_CBE_BIRR_OWNER_NAME`
2. Run backend:
   ```bash
   cd backend
   pip install -r requirements.txt
   python scripts/seed_pdfs.py /path/to/your/12/pdfs
   uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```
3. Run automated backend tests:
   ```bash
   cd backend && python tests/test_api.py
   ```
4. Build Android Flutter APK (on a machine with Flutter SDK):
   ```bash
   cd flutter_app
   flutter pub get
   flutter build apk --release --dart-define=STUDYHUB_API_URL=https://YOUR_HTTPS_BACKEND
   ```
   For production scale, replace SQLite with PostgreSQL and local `private_pdf_vault/` with private S3/GCS storage (signed URLs or backend streaming).
