# Kế hoạch tạo Web App ôn tập cho bé gái lớp 1

## 1. Phân tích nội dung chương trình (từ các file PDF)

### Toán lớp 1 - Học kỳ 1:
- **Cộng trừ trong phạm vi 10**: 3+6, 8-5, 7-5, 9-2-4, 8+1, v.v.
- **So sánh**: >, <, = (ví dụ: 2+3 ... 6-1, 7-1 ... 7+1)
- **Sắp xếp số**: từ lớn đến bé / bé đến lớn (1, 9, 10, 0)
- **Tìm số lớn nhất / bé nhất** trong dãy
- **Bài toán văn**: "Trên đĩa có 7 quả cam, bé lấy 1 quả. Còn bao nhiêu?"
- **Điền số vào ô trống**: 8 - ... > 4 + 3
- **Đếm hình học**: tam giác, khối lập phương
- **Dãy số**: 0; 2; 4; ...; 10

### Tiếng Việt lớp 1 - Học kỳ 1:
- **Đọc hiểu**: Đoạn văn ngắn (Bà ốm, Chiến sĩ đảo xa, Gà và Vịt, Châu chấu và cào cào)
- **Viết vần/tiếng/từ**: am, eo, iên, uông / bà, tre, hà, nam / quả chanh, chênh chếch
- **Chép câu**: "Em rất thích đi học..."
- **Phân biệt chữ**: g/gh, c/k, ng/ngh, âu/ay, c/k, g/gh
- **Điền từ**: Đồng sức đồng ... (lòng/nòng), trời ... (nắng/lắng)
- **Sắp xếp từ thành câu**: "Ca nô / đi / cho bé / bố mẹ"
- **Vần**: ua, ay, ươm, iêu, dương, iu, anh, ong, uôn, uôc, uôt
- **Bài tập chữ**: Khoanh chữ đúng (bê/ghế, nghé/ngé, cá cờ/kờ, gà/ghà)

---

## 2. Kiến trúc ứng dụng

### Tech Stack:
- **Frontend**: Vue 3 + TypeScript + Vite
- **Styling**: Tailwind CSS (mobile-first)
- **PWA**: Vite PWA Plugin (Workbox) - offline support, installable
- **State**: Pinia (lightweight)
- **Data**: JSON files (questions bank) - no backend needed
- **Icons**: Lucide Vue Next
- **Audio**: Web Speech API (text-to-speech cho đọc to)

### Cấu trúc thư mục:
```
/lop-1-web-app
├── public/
│   ├── manifest.json
│   ├── icons/ (PWA icons 72x72 đến 512x512)
│   └── sounds/ (nếu có âm thanh custom)
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── common/ (Button, Card, Modal, ProgressBar, Confetti)
│   │   ├── math/ (MathQuestion, NumberInput, ComparisonOperator)
│   │   ├── vietnamese/ (ReadingComprehension, FillBlank, WordSort, Spelling)
│   │   └── layout/ (Header, Footer, BottomNav, SubjectTabs)
│   ├── composables/
│   │   ├── useQuestions.ts
│   │   ├── useProgress.ts
│   │   ├── useSpeech.ts
│   │   └── usePWA.ts
│   ├── stores/
│   │   ├── progress.ts (Pinia)
│   │   └── settings.ts (Pinia)
│   ├── data/
│   │   ├── math-questions.json
│   │   ├── vietnamese-questions.json
│   │   └── question-types.ts
│   ├── views/
│   │   ├── HomeView.vue
│   │   ├── PracticeView.vue
│   │   ├── ExamView.vue
│   │   ├── ProgressView.vue
│   │   └── SettingsView.vue
│   ├── router/
│   │   └── index.ts
│   ├── App.vue
│   └── main.ts
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
```

---

## 3. Tính năng chi tiết

