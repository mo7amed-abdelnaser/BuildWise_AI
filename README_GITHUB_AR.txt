BuildWise AI — نسخة الرفع على GitHub
====================================

الملفات:
- index.html: واجهة الموقع
- style.css: التصميم والألوان والحركات والوضع الفاتح/الداكن
- app.js: التفاعلات وتبديل العربية/الإنجليزية
- assets/engineer-visual.webp: الصورة الرئيسية

طريقة الرفع:
1) فك ضغط الملف على جهازك.
2) افتح GitHub وأنشئ Repository جديدًا باسم buildwise-ai (Public).
3) اضغط Add file ثم Upload files.
4) ارفع محتويات المجلد نفسها (index.html وstyle.css وapp.js ومجلد assets)، وليس ملف ZIP فقط.
5) اضغط Commit changes.
6) افتح Settings ثم Pages.
7) اختر Deploy from a branch، ثم Branch: main و Folder: /(root)، ثم Save.
8) انتظر ظهور رابط GitHub Pages وافتحه.

مهم:
هذه نسخة الواجهة الأمامية. أدوات الموقع وتصميمها جاهزان، لكن الذكاء الاصطناعي لن يولّد النتائج قبل ربط Cloudflare Worker في خطوة لاحقة.
بعد نشر الموقع سننشئ Worker ونفعّل Workers AI Binding باسم AI، ثم نضع رابط Worker في زر الإعدادات داخل الموقع.
لا تضع أي API Key أو سر داخل ملفات GitHub أو JavaScript.

يمكن تجربة اللغة من زر العربية/English، والثيم من زر الشمس/القمر.
