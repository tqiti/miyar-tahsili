# نشر الموقع على Firebase وتفعيل الحسابات

## ١. أنشئ مشروع Firebase مستقلًا
1. افتح https://console.firebase.google.com واضغط **Create a project** (أو **Add project**)، وسمّه مثلًا `miyar-tahsili`.
2. لا تستخدم مشروع منصة نافس: المجموعتان `users` و`results` موجودتان فيه بالاسم نفسه، فتختلط البيانات.

## ٢. فعّل تسجيل الدخول
**Build ← Authentication ← Get started ← Sign-in method**، ثم فعّل:
- **Google**
- **Email/Password**

## ٣. فعّل قاعدة البيانات
**Build ← Firestore Database ← Create database**، واختر موقعًا قريبًا (مثل `europe-west`) ثم **Start in production mode**.

## ٤. انسخ إعدادات الويب إلى الموقع
1. **Project settings** (رمز الترس) ← **Your apps** ← رمز الويب `</>` ← سجّل تطبيقًا باسم `tahsili`.
2. انسخ الكائن `firebaseConfig` والصقه في `index.html` مكان `null`:
   ```js
   window.MIYAR_CONFIG={firebase:{apiKey:"…",authDomain:"…",projectId:"…",appId:"…"},ownerEmail:"بريدك@gmail.com"};
   ```
3. اكتب البريد نفسه في `firestore.rules` مكان `OWNER_EMAIL` (بأحرف صغيرة).

## ٥. انشر من جهازك
تحتاج Node.js مثبتًا على جهازك (https://nodejs.org)، ثم في مجلد المستودع:
```bash
npm install -g firebase-tools
firebase login
                            # المشروع tasili2 محدد مسبقًا في .firebaserc
firebase deploy             # ينشر الموقع وقواعد قاعدة البيانات معًا
```
يظهر في النهاية الرابط: `https://اسم-المشروع.web.app`

### اختياري: نشر تلقائي مع كل تعديل على GitHub
```bash
firebase init hosting:github
```
يطلب اسم المستودع `tqiti/miyar-tahsili`، ويضيف بنفسه مفتاح النشر وملف GitHub Actions، فينشر الموقع كلما تغيّر الفرع `main`.

## ٦. ربط نطاقك
1. **Build ← Hosting ← Add custom domain**، واكتب `tahsili.meyar-edu.com`.
2. يعطيك Firebase سجلات (غالبًا `TXT` للتحقق ثم `A` أو `CNAME`). أضفها كما هي عند مزوّد نطاق `meyar-edu.com`، واحذف أي سجل سابق باسم `tahsili`.
3. أضف النطاق نفسه في **Authentication ← Settings ← Authorized domains** حتى يعمل تسجيل الدخول عليه.
4. احذف النطاق من **GitHub ← Settings ← Pages ← Custom domain** حتى لا يتعارض الموقعان.

## ٧. أول دخول للمالك
1. افتح الموقع واضغط **تسجيل الدخول** وادخل بالبريد الذي كتبته في `ownerEmail`.
2. اختر دور **معلم** من الأعلى، فتظهر لك **إدارة المستخدمين**؛ منها تمنح صلاحية المعلم أو الشريك العلمي لمن يسجّل.
