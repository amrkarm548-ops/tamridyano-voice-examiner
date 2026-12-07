# الممتحن الصوتي — تمريضيانو

صفحة واحدة (`index.html`) — ممتحن صوتي (Gemini Live) لتقييم الأداء العملي في
Adult Medical-Surgical Nursing I. الملف قائم بذاته: مفيش build، ولا أي ملف
خارجي — الخطوط والـ CSS والـ JS كلها جوه.

## الرابط العام

https://amrkarm548-ops.github.io/tamridyano-voice-examiner/

- الريبو: https://github.com/amrkarm548-ops/tamridyano-voice-examiner (عام)
- الاستضافة: GitHub Pages من فرع `main` على المسار `/` (وضع legacy)، HTTPS مفروض.
- الملف المرفوع: `index.html` = نسخة حرفية من
  `C:\Users\HP\Downloads\Telegram Desktop\nursing-voice-examiner-c80e4692.html`
  (٣٦٩٬٨٦٠ بايت، sha256 يبدأ بـ `716ce5f7`).
- `.nojekyll` موجود عشان Pages ما يعدّيش الملفات على Jekyll.

## ملاحظات تشغيل

- الصفحة محتاجة **HTTPS** و**إذن مايك** — الاتنين متوفرين على رابط Pages.
- مفتاح Gemini **مش** مكتوب في الملف (مفيش `AIza...` جواه). المستخدم بيدخله في
  الصفحة وبيتحفظ في `localStorage` بتاع المتصفح بس.
- التحديث: عدّل `index.html` ثم `git push` — Pages بيبني لوحده في أقل من دقيقة.
