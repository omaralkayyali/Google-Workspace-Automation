<!-- ═══════════════════════════════ HEADER ═══════════════════════════════ -->
<p align="center">
  <img src="./.github/assets/header.png" alt="Google Workspace Automation — Omar Alkayyali" width="100%" />
</p>

<p align="center">
  <a href="https://www.omaralkayyali.com/links">
    <img src="https://readme-typing-svg.demolab.com?font=Alexandria&weight=500&size=22&duration=3000&pause=900&color=9B5CFF&center=true&vCenter=true&width=760&lines=Google+Apps+Script+automation+systems;Finance+%E2%80%A2+Media+%E2%80%A2+Content+workflows;Turning+Sheets+%26+Forms+into+pipelines;Zero+manual+work%2C+one+trigger+at+a+time." alt="Typing animation" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Apps%20Script-Automation-1E3A8A?style=for-the-badge&logo=googleappsscript&logoColor=white&labelColor=0F0F13" alt="Google Apps Script" />
  <img src="https://img.shields.io/badge/Sheets-Data%20Layer-7B1FA2?style=for-the-badge&logo=googlesheets&logoColor=white&labelColor=0F0F13" alt="Google Sheets" />
  <img src="https://img.shields.io/badge/Forms-Capture-D32F2F?style=for-the-badge&logo=googleforms&logoColor=white&labelColor=0F0F13" alt="Google Forms" />
  <img src="https://img.shields.io/badge/Drive-Storage-9B5CFF?style=for-the-badge&logo=googledrive&logoColor=white&labelColor=0F0F13" alt="Google Drive" />
</p>

<p align="center">
  <img src="https://img.shields.io/github/last-commit/omaralkayyali/Google-Workspace-Automation?style=flat-square&label=Last%20commit&color=7B1FA2&labelColor=0F0F13" alt="Last commit" />
  <img src="https://img.shields.io/github/languages/top/omaralkayyali/Google-Workspace-Automation?style=flat-square&color=1E3A8A&labelColor=0F0F13" alt="Top language" />
  <img src="https://img.shields.io/github/repo-size/omaralkayyali/Google-Workspace-Automation?style=flat-square&label=Size&color=D32F2F&labelColor=0F0F13" alt="Repo size" />
  <img src="https://img.shields.io/badge/Arabic-RTL%20ready-A1A1AA?style=flat-square&labelColor=0F0F13" alt="Arabic support" />
</p>

<!-- ═══════════════════════════════ ABOUT ═══════════════════════════════ -->
<img src="./.github/assets/title-about.png" alt="About" width="100%" />

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      Production automation systems built with <b>Google Apps Script</b> for real teams — a finance department and a media/content team.<br /><br />
      Each module turns manual entry from <b>Google Forms</b> and <b>Sheets</b> into an event-driven pipeline: numbering vouchers, routing records into monthly sheets, consolidating ledgers, and sorting production trackers <b>without breaking links, notes or dropdown chips</b>.
    </td>
    <td width="50%" valign="top" dir="rtl" align="right">
      أنظمة أتمتة فعلية مبنية بـ <b>Google Apps Script</b> لفرق عمل حقيقية — قسم مالي وفريق إعلامي وصناعة محتوى.<br /><br />
      كل وحدة تحوّل الإدخال اليدوي من <b>Google Forms</b> و<b>Sheets</b> إلى مسار عمل تلقائي: ترقيم السندات، توزيع السجلات على أوراق شهرية، تجميع التقارير المالية، وفرز جداول متابعة الإنتاج <b>دون المساس بالروابط والملاحظات والقوائم المنسدلة</b>.
    </td>
  </tr>
</table>

<!-- ═══════════════════════════════ MODULES ═══════════════════════════════ -->
<img src="./.github/assets/title-modules.png" alt="Modules" width="100%" />

<table width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <h3>🧾 <a href="./finance-automation">Finance Automation</a></h3>
      <sub dir="rtl">نظام الأتمتة المالية</sub>
      <p>Payment & receipt vouchers, disbursement requests and a 12-month general ledger — fed straight from Google Forms.</p>
      <img src="https://img.shields.io/badge/Trigger-onFormSubmit-1E3A8A?style=flat-square&labelColor=0F0F13" alt="onFormSubmit" />
      <img src="https://img.shields.io/badge/Scripts-4-7B1FA2?style=flat-square&labelColor=0F0F13" alt="4 scripts" />
    </td>
    <td width="33%" valign="top" align="center">
      <h3>🎬 <a href="./Media-Workflow-Sorter">Media Workflow Sorter</a></h3>
      <sub dir="rtl">فرز سير العمل الإعلامي</sub>
      <p>Cleans ghost rows and re-orders a production tracker by status weight — keeping formatting, links and chips intact.</p>
      <img src="https://img.shields.io/badge/Trigger-onEdit-1E3A8A?style=flat-square&labelColor=0F0F13" alt="onEdit" />
      <img src="https://img.shields.io/badge/Scripts-1-7B1FA2?style=flat-square&labelColor=0F0F13" alt="1 script" />
    </td>
    <td width="33%" valign="top" align="center">
      <h3>🎯 <a href="./Content-Workflow-Manager">Content Workflow Manager</a></h3>
      <sub dir="rtl">إدارة سير عمل المحتوى</sub>
      <p>Format-preserving sorter, backups, an operations log and a drag-and-drop <b>Kanban board</b> inside Google Sheets.</p>
      <img src="https://img.shields.io/badge/Trigger-onEdit%20%2B%20onOpen-1E3A8A?style=flat-square&labelColor=0F0F13" alt="onEdit + onOpen" />
      <img src="https://img.shields.io/badge/UI-Kanban-D32F2F?style=flat-square&labelColor=0F0F13" alt="Kanban UI" />
    </td>
  </tr>
