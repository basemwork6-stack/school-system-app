# تطبيق نظام المدرسة (Android)

يُبنى ملف APK تلقائياً عبر GitHub Actions عند كل تحديث على الفرع main، ويظهر في صفحة Releases باسم school-system.apk.

البناء يدوياً على جهازك (يحتاج Node 24 و JDK 21 و Android Studio):

    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug

الملف الناتج: android/app/build/outputs/apk/debug/app-debug.apk

## توقيع التطبيق
يُوقَّع كل إصدار بمفتاح خاص محفوظ في أسرار المستودع (`ANDROID_KEYSTORE_BASE64` و`ANDROID_KEYSTORE_PASSWORD`). لا يُحفظ المفتاح داخل المستودع. رقم الإصدار (versionCode) هو رقم البناء، فتُثبَّت التحديثات فوق التطبيق مباشرة.
