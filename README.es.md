<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-active.svg" alt="Español"></a>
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

El vocabulario cerrado de resultados que utiliza Mailwoman para indicar qué tipos de respuesta puede
satisfacer un registro del nomenclátor. Es un complemento del fork `mailwoman/whosonfirst-placetypes`
y sigue su misma estructura. El diseño se encuentra en `docs/engineering/reference/outcome-kinds.mdx`
en `sister-software/mailwoman`.

- `outcomes/<id>.json` contiene una definición por tipo de resultado, nombrada por su identificador (`natural.mountain`).
- `registry.json` es la tabla de solo adición de identificadores numéricos. Nunca se modifica, reutiliza ni elimina una fila.
- `exemptions/placetypes.json` enumera los placetypes que no tienen valor predeterminado, cada uno con su motivo.
- `data/outcomes-spec-latest.json` compila todas las definiciones en un único archivo, junto con los valores
  predeterminados de placetypes y las tablas inversas de evidencia. No lo edites a mano.

## Valores de evidencia

- OSM: `key=value`, o `key=*` para cualquier valor de la clave.
- GeoNames: `<feature class>.<feature code>`, como `T.MT`.
- Wikidata: un elemento de clase que debe coincidir exactamente con el campo `instance of` de un registro.
  Cualquier subclase que deba coincidir se incluye explícitamente.

`mw:evidence` afirma la pertenencia y `mw:counter_evidence` la descarta.

## Compilación

Desde una copia local de `sister-software/mailwoman`:

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

El paso de compilación rechaza cualquier hueco en el registro, un número reutilizado, una fila del registro
modificada, una definición cuyo `mw:id` no coincida con el registro, más de dos niveles y cualquier placetype
del repositorio de placetypes que no sea ni un valor predeterminado ni una excepción. Haz commit de la
especificación compilada y vuelve a ejecutar el comando para regenerar `@mailwoman/core/outcome/kinds`
fijado a ese commit.

## Licencia

Las definiciones están dedicadas al dominio público bajo CC0 1.0
(https://creativecommons.org/publicdomain/zero/1.0/).
