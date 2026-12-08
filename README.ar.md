<div dir="rtl">

# قالب LaTeX لمجلة MJCIS

[English](README.md) · **العربية**

[![Compile template](https://github.com/helghareeb/mjcis-latex-template/actions/workflows/build.yml/badge.svg)](https://github.com/helghareeb/mjcis-latex-template/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/helghareeb/mjcis-latex-template?label=template)](https://github.com/helghareeb/mjcis-latex-template/releases/latest)
[![Licence: LPPL 1.3c](https://img.shields.io/badge/licence-LPPL%201.3c-blue)](LICENSE)

هذا هو القالب الرسمي للأبحاث المقدَّمة إلى **مجلة المنصورة لعلوم الحاسبات والمعلومات (MJCIS)**،
https://mjcis.journals.ekb.eg. الإصدار 2.1 مخصّص لمجلد عام 2027 (المجلد 22).

> [!IMPORTANT]
> لا تقبل المجلة إلا الأبحاث المُعَدّة بقالب LaTeX هذا. ولا تُقبل ملفات Word ‏(‎.docx‎).

يُكتب البحث نفسه باللغة الإنجليزية، ويشرح ملف `main.tex` (بالإنجليزية) كلّ أجزاء البحث خطوةً
خطوة.

<p align="center">
  <a href="https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template-sample.pdf"><img src="docs/preview-1.png" width="48%" alt="الصفحة الأولى من البحث النموذجي"></a>
  <a href="https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template-sample.pdf"><img src="docs/preview-2.png" width="48%" alt="الصفحة الثانية من البحث النموذجي"></a>
</p>

## المحتويات

- [البدء السريع](#البدء-السريع)
- [ملفات القالب](#ملفات-القالب)
- [الكتابة على Overleaf](#الكتابة-على-overleaf)
- [الترجمة على جهازك](#الترجمة-على-جهازك)
- [حل المشكلات](#حل-المشكلات)
- [تقديم البحث](#تقديم-البحث)
- [الأسئلة والمشكلات](#الأسئلة-والمشكلات)
- [الترخيص](#الترخيص)

## البدء السريع

| أريد أن… | الخطوة |
|---|---|
| أكتب على **Overleaf** (الطريقة الموصى بها) | [**افتح القالب في Overleaf**](https://www.overleaf.com/docs?snip_uri=https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template.zip). يُنشئ هذا الرابط نسخةً خاصةً بك من القالب في حسابك على Overleaf، ويكفي الحساب المجاني. |
| أكتب على **جهازي** | [**نزّل القالب (zip)**](https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template.zip)، وفُكّ ضغطه، ثم ترجم `main.tex` بـ pdfLaTeX وBiber. |
| أرى شكل البحث في المجلة | [**البحث النموذجي PDF**](https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template-sample.pdf) |
| أحفظ بحثي على **GitHub** | اضغط زرّ **Use this template** أعلى هذه الصفحة. |

كل الإصدارات موجودة في صفحة [Releases](https://github.com/helghareeb/mjcis-latex-template/releases).

## ملفات القالب

| الملف | وصفه |
|---|---|
| `main.tex` | ملف بحثك، وهو أيضًا دليل المؤلفين: اقرأه، ثم ضع نصّك مكان نصّه. |
| `references.bib` | مراجعك (بصيغة BibLaTeX/BibTeX). |
| `figures/` | ملفات الأشكال (PDF أو PNG أو JPG). |
| `mjcis.cls` | ملف تنسيق المجلة. **لا تعدّله.** |
| `mjcis-logo.png` | شعار المجلة، ويستعمله ملف التنسيق. اتركه بجوار `main.tex`. |
| `README.md`، `README.ar.md` | هذه التعليمات بالإنجليزية والعربية. |

## الكتابة على Overleaf

1. اضغط [**افتح القالب في Overleaf**](https://www.overleaf.com/docs?snip_uri=https://github.com/helghareeb/mjcis-latex-template/releases/latest/download/MJCIS-LaTeX-template.zip)
   وسجّل الدخول، فيُنشئ Overleaf مشروعًا جديدًا في حسابك.
   أو نزّل ملف zip، ثم اختر في Overleaf ‏**New Project ← Upload Project** وارفع الملف كما هو دون
   فكّ ضغطه.
2. اترك المترجم على **pdfLaTeX** ‏(**Menu ← Compiler**)، والملف الرئيسي على `main.tex`.
3. اكتب في `main.tex`، وأضف مراجعك إلى `references.bib`، وارفع أشكالك إلى `figures/`، ثم اضغط
   **Recompile**. يشغّل Overleaf برنامج Biber للمراجع تلقائيًا.
4. لمشاركة البحث مع زملائك المؤلفين استعمل زرّ **Share** في مشروعك.

يُترجَم القالب في ثوانٍ قليلة، أي في حدود الوقت المسموح به في خطة Overleaf المجانية.

## الترجمة على جهازك

تحتاج إلى توزيعة TeX حديثة: **TeX Live 2023 أو أحدث**، أو **MiKTeX** (مع تحديثه)، أو
**MacTeX 2023 أو أحدث**. ترجم بـ **pdfLaTeX** و**Biber**:

<div dir="ltr">

```
latexmk -pdf main
```

</div>

أو خطوةً خطوة:

<div dir="ltr">

```
pdflatex main
biber main
pdflatex main
pdflatex main
```

</div>

### إعدادات المحرّر

- **TeXstudio**: السطور الأولى في `main.tex` تُخبر TeXstudio باستعمال pdfLaTeX وBiber. فإن ظهرت
  المراجع على هيئة **[?]** أو مفاتيح بخط عريض، فاجعل
  *Options ← Configure TeXstudio ← Build ← Default Bibliography Tool* على **Biber**.
- **TeXworks / TeXShop**: اختر *pdfLaTeX*، وشغّل *Biber* (لا BibTeX) مرة، ثم pdfLaTeX مرتين.
- **VS Code ‏(LaTeX Workshop)**: استعمل وصفة `latexmk` الافتراضية.

### الحزم التي يستعملها القالب

كلها موجودة في التثبيت الكامل لـ TeX Live وMacTeX، وعلى Overleaf. ويثبّت MiKTeX الحزم الناقصة
عند أول استعمال إذا كان خيار *Install missing packages on-the-fly* على *Yes* أو *Ask*.

<details>
<summary>قائمة الحزم</summary>

<div dir="ltr">

`stix2-type1`, `sourcesans` (older distributions: `sourcesanspro`), `inconsolata`, `biblatex`,
`biblatex-ieee`, `biber`, `csquotes`, `kvoptions`, `etoolbox`, `iftex`, `xcolor`, `graphics`,
`tools`, `booktabs`, `multirow`, `float`, `enumitem`, `threeparttable`, `lastpage`, `fancyhdr`,
`titlesec`, `lineno`, `geometry`, `caption`, `hyperref`, `microtype`, `siunitx`,
`algorithms`, `algorithmicx`, and as substitutes `newtx`, `lm`.

</div>

</details>

لتثبيت حزمة ناقصة:

- **TeX Live / MacTeX**: ‏`tlmgr install <package>` للحزمة المذكورة في رسالة الخطأ أو التحذير
  (مثلًا `tlmgr install stix2-type1 biblatex-ieee`)، أو حدّث كل شيء بـ
  `tlmgr update --self --all`.
- **Ubuntu / Debian**: ‏`sudo apt install texlive-latex-extra texlive-fonts-extra texlive-bibtex-extra texlive-science biber`
- **MiKTeX**: افتح *MiKTeX Console ← Updates ← Check for updates*، ثم ترجم، فتُثبَّت الحزم
  الناقصة عند أول استعمال.

إذا نقص خطّ أو نمط مراجع IEEE فإن القالب يُترجَم مع ذلك ببديل قريب، ويطبع تحذيرًا يذكر اسم الحزمة
المطلوب تثبيتها. وتُخرج هيئة التحرير البحث النهائي بخطوط المجلة، فلا يؤثر الخط البديل في تقديم بحثك.

## حل المشكلات

| المشكلة | الحل |
|---|---|
| تظهر المراجع على هيئة **[?]** أو مفاتيح بخط عريض | شغّل **Biber** لا BibTeX، ثم pdfLaTeX مرتين (انظر *إعدادات المحرّر*). |
| رسالة `I found no \citation commands` | المحرّر شغّل BibTeX. غيّر أداة المراجع إلى Biber. |
| رسالة `Found biblatex control file version x, expected version y` | إصدارا `biblatex` و`biber` غير متوافقين. حدّث التوزيعة كلها (TeX Live: ‏`tlmgr update --self --all`؛ MiKTeX: ‏*Check for updates*). |
| رسالة `File 'stix2.sty' not found` أو ملف `.sty` آخر ناقص | ثبّت الحزمة (انظر أعلاه) أو حدّث التوزيعة. |
| تحذير بأن القالب *designed for pdfLaTeX* | غيّر المترجم إلى pdfLaTeX؛ فـ XeLaTeX وLuaLaTeX غير مدعومَين. |
| في Overleaf: ‏*compile timed out* | القالب نفسه يُترجَم في ثوانٍ. الصور الكبيرة هي التي تُبطئه: استعمل أشكال PDF، أو JPG/PNG بدقة نحو 300 dpi لا أكثر. ولا ترسم مخططات كبيرة بـ TikZ/PGFPlots في كل ترجمة؛ احفظها PDF في `figures/`. |

## تقديم البحث

1. اترك `layout=preprint` في `main.tex`؛ فهو يضيف أرقام الأسطر للمحكّمين، ولا يُظهر التواريخ ولا
   DOI. واترك حقول *Editorial Office use only* فارغة.
2. اذكر معرّف ORCID لكل مؤلف (`\author[0000-0000-0000-0000]{Name}`).
3. ترجم البحث، وراجع ملف PDF، ثم قدّمه عبر https://mjcis.journals.ekb.eg ومعه:
   - ملف **PDF** للبحث،
   - وملف **ZIP لملفات المصدر**: ‏`main.tex` و`references.bib` ومجلد `figures/` وأي ملف آخر
     يحتاجه بحثك. وفي Overleaf: ‏**Menu ← Download ← Source**.
4. بعد قبول البحث تغيّر هيئة التحرير التنسيق إلى `publish`، وتضيف المجلد والصفحات والتواريخ وDOI.

## الأسئلة والمشكلات

[افتح بلاغًا (issue)](https://github.com/helghareeb/mjcis-latex-template/issues/new/choose)
بالعربية أو الإنجليزية، أو راسل هيئة التحرير عبر موقع المجلة. والتغييرات بين الإصدارات مذكورة في
[CHANGELOG.md](CHANGELOG.md).

## الترخيص

يُوزَّع ملف التنسيق والقالب بترخيص LaTeX Project Public License 1.3c (انظر [LICENSE](LICENSE)).
ولك أن تستعمل النص النموذجي في `main.tex` بحرية نقطةَ بداية لبحثك.

</div>
