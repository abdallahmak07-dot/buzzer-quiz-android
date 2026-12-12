# Buzzer Quiz — تطبيق أندرويد (Capacitor)

غلاف أندرويد أصلي يفتح الخادم الحي: https://a2xmngs6e383.ample.run
(الواجهة والمنطق على الخادم، فأي تحديث للموقع يظهر في التطبيق فوراً بدون إعادة بناء الـ APK.)

## الطريقة 1: البناء السحابي على GitHub (بدون أي تثبيت)
1. أنشئ مستودعاً جديداً على github.com وارفع محتوى هذا المجلد كما هو (بما فيه المجلد المخفي `.github`).
2. افتح تبويب **Actions** ثم **Build Android APK** ثم **Run workflow** (يعمل تلقائياً أيضاً عند كل push).
3. بعد دقائق افتح التشغيل الناجح ونزّل **buzzer-quiz-apk** من قسم Artifacts. بداخله `app-debug.apk`.
4. انقله للجوال وثبّته (فعّل "التثبيت من مصادر غير معروفة").

## الطريقة 2: على جهازك
المتطلبات: Node 20+ و JDK 21 و Android SDK (يأتي مع Android Studio).
```bash
npm install
npm run apk
# الناتج: android/app/build/outputs/apk/debug/app-debug.apk
```
أو افتحه في Android Studio: `npm run open` ثم Build > Build APK.

## تغيير رابط الخادم
عدّل `server.url` في `capacitor.config.json` ثم `npx cap sync android` وأعد البناء.

## ملاحظات
- الـ APK الناتج "debug" مناسب للتثبيت المباشر والتجربة. للنشر على Google Play تحتاج نسخة موقّعة (release) وحساب مطوّر.
- يتطلب التطبيق اتصالاً بالإنترنت لأن الخادم بعيد.
- Package ID: `com.buzzerquiz.app` (غيّره في `capacitor.config.json` و`android/app/build.gradle` قبل النشر على المتجر إن أردت).
