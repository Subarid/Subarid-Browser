# Subarid privacy policy

Effective: December 30, 2026
Covers: Subarid Browser for Windows, version 1.2.8 and later
Developer: Omar KSA, `subarid.browser@proton.me`

Short version: I don't collect anything. There are no accounts, no cloud sync, no analytics and no telemetry server. Your data stays on your PC.

## What I don't collect

Nothing about you reaches me: not your history, bookmarks, tabs, downloads, searches, form entries, passwords or vault contents, device IDs, IP address, usage stats or crash reports. I don't have any of it, so I can't share it or sell it.

## What goes over the network

- When it's idle, it's silent. Starting Subarid without opening a website, or viewing local `.html` files or `127.0.0.1` pages, makes no outbound connections from `Subarid.exe` or its `msedgewebview2.exe` processes. Versions up to 1.3.0 had an exception I missed: on a PC set to Google or Cloudflare DNS, the web engine connected to that DNS service at startup. The sites you opened were not sent there. 1.3.1 fixes it.
- WebView2's cloud reputation lookups are off (`IsReputationCheckingRequired = FALSE`). Crash reports stay local and have nowhere to upload to (`IsCustomCrashReportingEnabled = TRUE`).
- If you turn on oDoH (Oblivious DNS-over-HTTPS), nothing happens until your first real lookup. Then Subarid fetches the target's HPKE config from `odoh.cloudflare-dns.com` and sends encrypted RFC 9230 queries through the relay `odoh-relay.edgecompute.app`. The target never sees your IP, and the relay never sees what you looked up. You can change both under Settings > Privacy > Advanced.
- When you open a site or search, the request goes straight to that site or search engine, and their privacy policies apply.
- Side sites (from version 1.3.0) are sites you add to the column beside the page. While the column is showing, the ones you left open load when Subarid starts and stay connected, like an open tab. Close them there or hide the column and they stop. The two widgets that come with Subarid, Desert Journal and Downloads, are drawn by the app and connect to nothing.
- Translation runs only when you choose it. After that, the tab keeps translating the pages you open in it until you pick Show original. Translating a selection works by the same rules.
  - Between English and Arabic, the translation happens on your PC with files that come with Subarid, and the text isn't sent to a translation service.
  - The text goes to Google (`translate.googleapis.com`) in three cases: the page is in another language or you translate into another language, your PC couldn't do the translation, or you picked Google yourself. In the second case Subarid switches to Google without asking again.
- The Support Subarid link (New Tab page, Settings, main menu) opens my PayPal payment page, and only if you click it. Subarid sends nothing to PayPal on its own. If you do pay, that happens on PayPal's site under PayPal's privacy policy.

## What's stored on your PC

Everything lives in `%LOCALAPPDATA%\Subarid`, or in the app's own package data folder if you installed from the Microsoft Store.

- Passwords: an encrypted SQLite file, `vault.db`. The key comes from your master password through Argon2id and is also sealed to this PC with Windows DPAPI (plus the TPM if you have one). It opens only when you unlock it, and unlocked data is wiped from memory when you close the browser. After 3 wrong passwords in a row you wait 2, then 5, then 15 seconds. CSV imports cap each field at 8 KB, and Subarid can overwrite (shred) the source CSV right after the import.
- Bookmarks, side sites, settings, profiles and history: local database and config files, nowhere else.
- Translation files: the English and Arabic models are installed with the app. They're the same for everyone and hold nothing about you.
- InPrivate: nothing from a private window stays in your main profile after you close it.

## Protection that runs locally

- Lookalike domains (Punycode/homograph, brand names in subdomains) and risky double-extension downloads are checked on your PC. No URL is sent out to be checked.
- Ad and tracker filtering, popup blocking, Balanced tracking prevention, third-party cookie and storage partitioning (`ThirdPartyStoragePartitioning`, `PartitionedCookies`), WebRTC local IP protection and per-session Canvas/Audio/WebGL fingerprint noise all run locally too.

## Microsoft's part

Subarid runs on the Microsoft Edge WebView2 Runtime that comes with Windows, and it's distributed through the Microsoft Store. I've turned off telemetry and reputation lookups inside Subarid, but Windows itself, WebView2 Runtime updates and the Store are run by Microsoft under Microsoft's own privacy statement.

## Deleting your data

You can clear browsing data, remove vault entries or reset settings from inside Subarid. To remove everything, close Subarid, uninstall it from Windows Settings, and delete `%LOCALAPPDATA%\Subarid` if it's still there.

## What I can't protect you from

No browser makes you immune to everything. Subarid is provided AS IS, with no promise that it will stop every attack. I'm not responsible for loss or damage that comes from:

