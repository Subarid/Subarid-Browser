# Security Architecture & Vulnerability Disclosure — Subarid Browser

- **Maintainer:** Omar KSA
- **Security Contact:** `subarid.browser@proton.me`
- **Supported Version:** `v1.2.6` (Windows x64)

Subarid Browser is designed to be auditable from the outside—even as a closed-source binary—using standard Windows inspection tools (`dumpbin`, Process Explorer, TCPView, Wireshark, and SQLite verification).

---

## 1. Verifiable Binary & Runtime Hardening (`v1.2.6`)

Security researchers and system administrators can independently verify the following properties on the official Release `Subarid.exe` binary:

- **7/7 PE Binary Mitigations (`dumpbin /HEADERS /LOADCONFIG`):**
  - `HIGHENTROPYVA` (64-bit high-entropy ASLR)
  - `DYNAMICBASE` (ASLR)
  - `NXCOMPAT` (DEP)
  - `GUARD_CF` (Control Flow Guard)
  - `CETCOMPAT` (Intel CET Shadow Stack compatibility)
  - `EH Continuation` metadata
  - `DependentLoadFlag = 0x800` (`LOAD_LIBRARY_SEARCH_SYSTEM32` — prevents DLL planting/hijacking from the application or Downloads folder)
- **Minimal, System32-Only Import Surface (`dumpbin /IMPORTS`):** `Subarid.exe` imports exactly 18 Windows System32 DLLs (`bcrypt.dll` ordered before `ncrypt.dll`), with zero third-party DLLs in its import table and zero RSDS/PDB debug symbol records or local build paths embedded in the Release binary.
- **Silent Network Verification:** Under idle startup, loopback (`127.0.0.1`), and local `.html` viewing, both `Subarid.exe` and child `msedgewebview2.exe` processes open **0 outbound network sockets**.
- **CLI & External Launch Hardening:** External launch arguments reject oversized payloads, malformed encodings, control characters, unsafe schemes (`javascript:`, `data:`, `vbscript:`), UNC network paths, NTFS Alternate Data Streams (ADS), junctions, and out-of-scope symlinks fail-closed.
- **Vault V13 Security Properties:** Local encrypted SQLite database (`vault.db`) using Argon2id key derivation and split-knowledge design; explicit on-demand unlock; automatic memory wipe on browser exit; process-scoped progressive unlock backoff (`2s -> 5s -> 15s` cap after 3 consecutive failed attempts); 8 KB per-field CSV import cap and local CSV file shredding support.
- **On-Device Web Protections:** Local phishing/homograph/brand-in-subdomain detection, pre-write confirmation gate for high-risk double-extension downloads (0 bytes written if declined), WebView2 Balanced tracking prevention, `ThirdPartyStoragePartitioning`, `PartitionedCookies`, and WebRTC local-IP leak mitigation.

---

## 2. Threat Model & Explicit Non-Goals (What Subarid Cannot Prevent)

Honest security engineering requires stating boundaries clearly. Subarid protects your browsing session and local vault against passive network tracking, browser telemetry, common web phishing/download tricks, and casual offline disk inspection—**it is not a magic shield against an already compromised operating system or risky user decisions.**

Explicitly **out of scope** for any user-mode browser (including Subarid):
- **Compromised Host OS / Malware:** Active keyloggers, info-stealers, screen scrapers, rootkits, or malicious programs running under your Windows account or Administrator privileges can observe input or memory while the vault is unlocked.
- **User-Approved Actions:** Manually clicking "Yes/Continue" past phishing or double-extension download warnings, executing untrusted downloaded binaries, or typing credentials into a fraudulent site despite warnings.
- **Weak or Compromised Master Passwords:** Choosing a guessable master password or reusing it elsewhere weakens offline vault resistance.
- **Upstream Engine Zero-Days:** Rendering and JavaScript execution rely on the Windows-managed Microsoft Edge WebView2 Runtime; keep Windows and WebView2 Runtime up to date.
- **Traffic Correlation / Anonymity Against State Adversaries:** Subarid is a privacy-hardened daily browser, not an onion-routing anonymity network like Tor.

---

## 3. Responsible Vulnerability Disclosure

If you discover a security vulnerability in Subarid Browser, please report it privately rather than opening a public GitHub issue:

1. **Email:** Send details to `subarid.browser@proton.me` with the subject `[SECURITY] Subarid v1.2.6 - <short summary>`.
2. **Include:** Affected version, step-by-step reproduction instructions, observed vs. expected behavior, and (if relevant) proof-of-concept payloads or network captures.
3. **Response Target:** Acknowledgment within **72 hours**, followed by severity triage and coordinated fix timeline before public disclosure.

