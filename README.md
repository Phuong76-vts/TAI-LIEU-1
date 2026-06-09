# Gemini OCR Studio

Web OCR **ảnh & PDF** chỉ dùng **Google Gemini API** (không dùng Mistral). Tính năng:

- 📷 OCR ảnh (JPG/PNG…) và 📄 PDF bằng Gemini.
- 📋 **Copy raw text** (Markdown + LaTeX).
- 👁️ **Xem trước** có render công thức toán bằng **MathJax** và bảng Markdown.
- ✂️ Sau khi OCR, **tách đề thành từng câu hỏi**, chọn câu cần giải và để Gemini **tạo lời giải** (chi tiết hoặc ngắn gọn).
- 🔑 **API key nhập ở giao diện**, lưu trong `localStorage` của trình duyệt (không gửi tới server nào ngoài Google).

Stack: **React 18 + Vite**, `better-react-mathjax`, `marked`, `lucide-react`.

---

## 1. Chạy local

Yêu cầu: Node.js ≥ 18.

```bash
npm install
npm run dev
```

Mở http://localhost:5173 → nhấn **Nhập API key** → dán Gemini API key.

> Lấy key miễn phí tại https://aistudio.google.com/app/apikey

Build production:

```bash
npm run build      # tạo thư mục dist/
npm run preview    # xem thử bản build
```

---

## 2. Đưa lên GitHub

```bash
git init
git add .
git commit -m "Gemini OCR Studio"
git branch -M main
git remote add origin https://github.com/<tài-khoản>/<repo>.git
git push -u origin main
```

---

## 3. Deploy lên Vercel

**Cách A — qua giao diện web (khuyên dùng):**

1. Vào https://vercel.com → **Add New… → Project**.
2. Chọn repo vừa push.
3. Vercel tự nhận diện Vite. Để mặc định:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. Nhấn **Deploy**.

**Cách B — qua CLI:**

```bash
npm i -g vercel
vercel
vercel --prod
```

Không cần khai báo biến môi trường nào — API key do người dùng tự nhập trên giao diện và lưu cục bộ.

File `vercel.json` đã cấu hình rewrite SPA sẵn.

---

## Lưu ý

- Giới hạn gửi trực tiếp tới Gemini ~18MB/file (inline request). PDF rất lớn nên tách nhỏ trước.
- Nếu gặp lỗi `429`, bạn đã chạm giới hạn tốc độ của tier miễn phí — chờ chút rồi thử lại.
- Có thể đổi model OCR / model giải bài trong **Cài đặt**.

## Cấu trúc

```
src/
  App.jsx                  # bố cục & state chính
  lib/
    gemini.js              # mọi lời gọi Gemini API (OCR, tách câu, giải)
    useLocalStorage.js     # hook lưu key + đọc file base64
  components/
    SettingsModal.jsx      # nhập/kiểm tra API key, chọn model
    Uploader.jsx           # kéo thả / dán / chọn ảnh-PDF
    ResultPanel.jsx        # tab Raw text + Preview
    MathPreview.jsx        # render Markdown + MathJax
    QuestionSolver.jsx     # tách câu hỏi & tạo lời giải
  styles.css
```
