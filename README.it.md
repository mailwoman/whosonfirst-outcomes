<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-active.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# whosonfirst-outcomes

Il vocabolario chiuso degli esiti che Mailwoman utilizza per indicare quali tipi di risposta un record
del gazetteer può soddisfare. Accompagna il fork `mailwoman/whosonfirst-placetypes` e ne adotta la
struttura. Il progetto è documentato in `docs/engineering/reference/outcome-kinds.mdx` in
`sister-software/mailwoman`.

- `outcomes/<id>.json` contiene una definizione per ciascun tipo di esito, denominata con il suo identificatore (`natural.mountain`).
- `registry.json` è la tabella append-only degli identificatori numerici. Una riga non viene mai modificata,
  riutilizzata o rimossa.
- `exemptions/placetypes.json` elenca i placetype privi di valore predefinito, ciascuno con la relativa motivazione.
- `data/outcomes-spec-latest.json` raccoglie tutte le definizioni compilate in un unico file, insieme ai valori
  predefiniti dei placetype e alle tabelle inverse di evidenza. Non modificarlo manualmente.

## Valori di evidenza

- OSM: `key=value`, oppure `key=*` per qualsiasi valore della chiave.
- GeoNames: `<feature class>.<feature code>`, ad esempio `T.MT`.
- Wikidata: un elemento di classe, confrontato in modo esatto con `instance of` del record. Qualsiasi
  sottoclasse che debba corrispondere viene elencata esplicitamente.

`mw:evidence` afferma l'appartenenza e `mw:counter_evidence` la esclude.

## Compilazione

Da una copia locale di `sister-software/mailwoman`:

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

La fase di compilazione rifiuta eventuali lacune nel registro, numeri riutilizzati, righe del registro
modificate, definizioni il cui `mw:id` non concorda con il registro, più di due livelli e qualsiasi
placetype del repository placetypes che non sia né un valore predefinito né un'esenzione. Esegui il
commit della specifica compilata, quindi esegui nuovamente il comando per rigenerare
`@mailwoman/core/outcome/kinds` fissato a quel commit.

## Licenza

Le definizioni sono dedicate al pubblico dominio sotto CC0 1.0
(https://creativecommons.org/publicdomain/zero/1.0/).
