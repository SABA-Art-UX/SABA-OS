خطوات تشغيل تطبيق SABA OS (Full Screen على أندرويد وآيفون):

1. فك الضغط عن مجلد SABA_OS_PWA.zip.
2. استبدل ملف logo.png بشعار سابا الرسمي (يفضل صورة مربعة 512x512 بصيغة PNG وبنفس الاسم logo.png).
3. افتح ملف index.html ببرنامج Notepad وابحث عن:
   PUT_YOUR_APPS_SCRIPT_EXEC_URL_HERE
   واستبدله برابط الـ Web App المباشر من Apps Script (الذي ينتهي بـ /exec) ثم احفظ الملف.
   * تجد الرابط في ورقة Settings_Lists أمام Portal_WebApp_URL أو من Apps Script -> Deploy -> Manage deployments.
4. افتح موقع: https://app.netlify.com/drop
   واسحب مجلد المشروع بالكامل وأفلته في الصفحة (مجاني بالكامل بدون كارت بنكي).
5. ستحصل فوراً على رابط تطبيقك الجديد (مثل https://saba-os-app.netlify.app) — أرسله للفريق:
   - على أندرويد (Chrome): اضغط القائمة (⋮) ثم «تثبيت التطبيق / Install app».
   - على آيفون (Safari): اضغط زر المشاركة (Share) ثم «إضافة إلى الشاشة الرئيسية / Add to Home Screen».