### 3.1 Chế độ luyện tập (Practice Mode)
- **Chọn môn**: Toán / Tiếng Việt
- **Chọn loại bài**: Trắc nghiệm / Tự luận / Kết hợp
- **Chọn chủ đề**: Theo kỹ năng (cộng, trừ, so sánh, đọc hiểu, viết vần, v.v.)
- **Feedback tức thì**: Đúng/Sai với giải thích ngắn gọn
- **Gợi ý**: Nút "Gợi ý" hiển thị mẹo nhỏ
- **Đọc to**: Nút 🔊 đọc đề bài (Web Speech API)

### 3.2 Chế độ thi thực hành (Exam Mode)
- **Đề thi đầy đủ**: 10-15 câu, trộn trắc nghiệm + tự luận
- **Thời gian**: Đếm ngược (có thể tắt)
- **Kết quả chi tiết**: Điểm, sai câu nào, xem đáp án, giải thích
- **Lưu lịch sử**: Xem lại các lần thi trước

### 3.3 Theo dõi tiến độ (Progress Tracking)
- **Biểu đồ**: Điểm theo ngày/tuần (Chart.js hoặc SVG đơn giản)
- **Kỹ năng yếu**: Highlight các chủ đề sai nhiều
- **Streak**: Số ngày liên tiếp ôn tập
- **Huy hiệu**: "Thần tốc tính toán", "Người đọc hiểu giỏi", "Vần điệu chuẩn"

### 3.4 Tính năng PWA (Mobile-first)
- **Installable**: "Cài đặt lên màn hình chính"
- **Offline**: Service Worker cache tất cả assets + data
- **App-like**: Fullscreen, standalone, splash screen
- **Push notification** (tùy chọn): Nhắc ôn tập hàng ngày

### 3.5 UX cho bé 6-7 tuổi
- **Màu sắc**: Pastel hồng/xanh mint, thân thiện
- **Font**: Quicksand/Comic Neue - dễ đọc, vui nhộn
- **Touch target**: ≥44px, spacing rộng
- **Animation**: Confetti khi đúng, bounce nhẹ
- **Âm thanh**: Click, đúng/sai, hoàn thành (tùy chọn tắt)
- **Hướng dẫn**: Tooltip đầu tiên, icon gợi ý

---

## 4. Dữ liệu câu hỏi (Question Bank)

### Format JSON chung:
```json
{
  "id": "math-001",
  "subject": "math",
  "type": "multiple-choice",
  "topic": "addition-subtraction-10",
  "difficulty": 1,
  "question": "3 + 6 = … + 5",
  "options": ["9", "1", "2", "4"],
  "correctAnswer": "4",
  "explanation": "3 + 6 = 9. 9 - 5 = 4. Vậy đáp án là 4.",
  "audioHint": "Ba cộng sáu bằng chín. Chín trừ năm bằng bốn."
}
```

### Phân loại chủ đề Toán:
| Topic ID | Tên hiển thị | Mô tả |
|----------|--------------|-------|
| addition-10 | Cộng trong 10 | 1+2, 3+6... |
| subtraction-10 | Trừ trong 10 | 9-4, 7-5... |
| mixed-ops | Cộng trừ xen kẽ | 8-3+2, 4+5-1... |
| comparison | So sánh > < = | 2+3 ? 6-1 |
| number-order | Sắp xếp số | Lớn→bé, bé→lớn |
| min-max | Tìm min/max | Trong 1,9,10,0 |
| word-problem | Bài toán văn | Cam, sách, bi... |
| geometry | Hình học | Tam giác, lập phương |
| number-series | Dãy số | 0,2,4,...,10 |

### Phân loại chủ đề Tiếng Việt:
| Topic ID | Tên hiển thị | Mô tả |
|----------|--------------|-------|
| reading-comprehension | Đọc hiểu | Đoạn văn + hỏi đáp |
| writing-rhymes | Viết vần | am, eo, iên, uông... |
| writing-syllables | Viết tiếng | bà, tre, hà, nam... |
| writing-words | Viết từ | quả chanh, chênh chếch |
| copy-sentence | Chép câu | Chép đúng chính tả |
| spelling-choice | Chọn chữ đúng | g/gh, c/k, ng/ngh... |
| fill-blank | Điền từ/vần | Đồng sức đồng... |
| word-sort | Sắp xếp từ thành câu | Ca nô/đi/cho bé... |
| rhyme-words | Từ có vần | ua, ay, uôc, uôt... |

