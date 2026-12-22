# Security

Maintainer: Omar KSA, `subarid.browser@proton.me`
Supported version: 1.2.7 (Windows x64)

The source is closed, but you don't have to take my word for any of this. You can check it yourself with dumpbin, Process Explorer, TCPView, Wireshark and any SQLite browser.

## What you can check in 1.2.7

**Binary hardening.** `dumpbin /HEADERS /LOADCONFIG` on `Subarid.exe` shows all seven:

- `HIGHENTROPYVA` (64-bit high-entropy ASLR)
- `DYNAMICBASE` (ASLR)
- `NXCOMPAT` (DEP)
- `GUARD_CF` (Control Flow Guard)
- `CETCOMPAT` (CET shadow stack)
- EH continuation metadata
- `DependentLoadFlag = 0x800` (`LOAD_LIBRARY_SEARCH_SYSTEM32`), so DLLs load from System32 only, never from the app folder or Downloads

**Imports.** `dumpbin /IMPORTS` lists 18 DLLs, all from Windows System32. There are no third-party DLLs. The release build has no PDB/RSDS debug record and no local build paths.

**Network.** Idle, on `127.0.0.1`, or with a local `.html` file open, neither `Subarid.exe` nor the `msedgewebview2.exe` processes open an outbound socket.

**Launch arguments.** Links and files passed in from other programs are refused if they're oversized, badly encoded, contain control characters, use a non-web scheme (`javascript:`, `data:`, `vbscript:` and the rest), or point to a UNC path, an NTFS alternate data stream, or a junction or symlink that leads somewhere it shouldn't. If in doubt, it refuses.

**Vault.** `vault.db` is an encrypted SQLite file. Argon2id derives the key from your master password, and the result is sealed to the device with DPAPI (and the TPM when there is one). It unlocks only when you ask and is wiped from memory on exit. Three wrong passwords in a row start waits of 2, 5 and then 15 seconds, counted for the whole process. CSV import caps fields at 8 KB and can shred the source file.

**Web protection.** Lookalike-domain and brand-in-subdomain detection runs locally. High-risk double-extension downloads wait for your answer before anything is written (0 bytes if you say no). Balanced tracking prevention, `ThirdPartyStoragePartitioning`, `PartitionedCookies` and WebRTC local IP protection are on.

## Out of scope

Subarid protects your browsing and your vault from passive tracking, browser telemetry, the usual phishing and download tricks, and someone poking around your disk. It can't fix a compromised system or a bad call. These are out of reach for any browser running as a normal user, Subarid included:

- Malware on your Windows account or with admin rights. A keylogger or info-stealer can see what you type, and what's in memory while the vault is open.
- Things you approve yourself: clicking Continue past a phishing or download warning, running a file you don't trust, or typing your password into a fake site anyway.
- A weak or reused master password. It makes an offline attack far easier.
- Zero-days in the engine. Pages render in Microsoft's WebView2 Runtime, so keep Windows and WebView2 updated.
- Anonymity against a state-level adversary. Subarid is a hardened everyday browser, not Tor.

## Reporting a vulnerability

Please don't open a public issue for it. Email `subarid.browser@proton.me` with the subject `[SECURITY] Subarid 1.2.7 - short summary` and include:

- the version you tested
- exact steps to reproduce
- what happened, and what you expected
- a proof of concept or packet capture, if you have one

I'll reply within 72 hours, work out how serious it is, and agree on a fix timeline with you before anything goes public. Please test only on your own machine and test profiles, and leave other people's services alone.

---

# الأمان

المطوّر: Omar KSA، ‏`subarid.browser@proton.me`
الإصدار المدعوم: 1.2.7 ‏(Windows x64)

الكود مغلق، لكنك لا تحتاج أن تصدّق كلامي. تستطيع التحقق بنفسك عبر dumpbin وProcess Explorer وTCPView وWireshark وأي برنامج يفتح ملفات SQLite.

## ما تستطيع التحقق منه في 1.2.7

**تقسية الملف التنفيذي.** يُظهر `dumpbin /HEADERS /LOADCONFIG` على `Subarid.exe` الحمايات السبع كلها: `HIGHENTROPYVA` و`DYNAMICBASE` و`NXCOMPAT` و`GUARD_CF` و`CETCOMPAT` وEH Continuation، و`DependentLoadFlag = 0x800` الذي يجعل مكتبات DLL تُحمَّل من System32 فقط، لا من مجلد البرنامج ولا من التنزيلات.