Please test only against your own local machine and isolated test profiles. Do not attempt unauthorized access against third-party services.

---

# البنية الأمنية وسياسة الإبلاغ عن الثغرات — متصفح Subarid

- **المطوّر:** Omar KSA
- **بريد الأمان:** `subarid.browser@proton.me`
- **الإصدار المدعوم:** `v1.2.6` (Windows x64)

## 1. خصائص تقسية قابلة للتحقق المستقل
حتى بكونه مغلق المصدر، يمكن لأي باحث أمني التحقق من خصائص Subarid باستخدام أدوات فحص Windows القياسية (`dumpbin` و`TCPView` و`Wireshark`):
- **تقسية ثنائي PE الكاملة (7/7 عبر `dumpbin /HEADERS /LOADCONFIG`):** تفعيل `HIGHENTROPYVA` و`DYNAMICBASE` و`NXCOMPAT` و`GUARD_CF` و`CETCOMPAT` و`EH Continuation` وعلم `DependentLoadFlag 0x800` لمنع حقن مكتبات DLL من خارج `System32`.
- **سطح استيراد نظيف ومحدود (`dumpbin /IMPORTS`):** يستورد `Subarid.exe` بالضبط 18 مكتبة من `System32` فقط (`bcrypt.dll` قبل `ncrypt.dll`) دون أي مكتبات طرف ثالث في جدول استيراده، ودون أي سجلات تنقيح (`RSDS/PDB`) أو مسارات بناء محلية داخل النسخة النهائية.
- **صمت شبكي قابل للقياس:** صفر اتصالات صادرة من `Subarid.exe` و`msedgewebview2.exe` أثناء الخمول أو فتح الملفات المحلية وعنوان `127.0.0.1`.
- **أمان الخزينة والتحميلات وسطر الأوامر:** تشفير محلي بـ `Argon2id` مع تأخير تصاعدي مرتبط بالعملية (`2s -> 5s -> 15s` بعد 3 محاولات خاطئة متتالية) ومسح للذاكرة عند الإغلاق، ورفض مدخلات سطر الأوامر الخطرة (`UNC` و`ADS` ونقاط التوجيه والروابط الرمزية)، وإيقاف التحميلات ذات الامتدادات المزدوجة قبل كتابة أي بايت على القرص.

## 2. حدود الحماية (ما لا يمكن لأي متصفح منعه وحده)
المتصفح طبقة دفاع قوية لكنه **ليس حماية سحرية** تغني عن وعي المستخدم وسلامة النظام. تقع الحالات التالية خارج نطاق حماية أي متصفح يعمل في وضع المستخدم:
- **إصابة نظام Windows نفسه:** وجود برمجيات خبيثة أو مسجلات ضغطات مفاتيح أو برامج سرقة بيانات على الجهاز تمنح المهاجم قدرة قراءة ما تكتبه أثناء فتح الخزينة.
- **قرارات المستخدم المباشرة:** تجاوز تحذيرات التصيّد أو التحميلات الخطرة يدوياً، أو تشغيل ملفات تنفيذية غير موثوقة.
- **كلمة المرور الضعيفة:** اختيار كلمة مرور رئيسية سهلة التخمين للخزينة.
- **ثغرات محرك العرض العلوي:** يعتمد عرض الصفحات على `Microsoft Edge WebView2 Runtime`، لذا يجب إبقاء تحديثات Windows مفعّلة دائماً.
- **إخفاء الهوية عبر الشبكات المعقدة:** Subarid متصفح خصوصية يومي مُقسّى وليس شبكة توجيه مجهولة الهوية مثل Tor.

## 3. الإبلاغ المسؤول عن الثغرات
عند اكتشاف أي ثغرة أمنية، يُرجى عدم نشرها علناً في قسم `Issues`، وإرسال تقرير خاص إلى `subarid.browser@proton.me` بالعنوان `[SECURITY] Subarid v1.2.6 - <ملخص قصير>` يتضمن الإصدار وخطوات إعادة الإنتاج الدقيقة. نلتزم بتأكيد الاستلام خلال **72 ساعة** والتنسيق لإصلاح الثغرة قبل أي إفصاح علني. يُرجى قصر جميع الاختبارات على جهازك المحلي وملفات اختبار معزولة فقط دون استهداف أي جهات خارجية.
