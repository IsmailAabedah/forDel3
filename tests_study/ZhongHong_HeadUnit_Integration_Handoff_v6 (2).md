# شاشة ZhongHong (zh_dragon) في سيارة Saipa Quick — دليل التكامل الكامل لبناء لانشر
**الإصدار 6 — وثيقة واحدة مكتفية بذاتها** (لا تحتاج إلى أي إصدار سابق). تاريخ آخر اختبار ميداني: 17/11/2026، بتطبيق CarCheck 2.3 على الشاشة نفسها.

## 0. كيف تقرأ هذه الوثيقة

### 0.1 درجات الثقة (ثلاث حالات فقط — لا تخلط بينها)
| الرمز | المعنى | ما يفعله التطبيق الناتج |
|---|---|---|
| ✅ **Confirmed** | جُرّبت على الشاشة ونجحت (ويُذكر الدليل) | يُنفَّذ |
| ⚪ **Not tested** | موجودة في الشيفرة أو التحليل لكنها لم تُجرَّب من تطبيق عادي | لا تفترض نجاحها: جرّبها في أول تشغيل وتراجع عند الفشل |
| ⛔ **Not available** | بُحث عنها واختُبرت مساراتها المتاحة ولم يُعثر على وسيلة | لا تنفذها دون اختبار جديد؛ استخدم التطبيق الأصلي أو أخفِ الميزة |

### 0.2 سياسة الميزات غير المثبتة (إلزامية)
- **لا تخترع** واجهة برمجية أو خدمة أو إشارة CAN أو مفتاح MCU لمجرد أن الميزة مرغوبة.
- إذا لم تكن الوظيفة ✅، فاستخدم **التطبيق الأصلي** (انظر 8) أو **أخفِ الميزة**؛ ولا تعرض **بيانات وهمية** أبداً.
- كل قراءة قد تكون غير جاهزة (null/خطأ/قيمة افتراضية) يجب أن تُعرض كـ «غير متاح» لا كرقم.
- حالة بند مكتوبة بـ ⚪ لا تتحول إلى ✅ إلا بعد اختبار جديد على الشاشة.

### 0.3 المطلوب بناؤه (متطلبات المالك)
- **تطبيق Android مستقل أصلي** (APK)، **Kotlin** هي اللغة المفضلة، بلا Root ولا UID نظام ولا تعديل لـ `/system` ولا خدمة سحابية مدفوعة ولا لانشر خارجي. الشيفرة وحدات مستقلة لكل تكامل قابلة للاختبار منفصلة.
- الهدف: **لانشر** (HOME) يستغني قدر الإمكان عن واجهة النظام الأصلية، ويتحكم بكل ما ثبت أنه قابل للتحكم ويعرضه.
- **minSdk 19 / targetSdk 22 / SDK الجهاز 25.** (لا شيفرة native؛ الجهاز 32-بت ARM.)
- الواجهة **عربية** بينما لغة النظام `fa-IR` والمنطقة `Asia/Tehran` — لا تغيّر لغة النظام.
- **952×600 بكسل أفقي**، 7 بوصات، كثافة 1.5 (~634×400 dp، xdpi≈213): خطوط مقروءة وأزرار لمس كبيرة وتباين قوي وازدحام قليل.
- عدة **تخطيطات حقيقية مختلفة** للوحة (لا مجرد ألوان)، ونمط نهاري/ليلي تلقائي من الإضاءة مع تجاوز يدوي.
- تحية صوتية عربية اختيارية باسم المالك (قابل للضبط) وتنبيهات صوتية اختيارية (مثل «الباب مفتوح»)، قابلة للضبط، مع كبح التكرار، ولا تُنذر على إشارة غير مؤكدة. **TTS العربي غير مُختبر** (⚪): جرّبه، ولديك بديل تسجيل صوتي محلي.
- الأولوية **لكاميرا الرجوع**: عند الرجوع للخلف يملك النشاط الأصلي الشاشة؛ لا تعرض شيئاً كاملاً فوقه ولا تستهلك اللمس.
- فضّل **الأحداث (callbacks)** على الاستطلاع المتكرر، وألغِ التسجيل بنظافة، وتحمّل انقطاع الخدمات وإعادة الاتصال.

### 0.4 بيئة التشغيل (✅ من الشاشة)
| البند | القيمة |
|---|---|
| الطراز / البناء | `AOSP on zh_dragon` — `aosp_zh_dragon-userdebug 7.1.2 N2G48H` (بُني 14/2/2023)، أمان 5/10/2017 |
| النظام | Android 7.1.2 (SDK 25)، نواة 4.4.83، 32-بت |
| الشاشة | 952×600، كثافة 1.5، أفقية |
| إصدار MCU | 24.01.06 |
| هوية العملية التي اختُبرت | تطبيق عادي: `uid=10030(u0_a30)`، المجموعات `net_bt, everybody`، السياق `u:r:untrusted_app:s0` |
| الأذونات التي أعلنها CarCheck | `ACCESS_FINE_LOCATION`, `WRITE/READ_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW`, `BLUETOOTH`, `WRITE_SETTINGS`, `MODIFY_AUDIO_SETTINGS` — لا أذونات توقيع ولا نظام |
| غير متاح على الشاشة | Play Store (غائب/لا يعمل) ومدير ملفات النظام الأصلي؛ تثبيت التطبيقات يتم عبر ES File Explorer/مثبّت الحزم من لانشر مخصص. الأذونات «الخطرة» تُمنح وقت التثبيت (targetSdk 22) |

**كل ما في هذه الوثيقة اشتغل من تطبيق عادي بهذه الأذونات فقط.** وتشمل الواجهات المخفية (`ServiceManager` عبر reflection). مع ذلك يجب فحص الأذونات عند الإقلاع: `Settings.System.canWrite(ctx)` و`Settings.canDrawOverlays(ctx)` وأذونات التخزين والموقع، وتعطيل الميزة المعنية وحدها عند الفشل.

### 0.5 تثبيت التطبيق (ملاحظة للنشر)
التثبيت يتم بنسخ APK إلى فلاشة ثم فتحه من مدير الملفات. **انتبه:** ظهرت أخطاء «problem parsing the package» وكانت سببها نسخاً تالفاً للملفات إلى الفلاشة (الحجم يطابق ولا يكفي دليلاً)، لا التوقيع؛ أعد نسخ الملف عند ظهور الخطأ وتحقق من البصمة. كل أنواع التوقيع (v1+v2+v3) قُبلت بعد النسخ السليم.

### 0.6 قواعد السلامة للمنتج
- كاميرا الرجوع لها الأولوية دائماً.
- **لا تبنِ** من CAN: حالة الوسادة الهوائية، حزام الراكب، المساحات، النوافذ، الكبوت، `KeyPositionStatus`، حزام السائق (قرار واجهة). للوسادة الهوائية أضف اختصاراً إلى شاشة إعدادات السيارة الأصلية فقط.
- لا تعرض قراءة ضغط إطار قبل تحقق شروط الجاهزية (4.5).
- أبقِ واجهة المكالمات الأصلية متاحة؛ لا تضع فوقها شاشة ثانية.

## 1. جدول القدرات (الملخص التنفيذي)
| الميزة | الحالة | المسار | أين التفاصيل |
|---|---|---|---|
| قراءة السيارة (سرعة، عداد، غيار، أبواب، أضواء، فرامل، يد، حرارة) | ✅ | CAN (159 إشارة) | 4 |
| إشارة «المحرك شغّال» | ✅ | `Start_Stop_Green_LED_Output_Status`=1 | 4.4 |
| التعشيق اليدوي S/M (+/-) | ✅ | `Shifter_Lever_Signals` | 4.2 |
| القفل المركزي (حالة ثابتة) | ✅ | `FLH_Actuator_Switch_Status` | 4.3 |
| الصندوق | ✅ | `Trunk_Lid_Switch_Status` | 4.3 |
| ضغط/حرارة الإطارات | ✅ | CAN + شروط الجاهزية | 4.5 |
| الكبوت | ⛔ | لا إشارة | 4.3 |
| أزرار المقود (8 أزرار) | ✅ | مستمع MCU نطاق 4؛ التالي/السابق أيضاً `MEDIA_BUTTON` | 5 |
| الصوت (قراءة وكتابة) والنغمات والموازنة | ✅ | MCU نطاق 2 | 6 |
| السطوع | ✅ | `Settings.System.screen_brightness` | 6 |
| مصدر الصوت (استحواذ/تحرير) | ✅ | Logic `setCmd` | 6.3 |
| موسيقى USB (عرض وتحكم) | ✅ | `UsbMusicService` | 7.1 |
| موسيقى البلوتوث (تحكم) | ✅ | `MEDIA_BUTTON` + مصافحة EasyConnected | 7.2 |
| اسم/فنان أغنية البلوتوث | ⛔ (لم يُعثر على مصدر في المسارات المُختبرة؛ مسارات لم تُختبر) | — | 7.2 |
| الراديو (قراءة/ضبط/بحث) | ✅ | MCU نطاق 1 و4 | 7.3 |
| المكالمات: بداية/نهاية | ✅ | `btPhoneState` + تركيز الصوت | 7.4 |
| المكالمات: رنين/رد/واردة/رد-إنهاء برمجي | ⚪ لم تُختبر / ⛔ لا تحكم | — | 7.4 |
| دفتر الهاتف وسجل المكالمات | ⛔ | الواجهة الأصلية فقط | 7.4 |
| الفيديو/الصور/AUX/الإعدادات | ⚪ استدعاء الأنشطة لم يُختبر | أنشطة أصلية | 8 |
| إطفاء الشاشة، صفارة | ✅ | بث | 6.4 |
| نافذة عائمة | ✅ (لكن شاشة المكالمة الأصلية تغطيها) | TYPE_PHONE | 6.4 |
| جهاز مقبس الولاعة | ⛔ لا إشارات | — | 9 |
| مثبّت السرعة | ⛔ لا إشارة (يتصل بحاسوب المحرك) | — | 9 |
| سلوك النوم/إعادة التشغيل | ✅ جزئياً (18 ساعة = إعادة تشغيل كاملة؛ القصير ⚪) | — | 10 |

## 2. طبقة الوصول إلى الخدمات (مُختبرة كلها من تطبيق عادي)

### 2.1 الوصول إلى `ServiceManager` ✅
`android.os.ServiceManager` غير ظاهر في الـ SDK العام، وقد عمل عبر reflection من تطبيق عادي (`untrusted_app`) بلا أذونات خاصة:
```java
IBinder b = (IBinder) Class.forName("android.os.ServiceManager")
        .getMethod("getService", String.class).invoke(null, "_logic_service");   // null إن لم توجد
```
الخدمات المسجّلة المستخدمة: `_logic_service` و`zhonghong.mcu` ✅ (موجودتان). `zhbt_service` و`zh_can_service` تعيدان `null` ⛔. باقي الخدمات تُربط بـ `bindService` بمكوّن صريح.

### 2.2 أسلوب الاستدعاء (Parcel) الذي ثبت نجاحه
- **AIDL القياسي** (CAN، Logic، الوسيط، USB): `writeInterfaceToken(descriptor)` ثم المعاملات (`int`، `String`، `IBinder`، `boolean` كـ `int` 0/1)، `transact(code, data, reply, 0)`، ثم `reply.readException()` وقراءة النتيجة. المستمعات صنف `Binder` يستدعي `attachInterface(null, descriptor)` ويعالج `onTransact`، ويكتب `reply.writeNoException()`.
- **MCU غير قياسي**: ردّه لا يبدأ بكلمة استثناء (انظر 2.5).
- أعدّ تدوير (`recycle`) كل `Parcel`.

