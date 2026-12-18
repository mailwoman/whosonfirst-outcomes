<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-1d40bc?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-outcomes

O vocabulário fechado de resultados que o Mailwoman usa para declarar quais tipos de resposta um
registro do gazetteer pode satisfazer. Ele acompanha o fork `mailwoman/whosonfirst-placetypes` e
segue sua estrutura. O design está descrito em `docs/engineering/reference/outcome-kinds.mdx` em
`sister-software/mailwoman`.

- `outcomes/<id>.json` contém uma definição por tipo de resultado, nomeada pelo seu identificador (`natural.mountain`).
- `registry.json` é a tabela somente de acréscimo de identificadores numéricos. Uma linha nunca é alterada,
  reutilizada ou removida.
- `exemptions/placetypes.json` lista os placetypes que não têm valor padrão, cada um com o respectivo motivo.
- `data/outcomes-spec-latest.json` compila todas as definições em um único arquivo, com os padrões de
  placetype e as tabelas inversas de evidência. Não edite esse arquivo manualmente.

## Valores de evidência

- OSM: `key=value`, ou `key=*` para qualquer valor da chave.
- GeoNames: `<feature class>.<feature code>`, como `T.MT`.
- Wikidata: um item de classe, comparado de forma exata com o atributo `instance of` de um registro.
  Qualquer subclasse que deva corresponder é listada explicitamente.

`mw:evidence` afirma o pertencimento e `mw:counter_evidence` o nega.

## Compilação

A partir de um checkout de `sister-software/mailwoman`:

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

A etapa de compilação recusa lacunas no registro, números reutilizados, linhas alteradas no registro,
definições cujo `mw:id` diverge do registro, mais de dois níveis e qualquer placetype do repositório
de placetypes que não seja nem um padrão nem uma isenção. Faça commit da especificação compilada e
execute o comando novamente para regenerar `@mailwoman/core/outcome/kinds` fixado nesse commit.

## Licença

As definições são dedicadas ao domínio público sob CC0 1.0
(https://creativecommons.org/publicdomain/zero/1.0/).
