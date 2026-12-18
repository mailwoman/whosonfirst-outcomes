<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-active.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