### 2.3 CAN ✅ — الحزمة `com.zhonghong.can`
| البند | القيمة |
|---|---|
| الربط | `bindService(Intent().setClassName("com.zhonghong.can","com.zhonghong.can.CanService"), conn, BIND_AUTO_CREATE)` |
| الواجهة | `com.zhonghong.cancommon.ICanInterface` |
| الدوال | `1 void registerCallback(ICanDataCallback)`، `2 void unregisterCallback(ICanDataCallback)`، `3 void execCmd(int,String)`، `4 void execExtraCmd(int,String,String)`، **`5 ElementData getElementDataInfo(int module)`** |
| المستمع | `com.zhonghong.cancommon.ICanDataCallback`: `1 void onCanDataNotify(int module)` |
| الاستخدام الفعلي | سجّل المستمع؛ عند كل `onCanDataNotify(m)` استدعِ `getElementDataInfo(m)`. للوحدات 1..4 كلها (CarCheck يقرؤها كل ثانية وعند كل إشعار) |
| تنسيق الرد (`ElementData`) | بعد `readException()`: `int present` (0 = لا بيانات)، ثم `int n` (عدد الإطارات)، ثم لكل إطار: `int id`، `byte len` (بلا إشارة 0..255)، `byte[len]` (`readByteArray`). القيم في الإطار مرتبة بحيث تبدأ البيانات عند الفهرس 3 (انظر `bits` في 4.1) |
| مثال حقيقي | بعد الربط: 159 إشارة مفكوكة؛ إطارات: 564، 577، 695، 722، 800، 963، 1042، 1043، 1218، 1219 |
| الانقطاع | ✅ فك الربط ثم إعادته أعاد البيانات (اختبار `SVC.rebind`). عند `onServiceDisconnected` أو `!binder.isBinderAlive()` أعد `bindService` وسجّل المستمع من جديد |

### 2.4 Logic ✅ — خدمة النظام `_logic_service`
| البند | القيمة |
|---|---|
| الواجهة | `com.logic.common.aidl.ILogicInterface` |
| الدوال | `1 void registerLogicCallback(int domain, ILogicCallback)`، `2 void unregisterLogicCallback(int domain, ILogicCallback)`، `3 void setCmd(String cmd, String value, String extra)`، **`4 String getValue(String key, String extra)`** |
| المستمع | `com.logic.common.aidl.ILogicCallback`: `1 void onEventChanged(String event, String value, String extra)` |
| التسجيل | النطاقان **1 و2** سُجِّلا بنجاح؛ النطاق 2 يوصل `onMediaButtonPressed` |
| القراءات (`getValue(key,"")` — أُعيدت كنصوص) | `isAccOn`=`true`، `isPowerOn`=`true`، `isInBackState`=`false`، `isIllon`=`false`، `isRunning`=`true`، `getAvmState`=`0`، `isAuxState`=`false`، `getSourceId`=`4099`، `getThirdSourceId`=`4096`، `getFocusState`=`1`. كذلك `hasFocusById(id)` و`getFocusStateById(id)` (يعيدان `false`/`-1` للمصادر 0,1,3,13,14,15 عند الاختبار) |
| **تفسير مرجّح** لمعرّفات المصدر | `4096` = لا مصدر؛ `4096+n` (مثل `4099`) = المصدر `n` بلا تركيز. معرّفات المصدر (من ثوابت المصنع): 0 راديو، 1 موسيقى USB، 2 فيديو، 3 موسيقى البلوتوث، 4 موسيقى أونلاين، 9/10 SD، 11 AUX، 12 CarLife، **13 هاتف البلوتوث (مكالمة)**، 14 صوت (voice)، **15 تطبيق صوت خارجي**، 4096 لا مصدر، 4097 إيقاف |
| الأحداث التي وُجدت فعلاً (الاسم : قيم أمثلة) | `onAccStateChanged`: true/false، `onBackStateChanged`: true/false، `onSourceChanged`: (قيمة، إضافي) مثل `(0,4099)`، `(1,4099)`، `(3,0)`، `(15,3)`، `onFoucsStateChanged`، `receiverFoucsStateChanged`: `-2` عند بدء مكالمة و`1` عند انتهائها، `onThirdSourceChanged`: `13` عند بدء المكالمة و`4096` عند انتهائها، **`onMediaButtonPressed`**: (رمز، مصدر) مثل `(87,3)`، `(88,3)`، `(88,15)`، `(113,0)`، `(114,0)` |
| `setCmd` المسموح به | **فقط** `setSourceId` و`releaseSourceId` (انظر 6.3). لا ترسل `closeSourceId` ولا أي أمر آخر |
| الانقطاع | ⚪ لم يُجرَّب موت الخدمة؛ أعد `getService` وسجّل المستمع من جديد عند `!isBinderAlive()` (ويفضل `linkToDeath`) |

### 2.5 MCU ✅ — خدمة النظام `zhonghong.mcu`، الواجهة `android.zhonghong.IMcuService`
| الدالة | الكود | التنسيق المُجرَّب |
|---|---|---|
| `int getTest()` | 2 | ردّ قياسي |
| `boolean obtainInfo(int domain, int cmd, Parcel in, Parcel out)` | **3** | الكتابة: token، `domain`، `cmd=1`، ثم `writeByteArray(utf8("{\"all\":0}"))`. الرد: غير قياسي؛ آخر 4 بايت = `int` نجاح (1). ما قبله: `int len`، `int type`، ثم `readByteArray` بطول `len` والنص UTF-8 تنتهي بـ NUL (احذفه). |
| `boolean sendInfo(int domain, int cmd, Parcel in)` | **4** | token، `domain`، `cmd=1`، `writeByteArray(utf8(json))`. الرد: آخر `int` = 1 عند القبول |
| `int registDataChangedListener(int domain, IDataChangedListener)` | **5** | token، `domain`، `writeStrongBinder(listener)`. الرد غير قياسي: آخر `int` (1 = نجح) |
| `int unregistDataChangedListener(int domain, IDataChangedListener)` | **6** | مثل 5 |
- **المستمع** `android.zhonghong.IDataChangedListener`: `2 void notify(int domain, int cmd, int arg, Parcel data)`. لا تقرأ `data` كـ `Parcelable`: خذ `dataAvail()` بعد الأعداد الثلاثة.
- **القراءة تعيد غلافاً** `{"class":"setup|radio|...","result":"<JSON نصي>","status":"ok|off"}`: **يجب فكّ حقل `result`** (وهو JSON داخل نص) للوصول إلى المفاتيح. في الراديو `status="off"` إذا لم يكن يعمل. وفي الإصدار السابق خطأ تجاهل هذا الغلاف جعل كل مفاتيح MCU تبدو غير موجودة.
- النطاقات: **1** الراديو، **2** الصوت/الإعدادات، **3** حالة النظام (`CAR_RUN`، `MCU_SOURCE`، …)، **4** الأوامر وأزرار المقود (انظر 5 و7.3).
- **ممنوع** إرسال أي مفتاح غير القائمة البيضاء في 6.1 (لا `REQ_*` ولا `power_key` ولا `reset_key` ولا `update_state` ولا ما يخص `VIN/TUID`).
- مثال مفاتيح حقيقية للنطاق 2: `AM_LIMITER, FM_LIMITER, SYS_ARMSAVE1..3, SYS_AUDIOMODE=5, SYS_BEEP, SYS_BEEPVOL, SYS_BTVOL, SYS_FLAG, SYS_GPSVOL, SYS_LOUD, SYS_MID, SYS_MUTE, SYS_SYSFLAG2, SYS_TIME12H, SYS_TTSVOL, SYS_VOL, audiobal, audiofade, bass, treb`.
- الانقطاع: ⚪ عند `!isBinderAlive()` أعد `getService`، وأعد تسجيل مستمع النطاق 4 إن كان قيد الاستخدام.

### 2.6 وسيط الحالة ✅ — `com.zhonghong.aidlserver`
**`SystemStateService`** (`bindService` على `com.zhonghong.aidlserver/.service.SystemStateService`)، الواجهة `com.zhonghong.aidlib.state.SystemStateInterface`:
`1 registerCallBack(SystemStateCallBack)`، `2 unregisterCallBack(SystemStateCallBack)`، `3 int getTuidNumber()` (**لا تستدعه ولا تسجّله: معرّف الجهاز**)، `4 boolean getNetworkState()`، `5 boolean getBluetoothConnectState()`، `6 boolean getBluetoothInCallState()`.
المستمع `SystemStateCallBack` (كلها `void`): `1 notifyHeadlampState(boolean)`، `2 notifyVOL(int)`، `3 notifyBTPhoneState(int)`، `4 notifyACC(boolean)`، `5 notifyBTState(boolean)`، `6 notifyNetworkState(boolean)`، `7 notifyBackState(boolean)`، `8 notifyPowerState(boolean)`.
قيم مرصودة: `volume` = 7, 8, 9 (و12)؛ `btPhoneState` = 0, 2, 3, 7؛ `acc` و`back` = 0/1. ✅

**`SystemStateService2`** (`.../SystemStateService2`)، `com.zhonghong.aidlib.state.SystemStateInterface2`:
`8 boolean getBooleanInfo(int category,int type)`، `9 int getIntInfo(int,int)`، `10 String getStringInfo(int,int)`، `1/2 register/unregisterCallback(int,StateCallback)`، `12–14 setBoolean/Int/StringInfo` و`5–7 notify*` (لا تستخدم الكتابة ولا الإشعار). `StateCallback`: `1 notifyBoolean(int,boolean)`، `2 notifyInt(int,int)`، `3 notifyString(int,String)`.

| الفئة | النوع | الدالة | النتيجة | المعنى | الحالة |
|---|---|---|---|---|---|
| 1000 | 1001 | 8 | Boolean | ACC (true = شغّال) | ✅ true أثناء التشغيل |
| 1000 | 1003 | 8 | Boolean | الطاقة | ✅ true |
| 1000 | **1004** | **9** | **Integer** | **مستوى الصوت** | ✅ قيمه 7 و12 طابقت `notifyVOL` |
| 1000 | 1007 | 8 | Boolean | حالة إضاءة الشاشة (حسب الثوابت) | ✅ تعيد true؛ ⚪ الدلالة غير مؤكدة |
| 2000 | 2001 | 8 | Boolean | اتصال البلوتوث | ✅ true مع هاتف موصول |
| 1000 | 1002، 1005، 1006، 1009، 1010، 1012 | 8 / 9 | — | رجوع، كتم، أضواء أمامية، إنارة، سطوع، تحذير فرامل | ⚪ تعيد 0 ولم تُجرَّب أثناء تفعيلها |
| 2000 | 2002–2005 | 8 | Boolean | حالة الهاتف، الموسيقى، HFP، A2DP | ⚪ تعيد 0 ولم تُجرَّب أثناء تفعيلها |
| 3000 | 3001 | 8 | Boolean | الشبكة | ⚪ تعيد 0 |
ترتيب المعاملين (فئة، نوع) مثبت بالقيم غير الافتراضية أعلاه.

### 2.7 موسيقى USB ✅ — `com.zhonghong.yzmusic`
الربط: `Intent().setClassName("com.zhonghong.yzmusic","com.zhonghong.music.model.service.UsbMusicService")`، الواجهة `com.zhonghong.mediaaidl.usbmusic.IUsbMusicAidlInterface` (التفاصيل في 7.1).

### 2.8 خدمات غير متاحة ⛔
`zhbt_service` (راقبت 33 دقيقة مع اتصال ومكالمات)، `com.zhonghong.bluetooth.BtMusicService` و`IBtMusicAidlInterface`، `IRadioAidlInterface`، خدمة الفيديو (`onBind` تعيد `null`)، `com.zhonghong.radio.radioservice.action`. لا تبنِ عليها.

