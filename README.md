# مركز الابراج للتسوق — `v2.2.0` (نسخة الأمان المعزّز)

## الروابط المباشرة

- **🛍️ نسخة العملاء (APK نظيف بدون إدارة، صلاحيات جسر Android مصغّرة + سحب للأسفل للتحديث):**
  [⬇️ تحميل AlAbrajShopping-v2.2.0-Customers.apk (992 KB)](https://raw.githubusercontent.com/weweyaho-ui/alabraj-shopping-apk/main/AlAbrajShopping-v2.2.0-Customers.apk)
- **⚙️ نسخة الإدارة للمالك (APK مع لوحة الإدارة السحابية + سحب للأسفل للتحديث):**
  [⬇️ تحميل AlAbrajShopping-v2.2.0-Admin.apk (1004 KB)](https://raw.githubusercontent.com/weweyaho-ui/alabraj-shopping-apk/main/AlAbrajShopping-v2.2.0-Admin.apk)
- **☁️ لوحة الإدارة السحابية:**
  https://alabraj-store-api-608541227783.europe-west2.run.app/admin
- **🌐 المتجر الحي على الويب:**
  https://alabraj-store-api-608541227783.europe-west2.run.app/
- **🔒 سياسة الخصوصية:**
  https://weweyaho-ui.github.io/alabraj-shopping-apk/privacy.html

## أبرز تحسينات الأمان في `v2.2.0`
- قفل قواعد Firestore بالكامل (`allow read, write: if false`) وحصر القراءة والكتابة عبر خادم Cloud Run فقط (تقييم تدقيق مستقل: 5/5).
- تفعيل `helmet` (CSP، `HSTS`، `X-Content-Type-Options: nosniff`، `frame-ancestors 'none'`) و`express-rate-limit` وتقييد CORS لمسارات الإدارة.
- التحقق من إبطال الرموز (`verifyIdToken(..., true)`) وفحص البصمة الثنائية (Magic Bytes) للصور المرفوعة وتنظيف الصور اليتيمة تلقائياً.
- فصل جسر `AndroidBridge` في البناء بحيث لا تحتوي نسخة العملاء على `saveFile` أو `readAsset` أو منتقي الملفات، مع تعطيل `WebContentsDebugging` صراحةً.
- فرض `https://` فقط في الروابط الخارجية والصور والفيديو وحماية كافة قوالب عرض الصور بـ `safeImgUrl`.
- نقل الإصدارات القديمة إلى مجلد `archive/`.

## البصمات (SHA-256)
- **Customers APK v2.2.0:** `839ef8916b526df08e88e0647cb96f8f17351a51b2bc455ec43cce77a06c856f`
- **Admin APK v2.2.0:** `69248a6a8aa449d2aec92ccf7a92f947346e027f22458750c57a33789e38c112`
