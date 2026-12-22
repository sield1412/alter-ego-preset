# Alter Ego Preset v1.0

RisuAI용 **타아(Alter Ego) 프리셋 v1.0**과 전용 디스플레이 모듈, AD/LD 연동 플러그인 공식 배포 저장소입니다.

## 구성 파일

| 파일 | 역할 | 버전 | 자동 업데이트 |
| :--- | :--- | :--- | :--- |
| `Alter_Ego_Preset_v1.0.json` | RisuAI 메인 프리셋 (GPT `emit_prose` / 제미나이 평문 양용) | v1.0 | 수동 불러오기 |
| `Alter_Ego_Preset_Module_v1.0.zip` | 디스플레이 코어 모듈 (`.risum` 포함) | v1.0 | 수동 불러오기 |
| `Alter_Ego_Preset_Module_v1.0_editDisplay.lua` | 디스플레이 모듈 내부 Lua 원문 (감사·검토용) | v1.0 | — |
| `AD_for_Alter_Ego_Preset.js` | 거시 서사·아크 디렉팅 플러그인 (타아 연동) | v1.0.0 | `main` 자동 연동 |
| `LD_for_Alter_Ego_Preset.js` | 미시 장면·감각 디렉팅 플러그인 (타아 연동) | v1.0.0 | `main` 자동 연동 |
| `CHANGELOG.md` | 버전별 변경 및 검수 이력 | v1.0.0 | — |

## 설치 및 업데이트 운용 (`Release` / `Snapshot` 구분)

1. **프리셋**: `Alter_Ego_Preset_v1.0.json`을 RisuAI 프리셋으로 불러옵니다.
2. **디스플레이 모듈**: `Alter_Ego_Preset_Module_v1.0.zip`의 압축을 풀어 내부 `.risum` 파일을 모듈로 불러옵니다.
3. **플러그인**: `AD_for_Alter_Ego_Preset.js`와 `LD_for_Alter_Ego_Preset.js`를 RisuAI 플러그인으로 등록합니다.
   * 두 플러그인 모두 `main` 브랜치의 고정 파일 경로를 `//@update-url`로 참조합니다.
   * **운용 방식**: 개발·실험 중인 스냅샷은 로컬 RisuAI에 직접 넣어 테스트하고, 검증이 끝난 안정판만 `//@version`을 올려 `main` 브랜치에 커밋하면 `main` 자체가 안정 `release` 채널 역할을 합니다.
   * 기존 스토리지 키(`gh:taahToggles`, `ad_plugin:*`, `ld_plugin:*`)와 모듈 ID(`71c827d4-d649-4008-93b5-1da67ec736fd`)는 그대로 유지됩니다.