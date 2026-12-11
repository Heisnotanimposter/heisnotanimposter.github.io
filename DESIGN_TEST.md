# DESIGN TEST — Frontend Experiment Branch

> **이 문서는 실험 전용입니다. 운영 서비스와 무관하며, `main`에 병합하기 전까지
> 프로덕션에 어떤 영향도 주지 않습니다.**

## Isolation (프로덕션 보존 구조)

| 항목 | 값 |
|---|---|
| 운영본 경로 | `/Users/seungwonlee/Documents/GitHub/heisnotanimposter.github.io` |
| 운영본 브랜치 | `A1` = `main` = `ad44e11` (origin/HEAD → main, GitHub Pages 서빙 소스) |
| 실험 worktree | `/Users/seungwonlee/Documents/GitHub/heisnotanimposter.github.io-design-test` |
| 실험 브랜치 | `design-test` (from `main@ad44e11`) |
| 운영본 미추적 파일 | `LEARNING_ARCHIVE_LINKAGE_PLAN.md` — 그대로 보존됨 (실험과 분리) |

운영본 디렉토리는 checkout/수정하지 않았고, 실험은 별도 git worktree에서 수행합니다.
실험 종료 시 worktree만 제거하면 흔적이 없습니다:

```bash
git worktree remove ../heisnotanimposter.github.io-design-test
```

## Preview

```bash
cd /Users/seungwonlee/Documents/GitHub/heisnotanimposter.github.io-design-test
python3 -m http.server 8765 --bind 127.0.0.1
# 브라우저: http://127.0.0.1:8765/index.html
```

## v1 — Aero Skyway / Void & Relic (source: `~/Desktop/designlanguage.html`)

스펙 문서(`designlanguage.html`)를 운영본 `index.html`에 **CSS-only 리스킨**으로
처음 적용한 실험입니다. 콘텐츠·DOM·JS는 건드리지 않았습니다.

Spec → implementation mapping:

- **Monumental Scale vs Solitary Focus** — 컨테이너 `860px → 1160px`, 여백
  `clamp(36px, 6vw, 72px)`, 히어로 타이틀 `clamp(28px, 4.6vw, 46px)`,
  대신 메타 라벨은 11–12px mono로 작게 유지 (tiny focal points).
- **Atmospheric Light (Aero Skyway)** — `#F4F7FA` / `#DCE4EC` / `#2B5B84`.
- **Subterranean Dark (Void & Relic)** — `#0B0F17` / `#141B29` / `#A3B4CC`.
- **Times (Original, 복원)** — 운영본 `main@ad44e11`의 기존 디자인 언어
  (흑백 모노톤, Times New Roman, 최대 너비 860px)를 그대로 복원해
  `:root[data-theme="times"]` 스코프로 이식했습니다 (원본 `@media print`는
  현행 프린트 블록이 전 테마 강제하므로 제외). CV의 `.item-block` 등 원본에
  스타일이 없던 생성 마크업은 Times에서 카드 테두리 없이 원본 무스타일
  상태로 되돌리고, Aero 변수는 `:root:not([data-theme])`로 한정해
  Times/Void에 새지 않도록 했습니다. 이후 Times 가독성 개선(전통 방식):
  본문 행간 1.75(CJK 1.9 + `keep-all`), 목록 들여쓰기 28px, CV 항목 하단
  hairline 구분선, 섹션·표·카드 여백 확장을 Times 스코프로만 적용합니다.
  테마는 **Aero → Void → Times → Aero** 순으로 헤더 토글 버튼이 순환하며,
  버튼 라벨은 다음 테마명을 표시합니다. 저장값이 없으면 초기값은
  `prefers-color-scheme`(다크면 Void, 아니면 Aero)이고, 선택은 기기별
  `localStorage`(`design-test-theme`)에 저장됩니다.
- **Prismatic Accents** — 오로라 틸 `#4EE2EC`, 아이리데슨트 바이올렛 `#9D7BFF`,
  솔라 골드 `#F5D08A`는 글로우/보더/상태 칙에만 사용. 본문 텍스트용으로는
  대비를 확보한 딥 버전(`#0B7280` 등)을 별도 토큰으로 분리.
- **Organic Grounding** — 모스 그린 `#4A6B53` (Void에서는 `#7FA98B`)를
  카드 배지의 상태 점에만 절제해 사용.
