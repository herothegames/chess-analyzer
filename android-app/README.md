# محلل الشطرنج (Android)

تطبيق Android (WebView) يحمّل ملف `assets/chess-analyzer.html` محليًا.

## البناء محليًا (Android Studio)
1. افتح المجلد `android-app` في Android Studio.
2. اترك Gradle يزامن المشروع (سيحتاج Android SDK / Build-Tools).
3. من القائمة: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. ملف APK سيكون في:
   `app/build/outputs/apk/debug/app-debug.apk`

## البناء من سطر الأوامر
يتطلب:
- JDK 17
- Android SDK (platforms;android-35, build-tools)
- Gradle 8.7+

ثم:
```bash
gradle assembleDebug
```

## البناء عبر GitHub Actions
تم تضمين workflow في `.github/workflows/build-apk.yml`.
ادفع المشروع إلى GitHub ثم شغّل workflow يدويًا (Actions > Build APK > Run workflow)، وسيظهر ملف APK كـ Artifact باسم `chess-analyzer-debug-apk`.