### 2.9 مقتطفات مرجعية مُختبرة (Java؛ ترجمها إلى Kotlin كما هي)
```java
// استدعاء AIDL قياسي
Parcel d = Parcel.obtain(), r = Parcel.obtain();
d.writeInterfaceToken(desc); d.writeInt(domain); d.writeStrongBinder(callback);
binder.transact(code, d, r, 0); r.readException();          // ثم r.readInt() / r.readString()

// MCU: قراءة شاملة
Parcel in = Parcel.obtain(), d = Parcel.obtain(), r = Parcel.obtain();
d.writeInterfaceToken("android.zhonghong.IMcuService"); d.writeInt(domain); d.writeInt(1);
in.writeByteArray("{\"all\":0}".getBytes("UTF-8")); d.appendFrom(in, 0, in.dataSize());
mcu.transact(3, d, r, 0);
int size = r.dataSize(); r.setDataPosition(size - 4); int ok = r.readInt();
Parcel body = Parcel.obtain(); body.appendFrom(r, 0, size - 4); body.setDataPosition(0);
int len = body.readInt(); body.readInt(); byte[] b = new byte[len]; body.readByteArray(b);
String wrapper = new String(b, 0, len - 1, "UTF-8");               // ثم JSONObject(wrapper).getString("result")

// MCU: كتابة (نفس البنية لكن الكود 4 والرد آخر int)
in.writeByteArray("{\"SYS_VOL\":7}".getBytes("UTF-8")); d.appendFrom(in,0,in.dataSize()); mcu.transact(4,d,r,0);

// CAN: قراءة وحدة
Parcel r2 = call(can, "com.zhonghong.cancommon.ICanInterface", 5, module);
if (r2.readInt() != 0) { int n = r2.readInt(); for (...) { int id = r2.readInt(); int len = r2.readByte() & 255; byte[] a = new byte[len]; r2.readByteArray(a); } }
```

## 3. أي مصدر لأي معلومة (مصفوفة القراءة المعتمدة)
| المعلومة | المصدر الأساسي ✅ | بديل/تأكيد |
|---|---|---|
| ACC / الطاقة | Logic `onAccStateChanged` + `getValue(isAccOn/isPowerOn)` | وسيط `notifyACC/notifyPowerState`، CAN `PowerDistributionStatus` |
| الرجوع (R) | Logic `onBackStateChanged` | وسيط `notifyBackState`، `Settings.System back_state`، CAN غيار=10 |
| الإنارة الخارجية (نهار/ليل) | Logic `getValue(isIllon)` + MCU نطاق 3 `ILL_STATE` (الحدث `onIllStateChanged` ⚪ لم يظهر في الجلسة) | CAN مصابيح الموضع/القصيرة |
| مستوى الصوت | وسيط `notifyVOL` | MCU `SYS_VOL`، State2 (1000,1004) |
| الكتم | MCU `SYS_MUTE` | بث `android.media.MASTER_MUTE_CHANGED_ACTION` |
| اتصال البلوتوث | `Settings.System bt_connected` + وسيط `notifyBTState` | State2 (2000,2001)، بث `net.easyconn.bt.connected` |
| مكالمة جارية | `sys.btcall` (`true`/`false`) + وسيط `notifyBTPhoneState` | Logic `receiverFoucsStateChanged` |
| مصدر الصوت الحالي | Logic `getSourceId` و`onSourceChanged` | MCU نطاق 3 `MCU_SOURCE` |
| السرعة | CAN `Vehicle_Speed` (كم/س) | لا بديل مُختبر |
| غيار الناقل | CAN `Shifter_Lever_Signals` | — |
| حالة المحرك | CAN `Start_Stop_Green_LED_Output_Status` | CAN `Anti_theft_status_indication` (معكوس) |

> **القاعدة**: عند أي زوج `(0,2)` أو `(7,3)` في أحداث البلوتوث أو الصوت، تصرّف على **القيمة الثانية** في الزوج (يصلان في الملّي ثانية نفسها).

## 4. إشارات السيارة (CAN)

### 4.1 فك الإشارات
الإطارات تصل عبر `getElementDataInfo` (انظر 2.3). الدالة المعتمدة (ثبت أنها تعطي القيم الصحيحة):
```java
// byteIdx = رقم بايت البيانات كما في الملحق (A)، startBit داخل البايت، len طول البت
static long bits(byte[] frame, int byteIdx, int startBit, int len) {
    long v = 0;
    for (int i = 0; i < len; i++) {
        int pos = ((byteIdx + 3) * 8) + startBit + i;          // +3 لأن المصفوفة تسبقها 3 بايتات
        int b = pos >> 3;
        if (b >= frame.length) return -1;
        if (((frame[b] >> (pos & 7)) & 1) != 0) v |= (1L << i); // little-endian عبر البايتات
    }
    return v;
}
```
جدول كل الإشارات (159) في **الملحق A**. الإشارات الحية تتغير بالأحداث؛ اجمع الإطارات من الوحدات 1..4 ثم فكّ.
- لا تُظهر أي مؤشر قبل أن يصل أول إطار فعلاً (`null` ≠ 0).
- بعد تسجيل المستمع استدعِ `getElementDataInfo` للوحدات 1..4 مباشرة (لا تنتظر أول إشعار) كما يفعل CarCheck.
- لا تعرض ولا تسجّل الحقول الدائمة التغير (عدّادات/checksum): كل اسم يحوي `Checksum` أو `counter` أو يبدأ بـ `ODO` أو `is413`.

### 4.2 ناقل الحركة والتعشيق اليدوي (S/M) ✅
الإشارة `Shifter_Lever_Signals` (إطار 1218). **استخدم المساواة التامة ولا تستنتج من «أكبر من 12».**

| القيمة | المعنى | ثبوت |
|---|---|---|
| 9 | P | ✅ بخطوة معنونة |
| 10 | R | ✅ |
| 11 | N | ✅ |
| 12 | D | ✅ |
| **13** | **تم اختيار الوضع اليدوي (S/M) ولم يظهر رقم غيار بعد** | ✅ (12→13 عند الدخول) |
| **1…6** | **رقم الغيار اليدوي الحالي** | ✅ (1>2، 2>3، 3>4، 4>5، 5>6 بالرفع؛ 6>5، 5>4، 4>3، 3>2، 2>1 بالخفض) |

القيم عند ثلاث حالات (من الاختبار الواقف وتسجيل القيادة):
| الحالة | تسلسل القيم | ملاحظة |
|---|---|---|
| **الدخول إلى الوضع اليدوي** من D | `12 → 13` | عند الوقوف تبقى القيمة 13 إلى أن تضغط + أو −. أثناء السير تتحول مباشرة إلى رقم الغيار الحالي (مثال مسجَّل: `13 → 3` عند سرعة متوسطة) |
| **أثناء اختيار الغيارات** | `n → n±1` ضمن 1…6 | عند الوقوف: أول + أعطى `13 → 2` وأول − أعطى `2 → 1`؛ الضغطة الثانية للأعلى أو للأسفل لا تغيّر شيئاً (النظام يقيّد الغيار في الوقوف). أثناء السير كل ضغطة تغيّر الرقم |
| **الخروج من اليدوي إلى D** | `n → 12` مباشرة (مثال: `2→12`، `4→12`) | **لا تمر بالقيمة 13**؛ القيمة 13 لا تظهر إلا عند الدخول |

انتقالات أخرى مسجَّلة: `9→11` (P→N)، `10→9`، `11→10`، `11→12`، `12→11` (D↔N). القيم الانتقالية لحظية؛ اعرض ما تستقر عليه القيمة بعد 150 مللي ثانية.
> **قرار العرض:** `12`=D، `13`=«M/S»، `1..6`=«M1..M6»، بلا افتراض لأي قيمة أخرى (اعرض «—»).

### 4.3 الجسم: أبواب، صندوق، قفل، مصابيح، فرامل
| العنصر | الإشارة | التفسير | ثبوت |
|---|---|---|---|
| الأبواب الأربعة | `Front_LH/RH_Door_Switch_Status`، `Rear_LH/RH_...` (إطار 564) | **0 = مفتوح، 1 = مغلق** | ✅ |
| **الصندوق** | `Trunk_Lid_Switch_Status` | **0 = مفتوح، 1 = مغلق** | ✅ |
| **الكبوت** | `Bonnet_Switch_Status` | **لا تتغير الإشارة عند الفتح والإغلاق** — الحساس غير موصول | ⛔ أسقط الميزة |
| **القفل المركزي (حالة ثابتة)** | `FLH_Actuator_Switch_Status` (حالة مشغّل باب السائق) | **1 = مقفول، 0 = مفتوح** (ثابتة بعد الأمر) | ✅ |
| أمر القفل (نبضة) | `Door_Lock_Output__Status` | **2 = أمر قفل، 1 = أمر فتح** (الفتح يأتي بنبضتين) | ✅ |
| مصابيح الموضع/القصيرة/البعيدة | إطار 564 (مفاتيح) و963 (المخارج) | `1` = فعّال؛ اعتمد المخرج في 963 لحالة المصباح الفعلية | ✅ |
| الضباب الأمامي/الخلفي | مخرج 963 | المفتاح نبضة قصيرة؛ لا تعتمد عليه | ✅ |
| إشارات الانعطاف | مفاتيح 564 ومخارج 963، `Indicator_Lamps_Command`: 2 يسار، 1 يمين | تومض؛ لا تفسّر صفراً لحظياً | ✅ |
| الطوارئ | `Hazard_LED_Output_Status` | المفتاح نبضة | ✅ |
| دواسة الفرامل | إطارات 564/577/963 | 1 = مضغوطة | ✅ |
| فرامل اليد | `Hand_Brake_Switch_Status` | **1 = مشدودة، 0 = محررة** | ✅ |
| حزام السائق | `*Belt*` (564/722) | 0 = مربوط، 1 = غير مربوط | ✅ (لكن **قرار المالك: لا تعرض أي أحزمة**) |
| `KeyPositionStatus` | إطار 577 | نبضة اكتشاف مفتاح حول تغيّر الإشعال — **تجاهلها** | ✅ |

> ملاحظة: في الاختبار الأخير كانت التسميات «قفل/فتح» معكوسة في التقرير الآلي لأن المختبر نفّذ الخطوتين بالعكس؛ الجدول أعلاه هو الاتجاه الصحيح بعد تصحيحه.

### 4.4 الطاقة والمحرك ✅
- `PowerDistributionStatus` (إطار 577): **0 = OFF، 1 = ACC، 2 = ON، 3 = تشغيل المحرك (START، لحظي)**. يُستخدم مع `Start_Switch_Status` وقيم Logic.
- **المحرك شغّال:** `Start_Stop_Green_LED_Output_Status` (إطار 963) = **1 عند عمل المحرك** و**0 عندما تكون الكهرباء ON والمحرك مطفأ** — أُعيد القياس في دورتين بذراع غيار ثابتة وبقيمتين لا تتقاطعان. إشارة ثانية متسقة: `Anti_theft_status_indication` = **0 عند عمل المحرك** و1 عند توقفه.
- **تصحيح لمراجعة سابقة:** كانت التقديرات القديمة تقول إن الـ LED «مضاء والإشعال ON»؛ القياس الأخير يُثبت أنه مرتبط بعمل المحرك لا بالإشعال.
- `CAR_RUN` في MCU نطاق 3 **لا** يفرّق بين الحالتين (يبقى true في الاثنتين) فلا تستخدمه لحالة المحرك.
- عند ACC off لفترة طويلة يعيد النظام التشغيل كلياً (انظر 10).

### 4.5 ضغط وحرارة الإطارات ✅
- **الصيغة (مطابقة لشاشة النظام الأصلية):** `bar = ceil(raw × 1.378 + 100) / 100`، تُعرض **بمنزلة عشرية واحدة**؛ والحرارة `°C = raw − 40`. مثال: خام 88 ← 2.22 ← «2.2 بار» (طابق الشاشة الأصلية).
- **شروط جاهزية العجلة (كلها لازمة):** (1) `PEPS_TPMSSystemConfiguration == 1` (النظام مركّب)؛ (2) `…TyreSelfLocalizationStatus == 1` للعجلة (تم تحديد موقعها)؛ (3) `…TPMSError == 0` للعجلة. ويكفي ذلك: القراءة صحيحة منذ تشغيل الشاشة ولا تحتاج حركة (أكّد المالك بمقارنتها بالشاشة الأصلية).
- **قراءات غير صالحة:** إذا `cfg != 1` فلا يوجد TPMS؛ إذا `loc != 1` فالعجلة لم تُحدَّد؛ إذا `err != 0` فخطأ حساس. في كل ذلك اعرض «—» ولا تطبّق المعادلة.
- ⚪ **حارس احتياطي (غير مؤكد):** قيمة `94` متطابقة على العجلات الأربع معاً سُجّلت في تشغيلات قديمة قبل أول تحديث، فيُستحسن عدم عرضها (2.30 بار) إلا بعد أن تتغير قراءة واحدة على الأقل.

