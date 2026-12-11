<div align="center">
  <img src="./assets/logo.png" alt="شعار LuxTorch" width="112" />
  <h1>LuxTorch</h1>
  <p><strong>مصباح يدوي ذكي لأندرويد يعمل تلقائياً في الظلام باستخدام مستشعر الإضاءة المحيطة وحماية الجيب</strong></p>

  <p>
    <a href="./README.md">English</a> ·
    <strong>العربية</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
    <img src="https://img.shields.io/badge/Java_11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 11" />
    <img src="https://img.shields.io/badge/Android_Sensor_API-0F172A?style=for-the-badge" alt="Android Sensor API" />
    <img src="https://img.shields.io/badge/Min_SDK_28-1E293B?style=for-the-badge" alt="Min SDK 28" />
  </p>
</div>

---

<div dir="rtl" align="right">

## لقطات من التطبيق

</div>

<p align="center">
  <img src="./assets/1.jpeg" width="170" alt="لقطة شاشة 1" />
  <img src="./assets/2.jpeg" width="170" alt="لقطة شاشة 2" />
  <img src="./assets/3.jpeg" width="170" alt="لقطة شاشة 3" />
</p>

---

<div dir="rtl" align="right">

## نظرة عامة

**LuxTorch** هو تطبيق مصباح يدوي ذكي لنظام أندرويد يعتمد على مستشعرات الهاتف. يستخدم التطبيق مستشعر الإضاءة المحيطة (`Sensor.TYPE_LIGHT`) لقياس شدة الضوء بالوحدة القياسية (**lux**) وتشغيل الفلاش تلقائياً عند انخفاض الإضاءة عن الحد المحدد، بالتوازي مع مستشعر القرب (`Sensor.TYPE_PROXIMITY`) لمنع تشغيل الفلاش داخل الجيب أو الحقيبة.

---

## المميزات الرئيسية

- **الوضع التلقائي الذكي:** تشغيل وإطفاء الفلاش تلقائياً وفق مستوى الإضاءة المحيطة في الوقت الحقيقي.
- **التحكم في الحساسية:** شريط تمرير لضبط عتبة الظلام المطلوبة بدقة.
- **حماية الجيب (Pocket-Safe):** تعطيل الفلاش تلقائياً عند تغطية الشاشة أو وضع الهاتف في الجيب لتوفير البطارية.
- **التحكم اليدوي:** زر تشغيل/إطفاء تقليدي بنقرة واحدة عند تعطيل الوضع التلقائي.
- **مقياس إضاءة مباشر (Live Lux Meter):** عرض فوري لقراءة مستشعر الضوء بوحدة lux.
- **واجهة زجاجية حديثة (Glassmorphism):** تصميم بطاقات أنيق وبسيط.
- **إدارة واعية للبطارية:** تسجيل المستشعرات في `onResume()` وإلغاؤها في `onPause()`.

---

## آلية العمل

1. **مراقبة الإضاءة:** قراءة مستمرة لشدة الضوء عبر `Sensor.TYPE_LIGHT`.
2. **فحص القرب:** التحقق عبر `Sensor.TYPE_PROXIMITY` من أن الهاتف غير مغطى (`!isNear`).
3. **التحكم بالفلاش:** في الوضع التلقائي، إذا كان `currentLux < luxThreshold` و`!isNear` يتم تشغيل الفلاش عبر `CameraManager.setTorchMode()`، ويُطفأ فور اختلال أي شرط.

---

## التثبيت والبناء

### التثبيت من الإصدارات
1. حمّل أحدث ملف APK من صفحة [الإصدارات](https://github.com/abderrahmane-abt/LuxTorch/releases).
2. ثبّت التطبيق على جهاز أندرويد (Android 9.0 / API 28 أو أحدث).
3. امنح **صلاحية الكاميرا** المطلوبة للتحكم في فلاش LED.

### البناء من الكود المصدري

</div>

```bash
git clone https://github.com/abderrahmane-abt/LuxTorch.git
cd LuxTorch
./gradlew assembleDebug
```

<div dir="rtl" align="right">

---

## هيكل المشروع

</div>

```text
LuxTorch/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── ic_launcher-playstore.png
│       ├── java/com/moorixlabs/luxtorch/
│       │   └── MainActivity.java       # منطق المستشعرات والتحكم بالفلاش عبر CameraManager
│       └── res/                        # تخطيطات XML والتصاميم الزجاجية
├── assets/                             # الشعار ولقطات الشاشة
├── build.gradle.kts
├── settings.gradle.kts
└── LICENSE
```

<div dir="rtl" align="right">

---

## التفاصيل التقنية

- **اللغة وحزمة التطوير:** Java 11 · `minSdk 28` · `compileSdk / targetSdk 36`
- **المعمارية:** نشاط واحد (`MainActivity`) يطبّق `SensorEventListener`
- **الواجهات البرمجية الأساسية:** `SensorManager` (`TYPE_LIGHT`, `TYPE_PROXIMITY`) و`CameraManager.setTorchMode`
- **الصلاحيات:** `android.permission.CAMERA`

---

## الترخيص

مرخّص تحت رخصة **MIT** — انظر [`LICENSE`](./LICENSE).

</div>
