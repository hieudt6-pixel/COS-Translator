# COS Patch Note Translator

Tool dịch patch note CookieRun: OvenSmash từ EN sang VN/TH/ID/TW với Glossary tích hợp 600+ terms game official.

## Deploy lên Vercel (5 phút)

### Bước 1 — Push lên GitHub
```bash
# Tạo repo mới trên github.com, rồi:
git init
git add .
git commit -m "first commit"
git remote add origin https://github.com/YOUR_USERNAME/cos-translator.git
git push -u origin main
```

### Bước 2 — Connect Vercel
1. Vào **vercel.com** → Sign up bằng GitHub
2. Bấm **"Add New Project"**
3. Import repo `cos-translator` vừa tạo
4. Bấm **Deploy** (giữ nguyên mọi settings)

### Bước 3 — Thêm API Key
1. Vào project Settings → **Environment Variables**
2. Thêm:
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: key của bạn (lấy tại console.anthropic.com)
3. Bấm **Save** → vào **Deployments** → **Redeploy**

### Xong! 🎉
Vercel sẽ cho bạn link dạng `https://cos-translator-xxx.vercel.app`

---

## Cấu trúc project

```
cos-translator/
├── api/
│   └── translate.js    ← Backend proxy (giữ API key an toàn)
├── public/
│   └── index.html      ← Frontend tool
└── vercel.json         ← Cấu hình routing
```

## Cách dùng
1. Paste hoặc upload file .docx tiếng Anh
2. Chọn ngôn ngữ cần dịch
3. Xem glossary terms được match tự động
4. Bấm Dịch → nhận 2 bản cho mỗi ngôn ngữ (Mainsite + In-game)
5. Copy hoặc tải .docx