### 4.6 السرعة والعداد وحرارة الجو
- **السرعة:** `Vehicle_Speed` (إطار 1218، بايت 5) كم/س ✅.
- **العداد الكلي:** 32 بت = بايتات البيانات 0..3 من إطار 800 (little-endian)، **كل 1 = متر** ✅. شاشة الصيانة الأصلية تقسم على 1000 وتقتطع الكسر (مثال: 34,984,030 → 34,984 كم؛ قراءة 17/11 = 35,179 كم طابقت لوحة العدادات). لا تستخدم الـ16 بت السفلية وحدها.
- **حرارة الجو:** `AmbientTemp` (إطار 695): خام 110 = 15°C، 112 = 16°C (صيغة المصنع). التذبذب درجة واحدة سلوك ملحوظ لا دقة مضمونة.

### 4.7 إشارات لا تُبنى عليها ميزات (قرار)
الوسادة الهوائية (ولو بحالة)، حزام الراكب (لا حساس)، المساحات، النوافذ (لا بيانات)، الكبوت، `KeyPositionStatus`. التطبيق لا يعرض شيئاً منها؛ يكفي اختصار إلى شاشة إعدادات السيارة الأصلية للوسادة الهوائية.

### 4.8 بيانات أخرى موجودة في المفكّك (⚪ من التحليل، لم تُعد اختبارها ميدانياً)
- تحذيرات ناقل الحركة (مصباح التحذير، OBD، حرارة القابض/الناقل، وضع الشتاء، `Overal_Ratio`) في إطار 1218؛ عدّادان للمسافة (BCM إطار 800، ICM إطار 1219).
- حالة المصابيح التفصيلية (إطار 963: النهار، مصباح السقف، الفرامل، الرجوع، الزوايا).
- قيم تذكير الصيانة (زيت، فلتر زيت، فلتر هواء، فلتر وقود) كتبها المصنع في `Settings.System` — قابلة للقراءة دون Binder.
- حالات الإقفال عن بُعد، ومنع السرقة، وبطارية المفتاح، وPEPS، وقفل المقود: خام أو مفهومة جزئياً — لا تُحوَّل إلى ميزات للمستخدم دون معايرة.
- **الوسادة الهوائية:** إطار 722 يعرض حقولاً خاماً لم تُتحقق دلالتها. لا تبنِ منها تحذيراً؛ أبقِ اختصاراً إلى إعداد الوسادة الهوائية في شاشة إعدادات السيارة الأصلية.

## 5. أزرار المقود ✅

### 5.1 الصورة العامة
أزرار المقود **لا تظهر كجهاز إدخال** (`InputDevice` لا يعرض إلا شاشة اللمس Goodix) و**لا تصل كأحداث لوحة مفاتيح عامة**، لكنها **قابلة للاستخدام بالكامل** بقناتين مُختبرتين:
1. **مستمع MCU للنطاق 4** — يوصل **كل الأزرار الثمانية** بلا امتلاك مصدر الصوت.
2. **بث `android.intent.action.MEDIA_BUTTON`** (ضغط وتحرير، `KeyEvent`) — للتالي/السابق فقط، يصل إلى مستقبِل ديناميكي (`registerReceiver` بأولوية `SYSTEM_HIGH_PRIORITY`) ما دامت عملية التطبيق حيّة، وكـ `KeyEvent` إلى النشاط الأمامي (⚪ لم يُختبر وصوله والتطبيق خلفي تماماً).
تعتمد الشاشة الأصلية على القناة الأولى؛ لا يبطلها تسجيل مستمع ثانٍ (✅ بعد تسجيله وإلغائه بقيت الأزرار الأصلية تعمل).

### 5.2 جدول الأزرار (كلها مُقاسة)
| الزر | رمز MCU (البايت الأدنى من `X`) | قنوات أخرى |
|---|---|---|
| رفع الصوت | **23** | حدث الوسيط `notifyVOL`، MCU `SYS_VOL` |
| خفض الصوت | **24** | كذلك |
| MODE (تبديل المصدر) | **13** | لا شيء غير MCU |
| MUTE | **15** | لا شيء غير MCU |
| رد (أخضر) | **93** | لا شيء غير MCU |
| إنهاء (أحمر) | **92** | لا شيء غير MCU |
| زر السابق/التالي الأول (سمّاه المستخدم «›») | **100** | `MEDIA_BUTTON` رمز **88** (`KEYCODE_MEDIA_PREVIOUS`)، Logic `88\|3` أو `114\|0` (راديو) |
| زر السابق/التالي الثاني (سمّاه المستخدم «‹») | **99** | `MEDIA_BUTTON` رمز **87** (`KEYCODE_MEDIA_NEXT`)، Logic `87\|3` أو `113\|0` |
**قرار الاستخدام:** اعتمد دلالة أندرويد نفسها: 87 = التالي، 88 = السابق (لا فرق كبير في التطبيق). إن رآها المالك معكوسة فأضف إعداداً لتبديلها.
زرّا تشغيل/إيقاف والأمر الصوتي لم يُرصدا (غير موجودين على الأرجح)، وأزرار مثبّت السرعة بلا إشارة ⛔.

### 5.3 مستمع MCU: التفاصيل
- التسجيل: `registDataChangedListener(4, listener)` (كود 5) → الرد 1.
- كل ضغطة = **حدث واحد** (لا حدث تحرير): `notify(domain=4, cmd=3, arg=4, data)`، وبعد الأعداد الثلاثة تبقى حمولة من أعداد صحيحة: **`[2, 0, 2, X]`**.
- **رمز الزر = `X & 0xFF`** (البايت الأعلى دائماً = الرمز + 63؛ تجاهله). أمثلة مقيسة: رفع الصوت `X=22039 (0x5617)` ← 23؛ إنهاء `X=39772 (0x9B5C)` ← 92.
- الأعداد الثلاثة الأولى `cmd=3, arg=4` ثابتة في كل الأزرار الثمانية المقيسة.

### 5.4 قيود التنفيذ (مهم)
- وصول رمز الزر الأخضر/الأحمر **لا يعني** أن التطبيق يستطيع تنفيذ الرد أو الإنهاء: لا يوجد واجهة تحكم بالمكالمات (انظر 7.4). لا تعتمد هذه الأزرار لتنفيذ شيء غير ما يفعله النظام الأصلي بها.
- الأزرار التي يعالجها النظام الأصلي (MODE، MUTE، الصوت، الرد، الإنهاء) تُنفَّذ أصلاً قبل وصولها إليك: **راقب ولا تعيد التنفيذ** (حتى لا يتكرر الأمر).
- التالي/السابق: ينفّذها النظام الأصلي على المصدر الحالي (USB/راديو/بلوتوث بعد المصافحة). إن أردت أن يتحكم اللانشر بتشغيل معيّن فاستمع للبث ونفّذ الأمر المقابل (انظر 7.1 و7.2) أو امتلك المصدر 15 (6.3).
- جلسة `MediaSession` ⚪ لم تُختبر (تعطّل اختبارها بخطأ في أداة الفحص: أُنشئت خارج الخيط الرئيسي). ليست ضرورية لأن البث يصل.

## 6. التحكم بالصوت والشاشة والمصدر (كتابة) ✅

### 6.1 مفاتيح MCU النطاق 2 (القائمة البيضاء المُختبرة)
الكتابة: `sendInfo(2, 1, byteArray(utf8("{\"KEY\":VALUE}")))`، **القيمة عدد صحيح دائماً** (حتى للمفاتيح التي تُقرأ true/false). الاختبار: كتابة قيمة قريبة ثم قراءة ثم إعادة الأصل (3 محاولات) — **نجح لكل ما يلي**:
| المفتاح | النوع المقروء | ما كُتب في الاختبار | النتيجة |
|---|---|---|---|
| `SYS_VOL` | int (7…14 وقد يكون أقل) | −1 ثم الاسترجاع | ✅ |
| `SYS_MUTE` | boolean (تُكتب 0/1) | قلب ثم استرجاع | ✅ |
| `SYS_LOUD` | boolean (0/1) | قلب ثم استرجاع | ✅ |
| `SYS_BEEP` | boolean (0/1) | قلب ثم استرجاع | ✅ |
| `SYS_BEEPVOL` | int | ±1 ثم استرجاع | ✅ |
| `bass`، `SYS_MID`، `treb` | int (قيم مقروءة: bass=10، treb=7؛ نطاق المصنع لم يُتحقق منه) | +1 ثم استرجاع (ابقَ ضمن ±1 من الحالية) | ✅ |
| `audiobal`، `audiofade` | int | +1 ثم استرجاع | ✅ |
| `SYS_GPSVOL`، `SYS_TTSVOL`، `SYS_BTVOL` | int | ±1 ثم استرجاع | ✅ |
- كل كتابة تحتاج ~0.5 ثانية قبل أن تنعكس القراءة.
- سجّل **القيمة الأصلية قبل أي تغيير مؤقت** واسترجعها، وإلا بقي الصوت مغيَّراً.
- **لا تكتب** أي مفتاح آخر في هذا النطاق (`SYS_AUDIOMODE`، `AM_LIMITER`، `SYS_FLAG`… للقراءة فقط).
- **ممنوع** إرسال: `REQ_*`، `power_key`، `reset_key`، `update_state`، `MCU_STATE`، `BPOWER_ON`، كل ما يخص `VIN/TUID/PART_NUM/PRODUCT_ID` أو الساعة.

### 6.2 السطوع ✅ و ducking الملاحة
- `Settings.System.putInt(cr,"screen_brightness", v)` (يحتاج `WRITE_SETTINGS` الممنوح عند التثبيت): كتابة 230→190→230 عملت وانعكست. القيمة 230 هي القصوى. `screen_brightness_mode` للتلقائي.
- `navi_mix_value` **غير موجود** في الإعدادات على هذه الشاشة ⛔. تخفيض الموسيقى تحت الملاحة يديره النظام: انظر الخاصية `sys.stream.duckvalue` (⚪ لم تُختبر).

### 6.3 مصدر الصوت (Logic) ✅
- امتلاك المصدر: `setCmd("setSourceId","15", "")` ← `getSourceId`=15، `hasFocusById(15)`=true، ويصل `onSourceChanged (15, …)`.
- التحرير: `setCmd("releaseSourceId","15","")` ← يعود المصدر السابق (جُرّب والبلوتوث 3 يعود كما كان).
- مصادر معروفة (ثوابت المصنع): 0 راديو، 1 USB، 3 بلوتوث، 11 AUX، 13 هاتف البلوتوث (مكالمة)، 15 تطبيق صوت خارجي (للصوت الذي يشغّله اللانشر نفسه)، 4096 لا مصدر. `4096+n` (مثل 4099) = المصدر n بلا تركيز (تفسير مرجّح).
- لا ترسل `closeSourceId`.
- مع المصدر 15 تصل مفاتيح الوسائط عبر Logic نطاق 2 (`onMediaButtonPressed (88,15)` و`(87,15)` ✅). تبديل المصدر قد يقطع التشغيل الجاري (⚪ لم يُقس): أوقف أي تشغيل أصلي قبل أخذه.

### 6.4 أخرى ✅
- **صفارة:** `sendBroadcast(Intent("com.zhonghong.android.key").putExtra("data", 4608))` تصدر صفارة النظام.
- **إطفاء الشاشة:** بث `com.zhonghong.logic.close_screen` يطفئ الشاشة، واللمس يوقظها (✅ جُرّب).
- **نافذة عائمة:** `WindowManager` بنوع `TYPE_PHONE (2002)` تظهر فوق اللانشر والتطبيقات الأصلية **إلا شاشة المكالمة الأصلية** (تغطيها). جرّب `TYPE_SYSTEM_ERROR` أو `TYPE_PRIORITY_PHONE` إن أردت ظهوراً فوقها ⚪ (لم يُجرَّب)، ولا تضع شيئاً فوق كاميرا الرجوع.
- **بث `android.media.VOLUME_CHANGED_ACTION`** يصل عند تغيّر الصوت (36 مرة في جلسة الاختبار)؛ استعمله مع `notifyVOL`.

