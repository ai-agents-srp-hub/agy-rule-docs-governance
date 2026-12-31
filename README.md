# agy-rule-docs-governance

> **프로젝트 문서(`docs/`) · Wiki · 이슈 거버넌스 상시 규칙** — Google Antigravity 단일 Rule 독립 저장소 (`ai-agents-srp-hub`)

## 개요

`STD-DOC-001` 표준에 기반하여, 일상 개발·설계·배포·운영·PR/MR 문맥에서 별도 요청 없이도 **Issue / Git(`docs/`) / Wiki 3영역 배치 원칙**, **4대 절대 금지(SSOT, 실운영 정보 보안, `TODO.md`·고아 `TODO` 금지, 대량 이미지 금지)**, **코드-문서 동시 동기화 및 운영 환류 트리거**를 상시 적용하는 초경량 Antigravity 규칙입니다.

## 저장소 구조

- `AGENTS.md`: Antigravity 상시 로드 규칙 본문 (단일 파일 유지)
- `LICENSE`: Apache License 2.0
- `.gitattributes`: LF 개행 통일 설정
- `.gitignore`: OS·에디터 산출물 제외 설정

## 적용 방법

```bash
git clone git@github.com:ai-agents-srp-hub/agy-rule-docs-governance.git
```

프로젝트 루트 또는 Antigravity 전역 규칙 경로에 `AGENTS.md`를 연결하여 사용합니다. 상세 문서 작성·템플릿·감사 워크플로우가 필요한 경우 `agy-skill-docs-governance` 또는 올인원 번들인 `agy-plugin-docs-governance`와 함께 사용하십시오.

## 연관 저장소

- Skill 묶음: [agy-skill-docs-governance](https://github.com/ai-agents-srp-hub/agy-skill-docs-governance)
- 통합 Plugin: [agy-plugin-docs-governance](https://github.com/ai-agents-srp-hub/agy-plugin-docs-governance)

## 라이선스

Apache License 2.0 ([LICENSE](./LICENSE))
