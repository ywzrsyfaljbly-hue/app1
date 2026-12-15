# رصيد — Android APK

اسم التطبيق: **رصيد**. معرّف Android: `com.rasid.app`.

- واجهة التطبيق داخل WebView مدمج، دون فتح Chrome.
- خادم Python محلي وقاعدة SQLite داخل مساحة التطبيق.
- مصادقة Android الأصلية عبر BiometricPrompt.
- أيقونة التطبيق بخلفية بيضاء وهوية كحلية، مع حرف R واضح وJABALI مدمجة في شكل الجبال ورموز Y وJ و$ والآلة الحاسبة.
- خط الواجهة يفضّل Noto Naskh Arabic UI ثم Noto Naskh Arabic وRoboto وبدائل النظام.

## بناء APK عبر GitHub
1. ارفع محتويات هذا المجلد إلى جذر مستودع GitHub.
2. افتح Actions وشغّل **Build Rasid Android APK**.
3. بعد نجاح البناء نزّل Artifact باسم `rasid-debug-apk`.

الناتج Debug APK للتجربة والتثبيت الجانبي. لم يتم بناء APK أو اختباره على جهاز Android ضمن بيئة التحرير.
