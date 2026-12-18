# Subarid Browser

**Local-first, hardened privacy browser for Windows.**

Built in native C++ on a locked-down Microsoft Edge WebView2 environment — engineered for low resource overhead, silent network behavior, and disciplined local password protection.

- **Current Version:** 1.2.6
- **Platform:** Windows 10 / Windows 11 (x64)
- **Developer:** Omar KSA
- **Distribution:** Closed-source freeware — Official channel: **Microsoft Store** *(Store link will be added upon publication)*
- **Contact:** `subarid.browser@proton.me`

> **Notice:** This repository hosts public documentation, privacy guarantees, security architecture, and issue reporting for Subarid Browser. The browser source code is maintained privately and is not distributed here.

---

## Why Subarid Exists

Most modern browsers behave like cloud platforms first and browsers second: they sync profiles to remote servers, phone home on startup, run background updaters and crash uploaders, and keep dozens of heavy processes consuming RAM and VRAM while you work or game.

Subarid takes the opposite approach. It stays strictly on your machine, stays silent on the network until you navigate somewhere, gives you direct controls to cut memory and GPU usage on demand, and treats your passwords as a locked vault rather than an always-open autofill convenience.

---

## Key Features

### Privacy & Silent Network Design
- **Zero Idle Outbound Connections:** Opening Subarid without browsing externally—or viewing local `.html` files and loopback (`127.0.0.1`) pages—initiates **0 outbound network connections** from both `Subarid.exe` and its child `msedgewebview2.exe` processes.
- **Hardened WebView2 Environment:** Cloud URL/file reputation lookups are disabled (`IsReputationCheckingRequired = FALSE`) and crash reporting is isolated locally with no upload endpoint (`IsCustomCrashReportingEnabled = TRUE`).
- **On-Demand oDoH (Oblivious DNS-over-HTTPS):** When enabled, oDoH initializes lazily on your first external domain lookup rather than connecting at startup.
- **Built-In Tracking & Ad Defense:** Integrated ad/tracker filtering, popup blocking, WebView2 Balanced tracking prevention, third-party cookie and storage partitioning, WebRTC local-IP leak mitigation, and session-scoped Canvas/Audio/WebGL fingerprint mitigation.
- **InPrivate & Local Profile Isolation:** Private browsing sessions do not persist history, cookies, or session data to your main local profile, and multiple local profiles remain cleanly separated on disk.

### On-Device Security (No Cloud Lookups)
- **Local Phishing & Lookalike Detection:** Evaluates Punycode/homograph domains, `@` credential-deception URLs, and brand-in-subdomain spoofing locally on your PC without sending your URLs to external reputation servers.
- **Pre-Write Download Gate:** High-risk double-extension executables (such as `invoice.pdf.exe`) pause before writing to disk and prompt for explicit confirmation with **No/Cancel** as the safe default—writing 0 bytes if declined. Path traversal and reserved Windows filenames are sanitized automatically.
- **Hardened External Link Handling:** Command-line launch arguments validate inputs fail-closed, rejecting oversized payloads, unsafe schemes, UNC network paths, NTFS Alternate Data Streams (ADS), junctions, and out-of-scope symlinks.

### Vault V13 — Local Password Vault
Subarid replaces the traditional browser password manager with an isolated local vault (`vault.db`) designed around explicit consent:
- **Strong Local Cryptography:** Protected with **Argon2id** key derivation and a **Split-Knowledge** architecture stored exclusively on your disk.
- **Unlock on Demand, Clear on Exit:** Credentials stay encrypted at rest, unlock only when you explicitly enter your master password, and are cleared from memory when the browser closes.
- **Brute-Force Resistance:** Process-scoped progressive backoff (`2s -> 5s -> 15s` cap after 3 consecutive wrong passwords) sits on top of Argon2id and cannot be reset by closing and reopening the unlock prompt.
- **Safe Migration from Other Browsers:** Built-in CSV password import validates field sizes (8 KB per-field cap to guard against malformed exports) and supports immediate local shredding of the imported CSV file so plaintext passwords do not linger on disk.
- **Zero-Knowledge Reality:** Because nothing leaves your machine, **Omar KSA cannot recover a lost master password**. Keep a secure offline backup of your master password.

### Performance, Languages & Everyday Usability
- **Resource Controls Built for Heavy Workloads & Gaming:** Fast memory reclamation when tabs close, single-active-tab suspension (`1-Tab`), VRAM reduction controls, and an audio-only mode for background streams without GPU video overhead.
- **12 Languages with Native Arabic RTL:** Full right-to-left interface polish across menus, dialogs, settings, and security warnings.
- **Built-In Dynamic Page Translator:** Translates modern single-page apps, dynamic tables, SVG text, open Shadow DOM, and iframes cleanly while preserving technical identifiers, model numbers, and dates.

