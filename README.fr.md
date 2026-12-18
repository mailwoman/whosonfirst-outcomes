<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-1d40bc?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-outcomes

Le vocabulaire fermé des types de résultats utilisé par Mailwoman pour indiquer quels types de réponses
un enregistrement du répertoire géographique peut satisfaire. Il accompagne le fork
`mailwoman/whosonfirst-placetypes` et suit son organisation. La conception est documentée dans
`docs/engineering/reference/outcome-kinds.mdx` dans `sister-software/mailwoman`.

- `outcomes/<id>.json` contient une définition par type de résultat, nommée d'après son identifiant (`natural.mountain`).
- `registry.json` est la table d'identifiants numériques en ajout uniquement. Une ligne n'est jamais modifiée,
  réutilisée ni supprimée.
- `exemptions/placetypes.json` recense les placetypes sans valeur par défaut, chacun avec sa justification.
- `data/outcomes-spec-latest.json` compile toutes les définitions en un seul fichier, avec les valeurs par
  défaut des placetypes et les tables inverses de preuves. Ne le modifiez pas à la main.

## Valeurs de preuve

- OSM : `key=value`, ou `key=*` pour n'importe quelle valeur de la clé.
- GeoNames : `<feature class>.<feature code>`, par exemple `T.MT`.
- Wikidata : un élément de classe, mis en correspondance exacte avec la propriété `instance of` d'un
  enregistrement. Toute sous-classe devant correspondre est listée explicitement.

`mw:evidence` affirme l'appartenance et `mw:counter_evidence` l'exclut.

## Compilation

Depuis un clone de `sister-software/mailwoman` :

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

L'étape de compilation refuse tout trou dans le registre, tout numéro réutilisé, toute ligne de registre
modifiée, toute définition dont `mw:id` ne concorde pas avec le registre, plus de deux niveaux ainsi que
tout placetype du dépôt placetypes qui n'est ni une valeur par défaut ni une exemption. Commitez la
spécification compilée, puis relancez la commande pour régénérer `@mailwoman/core/outcome/kinds` épinglé
à ce commit.

## Licence

Les définitions sont dédiées au domaine public sous licence CC0 1.0
(https://creativecommons.org/publicdomain/zero/1.0/).
