<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-1d40bc?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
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
