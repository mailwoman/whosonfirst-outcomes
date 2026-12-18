<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-1d40bc?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-outcomes

ガゼティアのレコードがどの種類の回答を満たせるかを示すために、Mailwoman が使用する閉じた結果語彙です。
`mailwoman/whosonfirst-placetypes` フォークの対になるリポジトリであり、同じ構成を採用しています。
設計は `sister-software/mailwoman` の `docs/engineering/reference/outcome-kinds.mdx` に記載されています。

- `outcomes/<id>.json` には結果種別ごとの定義を 1 件ずつ格納し、ID にちなんで命名します（例: `natural.mountain`）。
- `registry.json` は数値 ID の追記専用テーブルです。行の変更、再利用、削除は一切行われません。
- `exemptions/placetypes.json` にはデフォルトを持たない placetype と、それぞれの理由を列挙します。
- `data/outcomes-spec-latest.json` はすべての定義を 1 ファイルにコンパイルしたもので、placetype のデフォルトと
  逆引きエビデンステーブルを含みます。手で編集しないでください。

## エビデンス値

- OSM: `key=value`、またはキーの任意の値を表す `key=*`。
- GeoNames: `<feature class>.<feature code>`（例: `T.MT`）。
- Wikidata: レコードの `instance of` と完全一致で照合されるクラス項目。一致させたいサブクラスは、それ自体を明示的に列挙します。

`mw:evidence` は所属を肯定し、`mw:counter_evidence` は所属を否定します。

## コンパイル

`sister-software/mailwoman` のチェックアウトから以下を実行します。

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

コンパイル手順は、レジストリの欠番、番号の再利用、レジストリ行の変更、レジストリと一致しない `mw:id` を持つ定義、
3 階層以上の深さ、および placetypes リポジトリ内でデフォルトにも例外にも属さない placetype を拒否します。
コンパイル済み仕様をコミットした後、同じコマンドを再度実行して、そのコミットに固定された `@mailwoman/core/outcome/kinds` を再生成します。

## ライセンス

これらの定義は CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/) によりパブリックドメインに提供されています。
