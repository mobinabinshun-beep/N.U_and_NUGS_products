# N.U_and_NUGS_products — نمایه و رجیستر محصولات N.U و NUGS

## NUGS governance and repository workflow

The canonical NUGS-wide rules are maintained in the [NUGS Protocol Registry](https://github.com/mobinabinshun-beep/Repository-of-protocols-principles-norms-manifestos-and-rules-for-the-Game-N.U-Studio-project.). All repositories registered as part of NUGS, including this repository, follow [NUGS-MAINLINE-ONLY-001](https://github.com/mobinabinshun-beep/Repository-of-protocols-principles-norms-manifestos-and-rules-for-the-Game-N.U-Studio-project./blob/main/01-PROTOCOL-REGISTRY/NUGS-MAINLINE-ONLY-001-fa.md): use only the existing `main` branch; do not create branches, clones, forks, worktrees, mirrors, parallel PR workflows, or alternate development paths. Make changes directly and sequentially on `main`. The Protocol Registry is the source for policy text and ratification status; this repository remains canonical for its own specialist content. If a safe direct change on `main` is not possible, stop that change and report the blocker rather than creating a parallel path.


- شناسهٔ نقش پیشنهادی: `NU-NUGS-PRODUCT-REGISTRY-001`
- نقش: **N.U & NUGS Product Portfolio / Product Index**
- وضعیت: `PROVISIONAL / INITIAL-DOCUMENTATION / NO-PRODUCT-DATA-AUDITED`
- دامنهٔ پیشنهادی: فهرست و نمایهٔ محصولات، بازی‌ها، داستان‌ها، کمیک‌ها و تولیدات رسانه‌ای N.U و NUGS، با تفکیک مالکیت و بخش.
- مرجع مسیریابی NUGS: [NUGS Map](https://github.com/mobinabinshun-beep/NU-Game-Studio-s-representative-repository-NUGS.Map-)

## مأموریت پیشنهادی

این مخزن به‌عنوان نمایهٔ سطح پورتفولیو برای شناسایی و ارجاع محصولات N.U و NUGS تعریف می‌شود. هر محصول باید شناسهٔ پایدار، نام canonical، مالک/بخش، نوع رسانه، وضعیت چرخهٔ عمر، brief، نسخه، مرجع دانش و پیوند به مخازن تخصصی خودش داشته باشد.

این مخزن **محل اجرای بازی، نگهداری وزن مدل، فایل‌های runtime، ابزارها، دارایی‌های canonical یا دانش تفصیلی نیست**. تا زمان تکمیل ممیزی ساختار و تأیید مالک، این نقش provisional است و هیچ محصولی صرفاً با ثبت در اینجا تأییدشده یا منتشرشده محسوب نمی‌شود.

## مرزبندی منابع canonical

| حوزه | مرجع |
|---|---|
| نمایهٔ سطح پورتفولیو و پیوند محصول | همین مخزن، پس از تأیید نقش |
| نقشه و مسیریابی NUGS | [NUGS Map](https://github.com/mobinabinshun-beep/NU-Game-Studio-s-representative-repository-NUGS.Map-) |
| دانش، کاتالوگ‌های تخصصی و منابع | [Danesh NUGS](https://github.com/mobinabinshun-beep/Danesh-NU-Library-Repository-NUGS) |
| هویت و دارایی‌های بصری بازی | [NU-Core-Reservoir-NUGS](https://github.com/mobinabinshun-beep/NU-Core-Reservoir-NUGS) |
| موتور، runtime و ساخت محصول | [NU-Motor-Reservoir-NUGS](https://github.com/mobinabinshun-beep/NU-Motor-Reservoir-NUGS) |
| مغز و برنامه‌ریزی تولید | [NU-Brain](https://github.com/mobinabinshun-beep/NU-Brain-Repository-NUGS) |
| ابزارهای ساخت و تست | [N.U_G_S_Tools](https://github.com/mobinabinshun-beep/N.U_G_S_Tools) |
| آزمون و شواهد | [Manual-Testing-and-Reporting-Log](https://github.com/mobinabinshun-beep/Manual-Testing-and-Reporting-Log) |
| تصمیم‌ها و تأییدها | [Repository](https://github.com/mobinabinshun-beep/Repository) |

## مسیر محصول

`Human brief → MAYA.NUGS-M.N → Agent → AI/model → approved tools → product-specific canonical repositories → QA evidence → human approval → product portfolio index`

ثبت نمایه با تولید، build، تست، تأیید یا انتشار محصول یکی نیست. هر وضعیت باید با شواهد مستقل پشتیبانی شود.

## حداقل رکورد پیشنهادی محصول

- `product_id` و `canonical_name`
- `owner_division` و `product_type`
- `lifecycle_state`: IDEA / BRIEF / SPECIFIED / BUILD / QA / APPROVED / RELEASED / RETIRED
- خلاصهٔ هدف، مخاطب و تجربهٔ مورد انتظار
- پیوندهای canonical برای دانش، دارایی، runtime، ابزار و QA
- وابستگی‌ها، پلتفرم و محدودیت‌های منابع
- نسخه، تاریخ بازبینی، مالک و approval/evidence references

## محدودیت‌ها

- N.U و NUGS در یک فهرست می‌توانند نمایه شوند، اما مالکیت، مجوز، داده و مرزهای سازمانی آن‌ها ادغام نمی‌شود.
- این مخزن مجوز دسترسی به داده‌های سازمان N.U یا فرمان‌دهی به مخازن دیگر ایجاد نمی‌کند.
- محصول یا داستان فاقد منبع و وضعیت روشن، به‌عنوان خروجی تأییدشده معرفی نمی‌شود.
- فایل‌های ورودی ناشناخته اجرا نمی‌شوند؛ provenance و مجوز باید ثبت شود.
- هیچ sync، workflow، انتشار یا اتوماسیون با این سند فعال نمی‌شود.

## وضعیت فعلی

در زمان تعیین این نقش، محتوای مخزن فقط عنوان اولیهٔ README بوده است. بنابراین نقش بالا بر اساس نام مخزن و هدف اعلام‌شده پیشنهاد شده و **برای تبدیل‌شدن به نقش CONFIRMED، به بازبینی و تأیید مالک و تعریف schema/ساختار کاتالوگ نیاز دارد**.


## ارتباط با زنجیرهٔ MAYA در NUGS
- [MAYA.NUGS-M.N](https://github.com/mobinabinshun-beep/Maya_Agent_MAYA.NUGS-M.N-_NUGS) — مالک brief-to-mission، هماهنگی و یکپارچه‌سازی خروجی‌های NUGS.
- [Agents_NUGS](https://github.com/mobinabinshun-beep/Agents_NUGS) — رجیستر عامل‌های تولید/تحلیل/QA و قرارداد handoff.
- [AIs_NUGS](https://github.com/mobinabinshun-beep/AIs_NUGS) — کاتالوگ مدل‌هایی که عامل‌ها بر اساس capability انتخاب می‌کنند.
- [NUGS Map — routing ماشین‌خوان](https://github.com/mobinabinshun-beep/NU-Game-Studio-s-representative-repository-NUGS.Map-/blob/main/routes/MAYA-NUGS-OPERATIONAL-ROUTING-v1.json) — مسیر کامل از brief تا evidence و نمایهٔ محصول.

برای هر بازی/داستان/کمیک/ویدیو، این نمایه فقط شناسه، مالک بخش، نوع رسانه، lifecycle و ارجاع‌ها را ثبت می‌کند. فایل‌های محتوا و assetها در مخازن canonical مربوط باقی می‌مانند. ثبت محصول تا زمانی که مالک، منبع، وضعیت QA و approval ثبت نشده باشد به‌عنوان RELEASED یا APPROVED نمایش داده نمی‌شود.


## Routing جاری تولید محصول
- [قرارداد گردش‌کار MAYA v2](https://github.com/mobinabinshun-beep/NU-Game-Studio-s-representative-repository-NUGS.Map-/blob/main/governance/MAYA-NUGS-OPERATIONAL-WORKFLOW-002-fa.md)
- [Routing ماشین‌خوان v2](https://github.com/mobinabinshun-beep/NU-Game-Studio-s-representative-repository-NUGS.Map-/blob/main/routes/MAYA-NUGS-OPERATIONAL-ROUTING-v2.json)

نمایهٔ محصول پس از وجود شناسه، مالک، منبع canonical، QA و approval به‌روزرسانی می‌شود. برای بازی، داستان، کمیک و ویدیو، این مخزن فقط index است؛ تولید و runtime در مخازن تخصصی باقی می‌ماند. وضعیت نقش این مخزن همچنان PROVISIONAL است.