</table>

<details>
<summary><b>🧾 Finance Automation</b> — scripts & logic &nbsp;·&nbsp; <sub>تفاصيل النظام المالي</sub></summary>
<br />

| Script | Entry point | What it does |
|:--|:--|:--|
| [`PaymentVoucher.js`](./finance-automation/PaymentVoucher.js) | `onPaymentVoucherSubmit` | Payment voucher · سند صرف — assigns serial numbers starting at **6800** |
| [`ReceiptVoucher.js`](./finance-automation/ReceiptVoucher.js) | `onReceiptVoucherSubmit` | Receipt voucher · سند قبض — numbering from **2639** and routing into monthly sheets (`دخل يناير`…) |
| [`DisbursementRequest.js`](./finance-automation/DisbursementRequest.js) | `onDisbursementFormSubmit` | Disbursement request · طلب صرف — numbering from **1** and routing into `مصاريف <month>` sheets |
| [`GeneralFinancialReport.js`](./finance-automation/GeneralFinancialReport.js) | `onFormSubmit_Income` · `updateGeneralReport` | Aggregates income & expenses across all 12 months into the master `التقرير العام` sheet |

</details>

<details>
<summary><b>🎬 Media Workflow Sorter</b> — how it sorts &nbsp;·&nbsp; <sub>آلية الفرز</sub></summary>
<br />

1. **Purge** — scans bottom-up and deletes rows whose idea title (column `A`) is empty.
2. **Weighted sort** — writes a temporary helper column with a weight per status, sorts by it, then removes the helper column so links and chips survive.

Status lifecycle: `منتهي` → `يتم كتابة المحتوى` → `يتم التصميم` → `يتم المونتاج` → `يتم التصوير` → `لم تبدأ` → `مؤجل` → `ملغي` → `تم النشر`

</details>

<details>
<summary><b>🎯 Content Workflow Manager</b> — features &nbsp;·&nbsp; <sub>الميزات</sub></summary>
<br />

- **Fast repositioning** — only the edited row moves (`copyTo` keeps rich text, Drive links, notes and data validation).
- **Static vs. moveable columns** — IDs and formula columns (delay, days remaining) stay put while content columns move.
- **Kanban board** — `Kanban.html` sidebar with drag-and-drop between stages and live stats (total, published, delayed).
- **Backups & logs** — one hidden backup sheet (no clutter) and a dedicated operations log.
- **Menu** — adds a custom menu on open for the board, manual sort, full cleanup and backup.

Stages: `فكرة` → `قيد الكتابة` → `قيد التصميم` → `قيد المراجعة` → `بانتظار النشر` → `جاهز للنشر` → `تم النشر` → `مؤرشف`

</details>

<!-- ════════════════════════════ ARCHITECTURE ════════════════════════════ -->
<img src="./.github/assets/title-architecture.png" alt="Architecture" width="100%" />

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#141419','primaryTextColor':'#F5F5F5','primaryBorderColor':'#7B1FA2','lineColor':'#9B5CFF','secondaryColor':'#1E3A8A','tertiaryColor':'#0F0F13','fontFamily':'Alexandria, sans-serif'}}}%%
flowchart LR
    F["📝 Google Form"] -->|onFormSubmit| S["⚙️ Apps Script"]
    E["✏️ Sheet edit"] -->|onEdit| S
    S -->|serial numbers| R[("📊 Responses sheet")]
    S -->|route by month| M[("🗓️ Monthly sheets")]
    M -->|aggregate| G["📈 General report"]
    S -->|sort and clean| T[("🎬 Production tracker")]
    T <-->|drag and drop| K["🗂️ Kanban board"]
