<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-1d40bc?style=flat-square" alt="Deutsch"></a>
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

Das geschlossene Ergebnisvokabular, mit dem Mailwoman beschreibt, welche Arten von Antworten ein
Gazetteer-Datensatz erfüllen kann. Es ergänzt den Fork `mailwoman/whosonfirst-placetypes` und nutzt
dessen Struktur. Das Design ist in `docs/engineering/reference/outcome-kinds.mdx` in
`sister-software/mailwoman` dokumentiert.

- `outcomes/<id>.json` enthält eine Definition pro Ergebnistyp, benannt nach seiner ID (`natural.mountain`).
- `registry.json` ist die nur erweiterbare Tabelle numerischer IDs. Eine Zeile wird niemals geändert,
  wiederverwendet oder entfernt.
- `exemptions/placetypes.json` listet die Placetypes ohne Standardzuordnung samt Begründung auf.
- `data/outcomes-spec-latest.json` enthält alle Definitionen kompiliert in einer Datei, einschließlich
  der Placetype-Standardwerte und der inversen Nachweistabellen. Bearbeiten Sie diese Datei nicht von Hand.

## Nachweiswerte

- OSM: `key=value` oder `key=*` für einen beliebigen Wert des Schlüssels.
- GeoNames: `<feature class>.<feature code>`, zum Beispiel `T.MT`.
- Wikidata: ein Klassenobjekt, das exakt mit dem `instance of`-Wert eines Datensatzes abgeglichen wird.
  Eine Unterklasse, die ebenfalls passen soll, wird selbst aufgeführt.

`mw:evidence` bestätigt die Zugehörigkeit, und `mw:counter_evidence` schließt sie aus.

## Kompilieren

Aus einem Checkout von `sister-software/mailwoman`:

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

Der Kompilierungsschritt lehnt Lücken im Register, wiederverwendete Nummern, geänderte Registerzeilen,
Definitionen deren `mw:id` nicht mit dem Register übereinstimmt, mehr als zwei Ebenen sowie jeden
Placetype aus dem Placetypes-Repository ab, der weder ein Standardwert noch eine Ausnahme ist.
Committen Sie die kompilierte Spezifikation und führen Sie den Befehl erneut aus, um
`@mailwoman/core/outcome/kinds` auf diesen Commit festzulegen.

## Lizenz

Die Definitionen sind unter CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/) gemeinfrei
freigegeben.
