<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-outcomes

Mailwoman 用于说明地名录记录可满足哪些答案类型的封闭结果词表。它是 `mailwoman/whosonfirst-placetypes`
分支仓库的配套仓库，并沿用其目录布局。设计文档位于 `sister-software/mailwoman` 仓库的
`docs/engineering/reference/outcome-kinds.mdx`。

- `outcomes/<id>.json` 为每种结果类型保存一份定义，按其 ID 命名（例如 `natural.mountain`）。
- `registry.json` 是仅追加的数字 ID 注册表。表中的行绝不会被修改、复用或删除。
- `exemptions/placetypes.json` 列出没有默认值的地方类型（placetype），并附带各自的原因。
- `data/outcomes-spec-latest.json` 将所有定义编译为单个文件，包含 placetype 默认值与反向证据表。
  请勿手动编辑。

## 证据值

- OSM：`key=value`，或使用 `key=*` 表示该键的任意值。
- GeoNames：`<feature class>.<feature code>`，例如 `T.MT`。
- Wikidata：类条目，与记录的 `instance of` 精确匹配。需要匹配的子类本身也必须显式列出。

`mw:evidence` 声明归属，`mw:counter_evidence` 排除归属。

## 编译

在 `sister-software/mailwoman` 检出目录中执行：

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

编译步骤会拒绝以下情况：注册表存在空号、数字被复用、注册表行被修改、定义的 `mw:id` 与注册表不一致、
层级超过两层，以及 placetypes 仓库中的某个 placetype 既无默认值也不在豁免列表中。提交编译后的规范，
然后再次运行该命令，以重新生成固定到该提交的 `@mailwoman/core/outcome/kinds`。

## 许可证

这些定义依据 CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/) 献入公有领域。
