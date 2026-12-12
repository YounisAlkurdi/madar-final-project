# أكاديمية مدار للمهارات الرقمية

موقع واجهة أمامية ثابتة (**Static Frontend**) مبني بالكامل باستخدام **HTML و CSS فقط** دون أي JavaScript، وباتجاه أساسي من اليمين إلى اليسار (`dir="rtl"` ولغة `lang="ar"`). يتكوّن المشروع من **5 صفحات رئيسية** مترابطة في الجذر، إضافةً إلى **صفحتين مساعدتين** داخل مجلد `widgets/` تعملان عبر إطارات مضمنة (`<iframe>`) متداخلة لاختبار مستويات التنقل (`_self`، `_parent`، `_top`).

> النسخة الإنجليزية من هذا الدليل متوفرة في: [README.en.md](README.en.md)

---

## 1. خريطة الملفات (Project Structure)

```text
madar-final-project/
├── index.html                          # الصفحة الرئيسية (المقدمة، المسارات المختارة، لوحة المهارات، شريط الدعوة)
├── courses.html                        # صفحة الدورات (6 مسارات موزعة على مجموعتين مع روابط قفز سريعة)
├── course.html                         # صفحة تفاصيل الدورة (مسار التنقل، ملخص الدورة، خطة التعلّم، الإطار المضمن، مصادر MDN)
├── schedule.html                       # صفحة البرنامج (اللقاءات القادمة القابلة للتمرير، بطاقة التذكير، الجدول الأسبوعي)
├── contact.html                        # صفحة تواصل معنا (قنوات التواصل، الأسئلة المتكررة، بطاقتا التنبيه المتداخلتان)
├── README.md                           # التوثيق الرئيسي للمشروع (النسخة العربية)
├── README.en.md                        # التوثيق الرئيسي للمشروع (النسخة الإنجليزية)
├── assets/
│   └── guide.pdf                       # ملف دليل الدورة القابل للتنزيل
├── css/
│   ├── shared.css                      # المتغيرات اللونية والخطوط والمسافات، التخطيط العام، المكونات المشتركة، وحالات التفاعل
│   ├── index.css                       # تنسيقات الصفحة الرئيسية (Hero، اللوحة الداكنة، ولوحة المهارات الست)
│   ├── courses.css                     # تنسيقات صفحة الدورات (أزرار القفز السريع وتعديلات البطاقات)
│   ├── course.css                      # تنسيقات صفحة تفاصيل الدورة (التخطيط الشبكي، البطاقة اللاصقة، خطة التعلّم، والإطار المضمن)
│   ├── schedule.css                    # تنسيقات صفحة البرنامج (صندوق اللقاءات القابل للتمرير والجدول الأسبوعي)
│   ├── contact.css                     # تنسيقات صفحة التواصل (شبكة التواصل، الأسئلة المتكررة، وبطاقتا التنبيه المتداخلتان)
│   ├── preview.css                     # تنسيقات صفحة المعاينة الخارجية داخل الإطار المضمن (widgets/preview.html)
│   └── session-card.css                # تنسيقات بطاقة الجلسة الداخلية داخل الإطار المضمن (widgets/session-card.html)
├── widgets/
│   ├── preview.html                    # الصفحة المساعدة الأولى: إطار المعاينة الخارجية المضمن في course.html
│   └── session-card.html               # الصفحة المساعدة الثانية: بطاقة الجلسة الداخلية المضمنة في widgets/preview.html
└── screenshots/                        # لقطات شاشة لاختبارات التجاوب عبر 3 مقاسات لكل صفحة
    ├── index-desktop.png
    ├── index-tablet.png
    ├── index-mobile.png
    ├── courses-desktop.png
    ├── courses-tablet.png
    ├── courses-mobile.png
    ├── course-desktop.png
    ├── course-tablet.png
    ├── course-mobile.png
    ├── schedule-desktop.png
    ├── schedule-tablet.png
    ├── schedule-mabile.png
    ├── contact-desktop.png
    ├── contact-tablet.png
    ├── contact-mobile.png
    ├── widgets_preview-desktop.png
    ├── widgets_preview-tablet.png
    ├── widgets_preview-mobile.png
    ├── widgets_session-card-desktop.png
    ├── widgets_session-card-tablet.png
    └── widgets_session-card-mobile.png
```

