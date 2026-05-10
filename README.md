# Rubik's Cube Showcase

لعبة مكعب روبيك مبنية بواجهة ويب ثلاثية الأبعاد، مع تجهيزات إضافية لنسخة ويندوز ونسخة أندرويد.

## المحتويات

- `index.html`
- `logo.gif`
- `scripts/build-desktop.ps1`
- `scripts/build-android.ps1`
- `desktop-launcher/`
- `android-app/`

## التشغيل السريع

افتح `index.html` في المتصفح.

## بناء نسخة ويندوز

شغّل:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build-desktop.ps1
```

سيتم إنشاء ملف تنفيذي داخل:

`dist\desktop\RubiksCubeShowcase\RubiksCubeShowcase.exe`

## بناء نسخة أندرويد APK

شغّل:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build-android.ps1
```

سيتم إنشاء ملف APK داخل:

`dist\android\app-debug.apk`

## ملاحظات

- اللعبة ما زالت تستخدم مكتبات Three.js والخطوط من الإنترنت.
- نسخة ويندوز تفتح اللعبة في المتصفح الافتراضي عبر سيرفر محلي صغير.
- نسخة أندرويد تشغّل اللعبة داخل WebView.

