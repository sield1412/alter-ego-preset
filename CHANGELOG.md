# Changelog

## [1.0.0] - 2026-12-22

### Alter Ego Preset (`Alter_Ego_Preset_v1.0.json`)
- `12b_Dynamic_Blueprint` 캐리어를 13개 핵심 토글(`persona_mode`, `subliminal_echo`, `output_channel` 포함)로 확장.
- `post_everything_guard` 제어 토글 추가 (`0: 끄기(기본·빈 래퍼 생략)` / `1: 켜기(외부 모듈 격리 방화벽)`), `output_channel=1`(제미나이) 시 속성 자동 제거.
- `08_Prompt_Cache` 최상위 캐시 구조, `01_Layer3-4`, `03b`, `06_Lorebook`, `13_Layer8` 의도된 원형 보존 및 CBS·XML 100% 균형 검증 완료.

### AD for Alter Ego Preset (`AD_for_Alter_Ego_Preset_v1.0.js`)
- `TAAH_TOGGLE_META` 13개 키 동기화 및 `ARC_GUIDE_LD_TAAH_TAIL` 추가.
- `isLdDirectiveMsg(m)` 엄격 판별 도입으로 `AD_GUIDE` 내부 언급 문구 오탐 버그 수정.
- `adjustBeforeLdDirective`·`insertOoc` 개선으로 AD→LD / LD→AD 실행 순서 불변성 및 이어쓰기(Continue) 정합성 확보.
- 1턴째 LD 활성 상태 감지 보강(`ld_plugin:settings:v1`·`default_guideline`·`pause`).
- 업스트림 `//@update-url` 제거.

### LD for Alter Ego Preset (`LD_for_Alter_Ego_Preset_v1.0.js`)
- 타아 연동 모드(`taahMode`, UI 스위치 `ldSetTaah`) 및 6조합(`alter_ego_target × persona_mode`) 시점 잠금(`resolveTaahPerspective`) 구현.
- `peekAndMaybeStripTaahToggles`, `loadTaahToggles`(`gh:taahToggles` 공용 캐시 + `chat.scriptstate` 폴백), `buildTaahContextBlock`, `buildTaahDirectivePatch`(` [TAAH_HARMONY] `) 통합.
- 업스트림 `//@update-url` 제거.

### Alter Ego Preset Module (`Alter_Ego_Preset_Module_v1.0.zip`)
- 중첩 HTML 블록 보호(`stashNestedTagBlock`: `style`, `script`, `pre`, `code`, `svg`, `details`, `table` 및 스트리밍 미닫힘 태그 보호).
- `taah-locus-bar` 자기 보호, 인라인 코드·미닫힘 펜스 보호, 선행 시각 요소(`<img>`, `<br>`, `<hr>`, 주석) 건너뛰기(`skipLeadingVisualPrefix`).
- 볼드·이중 `⟧⟧` 상태바 정리 및 3단(`Locus | Vector | Density`) 바 파싱, 본문 어디서나 `Beat:`/`Trace:` 숨김 태그 제거(`isHiddenTagLine`).
- `taah_quote_fix = 3` 곡선형 따옴표(`“”`/`‘’`) 모드 추가 및 Lua UTF-8 안전 패턴 검증 완료.
