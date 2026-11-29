# PSYCHOLOGY LAB V1.1 — Interaktiv Psixologik Ta’lim va Antimanipulyatsiya Platformasi

Ushbu loyiha **GitHub Pages** orqali bepul va hech qanday server yoki majburiy API kalitisiz joylashtirish uchun to‘liq tayyorlangan.

## GitHub Pages'ga joylashtirish (2 daqiqada)
1. GitHub'da yangi repository yarating (masalan: `psychology-lab`).
2. Ushbu arxiv ichidagi barcha fayllarni (`index.html`, `.nojekyll`, `manifest.json`, `custom-modules.js`, `README.md`) repository ildiziga (root) yuklang.
3. Repository ichida **Settings → Pages** bo‘limiga kiring.
4. **Build and deployment** ostida `Deploy from a branch` -> `main` (yoki `master`) branch va `/ (root)` papkasini tanlab **Save** tugmasini bosing.
5. 1 daqiqadan so‘ng ilovangiz `https://<username>.github.io/<repo-name>/` manzilida to‘liq ishga tushadi!

## V1.1 Yangilanishlar
- **Light Mode & Dark Mode (WCAG AA):** Kunduzgi va tungi rejimda barcha matnlar, formalar va D3.js xarita yuqori kontrastda ishlaydi.
- **API Kalitisiz To‘liq Ishlash:** 39 ta psixologik tushuncha, 9 ta suhbat simulyatori, 22+ qoidali xabarlar analizatori, Tesseract.js bepul brauzer OCR, 8 uslubli javob generatori, 6 turdagi imtihon va SM-2 xotira kartochkalari API kalitisiz ishlaydi.
- **Ixtiyoriy Gemini AI:** Sozlamalar bo‘limida ixtiyoriy ravishda shaxsiy Gemini API kalitingizni yoki proxy URL kiritib, generativ AI tahlilini ham qo‘shishingiz mumkin.
- **Modulli Kengaytirish:** Yangi dars va texnikalarni ilova ichidagi **«Shaxsiy Konspekt»** bo‘limidan (JSON eksport/import bilan) yoki `window.PsychologyLabRegistry.registerConcept(...)` orqali qo‘shish mumkin.
