# Subarid Browser

A privacy browser for Windows. Your data stays on your PC, and it doesn't touch the network until you open a site.

Version 1.3.1 · Windows 10 and 11 (x64) · Free, closed source · [Microsoft Store](https://apps.microsoft.com/detail/9MSTR68MCRLB)

Made by Omar KSA. Contact: `subarid.browser@proton.me`

This repo is for the docs, the privacy policy and bug reports. The source code isn't here.

There are no downloads here. Subarid is only available from the Microsoft Store, so please don't install copies from anywhere else.

## News

**30 December 2026.** Subarid 1.3.1 is out on the Microsoft Store. You'll find it there as Subarid Browser.

**Get it here:** https://apps.microsoft.com/detail/9MSTR68MCRLB

If you already have Subarid, the Store will update it for you. What's new:

- Move your widgets: hold one, drag it where you want it, and the others make room. Your order is kept.
- Fixed: if your PC uses Google or Cloudflare DNS, the web engine contacted that DNS service at startup, before you opened any site. The sites you opened were not sent there. From 1.3.1 it no longer connects.

![Moving a widget](images/side-sites-move-en.png)

I also took one memory reading on my own PC. Subarid was using 258.6 MB and another browser 1,189.0 MB. They did not have the same sites open, so take it as one reading, not a benchmark.

![Memory each browser was using](images/memory-en.png)

![The Task Manager picture](images/task-manager-en.png)

**28 December 2026.** Subarid 1.3.0 came out on the Microsoft Store:

- Side sites: your stocks, a video or the news sit next to the page as small live widgets. Click one and it grows into the full site. The page is never covered, and the button beside the menu hides the column.
- Press + and type a site's name or any address to add it. Typing sends nothing anywhere.
- Desert Journal: a short desert story every day, under dunes that follow the time on your PC. It works offline.
- The downloads widget fills with sand as a file comes in.
- Drag bookmarks on the bar to put them in the order you want.
- You can see a page opening: a small sun rises in the tab.
- Fixed: the first page of a new tab now gets fingerprint protection from the start.

![Side sites next to a page](images/side-sites-en.png)

**27 December 2026.** Subarid 1.2.8 came out on the Microsoft Store:

- English and Arabic pages are translated on your own PC. If Google refuses a translation in another language, you get a clear message.
- Gaming Mode puts pages to sleep while a full-screen game runs and wakes them when you come back.
- Fixed sites where part of the page was hidden.
- Fixed sign-ins that need to open an app on your PC. Subarid asks you first.

The download grew to about 52 MB, up from about 3 MB. Nearly all of that is the translation files.

**26 December 2026.** Subarid 1.2.7 passed Microsoft's review and became the first version on the Microsoft Store.

![Subarid New Tab page](images/newtab-en.png)

## Why I made it

Most browsers now sync everything to the cloud, call home the moment they start, and keep a pile of processes eating RAM and GPU memory while you work or play. I wanted the opposite: a browser that keeps your data on your machine, stays quiet until you visit something, lets you cut memory and VRAM use when you need to, and keeps your passwords locked until you ask for them.

Subarid is written in C++ on top of Microsoft Edge WebView2, with most of the extras switched off.

## Privacy

- Leave it idle, open a local `.html` file or a `127.0.0.1` page, and neither `Subarid.exe` nor its `msedgewebview2.exe` processes open a single outbound connection. From 1.3.0, sites you add to the side column yourself do connect, for as long as you keep them open there.
- WebView2's cloud reputation checks are off (`IsReputationCheckingRequired = FALSE`). Crash reports stay on your disk and are never uploaded (`IsCustomCrashReportingEnabled = TRUE`).
- If you turn on oDoH (Oblivious DNS-over-HTTPS), it starts with your first real lookup, not at launch.
- Ads, trackers and popups are blocked, and WebView2 tracking prevention is set to Balanced. Third-party cookies and storage are kept separate per site. WebRTC doesn't leak your local IP, and Canvas, Audio and WebGL fingerprints change every session.
- InPrivate windows leave no history or cookies in your main profile, and each local profile is kept apart on disk.

## Security checks that run on your PC

None of these send your URLs anywhere.

- Lookalike domains get flagged: Punycode/homograph tricks, an `@` in the address hiding the real host, and brand names stuffed into a subdomain.
- Double-extension downloads like `invoice.pdf.exe` stop before anything is written. The dialog defaults to No, and if you say no, not a single byte hits the disk. File names are also cleaned of path traversal and reserved Windows names.
- Links and files handed over by other programs are checked strictly. Oversized input, non-web schemes, control characters, UNC paths, NTFS alternate data streams, and junctions or symlinks that lead somewhere they shouldn't are all refused.

## Password vault (V13)

Subarid doesn't autofill passwords everywhere. It keeps them in a local vault, `vault.db`.

- The vault key comes from your master password through Argon2id, and it's also sealed to this PC by Windows (DPAPI, plus the TPM if you have one). A copied vault file can't be attacked offline on another machine.
- It only opens when you type your master password, and whatever was unlocked is wiped from memory when you close the browser.
- After 3 wrong passwords in a row you wait 2 seconds, then 5, then 15. Closing the unlock window and opening it again doesn't reset the wait.
- You can import a CSV exported from another browser. Each field is capped at 8 KB, and Subarid can shred the CSV right after so your passwords don't sit on disk in plain text.
- I can't recover a lost master password. Nobody can. Keep a copy somewhere safe and offline.

## Performance and everyday use

- Gaming Mode is on from the start. When a full-screen game covers Subarid, its pages go to sleep and give back memory and VRAM. If Subarid is on your second screen, the page you're looking at stays awake and only the other tabs sleep.
- Memory comes back quickly when you close tabs. 1-Tab mode suspends everything except the tab you're on, and you can lower VRAM use, which helps a lot when you're gaming.
- Audio-only mode keeps a stream playing in the background without the video loading your GPU.
- Downloads show a short notice when they start and when they finish, without getting in your way.
- 12 languages, with a proper right-to-left Arabic interface.
- Pages are translated between English and Arabic on your own PC, using Mozilla's open-source Bergamot engine and Firefox translation models. Google handles other languages, and takes over if your PC can't do it or you pick it yourself. Nothing is translated until you ask.
- The built-in translator handles single-page apps, tables that update on their own, SVG text, open Shadow DOM and iframes. It leaves model numbers, dates and technical identifiers as they are. Once you translate a page, the tab keeps translating as you browse until you pick Show original.

## Limits

Subarid can't save you from malware already running on Windows, a weak master password, or clicking through a warning yourself. The details are in [SECURITY.md](SECURITY.md) and [LICENSE](LICENSE).

## Docs

- [PRIVACY.md](PRIVACY.md): what goes over the network, what stays on disk, and where my responsibility ends.
- [SECURITY.md](SECURITY.md): how the binary is hardened, what's out of scope, and how to report a vulnerability.
- [LICENSE](LICENSE): the license terms, the AS IS disclaimer and the liability limits.

## Feedback

Bugs and ideas: open an issue here.

Security or privacy problems: email me at `subarid.browser@proton.me`. Please don't post an unfixed vulnerability in a public issue.

---

# متصفح Subarid

متصفح لـ Windows يحترم خصوصيتك. بياناتك تبقى على جهازك، ولا يتصل بالإنترنت حتى تفتح موقعاً.

الإصدار 1.3.1 · Windows 10 و11 (x64) · مجاني ومغلق المصدر · [Microsoft Store](https://apps.microsoft.com/detail/9MSTR68MCRLB)

المطوّر: Omar KSA. للتواصل: `subarid.browser@proton.me`

هذا المستودع للوثائق وسياسة الخصوصية والبلاغات. الكود المصدري ليس هنا.

لا توجد هنا ملفات للتحميل. Subarid متوفر من Microsoft Store فقط، فلا تثبّت نسخة من أي مكان آخر.

## الأخبار

**30 ديسمبر 2026.** نزل Subarid 1.3.1 على Microsoft Store، واسمه هناك صار Subarid Browser.

**رابط التحميل:** https://apps.microsoft.com/detail/9MSTR68MCRLB

إذا كان Subarid عندك، يحدّثه المتجر بنفسه. الجديد:

- رتّب الويدجات بنفسك: اضغط على أي ويدجت مع الاستمرار واسحبه لمكانه، والباقي يفسح له. ويبقى ترتيبك محفوظاً.
- إصلاح: إذا كان جهازك يستخدم DNS من Google أو Cloudflare، كان محرك الصفحات يتصل بتلك الخدمة عند التشغيل قبل أن تفتح أي موقع. المواقع التي تفتحها لم تُرسل إليها. ومن 1.3.1 توقف هذا الاتصال.

![تحريك ويدجت](images/side-sites-move-ar.png)

وأخذت قراءة واحدة للذاكرة من جهازي: Subarid كان يأخذ 258.6 ميجا، ومتصفح آخر 1,189.0 ميجا. المواقع المفتوحة لم تكن نفسها في الاثنين، فهي قراءة واحدة وليست اختباراً كاملاً.

![كم أخذ كل متصفح من الذاكرة](images/memory-ar.png)

![صورة مدير المهام](images/task-manager-ar.png)

**28 ديسمبر 2026.** نزل Subarid 1.3.0 على Microsoft Store، وكان الجديد فيه:

- المواقع الجانبية: الأسهم أو مقطع فيديو أو الأخبار بجانب الصفحة في ويدجت صغيرة حيّة. اضغط على واحدة فتكبر وتصير الموقع كاملاً. لا تغطي الصفحة أبداً، والزر الذي بجانب القائمة يخفي العمود.
- اضغط + واكتب اسم الموقع أو عنوانه لتضيفه. لا يُرسل شيء مما تكتبه إلى أي جهة.
- دفتر الصحراء: قصة قصيرة كل يوم، فوقها كثبان يتغير ضوؤها مع وقت جهازك. يعمل بلا إنترنت.
- ويدجت التنزيلات يمتلئ بالرمل مع تقدّم الملف.
- رتّب إشاراتك المرجعية بسحبها على الشريط.
- صار واضحاً أن الصفحة تفتح: شمس صغيرة تشرق في التبويب.
- إصلاح: أول صفحة في التبويب الجديد صارت محمية من تتبّع البصمة من بدايتها.

![المواقع الجانبية بجانب الصفحة](images/side-sites-ar.png)

**27 ديسمبر 2026.** نزل Subarid 1.2.8 على Microsoft Store، وكان الجديد فيه:

- الترجمة بين العربية والإنجليزية صارت تتم على جهازك. وإذا رفض Google ترجمة لغة أخرى تظهر لك رسالة واضحة.
- وضع اللعب: تنام الصفحات أثناء تشغيل لعبة بملء الشاشة، وتصحو حين ترجع.
- إصلاح مواقع كان يختفي جزء من محتواها.
- إصلاح تسجيل الدخول الذي يحتاج فتح تطبيق على جهازك، ويسألك Subarid أولاً.

حجم التحميل صار حوالي 52 ميجا بعد أن كان حوالي 3، وأغلب الزيادة ملفات الترجمة.

**26 ديسمبر 2026.** اجتاز Subarid 1.2.7 فحص مايكروسوفت، وكان أول إصدار على Microsoft Store.

![صفحة التبويب الجديد في Subarid](images/newtab-ar.png)

## لماذا صنعته

أغلب المتصفحات اليوم ترفع كل شيء إلى السحابة، وتتصل بخوادمها بمجرد تشغيلها، وتترك عمليات كثيرة تأكل الذاكرة وكرت الشاشة وأنت تعمل أو تلعب. أردت العكس: متصفحاً يُبقي بياناتك عندك، ويسكت حتى تزور موقعاً، ويعطيك أدوات تخفف بها استهلاك الذاكرة وVRAM، ويقفل كلمات مرورك حتى تطلبها.

Subarid مكتوب بـ C++ فوق Microsoft Edge WebView2، وأغلب الإضافات الزائدة فيه مطفأة.

## الخصوصية

- إذا تركته بلا تصفح، أو فتحت ملف `.html` محلياً أو صفحة على `127.0.0.1`، فلا يفتح `Subarid.exe` ولا عمليات `msedgewebview2.exe` التابعة له أي اتصال خارجي. ومن الإصدار 1.3.0، المواقع التي تضيفها بنفسك إلى العمود الجانبي تتصل ما دمت تتركها مفتوحة فيه.
- فحص السمعة السحابي في WebView2 مطفأ (`IsReputationCheckingRequired = FALSE`)، وتقارير الأعطال تبقى على قرصك ولا تُرفع لأي مكان (`IsCustomCrashReportingEnabled = TRUE`).
- إذا فعّلت oDoH فإنه يبدأ مع أول بحث فعلي عن عنوان موقع، لا عند تشغيل المتصفح.
- الإعلانات والمتعقبات والنوافذ المنبثقة محجوبة، ومنع التتبع في WebView2 على مستوى Balanced. كوكيز وتخزين الطرف الثالث منفصلة لكل موقع، وWebRTC لا يكشف عنوانك المحلي، وبصمات Canvas وAudio وWebGL تتغير مع كل جلسة.
- التصفح الخاص (InPrivate) لا يترك سجلاً ولا كوكيز في ملفك الرئيسي، وكل ملف شخصي منفصل عن غيره على القرص.

## فحوصات أمان تعمل على جهازك

لا يرسل أي منها روابطك لأي جهة.

- ينبهك على النطاقات المقلّدة: خدع Punycode والحروف المتشابهة، وعلامة `@` التي تخفي العنوان الحقيقي، وأسماء العلامات التجارية المحشوة في النطاق الفرعي.
- التحميلات ذات الامتداد المزدوج مثل `invoice.pdf.exe` تتوقف قبل كتابة أي شيء. الخيار الافتراضي «لا»، وإذا رفضت لا يُكتب ولا بايت. وينظّف المتصفح اسم الملف من محاولات الخروج من المجلد ومن الأسماء المحجوزة في Windows.
- الروابط والملفات القادمة من برامج أخرى يفحصها بصرامة، ويرفض المدخل الطويل جداً، وأي بروتوكول غير الويب، ومحارف التحكم، ومسارات الشبكة (UNC)، وتدفقات NTFS البديلة (ADS)، ونقاط الربط والروابط الرمزية التي تشير إلى مكان لا يجب أن تشير إليه.

## خزينة كلمات المرور (V13)

Subarid لا يملأ كلمات المرور تلقائياً في كل موقع. يحفظها في خزينة محلية اسمها `vault.db`.

- مفتاح الخزينة مشتق من كلمة مرورك الرئيسية بخوارزمية Argon2id، ومقفل كذلك على هذا الجهاز عبر Windows ‏(DPAPI، ومعه TPM إن وُجد). لو نُسخ ملف الخزينة فلا يمكن مهاجمته على جهاز آخر.
- لا تُفتح إلا حين تكتب كلمة المرور الرئيسية، وكل ما فُتح يُمسح من الذاكرة عند إغلاق المتصفح.
- بعد 3 محاولات خاطئة متتالية تنتظر ثانيتين، ثم 5، ثم 15. إغلاق نافذة الفتح وإعادة فتحها لا يلغي الانتظار.
- تستطيع استيراد كلمات مرورك من ملف CSV صدّرته من متصفح آخر. كل حقل محدود بـ 8 KB، ويستطيع Subarid تمزيق الملف بعد الاستيراد مباشرة حتى لا تبقى كلمات مرورك مكشوفة على القرص.
- لا أستطيع استرجاع كلمة المرور الرئيسية إذا نسيتها، ولا أحد غيري يستطيع. احفظ نسخة منها في مكان آمن خارج الجهاز.

## الأداء والاستخدام اليومي

- وضع اللعب مفعّل من البداية. إذا غطّت لعبة بملء الشاشة نافذة Subarid، تنام صفحاته وتحرّر الذاكرة وVRAM. وإذا كان على شاشتك الثانية، تبقى الصفحة التي أمامك شغالة وتنام بقية التبويبات فقط.
- الذاكرة ترجع بسرعة عند إغلاق التبويبات. وضع 1-Tab يجمّد كل التبويبات ما عدا الذي أمامك، وتستطيع تقليل استهلاك VRAM، وهذا يفرق كثيراً وقت اللعب.
- الوضع الصوتي يُبقي البث شغالاً في الخلفية دون أن يحمّل الفيديو على كرت الشاشة.
- عند التحميل يظهر إشعار قصير حين يبدأ وحين ينتهي، دون أن يقاطعك.
- 12 لغة، والواجهة العربية من اليمين لليسار كما يجب.
- الترجمة بين العربية والإنجليزية تتم على جهازك، بمحرك Bergamot المفتوح المصدر من Mozilla ونماذج ترجمة Firefox. أما Google فللغات الأخرى، أو إذا تعذرت الترجمة على الجهاز، أو إذا اخترته بنفسك. ولا يُترجم شيء إلا حين تطلب.
- المترجم المدمج يتعامل مع تطبيقات الصفحة الواحدة، والجداول التي تتحدث وحدها، ونصوص SVG، وShadow DOM المفتوح، وiframe، ويترك أرقام الموديلات والتواريخ والرموز التقنية كما هي. وإذا ترجمت صفحة يكمل التبويب الترجمة وأنت تتنقل حتى تختار «إظهار الأصل».

## حدود الحماية

Subarid لا يحميك من برنامج خبيث يعمل أصلاً على Windows، ولا من كلمة مرور ضعيفة، ولا إذا تجاوزت التحذير بنفسك. التفاصيل في [SECURITY.md](SECURITY.md) و[LICENSE](LICENSE).

## الوثائق

- [PRIVACY.md](PRIVACY.md): ما يخرج على الشبكة، وما يبقى على القرص، وأين تنتهي مسؤوليتي.
- [SECURITY.md](SECURITY.md): تقسية الملف التنفيذي، وما لا يغطيه المتصفح، وطريقة الإبلاغ عن ثغرة.
- [LICENSE](LICENSE): شروط الاستخدام وإخلاء المسؤولية.

## ملاحظات وبلاغات

للأخطاء والاقتراحات: افتح Issue هنا.

للمشاكل الأمنية أو مشاكل الخصوصية: راسلني على `subarid.browser@proton.me`، ولا تنشر ثغرة لم تُصلح بعد في Issue عام.
