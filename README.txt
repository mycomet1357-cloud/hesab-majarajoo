ساخت APK حساب‌های ماجراجو
==========================

1) Android Studio را نصب کن (از developer.android.com/studio).
2) پوشه‌ی balance-app را با گزینه‌ی Open در Android Studio باز کن.
   Android Studio خودش SDK و Gradle را دانلود می‌کند (اولین بار چند دقیقه طول می‌کشد).
3) از منوی Build گزینه‌ی Build Bundle(s) / APK(s) > Build APK(s) را بزن.
4) فایل APK در مسیر app/build/outputs/apk/debug/app-debug.apk ساخته می‌شود.
5) فایل را روی گوشی کپی کن و نصب کن. اگر گوشی اجازه نداد، «نصب از منابع ناشناس» را برای مرورگر یا فایل‌منیجر روشن کن.

نکته‌ها
- بازی کاملاً آفلاین کار می‌کند؛ Three.js داخل خود برنامه است.
- برای انتشار در گوگل پلی، از Build > Generate Signed Bundle استفاده کن.
- آیکن اپ را می‌توانی بعداً در Android Studio (New > Image Asset) اضافه کنی.