**المكتبات.** يُظهر `dumpbin /IMPORTS` ثماني عشرة مكتبة، كلها من System32 في Windows، ولا توجد أي مكتبة من طرف ثالث. نسخة الإصدار لا تحتوي سجل تنقيح PDB/RSDS ولا أي مسار من جهاز البناء.

**الشبكة.** وهو خامل، أو على `127.0.0.1`، أو مع ملف `.html` محلي، لا يفتح `Subarid.exe` ولا عمليات `msedgewebview2.exe` أي اتصال خارجي.

**مدخلات التشغيل.** الروابط والملفات القادمة من برامج أخرى تُرفض إذا كانت طويلة جداً، أو ترميزها معطوب، أو فيها محارف تحكم، أو ببروتوكول غير الويب (`javascript:` و`data:` و`vbscript:` وغيرها)، أو تشير إلى مسار شبكة UNC، أو تدفق NTFS بديل (ADS)، أو نقطة ربط أو رابط رمزي يقود إلى مكان لا يجب أن يقود إليه. وإذا شكّ المتصفح في شيء رفضه.

**الخزينة.** `vault.db` ملف SQLite مشفر. يشتق Argon2id المفتاح من كلمة مرورك الرئيسية، ثم يُقفل الناتج على الجهاز عبر DPAPI (ومعه TPM إن وُجد). لا تُفتح إلا حين تطلب، وتُمسح من الذاكرة عند الإغلاق. ثلاث محاولات خاطئة متتالية تبدأ انتظاراً مدته 2 ثم 5 ثم 15 ثانية، محسوباً على مستوى العملية كلها. واستيراد CSV يحد كل حقل بـ 8 KB ويستطيع تمزيق الملف الأصلي.

**حماية التصفح.** كشف النطاقات المقلّدة والعلامات التجارية في النطاق الفرعي يعمل محلياً. التحميلات ذات الامتداد المزدوج تنتظر موافقتك قبل كتابة أي شيء (صفر بايت إذا رفضت). ومنع التتبع على مستوى Balanced و`ThirdPartyStoragePartitioning` و`PartitionedCookies` وحماية العنوان المحلي في WebRTC كلها مفعّلة.

## ما لا يغطيه المتصفح

Subarid يحمي تصفحك وخزينتك من التتبع، ومن القياس عن بُعد، ومن خدع التصيّد والتحميل المعروفة، ومن شخص يفتّش في قرصك. لكنه لا يصلح نظاماً مخترقاً ولا قراراً خاطئاً. هذه الحالات خارج قدرة أي متصفح يعمل بصلاحيات مستخدم عادي، ومنها Subarid:

- برنامج خبيث على حسابك في Windows أو بصلاحيات المدير. مسجّل ضغطات المفاتيح أو برنامج سرقة البيانات يرى ما تكتبه، ويرى ما في الذاكرة والخزينة مفتوحة.
- ما توافق عليه بنفسك: الضغط على «متابعة» رغم تحذير تصيّد أو تحميل، أو تشغيل ملف لا تثق به، أو كتابة كلمة مرورك في موقع مزيف رغم التحذير.
- كلمة مرور رئيسية ضعيفة أو مكررة، فهي تسهّل الهجوم على الخزينة كثيراً.
- ثغرات غير معروفة في محرك العرض. الصفحات تُعرض عبر WebView2 Runtime من مايكروسوفت، فأبقِ Windows وWebView2 محدّثين.
- إخفاء الهوية أمام جهات بحجم دول. Subarid متصفح يومي مقوّى، وليس Tor.

## الإبلاغ عن ثغرة

لا تفتح Issue عاماً لها. راسلني على `subarid.browser@proton.me` بعنوان `[SECURITY] Subarid 1.2.7 - ملخص قصير`، واذكر:

- الإصدار الذي جرّبت عليه
- خطوات إعادة المشكلة بالضبط
- ما حدث، وما كنت تتوقعه
- إثبات المفهوم أو التقاط الشبكة إن وُجد

أرد خلال 72 ساعة، وأقيّم خطورة المشكلة، ونتفق على موعد الإصلاح قبل أي نشر علني. وأرجو أن تختبر على جهازك وملفات اختبار خاصة بك فقط، دون المساس بخدمات أي أحد آخر.