---

## Security Boundaries & Shared Responsibility

Subarid provides strong local defenses, but no browser is a magic shield against a compromised operating system, weak passwords, or manually bypassing security warnings. Review the full threat model and legal terms in [`SECURITY.md`](SECURITY.md) and [`LICENSE`](LICENSE).

---

## Documentation

- [Privacy Policy (`PRIVACY.md`)](PRIVACY.md) — Exact network behavior, local storage paths, and user responsibility boundaries.
- [Security Architecture & Vulnerability Reporting (`SECURITY.md`)](SECURITY.md) — Binary hardening, threat model, explicit non-goals, and responsible disclosure.
- [License & Legal Terms (`LICENSE`)](LICENSE) — Proprietary freeware license, warranty disclaimer (`AS IS`), and limitation of liability.

---

## Support & Feedback

- **Bug Reports & Feature Requests:** Open an issue in this repository.
- **Privacy or Security Disclosures:** Contact **Omar KSA** directly at `subarid.browser@proton.me` (do not post unpatched security vulnerabilities in public issues).

---

# متصفح Subarid

**متصفح خصوصية محلي ومُقسّى لنظام Windows.**

مبني بلغة C++ الأصلية فوق بيئة Microsoft Edge WebView2 مقفلة ومُقسّاة — صُمّم ليجمع بين خفة الاستهلاك، والصمت الشبكي التام، وحماية صارمة لكلمات المرور محلياً دون أي خوادم سحابية.

- **الإصدار الحالي:** 1.2.6
- **النظام المدعوم:** Windows 10 / Windows 11 (x64)
- **المطوّر:** Omar KSA
- **التوزيع:** برنامج مجاني مغلق المصدر — القناة الرسمية: **Microsoft Store** *(سيُضاف الرابط الرسمي فور اعتماد المتجر)*
- **التواصل:** `subarid.browser@proton.me`

> **تنويه:** هذا المستودع مخصّص للشفافية والتوثيق العام وسياسة الخصوصية والأمان وتلقي الملاحظات. الكود المصدري للمتصفح محفوظ محلياً ومغلق المصدر ولا يُنشر هنا.

---

## لماذا Subarid؟

أغلب المتصفحات الحديثة تعمل كمنصات سحابية تجمع بيانات الاستخدام وتفتح اتصالات في الخلفية فور تشغيلها وتستهلك الذاكرة وكرت الشاشة حتى أثناء اللعب أو العمل الثقيل. بُني **Subarid** على مبدأ معاكس تماماً: كل بياناتك تبقى على جهازك، والمتصفح لا يتصل بالشبكة إلا عندما تطلب أنت زيارة موقع، مع أدوات مباشرة لخفض استهلاك الذاكرة وVRAM، وخزينة كلمات مرور مغلقة لا تعمل بالتعبئة العشوائية.

---

## أبرز المميزات

### الخصوصية والصمت الشبكي
- **صفر اتصالات صادرة أثناء الخمول:** تشغيل المتصفح دون تصفح خارجي—أو فتح ملفات `.html` محلية وعنوان `127.0.0.1`—لا يفتح أي اتصال شبكي صادر من `Subarid.exe` أو من عمليات `msedgewebview2.exe` التابعة له.
- **تقسية بيئة WebView2:** تعطيل فحص سمعة الروابط والملفات السحابي (`IsReputationCheckingRequired = FALSE`) وعزل تقارير الأعطال محلياً دون إرسالها لأي خادم (`IsCustomCrashReportingEnabled = TRUE`).
- **خدمة oDoH عند الطلب فقط:** عند تفعيلها، لا تبدأ عند تشغيل المتصفح بل تتهيأ فقط عند أول استعلام لنطاق خارجي فعلي.
- **حماية مدمجة من الإعلانات والتتبع:** مانع إعلانات ومتعقبات مدمج، وحجب للنوافذ المنبثقة، ومنع تتبع متوازن، وتقسيم لكوكيز وتخزين الطرف الثالث، وتقليل تسرب عنوان WebRTC المحلي وبصمة المتصفح.
- **التصفح الخاص وعزل الملفات المحلية:** الجلسات المتخفية (`InPrivate`) لا تحفظ سجلاً أو كوكيز في ملفك الرئيسي، وتبقى الملفات الشخصية المحلية معزولة عن بعضها على القرص.

