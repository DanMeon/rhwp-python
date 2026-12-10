---
status: Draft
description: "v0.8.2 — 상류 rhwp v0.9.2 ('main' HEAD) 흡수. 상류 workspace 선언·'get_bin_data' 반환 타입 변경 대응 + HWP5 회귀 fixture 이관 경로 추종 + 메모 필드 분류 개선에 따른 IR baseline 갱신"
target: v0.8.2
last_updated: 2026-12-10
---

# v0.8.2 — 상류 v0.9 sync

v0.8.1 이 고정한 상류 pin `10f5c51e` (v0.7.17 + 68) 이후 상류 `main` 이 v0.9.2 까지 진행했다 (18,084 commit). 본 PATCH 는 그 결과를 pin 으로 흡수하고, 흡수 과정에서 깨지는 binding 빌드·회귀 fixture·IR baseline 세 지점만 맞춘다. 공개 API·IR schema (`"1.1"`) 불변, 추가 표면 없음.

외부 기여 PR [#37](https://github.com/DanMeon/rhwp-python/pull/37) 이 같은 sync 를 v0.9.2 태그 기준으로 먼저 제안했고, 그 커밋 (workspace 제외 + `get_bin_data` 대응) 을 작성자 기록째 채택한 위에 나머지를 얹는다.

주요 결정의 근거·대안·실패 시나리오는 짝 페어: [upstream-v0-9-sync-research.md](../../design/v0.8.2/upstream-v0-9-sync-research.md).

## 결정 사항

| 항목 | 값 | 근거 |
|---|---|---|
| 1 — submodule pin | `10f5c51e` → `c200afa5` (상류 `main` HEAD = v0.9.2 태그 `c5208776` + `.github/dependabot.yml` 1 commit) | `main` 추적 정책 유지. v0.9.2 태그와 코드 동일 — 차이는 상류 CI 설정 파일 1개. 자세한 비교는 ADR §1 |
| 2 — Cargo workspace | 우리 `[workspace]` 에 `exclude = ["external/rhwp"]` | 상류 0.9.x 가 자체 `[workspace]` 를 선언해, 제외하지 않으면 `multiple workspace roots` 로 빌드가 시작되지 않음 (PR #37) |
| 3 — `get_bin_data` 대응 | `PyBytes::new(py, &bytes)` | 상류 `DocumentCore::get_bin_data` 반환이 `Option<&[u8]>` → `Option<Vec<u8>>` 로 바뀜. 소비 측 borrow 만 조정, 동작 동일 (PR #37) |
| 4 — HWP5 회귀 fixture | 상류 이관 경로 `mydocs/pr/assets/issue7445/aift74/aift.hwp` 를 직접 참조 | 상류가 렌더 피델리티 미달로 `samples/aift.hwp` 를 이슈 자산으로 rename (git blob `dbc92dcc` 동일 — 바이트 동일). "fixture 는 submodule 에서 읽는다" 현행 정책 유지. 대안 (자체 복사 / 다른 샘플 전환) 비교는 ADR §2 |
| 5 — IR baseline | `tests/baselines/v0_3_2_aift_ir.json` 을 새 pin 출력으로 재생성 (2 줄 변경), 파일명 유지 | 상류 파서가 `MEMO/…` 지시어 필드를 `FieldType::Memo` 로 분류하기 시작해 2 개 `FieldBlock.field_kind` 가 `"unknown"` → `"memo"`. 원문 지시어와 일치하는 정확도 개선이라 갱신이 맞음. 파일명은 Frozen 문서가 링크해 유지. ADR §3 |
| 6 — 버전 등급 | v0.8.2 PATCH | 공개 API 시그니처·IR schema 불변, 표면 신규 0. 출력 값 변화는 상류 분류 정확도 개선 2 건뿐 |

## 인수조건

- **AC-1** — 새 pin 에서 `cargo check` / `cargo clippy --all-targets -- -D warnings` / `maturin develop --release` 가 기존 `Cargo.lock` 없이 (의존성 새로 해석) 통과하고, `rhwp.rhwp_core_version()` 이 `"0.9.2"` 를 반환한다.
- **AC-2** — `aift.hwp` 의 `to_ir()` JSON (source 제외) 이 재생성한 baseline 과 byte-equal 이고, 이전 baseline 대비 차이는 `MEMO/` 지시어를 가진 `FieldBlock` 2 개의 `field_kind` (`"unknown"` → `"memo"`) 뿐이다.
- **AC-3** — `table-vpos-01.hwpx` 의 `to_ir()` JSON 은 기존 baseline 과 byte-equal (변경 0).
- **AC-4** — `pytest -m "not slow"` 회귀 0 — 이관 경로의 `aift.hwp` 를 쓰는 기존 테스트 전부 통과. `aift.hwpx` / `table-vpos-01.hwpx` 의 `verify_hwpx_roundtrip()` 무손실 유지 (상류 `diff_documents` 비교 항목이 19 → 22 종으로 늘어난 상태에서).

## 영구 비목표

- **상류 `devel` 선제 채택** — 미릴리스 브랜치라 `main` 추적 정책상 다음 GA sync 대상.
- **`Cargo.lock` 커밋 정책 변경** — PR #37 이 보고한 `bindgen` 컴파일 실패는 의존성을 새로 해석한 환경에서 재현되지 않음 (상류 lock 과 같은 `prettyplease 0.3.0` 선택). 본 PATCH 범위 밖.
- **HWP5 writeback (v0.9.0)** — 별도 MINOR. 본 sync 로 상류 `export_hwp_with_adapter` 가 `&self` 로 바뀐 점은 v0.9.0 spec 작성 시 반영할 입력.

## 참조

- 짝 페어 (ADR): [upstream-v0-9-sync-research.md](../../design/v0.8.2/upstream-v0-9-sync-research.md)
- 상류 fixture 이관: [edwardkim/rhwp#8191](https://github.com/edwardkim/rhwp/pull/8191) (commit `60972534`), 이관 사유 `external/rhwp/mydocs/pr/assets/issue7445/aift74/README.md`
- 상류 릴리스: [v0.9.2](https://github.com/edwardkim/rhwp/releases/tag/v0.9.2)
