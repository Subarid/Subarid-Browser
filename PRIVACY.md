# Privacy Policy — Subarid Browser

- **Effective Date:** December 18, 2026
- **Applies To:** Subarid Browser for Windows (v1.2.6 and later)
- **Developer:** Omar KSA
- **Contact:** `subarid.browser@proton.me`

Subarid Browser does not collect, store, sell, or transmit your personal data. There are no user accounts, no cloud synchronization servers, no analytics pipelines, and no telemetry endpoints operated by the developer.

This policy explains what stays on your device, what network connections Subarid makes when you browse, where the boundary sits between Subarid and third-party components, and what remains the user's responsibility.

---

## 1. Information We Do Not Collect

Subarid does not collect or transmit any of the following:
- Browsing history, bookmarks, open tabs, or download lists
- Search queries or form inputs
- Passwords or vault contents
- Device identifiers, IP addresses, or hardware fingerprints
- Usage metrics, diagnostics, or automated crash reports

Because the developer collects no personal data, none is shared with advertisers, data brokers, or third parties.

---

## 2. Network Behavior & Transparency

Subarid is engineered to stay silent on the network until you explicitly ask it to connect:

- **Zero Idle Outbound Connections:** Starting Subarid without navigating externally—or viewing local `.html` files and loopback (`127.0.0.1`) pages—initiates zero outbound network connections from both `Subarid.exe` and its child `msedgewebview2.exe` processes.
- **Hardened WebView2 Settings:** Subarid explicitly disables cloud URL/file reputation lookups (`IsReputationCheckingRequired = FALSE`) and isolates crash reporting locally (`IsCustomCrashReportingEnabled = TRUE`, with no upload destination).
- **Oblivious DNS-over-HTTPS (oDoH):** When enabled, oDoH initializes lazily only upon your first external domain request—fetching the target HPKE configuration from `odoh.cloudflare-dns.com` and forwarding encrypted RFC 9230 DNS queries through the default oDoH relay `odoh-relay.edgecompute.app` (so the target never sees your IP address and the relay never sees your plaintext query). Both endpoints are configurable under Settings -> Privacy -> Advanced. It never connects eagerly at startup.
- **Websites, Search & User-Initiated Features:** When you visit a website, run a search, or manually trigger an online feature—such as page or selection translation (when you choose Translate, the page's text is sent to `translate.googleapis.com`, and that tab keeps translating the pages you open in it until you choose Show original)—your browser sends only the request required to complete that action directly to the chosen service. Those external services are governed by their own privacy policies.
- **Optional Support Link:** The "Support Subarid" link (New Tab page, Settings, main menu) opens the developer's PayPal payment page only when you click it. Subarid sends nothing to PayPal on its own; any payment happens on PayPal's site under PayPal's own privacy policy.

---

## 3. Data Stored Locally on Your Device

All persistent browser data is stored strictly on your Windows machine inside your local user data directory (`%LOCALAPPDATA%\Subarid`, or the equivalent Windows package local data folder when installed via Microsoft Store):

- **Password Vault (V13):** Credentials are stored locally in an encrypted SQLite database (`vault.db`) protected with Argon2id key derivation and a split-knowledge architecture. The vault unlocks only on explicit demand, enforces progressive unlock backoff (`2s -> 5s -> 15s` after 3 consecutive failed attempts), and clears unlocked secrets from memory when the browser closes. When importing passwords from a CSV file, Subarid enforces an 8 KB per-field limit and supports immediate local overwriting (shredding) of the source CSV file after import.
- **Browser Data:** Bookmarks, settings, local profiles, and local browsing history remain solely on your disk in local database and configuration files.
- **InPrivate Sessions:** Private browsing sessions are isolated and do not persist history, cookies, or session data to your main profile after closing.

---

## 4. On-Device Security & Tracking Protections

Subarid's built-in security mechanisms run entirely on your device without querying external cloud services:

- **Phishing & Download Checks:** Detection of homograph/Punycode domains, lookalike brand impersonation (including brand-in-subdomain patterns), and pre-write confirmation prompts for high-risk double-extension downloads are evaluated locally.
- **Tracking & Fingerprint Defenses:** Built-in ad/tracker filtering, popup blocking, WebView2 Balanced tracking prevention, third-party cookie and storage partitioning (`ThirdPartyStoragePartitioning` and `PartitionedCookies`), WebRTC local-IP leak mitigation, and session-scoped Canvas/Audio/WebGL fingerprint mitigation operate locally.

---

## 5. System & Third-Party Boundaries

Subarid runs on top of the Microsoft Edge WebView2 Runtime provided by Windows and is distributed officially through the Microsoft Store. While Subarid hardens its own browser environment to eliminate telemetry and cloud reputation lookups, Windows, WebView2 Runtime updates, and Microsoft Store installation/platform services are operated independently by Microsoft under Microsoft's own privacy statement.

---

## 6. Your Control & Data Deletion

Because all data lives exclusively on your computer, you have complete physical control over it:
- You can clear browsing data, remove vault entries, or reset settings directly inside Subarid.
- To erase all Subarid data permanently, close the browser and either uninstall Subarid via Windows Settings (for Microsoft Store installs) and/or delete `%LOCALAPPDATA%\Subarid`.

---

## 7. Security Limitations & User Responsibility

Subarid Browser implements strong local security and privacy defenses, but **no browser or software can guarantee absolute immunity** against all cyber threats. Security is a shared responsibility, and Subarid is provided on an **"AS IS"** basis without warranties of complete protection against compromise.

The developer (**Omar KSA**) is not responsible for data loss, unauthorized access, or security incidents resulting from user actions or factors outside Subarid's control, including:
- **Bypassing Security Warnings:** Choosing to proceed past phishing, homograph, or high-risk double-extension download warnings, or voluntarily entering sensitive information on untrusted websites (social engineering).
- **Compromised Operating System:** Malware, keyloggers, info-stealers, remote access tools, or administrative-level compromises already present on the user's Windows device.
- **Vault Master Password Management:** Choosing a weak or reused master password, exposing it to others, or losing it. Because the Password Vault is strictly local and zero-knowledge, **lost master passwords cannot be recovered** by the developer.
- **Third-Party Content & Downloads:** Files downloaded and executed by the user, third-party websites visited, or local network/ISP tampering outside encrypted channels.

For full warranty disclaimers and limitation of liability terms, refer to the `LICENSE` file in this repository.

---

## 8. Children's Privacy

Subarid does not collect personal information from anyone, including children under the age of 13 (or the applicable age of digital consent in your jurisdiction).

---

## 9. Policy Updates & Contact

If future versions introduce any feature that changes how data or network connections are handled, this document will be updated in this repository before that release ships, with a revised effective date at the top.

For privacy questions, technical verification inquiries, or security disclosures, contact:
- **Omar KSA** — `subarid.browser@proton.me`

---

# سياسة الخصوصية — متصفح Subarid

- **تاريخ السريان:** 18 ديسمبر 2026
- **النطاق:** متصفح Subarid لنظام Windows (الإصدار 1.2.6 وما بعده)
- **المطوّر:** Omar KSA
- **التواصل:** `subarid.browser@proton.me`

لا يجمع متصفح **Subarid** بياناتك الشخصية ولا يخزّنها على خوادم خارجية ولا يبيعها أو يشاركها مع أي جهة. لا توجد حسابات مستخدمين، ولا مزامنة سحابية، ولا أدوات تحليل استخدام أو تتبع مدمجة في المتصفح.

توضح هذه السياسة بوضوح ما يبقى على جهازك، وما يجري على الشبكة عند التصفح، والحدود التقنية الفاصلة بين المتصفح ومكونات نظام التشغيل، ومسؤولية المستخدم.

## 1. البيانات التي لا نجمعها
لا يجمع Subarid ولا يرسل أياً من الآتي: سجل التصفح، الإشارات المرجعية، التبويبات، التنزيلات، استعلامات البحث، محتويات الخزينة أو كلمات المرور، معرّفات الجهاز، أو تقارير الأعطال التلقائية.

## 2. السلوك الشبكي والشفافية
- **صفر اتصالات صادرة في الخمول:** تشغيل Subarid دون زيارة مواقع خارجية—أو فتح ملفات `.html` محلية وعنوان `127.0.0.1`—لا ينشئ أي اتصال شبكي صادر من `Subarid.exe` أو من عمليات `msedgewebview2.exe` التابعة له.
- **تقسية بيئة WebView2:** يعطّل المتصفح صراحةً فحص سمعة الروابط والملفات السحابي (`IsReputationCheckingRequired = FALSE`) ويعزل تقارير الأعطال محلياً دون إرسالها لأي خادم (`IsCustomCrashReportingEnabled = TRUE`).
- **خدمة oDoH عند الطلب فقط:** عند تفعيلها، لا تتهيأ `oDoH` عند تشغيل المتصفح، بل تبدأ فقط عند أول استعلام لنطاق خارجي فعلي؛ حيث تجلب إعدادات التشفير من `odoh.cloudflare-dns.com` وتُمرّر استعلامات DNS المشفّرة (`RFC 9230`) عبر مرحّل `odoh-relay.edgecompute.app` الافتراضي (بحيث لا يرى الهدف عنوان IP الخاص بك، ولا يرى المرحّل نص الاستعلام)، وكلا العنوانين قابل للتخصيص من «الإعدادات — الخصوصية — خيارات متقدمة».
- **المواقع والخدمات الخارجية والميزات اليدوية:** عند زيارتك لموقع أو استخدام محرك بحث أو تشغيل ميزة تتطلب اتصالاً بالإنترنت يدوياً—مثل ترجمة الصفحة أو النص المحدد (عند اختيارك ترجمة الصفحة يُرسل نصها إلى `translate.googleapis.com`، ويواصل التبويب ترجمة الصفحات التي تفتحها فيه حتى تختار إظهار الأصل)—يرسل المتصفح الطلب اللازم لتنفيذ ذلك الإجراء مباشرةً إلى الجهة المختارة، وتخضع تلك الخدمات لسياسات الخصوصية الخاصة بها.
- **رابط الدعم الاختياري:** رابط «ادعم Subarid» في صفحة التبويب الجديد والإعدادات والقائمة يفتح صفحة الدفع في PayPal فقط حين تضغطه، ولا يرسل Subarid أي شيء إلى PayPal من تلقاء نفسه؛ وأي دفع يتم داخل موقع PayPal ويخضع لسياسة الخصوصية الخاصة به.

## 3. البيانات المخزنة محلياً على جهازك
تُحفظ بياناتك حصراً على قرصك المحلي داخل مجلد بيانات المستخدم (`%LOCALAPPDATA%\Subarid`، أو مجلد البيانات المحلي المعادل لحزمة التطبيق عند التثبيت من Microsoft Store):
- **خزينة كلمات المرور (V13):** تُشفَّر محلياً داخل `vault.db` باستخدام خوارزمية `Argon2id` ومبدأ المعرفة المقسّمة، ولا تُفتح إلا عند طلبك الصريح، وتطبّق تأخيراً تصاعدياً عند تكرار كلمة المرور الخاطئة (`2s -> 5s -> 15s` بعد 3 محاولات خاطئة متتالية)، وتُمسح البيانات المفتوحة من الذاكرة فور إغلاق المتصفح. كما يطبّق المتصفح سقف `8 KB` لكل حقل عند استيراد `CSV` ويدعم تمزيق الملف المصدر محلياً فور الاستيراد.
- **بيانات المتصفح:** الإشارات المرجعية والإعدادات والملفات الشخصية والسجل المحلي تبقى على قرصك فقط داخل قواعد البيانات وملفات الإعدادات المحلية.
- **جلسات التصفح الخاص (`InPrivate`):** الجلسات المتخفية معزولة ولا تحفظ سجلاً أو كوكيز أو بيانات جلسة في ملفك الرئيسي بعد إغلاقها.

## 4. الحماية المحلية ومكافحة التتبع على الجهاز
تعمل آليات الحماية المدمجة في Subarid محلياً 100% دون إرسال روابطك أو ملفاتك لأي سحابة:
- **فحص التصيّد والتحميلات:** رصد نطاقات `Punycode` وتقليد العلامات التجارية (بما فيها النطاقات الفرعية)، وإيقاف التحميلات ذات الامتدادات المزدوجة بطلب تأكيد قبل الكتابة على القرص.
- **مكافحة التتبع والبصمة:** حجب الإعلانات والمتعقبات والنوافذ المنبثقة، ومنع التتبع المتوازن، وتقسيم كوكيز وتخزين الطرف الثالث (`ThirdPartyStoragePartitioning` و`PartitionedCookies`)، وتقليل تسرب عنوان WebRTC المحلي وبصمة Canvas وAudio وWebGL لكل جلسة.

## 5. حدود نظام التشغيل والمكونات الخارجية
يعتمد Subarid على بيئة `Microsoft Edge WebView2 Runtime` المدمجة في ويندوز ويُوزَّع رسمياً عبر متجر مايكروسوفت (`Microsoft Store`). وبينما يعطّل Subarid القياسات عن بُعد وفحص السمعة السحابي داخل بيئته الخاصة، فإن نظام Windows وتحديثات WebView2 Runtime وخدمات متجر مايكروسوفت تُدار بشكل مستقل من قِبل مايكروسوفت وتخضع لبيان الخصوصية الخاص بها.

## 6. التحكم الكامل وحذف البيانات
يمكنك مسح بيانات التصفح أو الخزينة من داخل الإعدادات في أي وقت. ولحذف جميع بيانات المتصفح نهائياً من جهازك، أغلق Subarid ثم أزل تثبيته من إعدادات Windows (لنسخة Microsoft Store) و/أو احذف المجلد `%LOCALAPPDATA%\Subarid`.

## 7. حدود الحماية ومسؤولية المستخدم وإخلاء المسؤولية
يطبّق متصفح **Subarid** طبقات حماية وخصوصية محلية متقدمة، إلا أنه **لا يوجد متصفح أو برنامج يمنح مناعة مطلقة أو «حماية سحرية»** ضد جميع التهديدات السيبرانية. الأمان مسؤولية مشتركة، ويُقدَّم المتصفح **«كما هو» (AS IS)** دون أي ضمان لعدم التعرض للاختراق في جميع الظروف.

لا يتحمّل المطوّر (**Omar KSA**) أي مسؤولية عن فقدان البيانات أو الاختراقات الناتجة عن تصرفات المستخدم أو عوامل خارجة عن نطاق المتصفح، ويشمل ذلك على سبيل المثال لا الحصر:
- **تجاوز التحذيرات الأمنية:** اختيار المتابعة رغم تحذيرات التصيّد أو النطاقات المقلّدة أو التحميلات ذات الامتدادات المزدوجة، أو إدخال بيانات حساسة طوعاً في مواقع غير موثوقة (الهندسة الاجتماعية).
- **إصابة نظام التشغيل:** وجود برمجيات خبيثة أو مسجلات ضغطات مفاتيح (Keyloggers) أو سرّاق بيانات أو اختراق على مستوى نظام Windows نفسه.
- **إدارة كلمة مرور الخزينة:** اختيار كلمة مرور رئيسية ضعيفة أو مشاركتها أو نسيانها؛ ونظراً لأن الخزينة محلية بالكامل وبمعرفة صفرية، **يستحيل على المطوّر استعادة كلمة المرور المفقودة أو فك تشفير بياناتك**.
- **الملفات والمواقع الخارجية:** تشغيل ملفات قام المستخدم بتحميلها من الإنترنت، أو التعامل مع مواقع خارجية غير آمنة.

تخضع الشروط القانونية الكاملة لإخلاء الضمان وتحديد المسؤولية لبنود ملف **`LICENSE`** المرفق في هذا المستودع.

## 8. خصوصية الأطفال
لا يجمع Subarid أي معلومات شخصية من أي مستخدم، بمن في ذلك الأطفال دون سن 13 عاماً (أو سن الموافقة الرقمية المعمول به في بلدك).

## 9. التحديثات والتواصل
عند إضافة أي ميزة مستقبلية تؤثر على البيانات أو الاتصالات الشبكية، ستُحدَّث هذه الصفحة قبل طرح الإصدار الجديد مع تحديث تاريخ السريان في الأعلى. لأي استفسار يتعلق بالخصوصية أو الأمن السيبراني:
- **Omar KSA** — `subarid.browser@proton.me`
