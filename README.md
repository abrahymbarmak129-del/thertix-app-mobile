# Thertix Companion (Android)

The phone side of Thertix. It shows what your platform is seeing, tells you
when something high severity lands, lets you approve or reject whatever is
waiting on you, and checks this phone for risky apps and files.

The included zip contains a signed APK at `thertix-app-mobile/dist/thertix-companion-1.0.0.apk`. Android 6.0
(API 23) or newer. No Play Store, no Firebase project, no root.

---

## Install it on your phone

1. Copy `dist/thertix-companion-1.0.0.apk` to the phone (USB, Drive, Telegram, anything).
2. Tap it. Android asks to allow installs from this source; allow it for that app only.
3. Open **Thertix** and accept the notification permission.

If your phone blocks the install, it is the usual sideload gate:
Settings -> Apps -> Special access -> Install unknown apps -> allow your file
manager or browser.

## Point it at your platform

Settings tab:

| Field | Default | What to put |
| --- | --- | --- |
| Project URL | - | `https://<project>.supabase.co` |
| Anon key | - | the project's `anon` key (or a user token with read access) |
| Events table | `security_events` | your events table |
| Approvals table | `automated_responses` | the table that holds pending automated responses |
| Time column | `created_at` | whichever column holds the event time |
| Status column | `status` | the column the app writes a decision into |
| Id column | `id` | primary key of the approvals table |
| Approved / rejected value | `approved` / `rejected` | whatever your workflow expects |
| Check every (minutes) | 15 | background poll interval |
| Background alerts | off | turns the foreground check on |

The key is stored in the app's private SharedPreferences. It is not in the APK,
not in this repository, and it never leaves the phone except as the
`apikey`/`Authorization` header towards your own project.

**Row level security matters.** The anon key can only read what your policies
allow. If the app shows "HTTP 401" or an empty list while the dashboard has
data, add a policy that lets the anon role select from `security_events` and
`automated_responses`, and update the status column on `automated_responses`.
That is a platform change, not an app change.

## What the four tabs do

**Live** - the newest rows from your events table: severity, title, detail, time,
device, rule id. High and critical are counted at the top.

**Decide** - every row in the approvals table with `status = pending`, with
Approve and Reject. A tap sends a `PATCH` that writes the status value plus
`decided_by = thertix-companion` and `decided_at`. If your table has no such
columns the app retries with the status column only, so it still works on a
minimal schema.

**Device** - two checks on this phone:
- installed apps that request sensitive permissions, sorted by how many high
  signal permissions they hold (SMS, accessibility, device admin, install
  packages, overlay, call log, microphone, all-files access), plus which apps
  have accessibility services and device admin rights enabled
- risky file types in shared storage (`.apk`, `.exe`, `.msi`, `.bat`, `.ps1`,
  `.vbs`, `.js`, `.hta`, `.scr`, `.jar`, `.iso`, `.docm`, `.xlsm`, ...)

**Settings** - connection, table names, alert timing, language, and the phone
details the app can see.

## What it can and cannot do on a phone without root

This matters, so it is written plainly.

**It can:**
- read your platform over HTTPS and write a decision back
- list installed apps and the permissions each one requests
- list which apps have accessibility services or device admin enabled
- see risky file types that the Android media index exposes in shared storage
- raise a notification for new high severity events while it is running

**It cannot:**
- read another app's private data, its databases, its cache or its traffic
- see files inside other apps' sandboxes, or scan the whole file system
  (Android 11+ scoped storage blocks that without `MANAGE_EXTERNAL_STORAGE`,
  which this app does not request)
- know what a permission is actually used for, only that it was requested
- receive real push messages: that needs a Firebase project and a server key,
  so the app polls on a timer instead. Alerts can be late by up to the poll
  interval, and Android may delay them further when the phone is dozing.
- block, kill or quarantine anything on the phone. It reports and it lets you
  decide; the acting happens on your platform or your PC.
- run invisibly: while background alerts are on, Android shows a permanent
  notification for the foreground check. That is by design.

## Verify the build yourself

```bash
$ANDROID_SDK/build-tools/34.0.0/apksigner verify --print-certs dist/thertix-companion-1.0.0.apk
$ANDROID_SDK/build-tools/34.0.0/aapt2 dump badging dist/thertix-companion-1.0.0.apk
```

Expected: package `com.thertix.companion`, versionName `1.0.0`, minSdk 23,
targetSdk 34, launchable activity `.MainActivity`, permissions INTERNET,
ACCESS_NETWORK_STATE, POST_NOTIFICATIONS, FOREGROUND_SERVICE,
FOREGROUND_SERVICE_DATA_SYNC, QUERY_ALL_PACKAGES.

## Build from source

No Gradle, no Android Studio project, one script:

```bash
# needs JDK 11+ and Android SDK build-tools 34 + platforms;android-34
ANDROID_SDK=$HOME/android ./build.sh
```

It runs aapt2 (resources), javac, d8 (dex), zipalign and apksigner, and writes
`dist/thertix-companion-1.0.0.apk`. The signing key is a debug key generated on
first build into `build/thertix-debug.keystore` (password `thertixdebug`, not a
secret). Replace it with your own key before publishing anywhere real.

Layout:

```
app/AndroidManifest.xml
app/java/com/thertix/companion/   MainActivity, Bridge, ThertixApi, Config, DeviceCheck, AlertService
app/assets/web/                   the UI: index.html, styles.css, app.js (EN + AR, RTL)
app/res/                          strings (en, ar), colors, theme, network config, icons
build.sh                          the whole build
```

