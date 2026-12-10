---
status: Draft
description: "v0.8.2 upstream-v0-9-sync ADR — pin 기준 / HWP5 회귀 fixture 이관 대응 / IR baseline 갱신 3건의 옵션 비교와 근거"
target: v0.8.2
last_updated: 2026-12-10
---

# v0.8.2 upstream-v0-9-sync — 설계 의사결정 리서치 요약

[v0.8.2/upstream-v0-9-sync.md](../../roadmap/v0.8.2/upstream-v0-9-sync.md) §결정 사항 중 외부 독자가 "왜?" 를 던질 만한 **3**건의 근거·대안·실패 시나리오를 기록한다. spec 본문이 최종 결정을 기술하고, 본 문서는 그 결정의 근거를 담는다.

## 결정 매트릭스

| # | 항목 | 옵션 비교 | 채택 | 1차 근거 |
|---|---|---|---|---|
| 1 | pin 기준 | A: 상류 `main` HEAD (`c200afa5`) / B: v0.9.2 태그 (`c5208776`, PR #37) | A | `main` 추적 정책. 둘의 차이는 상류 `.github/dependabot.yml` 1 파일 — 코드 동일 |
| 2 | HWP5 회귀 fixture | A: 상류 이관 경로 직접 참조 / B: `tests/fixtures/` 로 자체 복사 / C: `samples/` 의 다른 HWP5 로 전환 | A | 현행 "fixture 는 submodule" 정책 유지, 바이트 동일, 변경 최소 |
| 3 | IR baseline | A: 재생성 (파일명 유지) / B: 새 이름으로 재캡처 + 테스트 이름 변경 / C: 기존 baseline 유지 + 테스트 완화 | A | 차이가 상류 정확도 개선 2 건뿐, Frozen 문서 링크 보존 |

## 1. pin 기준

### 팩트

- 상류 GitHub compare `c5208776...c200afa5`: `ahead_by: 2, behind_by: 0`. 2 commit 은 `4e7bc15c ci: D3D 의존성의 비호환 자동 갱신 제한` + 그 merge, 변경 파일 `.github/dependabot.yml` 1 개.
- 이전 sync (v0.8.0 / v0.8.1) 는 모두 상류 `main` HEAD 를 pin 으로 썼다.

### 판단

코드가 같으므로 binding 관점 차이는 없다. 정책 일관성 (`main` HEAD 추적) 쪽을 택한다. CHANGELOG 에는 "v0.9.2 + CI 설정 1 commit" 으로 적어 태그 기준 독자도 바로 대응할 수 있게 한다.

## 2. HWP5 회귀 fixture

### 팩트

- 상류 [#8191](https://github.com/edwardkim/rhwp/pull/8191) (commit `60972534`) 이 `samples/aift.hwp` 를 `mydocs/pr/assets/issue7445/aift74/aift.hwp` 로 rename. 새 위치 blob `dbc92dccde8f…` 는 이전 pin 의 `samples/aift.hwp` blob 과 같다 (바이트 동일).
- 이관 사유 (상류 `aift74/README.md`): 74 쪽 렌더 피델리티가 기준 (90%) 미달이라 렌더 골든 검증에서 뺐다. 비렌더링 IR 왕복 검사는 상류 자신도 이관 경로를 읽게 바꿨다. "복원 조건" (전 쪽 90% 이상) 충족 시 회귀로 되돌린다고 적혀 있다.
- 우리 테스트가 쓰는 나머지 상류 샘플 4 개 (`table-vpos-01.hwpx`, `tac-img-02.hwpx`, `hwpx/business_overview.hwpx`, `hwpx/aift.hwpx`) 는 새 pin 에서도 `samples/` 에 그대로 있다.
- 상류는 Git LFS 를 쓰지만 `.gitattributes` 상 `pdf-large/` 만 대상 — 위 5 개 모두 일반 blob.

### 옵션 비교

- **A (채택) 이관 경로 직접 참조** — 변경은 경로 상수 1 개 (테스트·벤치) + 예제 기본값 3 곳. 단점: 상류가 복원 조건을 채워 다시 옮기면 경로가 또 바뀐다. 그때는 이번처럼 테스트가 `FileNotFoundError` 로 즉시 실패해 드러난다 (조용히 틀리지 않음).
- **B 자체 복사** — 상류 저장소 배치 변경과 완전히 분리되지만, 5.7 MB 바이너리를 우리 저장소에 추가하고 "fixture 는 submodule" 정책 (AGENTS.md) 을 바꾼다. 다른 샘플 4 개는 submodule 에 남아 기준이 둘로 갈린다.
- **C 다른 HWP5 샘플로 전환** — IR baseline (4.3 MB) · 74 쪽/표 90 개 전제의 테스트 다수를 다시 써야 하고, 상류가 같은 이유로 또 옮길 위험은 그대로.

### 판단

A. 정책 변경 (B) 은 본 PATCH 의 범위를 넘는 결정이라 별도로 판단한다.

## 3. IR baseline 갱신

### 팩트

- 새 pin 에서 `aift.hwp` 의 `to_ir()` 와 기존 baseline 의 구조 비교 결과 차이 2 건: `body[522].field_kind` / `body[525].field_kind` 가 `"unknown"` → `"memo"`.
- 두 블록의 `raw_instruction` 은 `MEMO/65535/1/…` / `MEMO/65535/2/…` — 원문이 메모 필드다. 우리 매퍼는 `FieldType::Memo => "memo"` (변경 없음) 이므로 상류 파서가 이 필드를 `Memo` 로 분류하기 시작한 결과다.
- `"memo"` 는 IR schema `"1.1"` 의 기존 `field_kind` 값 — schema 변경 없음.
- `table-vpos-01.hwpx` baseline 은 byte-equal 유지.
- baseline 파일 `v0_3_2_aift_ir.json` 은 Frozen `implementation/v0.4.0/migration.md` 가 링크한다.

### 옵션 비교

- **A (채택) 같은 명령으로 재생성, 파일명 유지** — diff 2 줄. 테스트의 갱신 안내 (`_REGEN_HINT`) 가 정한 경로 그대로.
- **B 새 이름으로 재캡처** — 이름은 정확해지지만 Frozen 문서 링크가 깨지고 (문서 lint 실패) 테스트 이름·trace 매핑도 바뀐다.
- **C 기존 baseline 유지 + 비교 완화** — 상류가 고친 분류를 회귀로 오인하거나, 완화 범위만큼 실제 회귀를 놓친다.

### 판단

A. 파일명의 `v0_3_2` 는 "v0.3.2 때 처음 캡처한 baseline" 이라는 계보 표지로 남는다.
