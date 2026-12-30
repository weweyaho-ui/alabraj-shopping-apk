# مركز الابراج للتسوق — `v3.1.0` (معرض حتى 10 صور + اختيار متعدد)

## الروابط المباشرة

- **⚙️ نسخة الإدارة للمالك (APK مع اختيار متعدد حتى 10 صور للمنتج + لوحة الإدارة السحابية):**
  [⬇️ تحميل AlAbrajShopping-v3.1.0-Admin.apk (1020 KB)](https://raw.githubusercontent.com/weweyaho-ui/alabraj-shopping-apk/main/AlAbrajShopping-v3.1.0-Admin.apk)
- **🛍️ نسخة العملاء (APK نظيف بدون إدارة + عرض جميع صور المعرض حتى 10 صور + سحب للأسفل للتحديث):**
  [⬇️ تحميل AlAbrajShopping-v3.1.0-Customers.apk (1008 KB)](https://raw.githubusercontent.com/weweyaho-ui/alabraj-shopping-apk/main/AlAbrajShopping-v3.1.0-Customers.apk)
- **☁️ لوحة الإدارة السحابية v3.1:**
  https://alabraj-store-api-608541227783.europe-west2.run.app/admin
- **🌐 المتجر الحي على الويب:**
  https://alabraj-store-api-608541227783.europe-west2.run.app/
- **🔒 سياسة الخصوصية:**
  https://weweyaho-ui.github.io/alabraj-shopping-apk/privacy.html

## جديد `v3.1.0`
- رفع حد معرض صور المنتج من **6 إلى 10 صور** في الخادم واللوحة السحابية ولوحة الإدارة داخل التطبيق.
- إصلاح منتقي الصور في Android (`onShowFileChooser` في نسخة الإدارة) ليفتح **الاختيار المتعدد حتى 10 صور دفعة واحدة** عبر `ACTION_PICK_IMAGES` (Android 13–16) مع بديل `ACTION_GET_CONTENT` + `EXTRA_ALLOW_MULTIPLE` (Android 7–12)، وقراءة `ClipData` قبل `getData` لضمان عدم ضياع الصور الإضافية.
- تحديث نافذة الإدارة داخل التطبيق (`admin.js`) لتدعم رفع وإدارة حتى 10 صور مع إعادة التعيين كصورة رئيسية والحذف وإضافة روابط `https://`.

## البصمات (SHA-256)
- **Admin APK v3.1.0:** `2a09d15031fdf8451af4aa748d6117a0ae043be779e0943a0efd5774ce705702`
- **Customers APK v3.1.0:** `9d7e155eb98ed107460f58c4ea78bfafc91cea62ab745f4ea1e1fd980979f138`
