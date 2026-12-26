# ابدأ من هنا - مشروع University Admission

## تقسيم المشروع
- `web/` يحتوي على ملفات الموقع فقط.
- `test/` يحتوي على ملفات الاختبارات فقط.
- `package.json` في المجلد الرئيسي لتشغيل الموقع والاختبارات من مكان واحد.

## تشغيل الموقع
1. افتح المجلد الرئيسي `UniversityAdmission_Project` في VS Code.
2. افتح Terminal وتأكد أنك في نفس المجلد الذي يحتوي على `package.json`.
3. نفّذ مرة واحدة:
   `npm install`
4. لتشغيل الموقع:
   `npm start`
5. افتح `http://localhost:5000`.

## تشغيل الاختبارات
من نفس الـ Terminal في المجلد الرئيسي:
- `npm test` : Unit + Integration + System.
- `npm run test:unit` : Unit Testing فقط.
- `npm run test:integration` : Integration Testing فقط.
- `npm run test:system` : System Testing فقط.
- `npm run test:defect` : Defect Testing فقط.

## ملاحظات مهمة
- لا توجد Database. الموقع يستخدم ملف `web/data.json` للتخزين المحلي، ويتم إنشاؤه تلقائيًا عند أول حفظ.
- الاختبارات تستخدم ملفات JSON تجريبية منفصلة داخل `test/` ولا تستبدل بيانات الموقع.
- اختبارات Defect منفصلة؛ قد تظهر FAIL إذا كان العيب ما زال موجودًا. سجّل النتيجة الفعلية ولا تغيّرها لتصبح PASS.
- لا تشغّل ملفات `.test.js` بالنقر عليها؛ شغّل الأوامر أعلاه من المجلد الرئيسي.

## مكان كل جزء
- ملفات الموقع: `web/server.js` و`web/lib/validation.js` و`web/public/`.
- ملفات الاختبارات: `test/validation.test.js` و`test/integration.test.js` و`test/system.test.js` و`test/defect.test.js`.
- ملف `package.json` موجود في الجذر فقط حتى تقدر تشغل الموقع والاختبارات من نفس الـ Terminal.
