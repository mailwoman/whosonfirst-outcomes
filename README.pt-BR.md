<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-active.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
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