---

## 2. كيفية فتح وتشغيل الموقع

1. افتح مجلد المشروع في محرر الأكواد (مثل VS Code) بدءاً من الصفحة الرئيسية `index.html`.
2. شغّل المشروع عبر **خادم محلي** مثل إضافة **Live Server** (أو عبر أي خادم محلي مثل `python -m http.server` أو `npx serve`) بدلاً من فتح الملفات مباشرة ببروتوكول `file://`.
3. **أهمية التشغيل عبر خادم محلي**:
   - اختبار سلوك الإطارات المضمنة المتداخلة (`widgets/preview.html` و `widgets/session-card.html`) وسمات `target` دون قيود `file://`.
   - فحص ترويسة `Referer` في الروابط الخارجية (`noopener` مقابل `noreferrer`) عبر تبويب الشبكة (Network) في أدوات المطورين.
   - ضمان عمل سمة `download` لملف `assets/guide.pdf` بشكل موثوق عبر مختلف المتصفحات.
4. **قابلية النقل والمسارات النسبية**:
   - تعتمد جميع الصفحات في الجذر على مسارات نسبية مباشرة (`css/shared.css`، `assets/guide.pdf`، `widgets/preview.html`، وصفحات الجذر).
   - تعتمد الصفحتان داخل `widgets/` على مسارات نسبية بالرجوع مستوى واحد (`../css/shared.css`، `../courses.html`، `../schedule.html`، `../contact.html`).
   - عند نقل مجلد المشروع أو فك ضغطه في أي مسار جديد، تستمر جميع الروابط والتنسيقات والإطارات المضمنة وتنزيل ملف `assets/guide.pdf` بالعمل دون أي تعديل.

---

## 3. المكونات المشتركة (Shared Components)

يحتوي ملف `css/shared.css` على المتغيرات التصميمية (`:root`) والتنسيقات الأساسية والمكونات المشتركة المستخدمة عبر صفحات المشروع:

