<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-1d40bc?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-outcomes

The closed outcome vocabulary Mailwoman uses to state what kinds of answer a gazetteer record can
satisfy. It is a companion to the `mailwoman/whosonfirst-placetypes` fork and uses its layout. The
design is `docs/engineering/reference/outcome-kinds.mdx` in `sister-software/mailwoman`.

- `outcomes/<id>.json` holds one definition per outcome kind, named by its id (`natural.mountain`).
- `registry.json` is the append-only table of numeric ids. A row is never changed, reused or removed.
- `exemptions/placetypes.json` lists the placetypes that have no default, each with its reason.
- `data/outcomes-spec-latest.json` is every definition compiled into one file, with the placetype
  defaults and the inverse evidence tables. Don't edit it by hand.

## Evidence values

- OSM: `key=value`, or `key=*` for any value of the key.
- GeoNames: `<feature class>.<feature code>`, such as `T.MT`.
- Wikidata: a class item, matched exactly against a record's `instance of`. A subclass that should
  match is listed itself.

`mw:evidence` asserts the member, and `mw:counter_evidence` denies it.

## Compiling

From a `sister-software/mailwoman` checkout:

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

The compile step refuses a registry gap, a reused number, a changed registry row, a definition whose
`mw:id` disagrees with the registry, more than two levels, and a placetype of the placetypes
repository that is neither a default nor an exemption. Commit the compiled spec, then run the command
again to regenerate `@mailwoman/core/outcome/kinds` pinned to that commit.

## License

The definitions are dedicated to the public domain under CC0 1.0
(https://creativecommons.org/publicdomain/zero/1.0/).