- going past a phishing, lookalike-domain or download warning, or typing sensitive details into a site you don't trust;
- malware, keyloggers, info-stealers, remote access tools or an admin-level compromise already on your Windows;
- a weak, reused, shared or forgotten master password (the vault is local only, so I can't recover it);
- files you download and run, sites you visit, or tampering on your network outside encrypted connections.

The full warranty disclaimer and liability terms are in [LICENSE](LICENSE).

## Children

Subarid doesn't collect personal information from anyone, children under 13 included (or whatever the age of digital consent is where you live).

## Changes

If a future version changes what data is handled or what connects to the network, I'll update this file before that version ships and change the date at the top.

Questions: Omar KSA, `subarid.browser@proton.me`

---

# سياسة الخصوصية في متصفح Subarid

تاريخ السريان: 30 ديسمبر 2026
تشمل: متصفح Subarid لـ Windows، الإصدار 1.2.8 وما بعده
المطوّر: Omar KSA، ‏`subarid.browser@proton.me`

باختصار: لا أجمع أي شيء. لا حسابات، ولا مزامنة سحابية، ولا أدوات تحليل، ولا خادم قياس. بياناتك تبقى على جهازك.

## ما لا أجمعه

لا يصلني منك شيء: لا سجل التصفح، ولا المفضلة، ولا التبويبات، ولا التنزيلات، ولا ما تبحث عنه، ولا ما تكتبه في النماذج، ولا كلمات المرور أو محتوى الخزينة، ولا معرّفات الجهاز، ولا عنوان IP، ولا إحصاءات الاستخدام، ولا تقارير الأعطال. ليس عندي شيء من هذا، فلا أستطيع مشاركته ولا بيعه.

## ما يخرج على الشبكة

- وهو خامل لا يتصل بشيء. تشغيل Subarid دون فتح موقع، أو فتح ملفات `.html` محلية أو صفحات على `127.0.0.1`، لا يفتح أي اتصال خارجي من `Subarid.exe` ولا من عمليات `msedgewebview2.exe` التابعة له. وفي الإصدارات حتى 1.3.0 كان هناك استثناء لم أنتبه له: على جهاز يستخدم DNS من Google أو Cloudflare كان محرك الصفحات يتصل بتلك الخدمة عند التشغيل. المواقع التي تفتحها لم تُرسل إليها. وأصلحته في 1.3.1.
- فحص السمعة السحابي في WebView2 مطفأ (`IsReputationCheckingRequired = FALSE`)، وتقارير الأعطال تبقى على جهازك ولا يوجد مكان ترفع إليه (`IsCustomCrashReportingEnabled = TRUE`).
- إذا فعّلت oDoH فلا يعمل شيء حتى أول بحث فعلي عن عنوان موقع. عندها يجلب Subarid إعدادات التشفير من `odoh.cloudflare-dns.com` ويرسل استعلامات DNS مشفرة (RFC 9230) عبر المرحّل `odoh-relay.edgecompute.app`. الخادم الهدف لا يرى عنوان IP الخاص بك، والمرحّل لا يرى ما تبحث عنه. وتستطيع تغيير العنوانين من الإعدادات > الخصوصية > خيارات متقدمة.
- حين تفتح موقعاً أو تبحث، يذهب الطلب مباشرة إلى ذلك الموقع أو محرك البحث، وتنطبق عليه سياسة خصوصيته.
- المواقع الجانبية (من الإصدار 1.3.0) مواقع تضيفها أنت إلى العمود بجانب الصفحة. ما دام العمود ظاهراً، تُحمَّل المواقع التي تركتها مفتوحة فيه عند تشغيل Subarid وتبقى متصلة مثل أي تبويب مفتوح. أغلقها هناك أو أخفِ العمود فتتوقف. أما الويدجتان الجاهزتان، دفتر الصحراء والتنزيلات، فيرسمهما المتصفح نفسه ولا تتصلان بشيء.
- الترجمة لا تعمل إلا حين تختارها. بعدها يكمل التبويب ترجمة الصفحات التي تفتحها فيه حتى تختار «إظهار الأصل». وترجمة النص المحدد تمشي على القواعد نفسها.
  - بين العربية والإنجليزية تتم الترجمة على جهازك بملفات تأتي مع Subarid، ولا يُرسل النص إلى خدمة ترجمة.
  - يذهب النص إلى Google ‏(`translate.googleapis.com`) في ثلاث حالات: إذا كانت الصفحة بلغة أخرى أو كنت تترجم إلى لغة أخرى، أو إذا تعذرت الترجمة على جهازك، أو إذا اخترت Google بنفسك. وفي الحالة الثانية ينتقل Subarid إلى Google دون أن يسألك مرة أخرى.
- رابط «ادعم Subarid» في صفحة التبويب الجديد والإعدادات والقائمة يفتح صفحة الدفع الخاصة بي في PayPal، ولا يفتحها إلا إذا ضغطته. Subarid لا يرسل إلى PayPal أي شيء من نفسه، وإذا دفعت فالدفع يحدث في موقع PayPal وتحت سياسة خصوصيته.

## ما يُحفظ على جهازك

كل شيء في `%LOCALAPPDATA%\Subarid`، أو في مجلد بيانات الحزمة الخاص بالتطبيق إذا ثبّته من Microsoft Store.

- كلمات المرور: ملف SQLite مشفر اسمه `vault.db`. المفتاح مشتق من كلمة مرورك الرئيسية بخوارزمية Argon2id، ومقفل أيضاً على هذا الجهاز عبر DPAPI في Windows (ومعه TPM إن وُجد). لا تُفتح الخزينة إلا حين تفتحها أنت، وما فُتح منها يُمسح من الذاكرة عند إغلاق المتصفح. بعد 3 محاولات خاطئة متتالية تنتظر ثانيتين، ثم 5، ثم 15 ثانية. وعند الاستيراد من CSV يكون كل حقل بحد أقصى 8 KB، ويستطيع Subarid الكتابة فوق ملف CSV الأصلي (تمزيقه) بعد الاستيراد مباشرة.
- المفضلة والمواقع الجانبية والإعدادات والملفات الشخصية والسجل: في قواعد بيانات وملفات إعدادات على جهازك، ولا مكان غيره.
- ملفات الترجمة: نماذج العربية والإنجليزية تُثبَّت مع التطبيق. هي نفسها عند الجميع، ولا تحتوي شيئاً عنك.
- التصفح الخاص (InPrivate): لا يبقى شيء من النافذة الخاصة في ملفك الرئيسي بعد إغلاقها.

## حماية تعمل على جهازك

- فحص النطاقات المقلّدة (Punycode والحروف المتشابهة، والعلامات التجارية في النطاق الفرعي) والتحميلات الخطرة ذات الامتداد المزدوج يعمل على جهازك، ولا يُرسل أي رابط للفحص.
- حجب الإعلانات والمتعقبات والنوافذ المنبثقة، ومنع التتبع على مستوى Balanced، وفصل كوكيز وتخزين الطرف الثالث (`ThirdPartyStoragePartitioning` و`PartitionedCookies`)، وحماية عنوانك المحلي في WebRTC، وتغيير بصمات Canvas وAudio وWebGL مع كل جلسة، كلها تعمل محلياً أيضاً.

## دور مايكروسوفت

يعمل Subarid على Microsoft Edge WebView2 Runtime الموجود مع Windows، ويُوزَّع عبر Microsoft Store. أطفأت القياس وفحص السمعة داخل Subarid، لكن Windows نفسه وتحديثات WebView2 Runtime والمتجر تديرها مايكروسوفت تحت بيان الخصوصية الخاص بها.

## حذف بياناتك

تستطيع مسح بيانات التصفح، أو حذف عناصر من الخزينة، أو إعادة ضبط الإعدادات من داخل Subarid. ولحذف كل شيء: أغلق Subarid، وأزل تثبيته من إعدادات Windows، واحذف `%LOCALAPPDATA%\Subarid` إن بقي موجوداً.

## ما لا أستطيع حمايتك منه

لا يوجد متصفح يحميك من كل شيء. Subarid مقدَّم «كما هو» (AS IS)، دون وعد بأنه يوقف كل هجوم. ولست مسؤولاً عن خسارة أو ضرر سببه:

- تجاوزك لتحذير تصيّد أو نطاق مقلّد أو تحميل خطر، أو إدخالك بيانات حساسة في موقع لا تثق به؛
- برنامج خبيث، أو مسجّل ضغطات مفاتيح، أو برنامج سرقة بيانات، أو أداة تحكم عن بُعد، أو اختراق بصلاحيات المدير موجود أصلاً على Windows عندك؛
- كلمة مرور رئيسية ضعيفة أو مكررة أو مشاركة أو منسية (الخزينة محلية فقط، فلا أستطيع استرجاعها)؛
- ملفات حمّلتها وشغّلتها، أو مواقع زرتها، أو عبث في شبكتك خارج الاتصالات المشفرة.

نص إخلاء الضمان وحدود المسؤولية كاملاً في [LICENSE](LICENSE).

## الأطفال

Subarid لا يجمع معلومات شخصية من أي أحد، والأطفال دون 13 سنة من ضمنهم (أو سن الموافقة الرقمية في بلدك).

## التغييرات

إذا غيّر إصدار قادم ما يتعامل معه المتصفح من بيانات أو ما يتصل به على الشبكة، أحدّث هذا الملف قبل صدوره وأغيّر التاريخ في أعلاه.

للأسئلة: Omar KSA، ‏`subarid.browser@proton.me`
