# دليل تشغيل مشروع Peregrine (Frontend & Backend)

## نظرة عامة

هذا المشروع يتكون من جزأين رئيسيين:
1. **Backend**: مطور باستخدام ASP.NET Core 8 وC# مع قاعدة بيانات SQL Server 2019
2. **Frontend**: مطور باستخدام Flutter

تم ربط الجزأين معاً لتوفير تطبيق متكامل لإدارة الحراس والعقود والحوادث.

## متطلبات النظام

### للـ Backend:
- .NET 8.0 SDK
- SQL Server 2019
- Visual Studio 2022 (اختياري، يمكن استخدام VS Code)

### للـ Frontend:
- Flutter SDK (أحدث إصدار)
- Android Studio أو VS Code مع إضافات Flutter
- Dart SDK

## خطوات التثبيت والتشغيل

### تثبيت وتشغيل الـ Backend:

1. **إعداد قاعدة البيانات**:
   - قم بفتح SQL Server Management Studio
   - أنشئ قاعدة بيانات جديدة باسم `PeregrineDB`
   - قم بتعديل سلسلة الاتصال في ملف `appsettings.json` لتناسب إعدادات SQL Server لديك

2. **تهيئة المشروع**:
   - افتح مجلد `PeregrineBackend` في Visual Studio أو VS Code
   - قم بتنفيذ الأوامر التالية في Terminal:
     ```
     dotnet restore
     dotnet ef migrations add InitialCreate
     dotnet ef database update
     ```

3. **تشغيل الخادم**:
   - قم بتنفيذ الأمر:
     ```
     dotnet run
     ```
   - سيتم تشغيل الخادم على العنوان: `https://localhost:5001`
   - يمكنك الوصول إلى توثيق Swagger على: `https://localhost:5001/swagger`

### تثبيت وتشغيل الـ Frontend:

1. **إعداد المشروع**:
   - افتح مجلد `peregrine_app_taha` في Android Studio أو VS Code
   - قم بتنفيذ الأمر:
     ```
     flutter pub get
     ```

2. **تعديل عنوان الخادم** (إذا لزم الأمر):
   - افتح الملفات التالية:
     - `lib/services/auth_service.dart`
     - `lib/services/accident_service.dart`
     - `lib/services/guard_service.dart`
   - قم بتعديل قيمة المتغير `_baseUrl` لتطابق عنوان خادم الـ Backend الخاص بك

3. **تشغيل التطبيق**:
   - قم بتوصيل جهاز أو تشغيل محاكي
   - قم بتنفيذ الأمر:
     ```
     flutter run
     ```

## بيانات تسجيل الدخول الافتراضية

- **اسم المستخدم**: admin
- **كلمة المرور**: Admin@123
- **الدور**: admin

## هيكل المشروع

### هيكل الـ Backend:
- **Controllers**: وحدات التحكم لواجهات الـ API
- **Models**: نماذج البيانات
- **Services**: طبقة الخدمات
- **Data**: سياق قاعدة البيانات والتكوينات

### هيكل الـ Frontend:
- **lib/models**: نماذج البيانات
- **lib/services**: خدمات الاتصال بالـ API
- **lib/screens**: شاشات التطبيق
- **lib/widgets**: مكونات واجهة المستخدم
- **lib/providers**: مزودي حالة التطبيق

## ملاحظات هامة

- تأكد من تشغيل خادم الـ Backend قبل تشغيل تطبيق الـ Frontend
- في حالة مواجهة مشاكل في الاتصال، تأكد من أن عنوان الخادم صحيح وأن الخادم يعمل
- يمكن العودة إلى وضع البيانات الوهمية في الـ Frontend عن طريق تعليق كود الـ API وإلغاء تعليق كود البيانات الوهمية

## الدعم والمساعدة

إذا واجهتك أي مشاكل أو كانت لديك استفسارات، يرجى التواصل مع فريق الدعم.