## 7. الوسائط والبلوتوث والراديو والمكالمات

### 7.1 موسيقى USB ✅ (أفضل تكامل)
**الخدمة:** `com.zhonghong.yzmusic/com.zhonghong.music.model.service.UsbMusicService`، الواجهة `com.zhonghong.mediaaidl.usbmusic.IUsbMusicAidlInterface` (كلها دوال قياسية):
| الكود | الدالة | النتيجة | ثبوت |
|---|---|---|---|
| 1 | `void registerDataChange(IUsbMusicAidlListener)` | — | ✅ |
| 2 | `void unregisterDataChange(IUsbMusicAidlListener)` | — | ⚪ |
| 3 | `boolean isPlaying()` | `int` 0/1 | ✅ |
| 4 | `String getTitle()` | نص | ✅ (مثال حقيقي: طوله 48 حرفاً) |
| 5 | `String getAlbum()` | نص (قد يكون فارغاً) | ✅ |
| 6 | `String getArtist()` | نص (طول 8 في المثال) | ✅ |
| 7 | `void setMusicSource()` | يحوّل مصدر الصوت إلى USB (`getSourceId`=1) | ✅ |
| 8 | `void next()` | — | ✅ تغيّر العنوان |
| 9 | `void prev()` | — | ✅ تغيّر العنوان |
| 10 | `void playPause()` | يبدّل | ✅ (0 ثم 1) |
| 11 | `void play()` | — | ✅ |
| 12 | `void pause()` | — | ✅ |
**المستمع** `com.zhonghong.mediaaidl.usbmusic.IUsbMusicAidlListener`: `1 void onId3(String, String, String)`، `2 void onPlayState(boolean)`؛ يُنهى كل استدعاء بـ `reply.writeNoException()`. ⚪ ترتيب نصوص `onId3` الثلاثة (عنوان/فنان/ألبوم) لم يُتحقق منه؛ **الطريق المُختبر:** عند وصول `onId3` اقرأ `getTitle()` و`getArtist()` و`getAlbum()`.
- **اختبار الأوامر آلياً:** 6/6 انعكست على الحالة (`pause→isPlaying=0`، `play→1`، `playPause` مرتين: 0 ثم 1، `next` يغيّر العنوان، `prev` يغيّر العنوان أو يعيد المقطع).
- **عند عدم وجود USB:** المكتبة فارغة (`audio=0`) والخدمة تقبل الاستدعاء.
- **عند سحب الفلاشة** (حدث `USB_DEVICE_DETACHED` ثم `MEDIA_EJECT`): يصل `onId3` بنصوص فارغة ثم `onPlayState(false)` وتعود حالة المصدر إلى `4099` (`onSourceChanged (0, 4099)`).
- **عند إدخالها:** `MEDIA_MOUNTED` ثم `onSourceChanged (1, 4099)` ثم `onId3` ثم `onPlayState(true)` — **يبدأ المشغّل الأصلي التشغيل تلقائياً**.
- **المكتبة:** `content://com.zhonghong.media/{audio,id3,video,image,txt,scan_state}` ✅ (10 صفوف في `audio` و`id3` مع فلاشة موسيقى). أسماء الأعمدة ⚪ **لم تُسجَّل في الاختبار** (اقرأ `getColumnNames()` وقت التشغيل ولا تفترض). قراءة مسار الملف وأغلفة الألبومات ⚪ لم تُختبر (بيانات ID3 النصية فقط مؤكدة عبر الخدمة).
- مثال تدفق حقيقي لحدث: `onSourceChanged (1,4099)` ← `onId3` ← `onPlayState(1)` ← … ← `onPlayState(0)` عند الإيقاف.

### 7.2 موسيقى البلوتوث (الهاتف)
**ما هو مؤكد ✅:**
- **حالة الاتصال:** `Settings.System bt_connected`، حدث `notifyBTState`، وقراءة `getBluetoothConnectState`، وState2 (2000,2001)، وبث `net.easyconn.bt.connected` — متسقة. بعد فصل الهاتف وإعادته يبقى المصدر كما هو والصوت غير مكتوم.
- **التحكم بتشغيل الهاتف:**
  - `AudioManager.dispatchMediaKeyEvent(KeyEvent(ACTION_DOWN/UP, KEYCODE_MEDIA_PLAY_PAUSE=85))` غيّر حالة موسيقى الهاتف ✅ (أكّده المالك؛ ويصل البث `MEDIA_BUTTON` رمز 85 إلى مستقبلات التطبيقات). **جرّب التالي/السابق (87/88) بنفس الطريقة ⚪.** النتيجة غير ثابتة: في تشغيل سابق فشل الاختبار نفسه، ولم يُحدَّد السبب (يُرجَّح أن المصدر لم يكن البلوتوث): افحص `getSourceId` قبل الإرسال وتحقق من النتيجة.
  - **مصافحة EasyConnected:** `sendBroadcast(Intent("net.easyconn.a2dp.acquire").setPackage("com.zhonghong.bluetooth"))`. في اختبار 15/11 انتقل `getSourceId` من `4099` (الهاتف يشغّل بلا تركيز) إلى `3`؛ وفي اختبار 17/11 كان المصدر `3` أصلاً (شاشة البلوتوث مفتوحة) فلم تتغيّر أي قراءة، وفي الحالتين أكّد المالك أن أزرار المقود حرّكت موسيقى الهاتف. **لم تُختبر أزرار المقود بدون المصافحة والمصدر 3** (لكن بثّ `MEDIA_BUTTON` وصل بالمصدر 3 دون امتلاك المصدر 15). **لا يوجد أمر release مقابل** في تطبيق البلوتوث؛ قد تبقى الحالة محجوزة إلى إعادة التشغيل: لا تُرسلها إلا بإذن المستخدم.
- قيمة `MCU_SOURCE` المرصودة أثناء موسيقى الهاتف: `13` (وقد ظهرت `15` في لقطة سبقت اختبار الاستحواذ)؛ لا تعتمد عليها وحدها.
**ما لم يُعثر عليه ⛔/⚪:**
- **اسم الأغنية/الفنان/الألبوم:** *لم يُعثر على مصدر يتيح للتطبيقات الخارجية قراءته عبر المسارات التي اختُبرت*: Provider (`btbase`، `btmusic`) والإعدادات والبث (`net.easyconn.music.status` وغيره) وسجلات النظام (مقروءة لكن صامتة أثناء تغيّر الأغنية) و`EasyConnected`. **اختبار `MediaSession` لم يكتمل** (خطأ في أداة الفحص)، و`zhbt_service` غير موجودة؛ **لذلك لا يمكن الجزم باستحالة الحصول عليه بكل الوسائل.** يُعامل كـ «لم يُعثر على مصدر بعد» مع مسارات غير مختبرة، لا كمستحيل.
- **غلاف الألبوم:** غير موجود في `BaseId3Info` (حسب تحليل المصدر).
- لا تخترع شاشة «قيد التشغيل: العنوان» للبلوتوث؛ اعرض «موسيقى البلوتوث» وأزرار تحكم فقط.

### 7.3 الراديو ✅ (MCU النطاق 1، والأمر في النطاق 4)
- القراءة: `obtainInfo(1,1,{"all":0})` ← الغلاف `{"class":"radio","result":"{...}","status":"ok|off"}`. **`status="off"` ⇒ الراديو لا يعمل** (ولا تفترض مفاتيح).
- مفاتيح مرصودة (تعمل والراديو شغّال): `freq`/`getfreq` (عدد صحيح بوحدة 10 كيلوهرتز: **10510 = 105.10 MHz**)، `RADIO_AREA`، `RADIO_NAME`، `RADIO_PLAYSTATE`، `RADIO_SREACH_STATE`، `RADIO_TEXT`، `AF`، `EON`، `HAVESIG`، `PTY`، `TP`، `TA_MODE`، `st`، `stind`، `scan`، `aps`، `loc`.
- **ضبط التردد ✅:** `sendInfo(1,1,{"freq":10520})` ← بعد ~2.5 ثانية قُرئ `10520`؛ واستُعيد الأصل بنجاح. خطوة FM = 10 (0.1 MHz). **للـ AM لم يُختبر** ⚪ (الخطوة 9 وفق التحليل؛ والرمز: `(band<<14)|freq` عند الحاجة).
- **البحث ✅:** `sendInfo(4,1,{"RADIO_SREACH_R":0})` على **النطاق 4 (لا 1)** ← انتقل التردد من 10510 إلى 10550 (محطة تالية واحدة)، ثم أعدنا الأصل بكتابة `freq`. الكتابة **0 فقط**، ولا حاجة لإعادة قيمة أخرى للمفتاح. `RADIO_SREACH_L` للاتجاه المعاكس ⚪ لم يُختبر.
- **أسئلة لم تُحسم ⚪:** هل يستمر البحث تلقائياً أم يتوقف عند أول محطة (المرصود: توقف عند محطة واحدة)؛ هل `scan` يختلف عن `RADIO_SREACH_R` (اسمان مختلفان، لم تُجرَّب قيم `scan`)؛ كيف يُوقف بحث جارٍ؛ دلالة `RADIO_SREACH_STATE` أثناء البحث. **لا تبنِ على هذه الأربعة دون اختبار.**
- معرفة أن الراديو يعمل: `status != "off"`، أو المصدر `getSourceId==0`/`MCU_SOURCE`.
- الراديو لا يعمل من تلقاء نفسه؛ شغّله من الواجهة الأصلية أولاً ثم اقرأ.

### 7.4 المكالمات
**مؤكد ✅ (مكالمات صادرة، ثلاث مرات متطابقة):**
| لحظة | `notifyBTPhoneState` / `btPhoneState` | Logic |
|---|---|---|
| بدء المكالمة | `0` ثم `2` (زوج) | `receiverFoucsStateChanged -2`، `onThirdSourceChanged 13` |
| بعد نحو ثانيتين | `0` ثم `2` (زوج ثانٍ) | — |
| إنهاء المكالمة | `7` ثم `3` | `receiverFoucsStateChanged 1`، `onThirdSourceChanged 4096` |
- القاعدة: **اعتمد القيمة الثانية في كل زوج**؛ فترة المكالمة = من أول `(0,2)` إلى `(7,3)`.
- الخاصية `sys.btcall`: غير معرّفة، ثم `true` أثناء المكالمة، ثم `false` بعدها ✅ (مؤكّد في اختبار قيادة). واستخدمها بالإضافة إلى الأحداث كعلم «مكالمة جارية».
**غير مؤكد/لم يُجرَّب ⚪:** المكالمات **الواردة**؛ التمييز بين **رنين** و**رد** (التسلسل ذاته في الحالتين)؛ التقاط `sys.btcall` وقراءة الوسيط `6` **أثناء** المكالمة (أُخذتا بعد انتهائها).
**غير متاح ⛔:** رد/رفض/إنهاء/طلب رقم برمجياً (لا واجهة تحكم بالمكالمات؛ الواجهة الخارجية غير موجودة)، **دفتر الهاتف وسجل المكالمات**: الواجهة الأصلية تعرضهما لكن `content://com.car.phone_data/contacts` و`call_log` تعيدان `null`، و`contacts_favorite` و`btcontacts` صفوفاً فارغة (حتى بعد `force_contactes`/`force_calllog`).
> **توجيه إلزامي:** **لا تبنِ واجهة مكالمات بديلة** اعتماداً على تسلسل `btPhoneState` الحالي؛ المكالمات الواردة لم تُختبر وحالتا الرنين والرد لم تُحسما. أبقِ **واجهة الهاتف الأصلية** (`android.bluetooth_btdial`) هي واجهة الاتصال والدفتر والسجل. يكفي اللانشر أن يُظهر مؤشراً «مكالمة جارية» ويتيح العودة إلى شاشة المكالمة الأصلية. ولا تفترض أن رمز الزر الأخضر/الأحمر على المقود يتيح لك تنفيذ الرد أو الإنهاء.
- **تحذير تقني:** شاشة المكالمة الأصلية **تغطي** نوافذ التطبيق العائمة؛ لا تعتمد على لوحة عائمة أثناء المكالمة.

