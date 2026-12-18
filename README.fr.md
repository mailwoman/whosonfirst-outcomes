<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-active.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
