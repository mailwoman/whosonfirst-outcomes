<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-1d40bc?style=flat-square" alt="한국어"></a>
</p>

# whosonfirst-outcomes

Mailwoman이 지명 사전 레코드가 충족할 수 있는 응답 유형을 명시하기 위해 사용하는 닫힌 결과 어휘입니다.
`mailwoman/whosonfirst-placetypes` 포크의 동반 저장소이며 동일한 구조를 따릅니다. 설계 문서는
`sister-software/mailwoman`의 `docs/engineering/reference/outcome-kinds.mdx`에 있습니다.

- `outcomes/<id>.json`에는 결과 유형별로 하나의 정의가 들어 있으며 ID를 파일명으로 사용합니다(`natural.mountain`).
- `registry.json`은 추가 전용 숫자 ID 테이블입니다. 행은 절대로 변경, 재사용 또는 제거되지 않습니다.
- `exemptions/placetypes.json`에는 기본값이 없는 placetype 목록과 각각의 사유가 정리되어 있습니다.
- `data/outcomes-spec-latest.json`은 모든 정의를 placetype 기본값 및 역방향 근거 테이블과 함께 하나의 파일로
  컴파일한 결과물입니다. 직접 편집하지 마세요.

## 근거 값

- OSM: `key=value`, 또는 해당 키의 임의 값을 뜻하는 `key=*`.
- GeoNames: `<feature class>.<feature code>` (예: `T.MT`).
- Wikidata: 레코드의 `instance of`와 정확히 일치하는 클래스 항목. 일치해야 하는 하위 클래스도 직접 나열해야 합니다.

`mw:evidence`는 소속을 긍정하고, `mw:counter_evidence`는 소속을 부정합니다.

## 컴파일

`sister-software/mailwoman` 체크아웃 디렉터리에서 실행합니다.

```sh
node packages/gazetteer/tools/outcomes/compile.run.ts
```

컴파일 단계는 레지스트리의 누락된 번호, 재사용된 번호, 변경된 레지스트리 행, 레지스트리와 `mw:id`가
일치하지 않는 정의, 두 단계를 초과하는 계층, 그리고 placetypes 저장소에서 기본값도 예외도 아닌 placetype을
거부합니다. 컴파일된 명세를 커밋한 뒤 명령을 다시 실행하여 해당 커밋에 고정된 `@mailwoman/core/outcome/kinds`를
다시 생성하세요.

## 라이선스

이 정의들은 CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/)에 따라 퍼블릭 도메인으로
기증되었습니다.
