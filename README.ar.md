<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-active.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

<div dir="rtl">

# whosonfirst-outcomes

المفردات المغلقة لأنواع النتائج التي يستخدمها Mailwoman لتحديد أنواع الإجابات التي يمكن لسجل
المعجم الجغرافي استيفاؤها. وهو مستودع مرافق لتفريعة `mailwoman/whosonfirst-placetypes` ويتبع
بنيتها نفسها. التصميم موثق في `docs/engineering/reference/outcome-kinds.mdx` ضمن
`sister-software/mailwoman`.

- يحتوي `outcomes/<id>.json` على تعريف واحد لكل نوع نتيجة، مسمىً بمعرّفه (`natural.mountain`).
- يمثّل `registry.json` جدول المعرّفات الرقمية القابل للإلحاق فقط؛ لا يُعدَّل أي صف أو يُعاد استخدامه
  أو يُزال مطلقاً.
- يسرد `exemptions/placetypes.json` أنواع الأماكن (placetypes) التي لا تملك قيمة افتراضية، مع ذكر
  السبب لكل منها.
- يجمع `data/outcomes-spec-latest.json` جميع التعريفات المصرَّفة في ملف واحد، مع القيم الافتراضية
  لأنواع الأماكن وجداول الأدلة العكسية. لا تقم بتحريره يدوياً.

## قيم الأدلة

- OSM:‏ `key=value`، أو `key=*` لأي قيمة للمفتاح.
- GeoNames:‏ `<feature class>.<feature code>`، مثل `T.MT`.
- Wikidata: عنصر فئة يُطابَق مطابقةً تامة مع خاصية `instance of` في السجل. وأي فئة فرعية ينبغي أن
  تتطابق تُدرَج صراحةً.

يثبت `mw:evidence` العضوية، بينما ينفيها `mw:counter_evidence`.

## التصريف

من نسخة محلية لمستودع `sister-software/mailwoman`:

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

ترفض خطوة التصريف وجود فجوة في السجل، أو رقماً معاداً استخدامه، أو صفاً معدَّلاً في السجل، أو تعريفاً
يخالف فيه `mw:id` ما في السجل، أو أكثر من مستويين، أو أي نوع مكان (placetype) من مستودع أنواع
الأماكن لا يكون قيمةً افتراضية ولا استثناءً. أودِع المواصفة المصرَّفة في التزام (commit)، ثم أعد
تشغيل الأمر لإعادة توليد `@mailwoman/core/outcome/kinds` مثبَّتاً على ذلك الالتزام.

## الترخيص

التعريفات مكرَّسة للملكية العامة بموجب CC0 1.0
(https://creativecommons.org/publicdomain/zero/1.0/).

</div>
