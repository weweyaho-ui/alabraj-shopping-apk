# مركز الابراج للتسوق — `v3.3.0` (قفل التمرير وحصر التحكم داخل النافذة)

## الروابط المباشرة

- **⚙️ نسخة الإدارة للمالك (APK مع اختيار حتى 10 صور + عرض متوازن + قفل كامل للخلفية):**
  [⬇️ تحميل AlAbrajShopping-v3.3.0-Admin.apk](https://raw.githubusercontent.com/weweyaho-ui/alabraj-shopping-apk/main/AlAbrajShopping-v3.3.0-Admin.apk)
- **🛍️ نسخة العملاء (APK نظيف بدون إدارة + قفل كامل للخلفية داخل النوافذ):**
  [⬇️ تحميل AlAbrajShopping-v3.3.0-Customers.apk](https://raw.githubusercontent.com/weweyaho-ui/alabraj-shopping-apk/main/AlAbrajShopping-v3.3.0-Customers.apk)
- **☁️ لوحة الإدارة السحابية:**
  https://alabraj-store-api-608541227783.europe-west2.run.app/admin
- **🌐 المتجر الحي على الويب:**
  https://alabraj-store-api-608541227783.europe-west2.run.app/
- **🔒 سياسة الخصوصية:**
  https://weweyaho-ui.github.io/alabraj-shopping-apk/privacy.html

## جديد `v3.3.0`
- تثبيت الصفحة الخلفية بالكامل (`position: fixed` + حفظ موقع التمرير واستعادته بنفس النقطة + `overscroll-behavior: none` + `inert` للعناصر الخلفية) عند فتح أي نافذة أو درج أو عارض صور.
- منع التمرير أو اللمس في المناطق الفارغة (`.backdrop` / رأس النافذة) من تحريك الخلفية أو إغلاق النافذة بالخطأ؛ يبقى التحكم محصوراً داخل النافذة المختارة وتُغلق بزر `×` أو زر الرجوع فقط.

## البصمات (SHA-256)
- **Admin APK v3.3.0:** `6403ecb54c23173548ff3a4486bc2ce7ee1e0c4a08958847ac25602d2e4c56b5`
- **Customers APK v3.3.0:** `dc3419a334a94a5a5ecd6c8f974519884d4f6ea40327d6d8e7ab3125e6ef390a`