| الكلاس / المكون | الوصف والدور | الصفحات المستخدمة فيها |
| :--- | :--- | :--- |
| `.container` | حاوية مركزية بعرض أقصى `1120px` مع حشوة جانبية `24px` (`16px` تحت `640px`) | جميع الصفحات الرئيسية الخمس (`index.html`, `courses.html`, `course.html`, `schedule.html`, `contact.html`) |
| `.header-site` (مع `.header-site__inner`, `.brand-link`, `.brand-mark`, `.brand-name`, `.brand-tagline`, `.nav-list`) | ترويسة الموقع العلوية وشعار «مدار» وقائمة التنقل الرئيسية ذات حالة الصفحة الحالية `aria-current="page"` | جميع الصفحات الرئيسية الخمس |
| `.footer-site` (مع `.footer-site__grid`, `.footer-site__note`, `.footer-site__bottom`) | تذييل الموقع الداكن (`#172B44`) بشبكة من 3 أعمدة مع حشوة سفلية `96px` | جميع الصفحات الرئيسية الخمس |
| `.section` | تباعد عمودي موحّد للأقسام (`48px` على سطح المكتب و `32px` تحت `640px`) | جميع الصفحات الرئيسية الخمس |
| `.page-intro` | قسم المقدمة العلوي للصفحات الداخلية | `courses.html`, `course.html`, `schedule.html`, `contact.html`, `widgets/preview.html` |
| `.heading-section` | صف عنوان القسم مع وصف اختياري ورابط أو شارة في الطرف المقابل | جميع الصفحات الرئيسية الخمس |
| `.grid-3` | شبكة بطاقات من 3 أعمدة تتحول إلى عمودين تحت `1024px` وعمود واحد تحت `640px` | `index.html`, `courses.html` |
| `.cta-strip` | شريط الدعوة لاتخاذ إجراء بخلفية نعناعية فاتحة (`#E1F3EF`) | `index.html`, `courses.html`, `schedule.html`, `contact.html` |
| `.card` | بطاقة بيضاء قياسية بحدود `#D7E0EA` وزوايا `16px` وحشوة `24px` | جميع الصفحات الرئيسية الخمس + `widgets/session-card.html` |
| `.card-course` (مع `__header`, `__symbol`, `__desc`, `__meta`) | بطاقة المسار التعليمي المرنة مع الرمز، الشارة، الوصف، البيانات الوصفية، وزر العرض الكامل | `index.html`, `courses.html` |
| `.badge` و `.badge--warm` | شارة تصنيف دائرية (`border-radius: 999px`) بلون أساسي أو دافئ (`#F59E0B`) | `index.html`, `courses.html`, `course.html`, `schedule.html`, `contact.html`, `widgets/preview.html` |
| `.btn` و `.btn-group` | التنسيق الأساسي للأزرار بارتفاع أدنى `44px` ومجموعة الأزرار المرنة | `.btn`: جميع الصفحات الرئيسية + `widgets/session-card.html` / `.btn-group`: `index.html`, `widgets/session-card.html` |
| `.primary-btn` | زر الإجراء الأساسي بلون `#0F766E` وحالة hover `#115E59` | جميع الصفحات الرئيسية الخمس |
| `.secondary-btn` | زر الإجراء الثانوي بخلفية بيضاء وحدود `#D7E0EA` | `index.html`, `courses.html`, `course.html`, `schedule.html`, `widgets/session-card.html` |
| `.sub-title` | عنوان فرعي تمهيدي صغير وعريض فوق العناوين الرئيسية | `index.html`, `courses.html`, `schedule.html`, `contact.html` |
| `.muted-text` | نص ثانوي بلون `#526477` وحجم `13px` | جميع الصفحات السبع (الخمس الرئيسية + الصفحتين داخل `widgets/`) |
| `.divider` | خط فاصل أفقي معرّف في `css/shared.css` للاستخدام العام عند الحاجة | معرّف في `css/shared.css` |
| `.help-fab` | رابط المساعدة الثابت العائم (`؟`) أسفل نهاية السطر للانتقال إلى `contact.html` | جميع الصفحات الرئيسية الخمس |

---

## 4. ملخص قرارات CSS Grid والمحاذاة

### توزيع خصائص المحاذاة في المشروع
- **محاذاة العناصر داخل الخلايا (`align-items` / `justify-items`)**:
  - في `css/index.css` داخل `.skills-grid`: تم استخدام `justify-items: center; align-items: center;` لتوسيط كل بطاقة مهارة (`.skill-tile` بأبعاد `140px × 44px`) أفقياً وعمودياً داخل خليتها (`180px × 64px`).
  - في `css/index.css` داخل `.hero-grid`: تم استخدام `align-items: center;` لمحاذاة عمود النص مع اللوحة الداكنة (`.hero-panel`) عمودياً في المنتصف.
  - في `css/course.css` (`.course-layout`) و `css/schedule.css` (`.schedule-grid`): تم استخدام `align-items: start;` لمنع تمدد العمود الجانبي (`320px`) ليطابق ارتفاع العمود الرئيسي، وهو شرط أساسي لعمل `position: sticky` في `course.html`.
- **محاذاة مجموعة المسارات (`justify-content` / `align-content`)**:
  - في `css/index.css` داخل `.skills-grid`: تم استخدام `justify-content: center; align-content: center;` لتوسيط شبكة المسارات كاملة (3 أعمدة × صفين) أفقياً وعمودياً داخل صندوق المهارات (`.skills-box`).
- **محاذاة عنصر واحد (`justify-self` / `align-self`)**:
  - في `css/index.css` داخل `.skill-tile--devtools` (بطاقة `DevTools` في `index.html`):
    ```css
    .skill-tile--devtools {
      justify-self: start;
      align-self: end;
      background-color: var(--color-dark);
      color: var(--bg-surface);
    }
    ```
    كُسرت قاعدة التوسيط الافتراضية لخلية `DevTools` وحدها لتستقر في بداية الخلية أفقياً (`start` — جهة اليمين في RTL) وأسفلها عمودياً (`end`).

