# مركز الابراج للتسوق — `v3.2.0` (إصلاح مقاس الصور ومعرض حتى 10 صور)

## الروابط المباشرة

- **⚙️ نسخة الإدارة للمالك (APK مع اختيار حتى 10 صور + عرض متوازن غير مقصوص):**
  [⬇️ تحميل AlAbrajShopping-v3.2.0-Admin.apk (1020 KB)](https://raw.githubusercontent.com/weweyaho-ui/alabraj-shopping-apk/main/AlAbrajShopping-v3.2.0-Admin.apk)
- **🛍️ نسخة العملاء (APK نظيف بدون إدارة + عرض حتى 10 صور متوازنة):**
  [⬇️ تحميل AlAbrajShopping-v3.2.0-Customers.apk (1008 KB)](https://raw.githubusercontent.com/weweyaho-ui/alabraj-shopping-apk/main/AlAbrajShopping-v3.2.0-Customers.apk)
- **☁️ لوحة الإدارة السحابية:**
  https://alabraj-store-api-608541227783.europe-west2.run.app/admin
- **🌐 المتجر الحي على الويب:**
  https://alabraj-store-api-608541227783.europe-west2.run.app/
- **🔒 سياسة الخصوصية:**
  https://weweyaho-ui.github.io/alabraj-shopping-apk/privacy.html

## جديد `v3.2.0`
- إصلاح تمدّد شبكة نافذة تفاصيل المنتج (`.pd-layout`) عبر `minmax(0, 1fr)` و`min-width: 0` و`overflow-x: hidden` بحيث لا يدفع شريط المصغّرات (حتى 10 صور) العرض خارج شاشة الجوال.
- تحويل عرض الصور في المعرض والبطاقات والسلة والمفضلة والمقارنة والإدارة إلى `object-fit: contain` مع ارتفاع متوازن (`clamp(220px, 66vw, 310px)` على الجوال) لمنع تكبير أو قصّ أي صورة عمودية أو أفقية أو بوستر.
- ضبط ضغط الصور في نافذة الإدارة المحلية (`640px` / `0.72`) لتحمّل حتى 10 صور بسلاسة.

## البصمات (SHA-256)
- **Admin APK v3.2.0:** `68205c2427a45354170505d5b3c8667481a886769188770bdab8851233506ec9`
- **Customers APK v3.2.0:** `f5c779f74a988b7588aabe6e3ba19bfa6709fb6a11e30af6fca9cbf9bdf1b746`
