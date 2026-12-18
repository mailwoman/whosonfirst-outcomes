<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-outcomes

Mailwoman 用來說明地名錄紀錄可滿足哪些答案類型的封閉結果詞彙表。它是 `mailwoman/whosonfirst-placetypes`
分支儲存庫的配套儲存庫，並沿用其目錄架構。設計文件位於 `sister-software/mailwoman` 儲存庫的
`docs/engineering/reference/outcome-kinds.mdx`。

- `outcomes/<id>.json` 為每種結果類型保存一份定義，以其 ID 命名（例如 `natural.mountain`）。
- `registry.json` 是僅供附加的數字 ID 註冊表。表中的列絕不會被修改、重複使用或移除。
- `exemptions/placetypes.json` 列出沒有預設值的地方類型（placetype），並附帶各自的原因。
- `data/outcomes-spec-latest.json` 將所有定義編譯為單一檔案，包含 placetype 預設值與反向證據表。
  請勿手動編輯。

## 證據值

- OSM：`key=value`，或使用 `key=*` 表示該鍵的任意值。
- GeoNames：`<feature class>.<feature code>`，例如 `T.MT`。
- Wikidata：類別項目，與紀錄的 `instance of` 精確比對。需要比對的子類別本身也必須明確列出。

`mw:evidence` 宣告歸屬，`mw:counter_evidence` 排除歸屬。

## 編譯

在 `sister-software/mailwoman` 檢出目錄中執行：

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

編譯步驟會拒絕以下情況：註冊表出現空號、數字被重複使用、註冊表列被修改、定義的 `mw:id` 與註冊表不一致、
層級超過兩層，以及 placetypes 儲存庫中的某個 placetype 既無預設值也不在豁免清單中。提交編譯後的規範，
然後再次執行該指令，以重新產生固定到該提交的 `@mailwoman/core/outcome/kinds`。

## 授權條款

這些定義依據 CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/) 奉獻至公眾領域。