The UI is a WebView over `assets/web`. Java does the network, the permissions
and the notifications; JavaScript only renders. The bridge between them is
`Bridge.java` and it returns JSON for every call.

### Preview the UI in a browser

`app/assets/web/index.html` runs in any browser with a mock bridge (sample
events, sample approvals, sample device scan). That is how the screens were
checked without a phone attached. On the phone the same page talks to
`ThertixNative` instead.

---

# بالعربية

## ما هو

الجانب الخاص بالهاتف من Thertix: يعرض ما تراه منصتك، وينبّهك عند وصول حدث عالي
الخطورة، ويتيح لك الموافقة أو الرفض لما ينتظر قرارك، ويفحص الهاتف من التطبيقات
والملفات الخطرة.

يُثبَّت من ملف APK موقّع في `dist/thertix-companion-1.0.0.apk`. يعمل على أندرويد
6.0 (API 23) أو أحدث، دون متجر Play ودون مشروع Firebase ودون روت.

## التثبيت

1. انسخ ملف APK إلى الهاتف بأي طريقة.
2. اضغط عليه، واسمح بالتثبيت من هذا المصدر عند السؤال.
3. افتح تطبيق Thertix واقبل إذن الإشعارات.

إن رفض الهاتف التثبيت: الإعدادات -> التطبيقات -> وصول خاص -> تثبيت تطبيقات غير
معروفة -> اسمح لمدير الملفات أو المتصفح الذي تستخدمه.

## الربط بالمنصة

من تبويب الإعدادات أدخل رابط المشروع `https://<project>.supabase.co` ومفتاح
`anon`، ثم أسماء الجداول والأعمدة إن اختلفت عن الافتراضية:
`security_events` للأحداث و`automated_responses` للموافقات، وعمود الوقت
`created_at`، وعمود الحالة `status`، وقيم الموافقة والرفض.

يُحفظ المفتاح داخل تخزين التطبيق الخاص على الهاتف، ولا يوجد في ملف APK ولا في
المستودع، ولا يخرج إلا في ترويسة الطلب إلى مشروعك.

**سياسات RLS مهمة**: مفتاح anon لا يقرأ إلا ما تسمح به السياسات. إذا ظهر خطأ
401 أو قائمة فارغة بينما اللوحة تعرض بيانات، فأضف سياسة تسمح لدور anon بالقراءة
من الجدولين وتحديث عمود الحالة. هذا تغيير في المنصة لا في التطبيق.

## التبويبات

- **مباشر**: أحدث الأحداث بالخطورة والعنوان والتفاصيل والوقت والجهاز ومعرّف القاعدة.
- **قرار**: كل صف حالته `pending` مع زرّي الموافقة والرفض؛ الضغط يرسل تحديثاً
  يكتب الحالة مع `decided_by` و`decided_at`، وإن لم يوجد العمودان يُعاد المحاولة
  بعمود الحالة فقط.
- **الجهاز**: التطبيقات التي تطلب أذونات حساسة مرتبة حسب خطورتها، وخدمات الوصول
  ومديرو الأجهزة المفعّلون، وأنواع الملفات الخطرة في التخزين المشترك.
- **الإعدادات**: الاتصال وأسماء الجداول وتوقيت التنبيه واللغة.

## ما يستطيعه وما لا يستطيعه بدون روت

**يستطيع**: قراءة المنصة عبر HTTPS وكتابة قرار، وسرد التطبيقات وأذوناتها، ومعرفة
خدمات الوصول ومديري الأجهزة، ورؤية الملفات الخطرة التي يعرضها فهرس الوسائط،
وإظهار تنبيه لكل حدث عالي الخطورة أثناء عمله.

**لا يستطيع**: قراءة بيانات تطبيق آخر أو حركته، ولا رؤية الملفات داخل مساحات
التطبيقات الخاصة أو فحص نظام الملفات كاملاً (تخزين أندرويد 11+ المقيد يمنع ذلك
دون إذن `MANAGE_EXTERNAL_STORAGE` وهو غير مطلوب هنا)، ولا معرفة استخدام الإذن
فعلياً بل طلبه فقط، ولا استقبال إشعارات فورية حقيقية (تحتاج Firebase) بل يفحص
دورياً وقد يتأخر التنبيه حتى مدة الفحص أو أكثر أثناء وضع توفير الطاقة، ولا حجر
أو إيقاف أي شيء على الهاتف: هو يعرض ويترك القرار لك.

## البناء من المصدر

```bash
ANDROID_SDK=$HOME/android ./build.sh
```

يحتاج JDK 11 أو أحدث وbuild-tools 34 وplatforms;android-34، ويشغّل aapt2 ثم
javac ثم d8 ثم zipalign ثم apksigner. مفتاح التوقيع مفتاح تصحيح يُنشأ عند أول
بناء (كلمة السر `thertixdebug` وليست سراً)؛ استبدله بمفتاحك قبل أي نشر حقيقي.

## المعاينة في المتصفح

ملف `app/assets/web/index.html` يعمل في أي متصفح بجسر وهمي ببيانات تجريبية، وهكذا
تم التحقق من الشاشات دون توصيل هاتف. على الهاتف تتصل الصفحة نفسها بـ
`ThertixNative` الحقيقي.

## الترخيص

MIT.