### حساب الفراغ المتاح في لوحة المهارات (`#skills-board` في `index.html`) عند عرض `1440px`
- **الحساب الأفقي**:
  - العرض الداخلي للحاوية `.container` (`max-width: 1120px` مطروحاً منه حاشيتان جانبيتان `24px × 2` ≈ `1072px`، أو عند الاعتماد على العرض التقريبي للمحتوى `1070px`).
  - عرض الأعمدة والفجوات في `.skills-grid` (`grid-template-columns: repeat(3, 180px); gap: 24px;`):
    - مجموع عرض الأعمدة الثلاثة: $3 \times 180 = 540\text{px}$.
    - مجموع الفجوات بين الأعمدة: $2 \times 24 = 48\text{px}$.
    - المجموع الكلي لعرض المسارات والفجوات: $540 + 48 = 588\text{px}$.
  - **المساحة الحرة المتبقية أفقياً**: $1070 - 588 = 482\text{px}$ (أو $1024 - 588 = 436\text{px}$ داخل الحشوة الداخلية لـ `.skills-box` البالغة `24px` من كل جانب).
- **الحساب العمودي**:
  - ارتفاع `.skills-box` المحدد في CSS هو `280px`، ومع حشوة علوية وسفلية `24px × 2 = 48px` يكون الارتفاع الداخلي المتاح $280 - 48 = 232\text{px}$.
  - ارتفاع الصفوف والفجوة في `.skills-grid` (`grid-template-rows: repeat(2, 64px); gap: 24px;`):
    - مجموع ارتفاع الصفين: $2 \times 64 = 128\text{px}$.
    - الفجوة العمودية بين الصفين: $24\text{px}$.
    - المجموع الكلي لارتفاع الصفوف والفجوة: $128 + 24 = 152\text{px}$.
  - **المساحة الحرة المتبقية عمودياً**: $232 - 152 = 80\text{px}$ (ضمن الإطار الكلي البالغ `280px`).
- **تفسير سلوك `justify-content` و `align-content`**:
  - لا يظهر أثر `justify-content` إذا استهلكت الأعمدة كامل العرض المتاح (مثلاً عند استخدام `1fr` أو أعمدة تساوي عرض الحاوية)، لأن هذه الخاصية توزع المساحة الحرة المتبقية فقط، وعند انعدامها (`0px`) لا توجد مسافة لتحريك المسارات.
  - وبالمثل، تحتاج المحاذاة العمودية (`align-content`) إلى ارتفاع متاح زائد أكبر من مجموع ارتفاع الصفوف والفجوات؛ لأن حاوية Grid ذات الارتفاع التلقائي (`auto`) تتقلص على قدر صفوفها فقط، لذا تم تثبيت `height: 280px` على `.skills-box` لإتاحة `80px` حرة يظهر فيها التوسيط العمودي.

---

## 5. نتائج اختبار الروابط وتجارب `target` في الإطارات المضمنة

### فحص أنواع الروابط في الموقع
- **الروابط الداخلية**: جميع روابط الترويسة والتنقل الرئيسي والبطاقات والتذييل بين `index.html`, `courses.html`, `course.html`, `schedule.html`, `contact.html` تعمل بالمسارات النسبية دون أخطاء.
- **روابط الأقسام (`#`)**:
  - `#foundation-tracks` و `#applied-tracks` في `courses.html` للقفز بين مجموعات الدورات.
  - `#syllabus` في `course.html` (ومن `schedule.html#syllabus` في زر خطة الدورة ومن التذييل `course.html#syllabus`).
  - `schedule.html#week-1` في زر «شاهد المواعيد» ببطاقة ملخص الدورة في `course.html` للقفز مباشرة إلى اللقاء الأول.
  - `contact.html#faq` في تذييل `course.html` و `contact.html`.
  - ضُبط `[id] { scroll-margin-top: var(--space-6); }` (`24px`) لتوفير مسافة مريحة أعلى القسم المستهدف.
