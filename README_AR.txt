# لوحة متابعة التطعيم 2026 — نسخة GitHub Pages جاهزة

هذه الحزمة جاهزة للرفع على GitHub وتشغيلها عبر GitHub Pages.

## الملفات الرئيسية
- index.html: لوحة المدير للهاتف.
- desktop.html: لوحة سطح المكتب.
- upload.html: صفحة رفع الموظفين.
- viewer.html: صفحة عرض بديلة للمدير.
- manifest.json + sw.js + icons/: ملفات تثبيت التطبيق PWA.
- docs/: أدلة الاستخدام المرفقة.

## طريقة الرفع على GitHub
1. افتح GitHub وأنشئ مستودع جديد، مثال: `tatveem2026`.
2. اضغط Add file ثم Upload files.
3. اسحب كل الملفات والمجلدات الموجودة داخل هذه الحزمة، وليس ملف ZIP نفسه.
4. اضغط Commit changes.
5. افتح Settings ثم Pages.
6. اختر:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /root
7. اضغط Save.
8. بعد دقيقة سيظهر رابط الموقع مثل:
   `https://USERNAME.github.io/tatveem2026/`

## الروابط بعد النشر
- لوحة المدير للهاتف: `https://USERNAME.github.io/tatveem2026/`
- لوحة الموظف للرفع: `https://USERNAME.github.io/tatveem2026/upload.html`
- لوحة سطح المكتب: `https://USERNAME.github.io/tatveem2026/desktop.html`
- صفحة العرض: `https://USERNAME.github.io/tatveem2026/viewer.html`

## ملاحظات مهمة
- لا ترفع ملف ZIP نفسه إلى GitHub Pages، بل ارفع الملفات التي بداخله.
- التطبيق يستخدم Firebase Realtime Database حسب الإعدادات الموجودة داخل ملفات HTML.
- إذا لم تظهر البيانات، تأكد من أن Firebase Database Rules تسمح بالقراءة والكتابة أثناء التجربة.
- إذا لم يظهر خيار التثبيت كتطبيق، افتح الموقع من Chrome/Edge وانتظر تحميل الصفحة، ثم من قائمة المتصفح اختر Install app أو Add to Home screen.
