<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-1d40bc?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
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
