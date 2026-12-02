# تطبيق الميزان لإدارة مكاتب المحاماة والقضايا (Al-Mizan Law Firm App)

تطبيق أندرويد متكامل يعمل دون إنترنت (**Offline-First**) مبني بلغة **Kotlin** و **Jetpack Compose** وفق معمارية **MVVM** وقاعدة بيانات **Room**، ومجهز بالكامل للرفع على **GitHub** مع سير عمل **GitHub Actions** لبناء التطبيق تلقائياً.

## أبرز المميزات والتحسينات:
1. **شاشة الإعدادات المتكاملة (`SettingsScreen`):**
   - تخصيص **اسم مكتب المحاماة** و**رمز العملة المالية** (تظهر تلقائياً في الرئيسية، الأتعاب، وتقارير PDF).
   - تفعيل/تعطيل **الوضع الليلي (Dark Mode)** و**قفل البصمة (Biometric Lock)** بشكل فوري ودائم.
   - ضبط **الوقت الافتراضي لمنبه اليوم السابق**، وتفعيل/تعطيل **الاهتزاز**، والوصول السريع لإذن المنبهات الدقيقة في أندرويد.
2. **نظام التنبيهات الذكي (Full-Screen Alarm):** جدولة مزدوجة عبر `AlarmManager.setAlarmClock` و `WorkManager` قبل موعد الجلسة بيوم واحد مع رنين مستمر واهتزاز وشاشة منبه كاملة فوق شاشة القفل.
3. **إدارة القضايا والجلسات والأتعاب والمستندات:** حفظ محلي كامل مع تصدير تقارير **PDF** ونسخ احتياطي مشفر (**AES**).
4. **جاهزية GitHub:** يتضمن `.gitignore` خاص بمشاريع Android Studio وسير عمل `.github/workflows/android-ci.yml`.

## خطوات الرفع إلى GitHub والتشغيل:
```bash
git init
git add .
git commit -m "Initial commit: Al-Mizan Law Firm Android App"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/AlMizanLawFirm.git
git push -u origin main
```
