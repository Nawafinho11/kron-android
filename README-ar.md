# كرون: ملف APK لأندرويد

هذا المشروع يغلّف التطبيق (مجلد `www`) داخل تطبيق أندرويد باستخدام Capacitor.
بناء الـAPK يتم على GitHub مجاناً، فلا تحتاج تثبيت Android Studio.

## الطريقة الأسرع: بناء APK على GitHub (بدون تثبيت أي شيء)
1. أنشئ حساباً على github.com، ثم مستودعاً جديداً (Private يكفي).
2. ارفع محتويات هذا المجلد كلها إلى المستودع (Add file ← Upload files). تأكد أن المجلد المخفي `.github` ارتفع أيضاً.
3. افتح تبويب **Actions** ← **Build Android APK** ← **Run workflow**.
4. بعد نحو ٥ إلى ١٠ دقائق افتح التشغيل المكتمل، ونزّل **kron-apk** من قسم Artifacts. بداخله `app-debug.apk`.
5. انقل الملف إلى هاتفك وثبّته. قد يطلب منك Android السماح بالتثبيت من مصدر غير معروف.

## بناء APK على جهازك
المتطلبات: Node 20+ و JDK 21 و Android Studio (أو Android SDK).

    npm install
    npx cap add android
    cp -r resources/android/res/. android/app/src/main/res/
    npx cap sync android
    cd android && ./gradlew assembleDebug

الملف الناتج: `android/app/build/outputs/apk/debug/app-debug.apk`
(أو افتح المشروع بـ `npx cap open android` وابنه من Android Studio.)

## تسجيل الدخول داخل تطبيق الأندرويد
- **البريد وكلمة المرور** يعملان بعد ضبط Firebase (انظر الملف `firebase-config.js`).
- **دخول Google** مخفي داخل تطبيق الأندرويد عمداً، لأن Google تمنع تسجيل الدخول من داخل WebView. يعمل دخول Google في نسخة الويب وفي نسخة PWA.
  لإضافته للتطبيق الأصلي نحتاج إضافة `@capacitor-firebase/authentication` وملف `google-services.json` وبصمة SHA-1.
- في Firebase أضف `localhost` إلى Authorized domains إن لم يكن موجوداً. هو مضاف تلقائياً في المشاريع الجديدة.

## لنشر التطبيق على متجر Google Play
ملف `app-debug.apk` للتجربة فقط. للنشر تحتاج ملف AAB موقّعاً بمفتاحك (`./gradlew bundleRelease` بعد إعداد مفتاح التوقيع)، وحساب مطوّر في Google Play.

## بديل بدون APK: تثبيت كتطبيق ويب (PWA)
انشر مجلد `www` على استضافة https (Netlify أو Firebase Hosting). افتح الرابط في Chrome على أندرويد، ثم القائمة ← «تثبيت التطبيق». أو استخدم pwabuilder.com لتحويل الرابط إلى APK، وفي هذه الحالة يعمل دخول Google أيضاً.

## ملفات المشروع
- `www/`: التطبيق (index.html وأيقوناته وmanifest وservice worker وfirebase-config.js).
- `capacitor.config.json`: اسم التطبيق `كرون` ومعرّفه `com.kron.app`.
- `resources/android/res/`: أيقونات التطبيق على أندرويد.
- `.github/workflows/build-apk.yml`: خطوات البناء الآلي.
