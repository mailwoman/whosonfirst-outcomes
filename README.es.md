<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-1d40bc?style=flat-square" alt="Español"></a>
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
