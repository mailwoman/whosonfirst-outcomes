<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-active.svg" alt="Deutsch"></a>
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
