# كارد برو K - مشروع Android مع البناء التلقائي عبر GitHub Actions

تم تجهيز هذا المشروع بملف `.github/workflows/build_apk.yml` وإعدادات Gradle الجذرية (`settings.gradle` و `build.gradle` و `gradle.properties`) لتوليد ملف **APK** سحابياً تلقائياً دون الحاجة لتثبيت Android Studio على جهازك.

## خطوات استخراج ملف APK من GitHub (من الهاتف أو الحاسوب):
1. فك الضغط عن الملف `CardProK_Android_GitHubActions.zip`.
2. أنشئ مستودعاً جديداً (Repository) على حسابك في **GitHub** (مثلاً باسم `CardProK`).
3. ارفع جميع ملفات ومجلدات المشروع إلى المستودع (مع التأكد من وجود مجلد `.github/workflows/build_apk.yml` ومجلد `app`).
4. انتقل إلى تبويب **Actions** في المستودع، واختر **Build CardPro K APK** ثم اضغط **Run workflow** (أو يبدأ تلقائياً عند الرفع).
5. بعد انتهاء البناء وظهور علامة الصح الخضراء، انزل إلى قسم **Artifacts** في أسفل الصفحة وحمّل ملف **`CardProK-Android-APK`** الذي يحتوي على `app-debug.apk` الجاهز للتثبيت المباشر على هاتفك.