### الحماية المحلية (دون إرسال روابطك لأي سحابة)
- **كشف التصيّد والنطاقات المقلّدة محلياً:** فحص عناوين `Punycode` وخدع `@` وتقليد العلامات التجارية داخل النطاقات الفرعية محلياً بالكامل على جهازك.
- **بوابة تأكيد قبل الكتابة للتحميلات الخطرة:** الملفات ذات الامتدادات المزدوجة (مثل `invoice.pdf.exe`) تتوقف قبل كتابة أي بايت على القرص مع رسالة تأكيد واضحة يكون الخيار الافتراضي الآمن فيها هو **لا/إلغاء** (دون كتابة أي بايت عند الرفض).
- **تقسية استقبال الروابط الخارجية:** يرفض المتصفح مدخلات سطر الأوامر الخطرة والروابط المبالغ في طولها ومسارات الشبكة (`UNC`) وتدفقات `NTFS ADS` ونقاط التوجيه (`Junctions`) والروابط الرمزية الخارجة عن النطاق.

### خزينة كلمات المرور (Vault V13)
لا يتعامل Subarid مع كلمات مرورك كحقل تعبئة مفتوح دائماً، بل كخزينة محلية معزولة داخل `vault.db`:
- **تشفير محلي قوي:** مبنية على اشتقاق المفاتيح بخوارزمية **Argon2id** ومبدأ **المعرفة المقسّمة (Split-Knowledge)** على قرصك المحلي فقط.
- **الفتح عند الطلب والمسح عند الإغلاق:** تبقى بياناتك مشفّرة على القرص، ولا تُفتح إلا برمزك الرئيسي حين تطلب ذلك، وتُمسح الأسرار المفتوحة من الذاكرة فور إغلاق المتصفح.
- **مقاومة التخمين:** تأخير تصاعدي مرتبط بالعملية (`2s -> 5s -> 15s` بعد 3 محاولات خاطئة متتالية) فوق تكلفة `Argon2id`، ولا يمكن التحايل عليه بإغلاق نافذة الخزينة وإعادة فتحها.
- **انتقال آمن من المتصفحات الأخرى:** استيراد ملفات `CSV` مع سقف آمن لحجم الحقول (`8 KB`) ودعم تمزيق ملف `CSV` الأصلي محلياً فور الاستيراد حتى لا تبقى كلمات مرورك كنص مكشوف على القرص.
- **ملاحظة مهمة:** لأن الخزينة محلية بالكامل وبمعرفة صفرية، **لا يمكن للمطوّر استعادة كلمة المرور الرئيسية إذا فُقدت**.

### الأداء واللغات والاستخدام اليومي
- **أوضاع تخفيف الموارد للألعاب والعمل الثقيل:** استرداد سريع للذاكرة عند إغلاق التبويبات، ووضع التبويب النشط الواحد (`1-Tab`)، وتقليل استهلاك `VRAM`، والوضع الصوتي لتشغيل الصوتيات في الخلفية دون إرهاق كرت الشاشة.
- **دعم أصلي للعربية (RTL) و12 لغة:** واجهات وقوائم وتحذيرات أمنية مصممة بشكل نظيف ومتقن من اليمين إلى اليسار.
- **مترجم مدمج للصفحات الديناميكية:** يترجم تطبيقات الويب الحديثة والجداول المتغيرة و`Shadow DOM` و`iframe` و`SVG` مع الحفاظ على أرقام الموديلات والتواريخ والأكواد التقنية كما هي.

---

## حدود الحماية والمسؤولية المشتركة
يوفر Subarid طبقات حماية محلية قوية، لكنه ليس درعاً سحرياً ضد إصابة نظام التشغيل أو كلمات المرور الضعيفة أو تجاوز التحذيرات الأمنية يدوياً. يُرجى الاطلاع على التفاصيل الكاملة في [`SECURITY.md`](SECURITY.md) و[`LICENSE`](LICENSE).

## الوثائق الرسمية
- **سياسة الخصوصية وحدود المسؤولية:** [`PRIVACY.md`](PRIVACY.md)
- **البنية الأمنية والإبلاغ عن الثغرات:** [`SECURITY.md`](SECURITY.md)
- **الرخصة والشروط القانونية وإخلاء المسؤولية:** [`LICENSE`](LICENSE)

## الدعم والإبلاغ
- **الملاحظات واقتراحات التطوير:** افتح تذكرة في قسم `Issues` بهذا المستودع.
- **البلاغات الأمنية أو استفسارات الخصوصية:** تواصل مباشرةً مع **Omar KSA** عبر `subarid.browser@proton.me` (يُرجى عدم نشر أي ثغرة أمنية علناً).