- **روابط التواصل**: `mailto:hello@madar.example` و `tel:+96260000000` في `contact.html` مع `dir="ltr"` لعرضهما بشكل سليم داخل واجهة RTL.
- **رابط التنزيل**: `assets/guide.pdf` مع السمة `download` في `course.html` و `schedule.html` و `contact.html` يبدأ تنزيل الدليل مباشرة عند اختباره عبر خادم محلي.

### نتائج اختبار الروابط الثلاثة داخل `widgets/session-card.html`
عند تشغيل الاختبار من **تحميل جديد لصفحة `course.html`** في كل مرة (حيث `course.html` هو الإطار الأعلى `_top`، و `widgets/preview.html` هو الإطار الأب `_parent`، و `widgets/session-card.html` هو الإطار الداخلي `_self`):

| الرابط والوجهة | السمة `target` | الإطار الذي تغيّر | هل تغيّر عنوان الصفحة الرئيسية؟ | أين بقي المحتوى المحيط؟ |
| :--- | :--- | :--- | :--- | :--- |
| `../courses.html` («داخل الإطار») | `target="_self"` | الإطار الداخلي الصغير فقط (`session-card.html` داخل `widgets/preview.html`) | **لا** — بقي عنوان التبويب `مدار — تفاصيل الدورة` | بقيت صفحة `course.html` كاملةً وإطار المعاينة الخارجي (`widgets/preview.html`) محيطين بالصفحة المحمّلة داخله |
| `../schedule.html` («داخل المعاينة») | `target="_parent"` | إطار المعاينة الخارجي الأب (`iframe.preview-frame` في `course.html`) | **لا** — بقي عنوان التبويب `مدار — تفاصيل الدورة` | بقيت صفحة `course.html` المحيطة بإطار المعاينة (الترويسة، الملخص، خطة التعلّم، المصادر، والتذييل) كما هي |
| `../contact.html` («في الصفحة كاملة») | `target="_top"` | نافذة المتصفح كاملة (الإطار الجذري الأعلى) | **نعم** — تغيّر العنوان إلى `مدار — تواصل معنا` | لم يبقَ أي محتوى محيط من `course.html` أو الإطارات المضمنة، وحلت `contact.html` محل الصفحة كاملة |

---

## 6. الفرق بين `rel="noopener"` و `rel="noreferrer"`

في قسم المصادر الخارجية بصفحة `course.html` يوجد رابطان خارجيان إلى توثيق MDN يفتحان في تبويب جديد (`target="_blank"`):
- **مرجع روابط HTML (MDN)** يستخدم `rel="noopener"`:
  - يمنع الصفحة الخارجية المفتوحة في التبويب الجديد من الوصول إلى كائن `window.opener` الخاص بصفحة `course.html` (لحمايتها من هجمات Tabnabbing أو التحكم في التبويب الأصلي).
  - يستمر المتصفح في إرسال ترويسة `Referer` في طلب HTTP وفق سياسة المتصفح الافتراضية.
- **مرجع محاذاة Grid (MDN)** يستخدم `rel="noreferrer"`:
  - يوفّر نفس حماية `noopener` ضد الوصول إلى `window.opener` في المتصفحات الحديثة.
  - **يمنع أيضاً إرسال ترويسة `Referer`** في طلب HTTP، فلا يتلقى الموقع الخارجي عنوان الصفحة التي انطلق منها المستخدم.
- **لماذا يجب فحص ذلك عبر Live Server بدلاً من `file://`؟**
  - لأن فتح الملفات عبر بروتوكول `file://` لا يرسل ترويسة `Referer` عبر HTTP أصلاً ولا يطبّق قواعد Origin الخاصة بالخادم، بينما التشغيل عبر خادم محلي (`http://localhost` أو `127.0.0.1`) يتيح فحص الترويسات الفعلية في تبويب **Network** بأدوات المطورين والتأكد من وجود `Referer` مع `noopener` وغيابه مع `noreferrer`.