```

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      🧱 <b>Decoupled modules</b> — every folder is a standalone Apps Script project.<br />
      ⚡ <b>Event-driven</b> — runs on <code>onFormSubmit</code>, <code>onEdit</code> and <code>onOpen</code> triggers.<br />
      🔗 <b>Format-safe</b> — sorting never breaks links, notes or dropdown chips.<br />
      🔐 <b>Config abstraction</b> — real spreadsheet IDs are replaced with placeholders.
    </td>
    <td width="50%" valign="top" dir="rtl" align="right">
      🧱 <b>وحدات مستقلة</b> — كل مجلد مشروع Apps Script قائم بذاته.<br />
      ⚡ <b>قائم على الأحداث</b> — يعمل عبر مشغّلات <code>onFormSubmit</code> و<code>onEdit</code> و<code>onOpen</code>.<br />
      🔗 <b>حماية التنسيق</b> — الفرز لا يكسر الروابط والملاحظات والقوائم المنسدلة.<br />
      🔐 <b>فصل الإعدادات</b> — معرّفات الشيتات الحقيقية مستبدلة بقيم بديلة.
    </td>
  </tr>
</table>

<!-- ═════════════════════════════ TECH STACK ═════════════════════════════ -->
<img src="./.github/assets/title-stack.png" alt="Tech Stack" width="100%" />

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,html,css,gcp,github&theme=dark" alt="JavaScript, HTML, CSS, Google Cloud, GitHub" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google%20Apps%20Script-0F0F13?style=for-the-badge&logo=googleappsscript&logoColor=4285F4" alt="Google Apps Script" />
  <img src="https://img.shields.io/badge/Google%20Sheets-0F0F13?style=for-the-badge&logo=googlesheets&logoColor=34A853" alt="Google Sheets" />
  <img src="https://img.shields.io/badge/Google%20Forms-0F0F13?style=for-the-badge&logo=googleforms&logoColor=9B5CFF" alt="Google Forms" />
  <img src="https://img.shields.io/badge/Google%20Drive-0F0F13?style=for-the-badge&logo=googledrive&logoColor=FBBC04" alt="Google Drive" />
</p>

<!-- ═══════════════════════════ GETTING STARTED ═══════════════════════════ -->
<img src="./.github/assets/title-setup.png" alt="Getting Started" width="100%" />

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <ol>
        <li>Open the target Google Sheet → <b>Extensions → Apps Script</b>.</li>
        <li>Paste the module's script files (and <code>Kanban.html</code> for the Content Workflow Manager).</li>
        <li>Replace every <code>YOUR_..._ID_HERE</code> placeholder with your own spreadsheet IDs.</li>
        <li><b>Finance:</b> add an installable <i>On form submit</i> trigger for each entry function.</li>
        <li><b>Media / Content:</b> <code>onEdit</code> and <code>onOpen</code> run automatically — just reload the sheet.</li>
      </ol>
    </td>
    <td width="50%" valign="top" dir="rtl" align="right">
      <ol>
        <li>افتح الشيت المطلوب ← <b>الإضافات ← Apps Script</b>.</li>
        <li>الصق ملفات السكربت الخاصة بالوحدة (ومعها <code>Kanban.html</code> لنظام إدارة المحتوى).</li>
        <li>استبدل كل قيمة <code>YOUR_..._ID_HERE</code> بمعرّفات الشيتات الخاصة بك.</li>
        <li><b>النظام المالي:</b> أضف مشغّل <i>On form submit</i> لكل دالة إدخال.</li>
        <li><b>الميديا والمحتوى:</b> الدالتان <code>onEdit</code> و<code>onOpen</code> تعملان تلقائياً — أعد تحميل الشيت فقط.</li>
      </ol>
    </td>
  </tr>
</table>

<!-- ══════════════════════════════ SECURITY ══════════════════════════════ -->
<img src="./.github/assets/title-security.png" alt="Security" width="100%" />

> [!WARNING]
> Never commit real spreadsheet IDs, folder IDs, API keys or internal email addresses. Keep the `YOUR_..._ID_HERE` placeholders in the repository and set the real values only inside your Apps Script project.
>
> <sub dir="rtl">لا ترفع أبداً معرّفات الشيتات أو المجلدات الحقيقية أو المفاتيح أو عناوين البريد الداخلية. أبقِ القيم البديلة في المستودع، وضع القيم الحقيقية داخل مشروع Apps Script فقط.</sub>

<!-- ════════════════════════════ LET'S CONNECT ════════════════════════════ -->
<img src="./.github/assets/title-connect.png" alt="Let's Connect" width="100%" />

<p align="center">
  Need an automation for your team's workflow? Let's build it together. 🚀<br />
  <sub dir="rtl">عندك شغل يدوي متكرر؟ خلّينا نأتمته سوا</sub>
</p>

<p align="center">
  <a href="https://www.omaralkayyali.com/links"><img src="https://img.shields.io/badge/-omaralkayyali.com-0F0F13?style=for-the-badge&logo=googlechrome&logoColor=9B5CFF" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/omaralkayyali"><img src="https://img.shields.io/badge/-LinkedIn-0F0F13?style=for-the-badge&logo=linkedin&logoColor=2F55D4" alt="LinkedIn" /></a>
  <a href="mailto:omaralkayyali.m@gmail.com"><img src="https://img.shields.io/badge/-omaralkayyali.m@gmail.com-0F0F13?style=for-the-badge&logo=gmail&logoColor=D32F2F" alt="Email" /></a>
  <a href="https://github.com/omaralkayyali"><img src="https://img.shields.io/badge/-GitHub-0F0F13?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<p align="center">
  <img src="./.github/assets/footer.png" alt="Building useful software, one commit at a time." width="100%" />
</p>