## 8. فتح التطبيقات الأصلية (احتياط ووجهات)
الأنشطة التالية **مرصودة ومُصدَّرة على هذه الشاشة** (من تحليل manifest الحقيقي للتطبيقات المثبّتة)، لكن **استدعاءها من تطبيق عادي ⚪ لم يُختبر** (كان المصنع يفتحها بنفسه، وCarCheck لم يشغّل أياً منها). اسحبها بـ `startActivity` مع `FLAG_ACTIVITY_NEW_TASK` عبر الـ **action** أو المكوّن الصريح، وأظهر «غير متاح» إن فشل `resolveActivity`.
| الوجهة | الحزمة | النشاط / الـ action | ملاحظات |
|---|---|---|---|
| الفيديو (USB) | `com.zhonghong.yzvideo` (v20240105.01) | `com.zhonghong.yzvideo.view.MainActivity` (`MAIN`/`VIEW`/action `com.zhonghong.video_activity`) | الخدمة بلا Binder؛ لا تحكم من الخارج |
| الهاتف / الاتصال | `com.zhonghong.bluetooth` (v202401051453) | `com.zhonghong.bluetooth.MainActivity` + action `android.bluetooth_btdial`؛ الإعدادات `android.bluetooth_btsettings` | هذه هي واجهة الاتصال والدفتر والسجل |
| موسيقى البلوتوث | `com.zhonghong.bluetooth` | `MusicActivity` + action `android.bluetooth_btmusic` | شاشة المصنع للموسيقى |
| الراديو | `com.zh.yzradio` (v202211090303) | `com.zh.yzradio.MainActivity` (`MAIN`/`VIEW`) | شغّله ثم اقرأ MCU |
| موسيقى USB (قائمة وتشغيل) | `com.zhonghong.yzmusic` (v202303211539) | `com.zhonghong.yzmusic.view.MainActivity` (`MAIN`/`VIEW`/`com.zhonghong.usb_music_activity`/`com.zhonghong.usb_music_list`، القائمة مقتطعة في السجل) | مُصدَّر صراحة |
| AUX | `com.zh.auxin` (v202110211840) | `com.zh.auxin.MainActivity` | |
| الصور | `com.zhonghong.yzpicture` (v202206021631) | `com.zhonghong.yzpicture.view.MainActivity` (`MAIN`/`VIEW`) | مُصدَّر صراحة |
| الإعدادات | `com.zh.settings` (v202401051446) | `com.zh.settings.MainActivity` (action `com.zhonghong.action.set`)؛ المعادل: `com.zh.settings.EqActivity` (`com.zhonghong.action.eq`) | |
| إعدادات السيارة (الوسادة الهوائية، TPMS…) | `com.zhonghong.carsetting` (v202401171303) | `com.zhonghong.carsetting.MainActivity` | **اختصار إلزامي للوسادة الهوائية** |
| لانشر المصنع | `com.zhonghong.launcher` (v202401051430) | `…activity.LauncherActivity` (`MAIN`)؛ `…activity.MediaActivity` (`com.zhonghong.launcher.MEDIA_ACTION`)؛ `…activity.NaviActivity` (`com.zhonghong.launcher.NAVI_ACTION`) | احتياطي |
| إدارة الملفات / المتصفح | `com.estrongs.android.pop` (ES File Explorer)، `com.xbrowser.play` (X Browser) | — | طريق تثبيت التطبيقات من الفلاشة |
| الملاحة | `com.polstar.polnav6` (Target)، `org.rajman.neshan.traffic.tehran.navigator` (نشان)، Google Maps إن وُجدت | — | `STREAM_NAVI=10` و`sys.stream.duckvalue` مفيدان؛ ⚪ لم يُختبر مزج الصوت الفعلي |
تطبيق **CarLife غير مثبّت** (المعرّف 12 موجود في الثوابت فقط) — لا تفتحه. تطبيق المحاكاة `net.easyconn` مثبّت (EasyConnected).
**ملاحظة صوتية:** التطبيقات الأصلية تملك الصوت؛ اللانشر لا يشغّل وسائط بنفسه، يتحكم بما هو قائم أو يفتح التطبيق الأصلي.

## 9. ما هو غير متاح أو لا يُبنى عليه (قائمة قاطعة)
| البند | الحالة | البديل |
|---|---|---|
| اسم الأغنية في البلوتوث | ⛔ لم يُعثر على مصدر (مع مسارات غير مختبرة: MediaSession وغيره) | اعرض «موسيقى البلوتوث» فقط |
| دفتر الهاتف / سجل المكالمات | ⛔ `null`/فارغ من التطبيق الخارجي | افتح الواجهة الأصلية |
| رد/إنهاء/اتصال برمجي | ⛔ | الواجهة الأصلية |
| التمييز بين رنين/رد، المكالمات الواردة | ⚪ | لا تبنِ واجهة مكالمات |
| `zhbt_service`، `BtMusicService`، `IRadioAidlInterface`، خدمة الفيديو | ⛔ لا Binder | — |
| الكبوت | ⛔ لا إشارة | تُسقط الميزة |
| حزام الراكب، المساحات، النوافذ، الوسادة الهوائية، `KeyPositionStatus` | ⛔/قرار منتج | لا تُعرض (اختصار لإعدادات السيارة للوسادة) |
| جهاز مقبس الولاعة | ⛔ لا إشارات (لا يتفاعل مع الشاشة) | — |
| أزرار مثبّت السرعة | ⛔ تتصل بحاسوب المحرك | — |
| `navi_mix_value` | ⛔ غير موجود | — |
| أزرار تشغيل/إيقاف وأمر صوتي على المقود | ⚪ لم تُرصد | — |
| MediaSession، `AudioManager` للتالي/السابق على الهاتف، TTS العربي، فتح الأنشطة الأصلية، إعادة الإقلاع القصير | ⚪ لم تُختبر | اختبرها قبل الاعتماد |

## 10. دورة الحياة والصلابة
### 10.1 ما قيس
- **بعد إطفاء طويل (نحو 18 ساعة): أعاد النظام التشغيل بالكامل** (عدّاد الوقت أُعيد من الصفر؛ لا تبقى العملية). وفي ساعات الاختبار الطويلة أثناء تشغيل الشاشة بقيت العملية حيّة عبر عدة دورات ACC (≈42 دقيقة).
- **لم يُقَس** الإطفاء القصير (5–10 دقائق): قد ينام النظام بدل إعادة التشغيل ⚪. لا تفترض أيهما.
### 10.2 المطلوب من التطبيق (يتحمل الاحتمالين)
1. **كونه التطبيق الرئيسي (HOME)** كي يبدأ تلقائياً مع كل إقلاع (الأسهل والمضمون)؛ إن أردت بدءاً إضافياً فاستقبل `BOOT_COMPLETED` ⚪ (لم يُختبر ولم يُعلن في CarCheck).
2. **خدمة أمامية** (`startForeground`) تحمل الاتصالات، لتقليل احتمال قتل العملية (⚪ لم يثبت أثرها).
3. **إعادة الاتصال:** راقب `onServiceDisconnected` و`binder.isBinderAlive()`؛ أعد `bindService` لـ CAN (✅ ثبتت إعادة الربط)، وأعد `getService` لـ Logic وMCU (⚪ لم يُجرَّب موتها)، وأعد تسجيل كل المستمعات (CAN، Logic نطاق 1 و2، الوسيط، USB، مستمع MCU للنطاق 4).
4. **استعادة الحالة:** بعد إعادة الإقلاع أو قتل العملية، اقرأ فوراً الحالة الراهنة: `getValue` من Logic، قراءة MCU الشاملة (النطاقات 1..3)، `getElementDataInfo` للوحدات 1..4، `getSourceId`، `isPlaying` من USB، ثم ارسم الواجهة؛ لا تنتظر أول حدث.
5. **سجل استرجاع قبل أي كتابة مؤقتة** (قيمة أصلية على القرص): إن مات التطبيق بين الكتابة والاسترجاع فاسترجع عند الإقلاع التالي.
6. لا تفترض وجود الوقت الصحيح عند الإقلاع (أُرسل `TIME_SET` أثناء الجلسة): لا تعتمد على الساعة قبل وصول `TIME_SET`.

## 11. توصيات معمارية موجزة
- **وحدات مستقلة:** `CanSource`، `LogicSource`، `McuSource`، `StateBroker`، `UsbMusic`، `BtControl`، `Radio`، `WheelKeys`، `Settings`، مع واجهة موحّدة تُرجع `Confirmed(value)` أو `Unavailable(reason)`.
- **مصدر الحقيقة** لكل معلومة من جدول القسم 3؛ لا تخلط مصدرين متعارضين.
- **تجاهل نبضات معروفة:** `KeyPositionStatus`، مفاتيح الضباب والطوارئ كنبضات، وأي إشارة يومض أو تعدّاد.
- **عرض بلا افتراض:** القيمة غير المقروءة → «—».
- **الاختبار:** كل مصدر يُختبر بمحاكاة (CAN حيّ، Logic، MCU) قبل ربط الواجهة.

## 12. سجل التحقق وما صُحِّح عن المراجعات السابقة

### 12.1 كيف تحقّقنا
| الجولة | التاريخ | الأداة | ما غطّته |
|---|---|---|---|
| قيادة وجمع أولي | 27–31 تشرين الأول 2026 | CarCheck 1.1 | CAN، Logic، MCU قراءة، الوسيط، USB، الأضواء والأبواب والغيار والعداد |
| الفحص الميداني الأول | 15 تشرين الثاني 2026 | CarCheck 2.1 | اكتشاف مسارات المقود، المصافحة، الإطفاء الطويل |
| الفحص الميداني الشامل | 17 تشرين الثاني 2026 | CarCheck 2.3 | الكتابات المتراجعة، الراديو، المقود (8 أزرار)، التعشيق اليدوي، القفل، المحرك، المكالمات، الإطارات |
كل بند ✅ في هذه الوثيقة له دليل في تقرير آلي (`carcheck2_report_latest.txt/.json`) وسجل الجلسة (`carcheck2_log_latest.txt`).

### 12.2 تصحيحات على ما كان مكتوباً سابقاً (التي يجب أن تعتمدها الأداة)
| ما كان يُقال | الصحيح الآن |
|---|---|
| «لا تفترض أن بث/أحداث Android القياسية تُولَّد لأزرار المقود» | **تُولَّد**: `MEDIA_BUTTON` (87/88) يصل للتالي/السابق كبث وكـ KeyEvent؛ وكل الأزرار الثمانية تصل عبر مستمع MCU للنطاق 4 |
| `Start_Stop_Green_LED_Output_Status` = «الإشعال مضاء» | = **المحرك شغّال** (0 والإشعال ON بلا محرك) — ثبت في دورتين |
| الكبوت «غير مجرَّب» | **غير موصول** (لا تغيّر عند الفتح والإغلاق) |
| القفل المركزي: «نبضات فقط، المعنى غير معروف» | `FLH_Actuator_Switch_Status` = **1 مقفول / 0 مفتوح** (ثابتة)؛ نبضة `Door_Lock_Output__Status`: **2 قفل، 1 فتح** |
| التعشيق اليدوي: «13 = يدوي، 2–4 أرقام» | 13 = دخول؛ **1..6 = رقم الغيار**؛ الخروج `n→12` مباشرة |
| شرط ضغط الإطارات «أن تتغير القراءة بعد التشغيل» | **أُلغي**: القراءة صحيحة منذ التشغيل بشرط cfg/loc/err (طابقت الشاشة الأصلية) |
| قراءة MCU: «JSON مباشر» | **غلاف** `{class,result,status}` ويجب فكّ `result` |
| كتابة MCU: «غير مؤكدة» | **مؤكدة** لكل مفاتيح 6.1 (عدد صحيح، حتى للمنطقية) |
| `zhbt_service` «قد تظهر مع مكالمة» | لم تظهر طوال 33 دقيقة مع اتصال ومكالمات: ⛔ |
| الراديو «لم تُلتقط مفاتيحه» | ✅ التُقطت: وحدة 10 كيلوهرتز، البحث على النطاق 4 |
| دفتر الهاتف «يعيد null» | يؤكَّد: لا قراءة، حتى بعد `force_contactes` |
| «اسم الأغنية غير ممكن» | **ليس جازماً**: لم يُعثر على مصدر في المسارات المُختبرة؛ MediaSession لم يكتمل (خطأ في الأداة) |
| العملية «تبقى حيّة عبر ACC off» | بقيت عبر دورات قصيرة ضمن الجلسة؛ **بعد 18 ساعة أعاد النظام التشغيل** |
| (اختبار MediaSession «لا يعمل») | **باطل**: لم تُنشأ الجلسة أصلاً (خطأ في الأداة) |

