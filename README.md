<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-active.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