---

## 5. Kế hoạch triển khai (Phases)

### Phase 1: Foundation (Tuần 1)
- [ ] Setup Vite + Vue 3 + TS + Tailwind + Pinia
- [ ] Cấu hình PWA (manifest, service worker, icons)
- [ ] Router + Layout cơ bản (Header, BottomNav)
- [ ] Theme: Colors, fonts, dark/light mode
- [ ] Responsive breakpoints mobile-first

### Phase 2: Core Components (Tuần 1-2)
- [ ] Question renderers cho từng loại (MCQ, FillBlank, Sort, Input)
- [ ] Math-specific components (NumberPad, ComparisonButtons)
- [ ] Vietnamese-specific components (RhythmInput, WordSort)
- [ ] Feedback modal (Đúng/Sai + Giải thích + Confetti)
- [ ] Audio: Text-to-speech wrapper

### Phase 3: Data & Logic (Tuần 2)
- [ ] Tạo question bank JSON từ PDF (≈200-300 câu)
- [ ] Store: Progress, Settings, ExamHistory
- [ ] Composables: useQuestions, useProgress, useSpeech
- [ ] Exam engine: shuffle, timer, scoring

### Phase 4: Views (Tuần 2-3)
- [ ] HomeView: Dashboard với streak, quick start
- [ ] PracticeView: Filter topic, infinite practice
- [ ] ExamView: Full exam flow + result
- [ ] ProgressView: Charts, weak topics, badges
- [ ] SettingsView: Sound, theme, reset data

### Phase 5: Polish & PWA (Tuần 3)
- [ ] Offline testing
- [ ] Install prompt UX
- [ ] Splash screen, loading states
- [ ] Accessibility: font size, contrast, reduce motion
- [ ] Performance: lazy load, code splitting

### Phase 6: Content & Launch (Tuần 3-4)
- [ ] Review toàn bộ câu hỏi (kiểm tra chính xác)
- [ ] Thêm audio hints cho câu khó
- [ ] Test trên iPhone/Android thực tế
- [ ] Deploy: GitHub Pages / Netlify / Vercel
- [ ] Tạo QR code chia sẻ cho bé

---

## 6. Ước lượng công sức

| Task | Thời gian |
|------|-----------|
| Setup + Config | 4h |
| Components (15+) | 12h |
| Question Bank (data entry) | 8h |
| Stores + Composables | 6h |
| Views (5) | 10h |
| PWA + Polish | 6h |
| Testing + Deploy | 4h |
| **Tổng** | **~50h** |

---

## 7. Deployment

- **GitHub Pages**: Free, custom domain support
- **Netlify**: Drag-drop deploy, form handling nếu cần
- **Vercel**: Edge network, analytics
- **HTTPS**: Required cho PWA install

---

## 8. Mở rộng tương lai

- [ ] Multi-user (hồ sơ từng con)
- [ ] Parent dashboard (xem báo cáo con)
- [ ] AI-generated questions theo điểm yếu
- [ ] Voice recognition (bé đọc to → chấm điểm)
- [ ] Multi-language (English basics)
- [ ] Sync cloud (Firebase/Supabase)

---

## 9. Bắt đầu ngay

```bash
cd /Users/vfa/Documents/vinh1508/lop-1
pnpm create vite@latest lop-1-web-app -- --template vue-ts
cd lop-1-web-app
pnpm install
pnpm add -D tailwindcss postcss autoprefixer @vitejs/plugin-vue
pnpm add pinia vue-router @vueuse/core lucide-vue-next chart.js
pnpm dlx tailwindcss init -p
# Cấu hình vite.config.ts cho PWA plugin
pnpm add -D vite-plugin-pwa workbox-window
```

---

*Tạo ngày: 2026-12-13*
*Dựa trên: 7 file PDF chương trình lớp 1 HK1*