### 12.3 فحص ذاتي مقترح عند أول تشغيل
1. اربط CAN واقرأ الوحدات 1..4؛ تحقق من وجود الإطارات 564 و577 و1218.
2. استدعِ `getService("_logic_service")` و`getService("zhonghong.mcu")` واقرأ `getValue("getSourceId")` وقراءة MCU النطاق 2 (مع فك الغلاف).
3. اربط `SystemStateService` و`UsbMusicService` وسجّل المستمعات.
4. اكتب إلى كل ميزة غير مؤكدة (⚪) مرة واحدة مع التراجع وسجّل النتيجة؛ عطّل كل ميزة تفشل وأخبر المستخدم في «حالة النظام».

## 13. خلاصة حالة كل ميزة (للتصنيف في الكود)
- **Confirmed (نفّذ):** قراءة CAN كلها المذكورة في 4؛ أزرار المقود الثمانية؛ كتابة الصوت/النغمات/السطوع؛ امتلاك/تحرير مصدر الصوت 15؛ موسيقى USB (قراءة/تحكم/مستمع)؛ التحكم بموسيقى الهاتف عبر `MEDIA_BUTTON`؛ الراديو (قراءة/ضبط/بحث FM)؛ بداية/نهاية المكالمة؛ الصفارة، إطفاء الشاشة، النافذة العائمة (بشروطها).
- **Not tested (لا تفترض):** التالي/السابق عبر `AudioManager` للهاتف؛ `MediaSession`؛ مكالمة واردة؛ الرنين مقابل الرد؛ ضبط AM؛ `RADIO_SREACH_L`؛ بدء النظام عند الإقلاع عبر `BOOT_COMPLETED`؛ TTS العربي؛ فتح الأنشطة الأصلية؛ الإطفاء القصير؛ أثر الخدمة الأمامية على بقاء العملية؛ أعمدة مزوّد المكتبة؛ ترتيب معاملات `onId3`.
- **Not available (لا تنفّذ):** اسم الأغنية (حتى الآن)، دفتر الهاتف/السجل، التحكم البرمجي بالمكالمات، `zhbt_service` وأخواتها، الكبوت، الوسادة الهوائية/حزام الراكب/المساحات/النوافذ، جهاز مقبس الولاعة، مثبّت السرعة، `navi_mix_value`.


## الملحق A — خريطة إشارات CAN الكاملة (159 إشارة، مستخرجة من مفكّك المصنع)

Format: `Signal  byte N  bit B  len L` — `N` is the data-byte index (add 3 for the array index), `B` the start bit inside the byte, `L` the bit length, little-endian across bytes. Frames: CarStatus = 564 and 577, CarSet = 963, 800, 722, 1219, 1218, TPMS = 1042 and 1043, AmbientTemp = 695. Semantics that are confirmed are listed in section 3.1; everything else is the raw signal name from the factory decoder.

```
## CarStatusInfo
  -- frame 564
   LH_Indicator_Switch_Status                   byte0  bit0  len1
   RH_Indicator_Switch_Status                   byte0  bit1  len1
   Position_Lamp_Switch_Status                  byte0  bit2  len1
   Low_Beam_Switch_Status                       byte0  bit3  len1
   High_Beam_Lamp_Switch_Status                 byte0  bit4  len1
   Front_Fog_Lamp_Switch_Status                 byte0  bit5  len1
   Rear_Fog_Lamp_Switch_Status                  byte0  bit6  len1
   Horn_Switch_Status                           byte0  bit7  len1
   Front_LH_Door_Switch_Status                  byte1  bit0  len1
   Front_RH_Door_Switch_Status                  byte1  bit1  len1
   Rear_LH_Door_Switch_Status                   byte1  bit2  len1
   Rear_RH_Door_Switch_Status                   byte1  bit3  len1
   Trunk_Lid_Switch_Status                      byte1  bit4  len1
   Bonnet_Switch_Status                         byte1  bit5  len1
   Wash_Pump_Switch_Status                      byte2  bit0  len1
   Wiper_INT_Switch_Status                      byte2  bit1  len1
   Wiper_Low_Speed_Switch_Status                byte2  bit2  len1
   Wiper_High_Speed_Switch_Status               byte2  bit3  len1
   Wiper_Auto_Switch_Status                     byte2  bit4  len1
   Rear_Wiper_Switch_Status                     byte2  bit5  len1
   Rear_Wash_Pump_Switch_Status                 byte2  bit6  len1
   Front_Wiper_Return_Switch_Status             byte2  bit7  len1
   Start_Switch_Status                          byte3  bit0  len2
   AC_Switch_Status                             byte3  bit2  len1
   Screen_Heater_Switch_Status                  byte4  bit0  len1
   Brake_Pedal_Switch_Status                    byte4  bit1  len1
   Hand_Brake_Switch_Status                     byte4  bit2  len1
   Reverse_Gear_Switch_Status                   byte4  bit3  len1
   Driver_Seat_Belt_Switch_Status               byte4  bit4  len1
   Passanger_Seat_Belt_Switch_Status            byte4  bit5  len1
   Passanger_Load_Cell_Switch_Status            byte4  bit6  len1
   Remote_Status                                byte5  bit0  len2
   Global_Lock_Unlock_Status                    byte5  bit2  len2
   FLH_Actuator_Switch_Status                   byte5  bit4  len1
   FRH_Actuator_Switch_Status                   byte5  bit5  len1
   Master_Lock_Switch_Status                    byte5  bit6  len1
   Anti_theft_Status                            byte5  bit7  len1
   LH_Window_Switch_Status                      byte6  bit0  len2
   RH_Window_Switch_Status                      byte6  bit2  len2
   Hazard_Switch_Status                         byte7  bit0  len1
   Trunk_Lid_Command_Switch_Status              byte7  bit1  len1
   Indicator_Lamps_Command                      byte7  bit2  len2
   Shock_Sensor_Command                         byte7  bit4  len1
   Resons_For_Lock_change_status                byte7  bit5  len2
  -- frame 577
   PowerDistributionStatus                      byte0  bit0  len2
   PKE_RKE_UnlockSignal                         byte0  bit2  len2
   PKE_RKE_LockSignal                           byte0  bit4  len2
   PKE_RKE_LuggageUnlockSignal                  byte0  bit6  len2
   BrakePedalStatus                             byte1  bit0  len2
   RemoteWindowUpSignal                         byte1  bit2  len1
   RemoteWindowDownSignal                       byte1  bit3  len1
   SearchCarSignal                              byte1  bit4  len1
   KeyInCarAlarmSignal                          byte1  bit5  len1
   KeyBatteryStatus                             byte1  bit6  len1
   RemoteAlarmCommand                           byte2  bit0  len4
   KeyPositionStatus                            byte2  bit4  len3
   Key_Position_Light_Command                   byte3  bit0  len3
   UnlockModeTransitionSignal                   byte3  bit3  len1
   UnallowStartupSignal                         byte3  bit4  len4
   PERequestButtonSignal                        byte4  bit0  len2
   Anti_theft_status_indication                 byte4  bit2  len2
   PEPS_Fail_Status                             byte4  bit4  len1
   PEPS_Anti_theft_Command                      byte4  bit5  len1
   IGSwitchSteerlockStatus                      byte4  bit6  len2
   IGSwitchSteerlockFaultBit                    byte5  bit0  len1
   ESCLLock_UnlockFailIndication                byte5  bit1  len2
   PEPS_AlarmStatus                             byte5  bit3  len2
   PEPS_ICMAlarm                                byte6  bit0  len4
   PEPS_ICMInd                                  byte6  bit4  len4
   ACCRelaySt                                   byte7  bit0  len1
   IG1RelaySt                                   byte7  bit1  len1
   IG2RelaySt                                   byte7  bit2  len1
   StartRelaySt                                 byte7  bit3  len1
## CarSetInfo
  -- frame 963
   Left_Indicator_Lamp_Status                   byte0  bit0  len2
   Right_Indicator_Lamp_Status                  byte0  bit2  len2
   Position_Lamp_Status                         byte0  bit4  len2
   Low_Beam_Status                              byte0  bit6  len2
   High_Beam_Status                             byte1  bit0  len2
   Front_Fog_Lamp_Status                        byte1  bit2  len2
   Rear_Fog_Lamp_Status                         byte1  bit4  len2
   Daylight_Status                              byte1  bit6  len2
   Roof_Lamp_Status                             byte2  bit0  len2
   Brake_Lamp_Status                            byte2  bit2  len2
   Reversing_Lamp_Status                        byte2  bit4  len2
   Left_Corner_Lamp_Status                      byte2  bit6  len2
   Right_Corner_Lamp_Status                     byte3  bit0  len2
   Vehicle_Type                                 byte3  bit2  len4
   Front_Wiper_Output_Status                    byte4  bit0  len3
   Rear_Wiper_Output_Status                     byte4  bit3  len2
   Wash_Output_Status                           byte4  bit5  len2
   Horn_Relay__Status                           byte5  bit0  len2
   Screen_Heater_Relay__Status                  byte5  bit2  len2
   Isolator_Relay__Status                       byte5  bit4  len2
   Veco_Relay__Status                           byte5  bit6  len2
   Door_Lock_Output__Status                     byte6  bit0  len2
   Trunk_Output__Status                         byte6  bit2  len2
   Buzzer_Output__Status                        byte6  bit4  len2
   Reaview_Mirror_Output__Status                byte6  bit6  len2
   Hazard_LED_Output_Status                     byte7  bit1  len1
   Master_Lock_LED_Output_Status                byte7  bit2  len1
   Child_Lock_LED_Indicator_Output_Status       byte7  bit3  len1
   Anti_theft_Indicator_Output_Status           byte1  bit4  len1
   Start_Stop_Amber_LED_Output_Status           byte1  bit5  len1
   Start_Stop_Green_LED_Output_Status           byte1  bit6  len1
  -- frame 800
   ODO_calculated_By_BCM                        byte0  bit0  len16
  -- frame 722
   Checksum_of_message_Airbag_1                 byte0  bit0  len8
   The_crash_intensity_describes_whether_there_is_a_crash byte1  bit0  len3
   Driver_seatbelt_lock_recognition             byte2  bit0  len2
   Passenger_seatbelt_lock_recognition          byte2  bit2  len2
   Airbag_counter_for_live_check                byte4  bit4  len4
   Error_flag_of_the_airbag_ECU                 byte5  bit1  len1
   Passenger_airbag_cut_off_status              byte5  bit2  len1
  -- frame 1219
   ODO_calculated_By_ICM                        byte0  bit0  len16
  -- frame 1218
   Torque_Reserve_Request                       byte0  bit0  len8
   Transmission_EOL_Status                      byte1  bit0  len8
   Fuel_Cut_Off_Assist_Flag                     byte1  bit1  len1
   Shifter_Lever_Signals                        byte1  bit2  len4
   Winter_Mode_Status                           byte1  bit6  len1
   Transmission_Warning_Lamp                    byte2  bit0  len1
   OBD_Warning_Flag_Request                     byte2  bit1  len1
   Clutch_Temperature_Warning                   byte2  bit2  len1
   Transmision_Temperature_Warning              byte2  bit3  len1
   Overal_Ratio                                 byte3  bit0  len16
   Vehicle_Speed                                byte5  bit0  len8
## TpmsInfo
  -- frame 1042
   FLTyrePressureValue                          byte0  bit0  len8
   FRTyrePressureValue                          byte1  bit0  len8
   RLTyrePressureValue                          byte2  bit0  len8
   RRTyrePressureValue                          byte3  bit0  len8
   FLTyreTemperatureValue                       byte4  bit0  len8
   FRTyreTemperatureValue                       byte5  bit0  len8
   RLtyreTemperatureValue                       byte6  bit0  len8
   RRTyreTemperatureValue                       byte7  bit0  len8
  -- frame 1043
   FLtyrePressureStatus                         byte0  bit0  len3
   FLtyreTemperatureStauts                      byte0  bit3  len3
   FLTPMSError                                  byte0  bit6  len1
   FLAirLeakError                               byte0  bit7  len1
   FRTyrePressureStatus                         byte1  bit0  len3
   FRTyreTemperatureStauts                      byte1  bit3  len3
   FRTPMSError                                  byte1  bit6  len1
   FRAirLeakError                               byte1  bit7  len1
   RLTyrePressureStatus                         byte2  bit0  len3
   RLtyreTemperatureStauts                      byte2  bit3  len3
   RLTPMSError                                  byte2  bit6  len1
   RLAirLeakError                               byte2  bit7  len1
   RRtyrePressureStatus                         byte3  bit0  len3
   RRTyreTemperatureStauts                      byte3  bit3  len3
   RRTPMSError                                  byte3  bit6  len1
   RRAirLeakError                               byte3  bit7  len1
   FLTyreSelfLocalizationStatus                 byte4  bit0  len2
   FRTyreSelfLocalizationStatus                 byte4  bit2  len2
   RLTyreSelfLocalizationStatus                 byte4  bit4  len2
   RRTyreSelfLocalizationStatus                 byte4  bit6  len2
   PEPS_TPMSSystemConfiguration                 byte5  bit0  len2
   FLSensorLowBattery                           byte5  bit2  len1
   FRSensorLowBattery                           byte5  bit3  len1
   RLSensorLowBattery                           byte5  bit4  len1
   RRSensorLowBattery                           byte5  bit5  len1
   is413CanValid                                byte8  bit0  len8
## AmbientTempInfo
  -- frame 695
   AmbientTemp                                  byte0  bit0  len8
```

