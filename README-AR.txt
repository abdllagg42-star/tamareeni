تماريني - ملفات تجهيز تطبيق الويب

1) ارفع جميع محتويات هذا المجلد إلى مستودع GitHub عام (Public).
2) فعّل GitHub Pages من Settings > Pages > Deploy from a branch > main > /(root) ثم Save.
3) انتظر ظهور رابط ينتهي بـ github.io وافتحه للتأكد من أن التطبيق يعمل.
4) افتح https://www.pwabuilder.com والصق رابط GitHub Pages.
5) اختر Package for stores ثم Android ثم Generate Package.
6) اختر Google Play، واجعل Signing key = New، ثم نزّل الحزمة.
7) احتفظ بملف signing.keystore وملف signing-key-info.txt في مكانين آمنين. لا تشاركهما.
8) ملف .aab مخصص للرفع إلى Google Play Console، وملف .apk للاختبار على الهاتف.

ملاحظات:
- لا تغيّر package ID بعد نشر التطبيق.
- احتفظ بمفتاح التوقيع وكلمات مروره لتحديث التطبيق مستقبلاً.
- أول تشغيل يحتاج إنترنت حتى تُحمّل ملفات التطبيق وتُخزّن محلياً.
- التذكير الموجود في النسخة الحالية يعمل أثناء فتح الصفحة فقط، وليس كمنبّه مضمون في الخلفية.
- تخزين بيانات Local Storage مرتبط بعنوان الموقع؛ لا تغيّر رابط GitHub Pages بعد بدء استخدام التطبيق إن أردت الاحتفاظ بالبيانات.