---

## 7. شرح التموضع (`position: sticky` و `position: fixed`)

1. **التموضع اللاصق (`position: sticky`)**:
   - **بطاقة ملخص الدورة في `course.html` (`.course-summary`)**:
     - مضبوطة على `position: sticky; top: 24px;` داخل `.course-sidebar` ضمن شبكة `.course-layout` التي تستخدم `align-items: start;`، فتبقى البطاقة ظاهرة على بُعد `24px` من أعلى الشاشة أثناء التمرير على مقاسات سطح المكتب (`≥ 1024px`).
     - عند النزول تحت `1024px` (`@media (max-width: 1023px)`), تتحول الشبكة إلى عمود واحد، وتُقدّم البطاقة للأعلى عبر `.course-sidebar { order: -1; }`, وتعود `.course-summary` إلى التدفق الطبيعي (`position: static; top: auto;`).
   - **صندوق اللقاءات في `schedule.html` (`.schedule-sessions`)**:
     - تم فصل شريط الرأس الداكن (`.schedule-sessions__top`) أعلى حاوية التمرير (`.sessions-list` ذات `max-height: 372px; overflow-y: auto;`) داخل بطاقة `.schedule-sessions { overflow: hidden; }`، مما يحافظ على بقاء عنوان «اللقاءات القادمة» ثابتاً أعلى القائمة أثناء تمرير اللقاءات دون تداخل.

2. **التموضع الثابت (`position: fixed`)**:
   - **زر المساعدة الدائري (`.help-fab`)**:
     - مثبت عبر `position: fixed; bottom: 20px; inset-inline-end: 20px; z-index: 10; top: 50%;` (وفي `css/courses.css` تحت `640px` يثبت أسفل الصفحة عبر `top: auto; bottom: 20px;`).
     - **حجز المساحة في التذييل**: أُضيفت حشوة سفلية `padding-bottom: 96px;` على `.footer-site` في `css/shared.css` لضمان بقاء نهاية محتوى التذييل مقروءة بالكامل وعدم تغطيتها بواسطة الزر الثابت عند التمرير إلى آخر الصفحة.

---

## 8. مشكلتان تقنيتان أثناء التنفيذ وكيفية حلهما

### المشكلة 1: منع التمرير الأفقي للصفحة مع السماح بتمرير الجدول في `schedule.html`
- **سبب المشكلة**: الجدول الأسبوعي (`.schedule-table`) يحتاج إلى `min-width: 640px` لعرض الأعمدة الأربعة بوضوح، وهو ما يتجاوز عرض شاشات الجوال (`390px` و `320px`) ويؤدي إلى ظهور تمرير أفقي على مستوى الصفحة كاملة.
- **الحل**: تغليف الجدول بعنصر `.table-scroll` يحمل `overflow-x: auto;` داخل بطاقة `.schedule-table-box { padding: 0; overflow: hidden; }` في `css/schedule.css`، مع استخدام `minmax(0, 1fr)` في تخطيطات Grid و `min-width: 0` على الأعمدة المرنة.
- **التحقق من الإصلاح**: اختبار `schedule.html` على عرض `390px` و `320px` والتأكد من حصر التمرير الأفقي داخل الجدول فقط مع بقاء الصفحة ثابتة دون شريط تمرير أفقي.

### المشكلة 2: ضبط ارتفاعات وأحجام الإطارات المضمنة المتداخلة في `course.html` و `widgets/`
- **سبب المشكلة**: استخدام `scrolling="no"` على الإطارين المضمنين (`.preview-frame` في `course.html` و `iframe` داخل `widgets/preview.html`) يعني أن أي زيادة في ارتفاع المحتوى الداخلي على الشاشات الضيقة قد تؤدي إلى قص الأزرار أو النصوص إذا بقي الارتفاع ثابتاً.
- **الحل**: تحديد ارتفاع مناسب لسطح المكتب والتابلت (`height: 320px` في `css/course.css` و `height: 190px` في `css/preview.css`)، ثم زيادته في استعلامات الوسائط الضيقة (`height: 390px` تحت `640px` في `css/course.css` و `height: 240px` تحت `400px` في `css/preview.css`)، مع تقليل الحشوات وحجم الأزرار في `css/session-card.css`.
- **التحقق من الإصلاح**: معاينة `course.html` و `widgets/preview.html` و `widgets/session-card.html` عبر المقاسات الثلاثة والتأكد من ظهور جميع النصوص والأزرار الثلاثة كاملةً دون قص أو تداخل.