## الملحق B — مفاتيح MCU الفعلية (من قراءة الشاشة، 17/11/2026)
القراءة: `obtainInfo(domain,1,{"all":0})` ثم فك الحقل `result`. **n** = عدد، **b** = منطقي، **s** = نص. الحالة: **R** للقراءة فقط؛ **W✅** كتابة مؤكدة (عدد صحيح)؛ **W⚪** لم تُجرَّب ولا تكتبها؛ **✗** ممنوع.

### النطاق 1 — الراديو (`status="off"` إن لم يعمل)
| المفتاح | النوع | مثال | الحالة |
|---|---|---|---|
| `freq` / `getfreq` | n | 10510 (= 105.10 MHz) | `freq`: **W✅** (`{"freq":N}` على النطاق 1)؛ `getfreq`: R |
| `RADIO_AREA` | n | 0 | R |
| `RADIO_NAME` | s | — | R |
| `RADIO_PLAYSTATE` | n | 1 | R |
| `RADIO_SREACH_STATE` | b | false | R (دلالته أثناء البحث ⚪) |
| `RADIO_TEXT` | s | — | R |
| `AF`، `PTY`، `scan` | n | 2، 127، 0 | R |
| `EON`، `HAVESIG`، `TA_MODE`، `TP`، `aps`، `loc`، `st`، `stind` | b | true، false… | R |
**أمر البحث** يُكتب على النطاق **4**: `{"RADIO_SREACH_R":0}` (التالي ✅) أو `{"RADIO_SREACH_L":0}` (⚪).

### النطاق 2 — الصوت والإعدادات
| المفتاح | النوع | مثال | الحالة |
|---|---|---|---|
| `SYS_VOL` | n | 7 | **W✅** |
| `SYS_MUTE` | b | false | **W✅** (تُكتب 0/1) |
| `SYS_LOUD` | b | false | **W✅** (0/1) |
| `SYS_BEEP` | b | true | **W✅** (0/1) |
| `SYS_BEEPVOL` | n | 2 | **W✅** |
| `SYS_GPSVOL` | n | 10 | **W✅** |
| `SYS_TTSVOL` | n | 0 | **W✅** |
| `SYS_BTVOL` | n | 12 | **W✅** |
| `bass`، `SYS_MID`، `treb` | n | 10، 7، 7 | **W✅** |
| `audiobal`، `audiofade` | n | 7، 7 | **W✅** |
| `SYS_USER_BASS/MID/TREB` | n | 7 | R |
| `SYS_AUDIOMODE` | n | 5 | R (قراءة فقط) |
| `backlight` | n | 80 | R (W⚪ لا تكتب) |
| `setautobrighton` | b | true | R (W⚪) |
| `TFT1` | b | true | R (W⚪) |
| `carspeed_volume` | n | 0 | R (W⚪) |
| `defvol` | n | 25 | R |
| `AM_LIMITER`، `FM_LIMITER` | n | 10، 9 | R |
| `SYS_ARMSAVE1..3`، `SYS_FLAG`، `SYS_SYSFLAG2`، `SYS_TIME12H` | n/b | 13/0/0، 128، 6، false | R ✗ للكتابة |
| `SYS_YEAR/MONTH/DAY/HOUR/MINUTE/SECOND` | n | 56 (=2026−1970)، 11، 17، 4، 55، 9 (الساعة تبدو بتوقيت UTC: 04:55 مقابل 08:25 محلياً) | R ✗ |
| `canver`، `mcuver`، `mcu103ver`، `mcuverinside` | s | سلاسل بايتات | R |
| `VIN_DATA`، `TUID_DATA`، `PART_NUM_DATA`، `PRODUCT_ID_DATA` | s | — | **✗ لا تقرأ ولا تسجّل ولا ترسل** (معرّفات الجهاز/السيارة) |

### النطاق 3 — حالة النظام (قراءة فقط)
`ACC_STATE`(b)، `BACK_SIGNAL`(b)، `BPOWER_ON`(b)، `CAR_RUN`(b؛ **يبقى true مع الكهرباء ON والمحرك مطفأ**: لا يدل على المحرك)، `ILL_STATE`(b)، `MCU_SOURCE`(n؛ قراءات: 15 في الفحص الآلي، 13 أثناء موسيقى الهاتف؛ دلالتها الدقيقة غير محسومة)، `MCU_STATE`(n)، `NEED_SHOWDIALOG`(n)، `POWER_STATE`(b)، `RADAR_BEEP`(n)، `RESERVED_BLOCK`(s)، `SOURCE_VAILFLAG`(n).

### النطاق 4 — الأوامر وأزرار المقود
- الكتابة المسموحة المُختبرة: `{"RADIO_SREACH_R":0}`.
- مستمع الأزرار: انظر 5.3.
- **ممنوع** إرسال أي شيء آخر (`REQ_*`، `power_key`، `reset_key`، `update_state`…).

## الملحق C — الأحداث والبثوث المرصودة فعلاً
**Logic** (`ILogicCallback.onEventChanged(event,value,extra)`):
| الحدث | القيم المرصودة (value, extra) |
|---|---|
| `onAccStateChanged` | (true\|false, null) |
| `onBackStateChanged` | (true\|false, null) |
| `onSourceChanged` | القيمة الأولى = **المصدر الجديد** والثانية = **السابق** (استُنتج من إدخال/سحب الفلاشة: `(1,4099)` عند الإدخال و`(4099,1)` عند السحب). المرصودة: (0,3)، (0,4099)، (1,0)، (1,4099)، (2,1)، (2,4099)، (3,0)، (3,2)، (3,4097)، (3,4099)، (15,3)، (4099,0)، (4099,1)، (4099,3) |
| `onFoucsStateChanged` | (1,0)، (1,1)، (1,2)، (1,3)، (1,15)، (1,4099) |
| `receiverFoucsStateChanged` | (-2,3)، (-2,4099) عند المكالمة؛ (1,3)، (1,4099) عند انتهائها |
| `onThirdSourceChanged` | (13,3)، (13,4099) بداية مكالمة؛ (4096,3)، (4096,4099) نهايتها |
| `onMediaButtonPressed` | (87,3)، (88,3)، (87,15)، (88,15)، (87,4099)، (88,4099)، (113,0)، (114,0) |
**الوسيط:** `back` 0/1، `acc` 0/1، `volume` 7/8/9، `btPhoneState` 0/2/3/7.
**بثوث `Intent`:** `android.intent.action.MEDIA_BUTTON` (ضغط/تحرير)، `android.media.VOLUME_CHANGED_ACTION`، `android.media.MASTER_MUTE_CHANGED_ACTION`، `net.easyconn.bt.connected`، `net.easyconn.mirror.out`، `net.easyconn.link.out`، `android.intent.action.MEDIA_MOUNTED/UNMOUNTED/EJECT`، `android.hardware.usb.action.USB_DEVICE_ATTACHED/DETACHED`، `android.intent.action.TIME_SET`، `android.net.conn.CONNECTIVITY_CHANGE`، `android.net.wifi.WIFI_STATE_CHANGED`. **أحداث نظام المصنع التي يمكن إرسالها:** `com.zhonghong.android.key` (`data=4608` صفارة)، `com.zhonghong.logic.close_screen` (إطفاء)، `net.easyconn.a2dp.acquire` (حزمة `com.zhonghong.bluetooth`)، `net.easyconn.bt.checkstatus` و`net.easyconn.connect.checkstatus` و`net.easyconn.link.checkstatus` (استعلام الحالة، تردّ ببث).
**لا ترسل:** `com.zhonghong.bluetooth.call_last_number` (يعيد طلب آخر رقم)، `action.radio.RDS_TRAFFIC`، أي بث غير مذكور أعلاه.

## الملحق D — الإعدادات والخصائص (قراءة 17/11/2026)
| البند | القيمة | الدلالة |
|---|---|---|
| `Settings.System back_state` | false | الرجوع |
| `Settings.System bt_connected` | true | اتصال البلوتوث |
| `Settings.System key_bluetooth_state` / `key_signal_state` / `key_battery_state` | 2 / 5 / 3 | حالة البلوتوث والإشارة والبطارية (دلالتها ⚪) |
| `Settings.System screen_brightness` | 230 | قابلة للكتابة ✅ |
| `Settings.System screen_brightness_mode`، `navi_mix_value` | غير موجودة | — |
| `Settings.System system_state_aux`، `time_12_24` | 0، 24 | — |
| خصائص: `sys.btcall`، `sys.innavi`، `sys.stream.duckvalue` | غير معرّفة خارج المكالمة | `sys.btcall`=`true` أثناء المكالمة |
| `sys.carlifevr` | false | — |
| `zh.navi.pidlist` | قائمة PIDs لتطبيقات الملاحة | — |
| `persist.sys.default.launcher` | `com.zhonghong.launcher/…LauncherActivity` | لانشر المصنع الحالي |
| `ro.kernel.android.mcu` / `ro.kernel.android.bt` | `ttyAMA2` / `goc_serial` | منفذ MCU والبلوتوث (GOC) — **لا تفتح المنافذ التسلسلية** |
| `persist.phone.easyconnect`، `ro.zh.multi.audio_channel` | true، true | EasyConnected مفعّل؛ قنوات صوت متعددة |
| `ro.boot.selinux` | `permissive` | — (لا تعتمد عليه في التصميم) |
| `AudioManager` | لا مهايئ بلوتوث في Android (`BluetoothAdapter` = none)؛ عند الاختبار: stream3=7، stream0=12، stream10=10 (تطابق `SYS_VOL`/`SYS_BTVOL`/`SYS_GPSVOL` وقت القياس؛ ⚪ لا تعتمد على التطابق) | صوت Android منفصل عن مسار البلوتوث الأصلي |
