# Alter Ego Preset v1.0

RisuAI용 **타아(Alter Ego) 프리셋 v1.0**과 전용 디스플레이 모듈, AD/LD 연동 플러그인 저장소입니다.

## 구성 파일

| 파일 | 구분 | 역할 | 버전 | 자동 업데이트 |
| :--- | :--- | :--- | :--- | :--- |
| `Alter_Ego_Preset_v1.0.json` | 설치용 | RisuAI 메인 프리셋 (GPT `emit_prose` / 제미나이 평문 양용) | v1.0 | 수동 불러오기 |
| `Alter_Ego_Preset_Module_v1.0.risum` | 설치용 | 디스플레이 코어 모듈 (실제 RisuAI 적용 파일) | v1.0 | 수동 불러오기 |
| `AD_for_Alter_Ego_Preset.js` | 설치용 | 거시 서사·아크 디렉팅 플러그인 (타아 연동) | v1.0.0 | `main` 자동 연동 |
| `LD_for_Alter_Ego_Preset.js` | 설치용 | 미시 장면·감각 디렉팅 플러그인 (타아 연동) | v1.0.0 | `main` 자동 연동 |
| `Alter_Ego_Preset_Module_v1.0_editDisplay.lua` | 참고용 | `.risum` 내부 Lua 코드 원문 (설치 불필요·검토/감사 전용) | v1.0 | — |
| `CHANGELOG.md` | 문서 | 버전별 변경 및 검수 이력 | v1.0.0 | — |
| `LICENSE` | 문서 | 라이선스(CC BY-NC-SA 4.0) 및 원작자·변경 사항 고지 | — | — |

## 설치 및 업데이트 운용

1. **프리셋**: `Alter_Ego_Preset_v1.0.json`을 RisuAI 프리셋으로 불러옵니다.
2. **디스플레이 모듈**: `Alter_Ego_Preset_Module_v1.0.risum`을 RisuAI 모듈로 불러옵니다.
3. **플러그인**: `AD_for_Alter_Ego_Preset.js`와 `LD_for_Alter_Ego_Preset.js`를 RisuAI 플러그인으로 등록합니다.
   - GitHub URL은 대소문자와 공백을 구분하므로 저장소 내 파일명을 `//@update-url`과 정확히 일치시켜야 합니다(`AD_for_Alter_Ego_Preset.js`, `LD_for_Alter_Ego_Preset.js`).
   - 개발·실험본(snapshot)은 로컬에서 먼저 테스트하고, 검증이 끝난 안정판(release)만 `//@version`을 올려 `main` 브랜치에 커밋합니다.

## 라이선스 및 출처

이 저장소는 **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode)**(비상업적 이용, 출처 표시, 동일조건변경허락)에 따라 배포됩니다.

- **`AD_for_Alter_Ego_Preset.js`**: 원작 [ohohodeathwa/adgetoverhere](https://github.com/ohohodeathwa/adgetoverhere) (`Copyright (c) 2026 ohohodeathwa`, `CC BY-NC-SA 4.0`) 기반 수정본.
- **`LD_for_Alter_Ego_Preset.js`**: 원작 [ohohodeathwa/ldmakeithorny](https://github.com/ohohodeathwa/ldmakeithorny) 기반 수정본 (세부 변경 내역은 `LICENSE` 및 `CHANGELOG.md` 참조).
- **`Alter_Ego_Preset_v1.0.json` / `.risum`**: 프리셋 및 디스플레이 모듈 커스텀본.