---

## 9. الاختبارات المنفذة ولقطات الشاشة (`screenshots/`)

### ملخص الاختبارات المنفذة
- **مقاسات العرض المختبرة**: `1440px` (سطح المكتب)، `834px` (التابلت)، `390px` و `320px` (الجوال).
- **حدود الانتقال (Breakpoints)**: التحقق من نقاط التحول عند `1024px / 1023px` (التحول بين تخطيط سطح المكتب والتابلت) وعند `640px / 639px` (التحول إلى عمود واحد في الجوال)، إضافةً إلى `400px` داخل `widgets/`.
- **التبديل المؤقت إلى LTR**: اختبار تحويل `dir="rtl"` إلى `dir="ltr"` للتحقق من انعكاس التخطيط بسلاسة بفضل استخدام الخصائص المنطقية (`padding-inline`, `margin-inline`, `inset-inline-start`, `inset-inline-end`, `text-align: start`).
- **التكبير 200% (Zoom 200%)**: التأكد من قابلية القراءة وعدم تداخل العناصر أو اختفاء الأزرار عند تكبير المتصفح إلى `200%`.
- **التنقل بلوحة المفاتيح**: اختبار التنقل بمفتاح `Tab` والتحقق من وضوح حلقة التركيز `:focus-visible` (`outline: 3px solid var(--color-primary); outline-offset: 4px;` في `shared.css` و `outline-offset: 2px;` في `session-card.css`).

### جدول لقطات الشاشة في مجلد `screenshots/`

| الصفحة / المكون | سطح المكتب (`1440px`) | التابلت (`834px`) | الجوال (`390px`) |
| :--- | :--- | :--- | :--- |
| الرئيسية (`index.html`) | [index-desktop.png](screenshots/index-desktop.png) | [index-tablet.png](screenshots/index-tablet.png) | [index-mobile.png](screenshots/index-mobile.png) |
| الدورات (`courses.html`) | [courses-desktop.png](screenshots/courses-desktop.png) | [courses-tablet.png](screenshots/courses-tablet.png) | [courses-mobile.png](screenshots/courses-mobile.png) |
| تفاصيل الدورة (`course.html`) | [course-desktop.png](screenshots/course-desktop.png) | [course-tablet.png](screenshots/course-tablet.png) | [course-mobile.png](screenshots/course-mobile.png) |
| البرنامج (`schedule.html`) | [schedule-desktop.png](screenshots/schedule-desktop.png) | [schedule-tablet.png](screenshots/schedule-tablet.png) | [schedule-mabile.png](screenshots/schedule-mabile.png) |
| تواصل معنا (`contact.html`) | [contact-desktop.png](screenshots/contact-desktop.png) | [contact-tablet.png](screenshots/contact-tablet.png) | [contact-mobile.png](screenshots/contact-mobile.png) |
| المعاينة الخارجية (`widgets/preview.html`) | [widgets_preview-desktop.png](screenshots/widgets_preview-desktop.png) | [widgets_preview-tablet.png](screenshots/widgets_preview-tablet.png) | [widgets_preview-mobile.png](screenshots/widgets_preview-mobile.png) |
| بطاقة الجلسة (`widgets/session-card.html`) | [widgets_session-card-desktop.png](screenshots/widgets_session-card-desktop.png) | [widgets_session-card-tablet.png](screenshots/widgets_session-card-tablet.png) | [widgets_session-card-mobile.png](screenshots/widgets_session-card-mobile.png) |