- **Typography** — 디스플레이: Cinzel (ALL CAPS, tracking `0.24–0.28em`),
  본문: Inter 300–400, 라벨/메타: JetBrains Mono 11–12px.
  단, CJK 헤딩은 `:lang(ko|ja|zh)` 규칙으로 tracking을 `0.08em`으로
  조이고 `text-transform`을 끕니다 (Cinzel에 CJK 글리프 없음, 한국어
  자간 과다 방지). 한국어 디스플레이는 Noto Serif KR로 폴백합니다.
- **Megalithic Geometry** — border-radius `2px` (버튼/뱃지 `1px`).
- **Hairline Dividers** — `1px` 저투명 보더 + 섹션 헤딩은 좌우 그라데이션
  페이드로 경계에서 사라지게 표현.
- **Frosted Mist & God-Rays** — 헤더/카드 `backdrop-filter: blur(24px)`,
  고정 배경 레이어(radial aurora mist + `repeating-linear-gradient` 광선)에
  26초 `ambient-drift` 애니메이션. `prefers-reduced-motion` 존중.
- **Glacial Easing** — 전이 기본값 `800ms cubic-bezier(0.16, 1, 0.3, 1)`.
- **Luminous Hover** — 위치 이동 없이 보더 글로우 + 상단 빛 쓸림
  (`::before` 그라데이션 sweep)만으로 반응.
- **Print** — 테마와 무관하게 항상 흰 종이/검정 글자(Aero paper)로 강제.

## Preservation guarantees (zero-data-loss)

운영본과 실험본을 기계적으로 대조해 검증했습니다 (2026-12-11):

- `id` 45개 전부 유지 (신규: `themeToggle`, `metaThemeColor` 2개만 추가)
- `data-i18n` 74개, `data-key` 8개, `onclick` 8개, `data-lang` 4개 — 순서 포함 동일
- 4개 언어(EN/KOR/JP/CHN) 번역 키 각 107개 — **완전 동일**
- 본문 인라인 스크립트(번역 사전 + 뷰/모달/검색 로직) — **byte-identical**
- `</style>` 이하 본문은 테마 토글 버튼과 토글 스크립트 삽입을 제외하고 동일
- 인라인 스크립트 3개 전부 `node --check` 통과, CSS 중괄호 균형 154/154

브라우저 검증 (headless Chrome + CDP, 로컬 서버):

- Aero→Void→Times 토글 순환, Times 적용 시 원본 스타일 복귀 확인,
  `localStorage` 저장/복원 확인
- 한국어 전환 시 `lang=ko`, 헤딩 자간 `3.2px`로 축소 확인
- 뷰 전환(Showcase ↔ Curriculum), 검색 필터(no-match 0건 / 리셋 7건),
  모달 열기(CS229, 탭 5개) 동작 확인
- 390px 모바일 에뮬레이션: 가로 오버플로 요소 0개

## Known limitations / next experiments

- 모바일 헤더는 브랜드/컨트롤/내비 3단 구조입니다 (토글 버튼 추가로
  2단으로는 390px에서 줄바꿈이 어색해 의도적으로 3단으로 고정).
  내비 라벨은 모바일에서 2줄 래핑을 허용해 잘림을 방지합니다
  (데스크톱 고정폭 슬롯 규칙은 그대로 유지).
- 히어로 표(`.academic-table`)는 DOM 보존을 위해 래퍼를 추가하지 않았어
  좁은 화면에서 열이 압축됩니다. 모바일 전용 재설계는 다음 실험 후보.
- 스펙의 "팔레트가 교대한다"는 아이디어는 v1에서 테마 토글로 구현했고,
  섹션별 Aero/Void 교대 레이아웃은 후속 실험 후보입니다.
- god-ray/오로라 배경은 의도적으로 매우 은은합니다. 강화 시
  `body::before/::after`의 `--glow-*`, `--ray` 토큰만 조정하세요.
- 기존 `feature/aero-stoic` 브랜치(과거 atmospheric 디자인)는 현재
  `main`의 조상 커밋이라 콘텐츠가 27개 커밋 뒤처져 있어 재사용하지
  않고 이 브랜치에서 새로 시작했습니다.

## Rollback

실험이 실패하면 이 브랜치만 버리면 됩니다. 운영본(`A1`/`main`)은
처음부터 건드리지 않았으므로 롤백할 것이 없습니다.
