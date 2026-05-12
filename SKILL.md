---
name: doc-to-wiki-field-style
description: Convert Markdown (.md) or Word (.docx) design documents into Confluence Wiki deliverables in "필드파트 콘텐츠 기획 스타일" for Netmarble Neo Project T (Game of Thrones Kingsroad). Always produces TWO output files automatically — (1) a Confluence-pasteable Markdown file (text-only, no inline mockups, with a "HTML 기획서" link section at the top), and (2) a Confluence HTML-macro-ready HTML file with full field-part standard styling (gold/beige theme, tab navigation, visual mockups for HUD / world map / panels / result screens / progress cards). The two outputs are designed to live as TWO SEPARATE Confluence pages (a sister-page pattern), not a single combined page. Optionally uploads to Confluence directly via the wiki MCP after user confirmation — creating both pages and auto-linking them. Use whenever the user asks to convert MD/DOCX for wiki, says "이거 wiki용으로 만들어줘", "wiki에 올릴 자료 만들어줘", "필드파트 스타일로 wiki 자료 만들어줘", or otherwise needs a Confluence-ready document with the field-part standard. Replaces the legacy doc-to-html-field-style skill.
---

# 필드파트 콘텐츠 기획서 → Confluence Wiki 변환기

넷마블네오 프로젝트T 필드파트의 표준 콘텐츠 기획서를 **Confluence Wiki 게시용 산출물 2종**으로 자동 변환한다. 이전 스킬 `doc-to-html-field-style`을 폐기하고 이를 대체한다.

본 스타일은 콘텐츠 종류와 무관하게 적용 가능한 필드파트 표준이다 — 권역 이벤트, 던전, 신규 콘텐츠, 시즌 콘텐츠, 월드보스, 탐험 콘텐츠 등 모든 필드 콘텐츠 기획서에 사용된다.

## 트리거 시점

다음 표현 중 하나라도 나오면 본 스킬을 사용한다:

- "이거 wiki용으로 만들어줘"
- "wiki에 올릴 자료 만들어줘"
- "Confluence에 올릴 자료 만들어줘"
- "필드파트 스타일로 wiki 자료 만들어줘"
- "이 기획서를 컨플루언스용으로 바꿔줘"
- ".md / .docx 파일을 wiki에 올릴 수 있게 만들어줘"

## 핵심 원칙 — 두 파일 = 두 페이지 분리 운영

사용자가 한 가지만 요청해도 두 파일을 모두 생성한다. 두 파일은 **Confluence에서 별도 페이지로 분리 운영**되는 것을 전제로 한다 — 한 페이지에 MD + HTML 매크로를 혼합하는 것이 아니라, 자매 페이지(또는 부모-자식) 패턴.

| 파일명 | 대응 Confluence 페이지 | 특징 |
| --- | --- | --- |
| `{name}.md` | `{원본 제목}` 페이지 (텍스트 위주) | 표준 GFM. **시각 mockup 인라인 플레이스홀더 사용 안 함**. 첫 H2 섹션 "HTML 기획서"에 HTML 페이지 링크만 둠. 검색·코멘트·인덱싱에 최적화. |
| `{name}.html` | `{원본 제목} HTML 기획서` 페이지 (시각 위주) | HTML 매크로 하나로 통째 임베드. 시각 mockup·탭·골드 디자인 모두 적용. baseline CSS를 **그대로** 매크로 안에 임베드 (방어적 변환 자동 적용 안 함). |

이 패턴의 근거는 사용자의 실제 운영 페이지(`wiki.nmn.io/pages/viewpage.action?pageId=390250021`, `pageId=390250468`) 분석에서 확인됨.

## 출력 (선택) — Confluence 자동 업로드

두 파일 생성 후 **항상 사용자에게 질문한다**:

```
두 파일 생성이 완료되었습니다. Confluence에 두 페이지로 자동 업로드할까요?
- 예 → 부모 페이지 / 스페이스 키를 알려주세요
- 아니오 → 파일만 사용
```

사용자 동의 시 다음 순서로 진행 (자세한 절차는 `references/confluence-upload.md`):

1. HTML 페이지 먼저 생성 → 새 pageId 확보
2. MD 본문 첫 H2 섹션 "HTML 기획서"에 위 HTML 페이지 링크 삽입
3. MD 페이지 생성
4. 두 페이지 URL을 사용자에게 안내

MCP가 연결되지 않은 환경(`mcp__wiki__*` 도구 부재)에서는 업로드 단계를 자동으로 스킵하고, 파일 2종만 산출.

## 작업 절차

### 1단계 — 입력 파일 확인 및 콘텐츠 추출

- **`.md` 파일**: 텍스트 그대로 읽어 구조 분석
- **`.docx` 파일**: docx 변환 도구로 텍스트 + 표 + 이미지 참조 추출
- **여러 파일 동시 처리**: 각각 개별 변환 (한 파일당 MD + HTML 2개씩 산출)

### 2단계 — 문서 구조 자동 분석

추출한 콘텐츠를 다음 기준으로 자동 섹션 분리:

- 최상위 헤딩 (`#` 또는 H1) → 문서 제목
- 1뎁스 섹션 (`##` 또는 H2) → HTML 측 탭 / MD 측 섹션 그대로
- 2~3뎁스 섹션 (`###`/`####` 또는 H3/H4) → 내부 sub-heading
- 표(`|`) → tbl-wrap 표 컴포넌트
- 코드 블록(```) → pre/code 컴포넌트
- 인용 블록(`>`) → callout 컴포넌트 (cl-g/cl-b/cl-r/cl-a 자동 선택)
- 변경 이력 표 → 전용 hist-row 컴포넌트
- 목록 → ul/ol

**HTML 탭 분할 권장 5~9개**: 11개 이상이면 인접 섹션 묶고, 2개 이하이면 H3을 H2로 승격. MD에는 이 제약 적용 안 함 (원본 H2 구조 그대로 유지).

### 3단계 — 시각 mockup 자동 매핑 (HTML 전용)

다음 키워드가 본문에 있으면 HTML 측에 해당 mockup 컴포넌트를 자동 삽입한다. **MD 측에는 mockup 자리 표시 안 함** — 시각 자료는 HTML 페이지에 위임.

| 본문 키워드 | HTML mockup 컴포넌트 |
| --- | --- |
| "라운드", "단계 N / N", "토너먼트", "웨이브" | `round-grid` (3~5개 진행 카드) |
| "월드맵", "지도", "마커", "권역 위치" | `map-mock` |
| "참여 패널", "확인 팝업", "모달 UI", "입장 패널" | `panel-mock` |
| "HUD", "인게임 UI", "상태 표시" | `hud-mock` |
| "결과 화면", "보상", "클리어 등급", "정산" | `result-mock` |
| "진행 화면", "사이 화면", "전환", "버퍼", "정비" | `buffer-mock` |
| "흐름도", "동선", "플로우", "시퀀스" | `ascii-flow` |
| "테이블 관계", "ERD", "참조", "데이터 구조" | `ascii-flow` with arrows |
| "공식", "계산식", "점수 산정", "수식" | `formula` 블록 (다크 배경) |
| "협업", "결정 필요", "TBD", "확정 필요", "협의" | `collab-grid` |

상세 마크업은 `references/components.md`.

### 4단계 — 두 파일 동시 생성

#### 파일 1: `{name}.md` (Confluence 페이지 본문 — 텍스트 위주)

**구조**:

```markdown
# {원본 제목}

## HTML 기획서

[HTML 기획서 페이지 보기](<HTML 페이지 URL or placeholder>) — 시각 mockup·UX 플로우·UI 시안이 포함된 HTML 버전.

> 본 문서는 텍스트 위주의 본문이며, 시각 자료는 HTML 기획서 페이지를 참조하세요.

## 변경 이력
| 버전 | 작성일 | 작성자 | 변경 사항 |
| ... |

## 1. 콘텐츠 개요
...
```

**규칙**:
- 표준 GFM(GitHub Flavored Markdown)만 사용. Confluence 전용 매크로 문법 사용 금지.
- 이모지(📌, ✅, ⚠️ 등) 절대 사용 금지 — Confluence 마크다운 변환 시 에러.
- 시각 mockup 자리에 인라인 플레이스홀더 사용 안 함. 모든 시각 자료는 HTML 페이지에 위임.
- 첫 H2 섹션은 **"HTML 기획서"** — HTML 페이지 링크 + 한 줄 안내만.
- 변경 이력 표는 두 번째 H2 섹션으로.
- 본문은 표·목록·인용·코드블록·ASCII flow 중심.

자세한 규칙은 `references/markdown-output.md`.

#### 파일 2: `{name}.html` (Confluence HTML 매크로 본문)

**구조**:

```
<style>
[baseline CSS — field-style-reference.html 그대로 사용. 외부 폰트 import / 글로벌 셀렉터 / position:sticky 등 모두 그대로 유지]
</style>

<div class="doc-header">...</div>
<div class="tab-bar">...</div>
<div class="tab-content active" id="t01">...</div>
[...]
<div class="doc-footer">...</div>

<script>
[탭 전환 + 키보드 단축키]
</script>
```

**규칙**:
- baseline `references/field-style-reference.html`을 그대로 사용. CSS / 구조 손대지 않음.
- `<!DOCTYPE>`/`<html>`/`<head>`/`<body>`는 매크로 안에 두지 않음 (단지 `<style>` ... `</script>` 시퀀스만).
- **방어적 변환을 자동 적용하지 않음**: 외부 폰트 CDN import 유지 / `html, body{...}` 글로벌 셀렉터 유지 / `*{...}` 유니버설 유지 / `position: sticky` 유지 / `.field-doc-wrap` wrapper 추가 안 함.
- 이유: Confluence HTML 매크로는 iframe sandbox 환경이라 외부 페이지에 영향 없음. 사용자의 실제 운영 페이지가 이 패턴을 사용.
- 단, 사용자가 명시적으로 `--safe` 또는 "방어적 변환 적용해줘"라고 말하면 `references/confluence-conversion.md`의 5규칙을 적용.

자세한 절차는 `references/confluence-conversion.md` (옵션 사항).

### 5단계 — 필드파트 표준 스타일 (HTML 측)

전체 디자인은 `references/field-style-reference.html`의 baseline을 따른다:

- **레이아웃**: 왼쪽 240px 사이드바 + 메인 콘텐츠. 상단 가로탭 사용 금지 (2026-05-12 표준 변경).
- 메인 컬러: `#A87820` (gold), `#C99A2A` (gold2), `#D4B060` (gold-dim)
- 배경: `#F7F4EE` 베이지 톤
- 다크 mockup 영역: `#1A1510` 배경 + 골드 글로우
- 폰트: 시스템 폰트 폴백 체인 (Noto Sans KR / Noto Serif KR / JetBrains Mono / Cinzel + 시스템 폰트)
- 분류 색상 변수: `--umber` / `--horn` / `--mand` / `--grey` (도메인 적응 가능)
- 본문 폭: `.pane{max-width:920px}` (한국어 가독성 최적)

#### 레이아웃 — 사이드바 + 메인

```html
<button class="sidebar-toggle" aria-label="메뉴 토글">☰</button>
<aside class="doc-sidebar">
  <div class="sidebar-meta">[제목 / 버전 / 작성자]</div>
  <nav class="tab-bar">[세로 탭 목록]</nav>
</aside>
<main class="doc-main">
  <div class="tab-content active">[본문]</div>
  <div class="doc-footer">[CONFIDENTIAL · v0.X.X (DRAFT)]</div>
</main>
```

특징:
- Sticky 사이드바 (`position:sticky;top:0;height:100vh`)
- Active 탭: 왼쪽 골드 막대 4px + 골드 배경 (색맹 친화)
- DRAFT 메타 태그는 상단에서 제거 — footer의 `v0.X.X (DRAFT)`로만 표시
- 모바일(`@media (max-width:720px)`)에서 사이드바 햄버거 토글

자세한 마크업은 `references/components.md`의 1.1 / 1.5 섹션.

#### 콘텐츠별 컬러 변수 (도메인 적응)

baseline에는 결투 축제용 가문별 컬러 변수가 정의되어 있다. 다른 콘텐츠 작성 시:

- **3종 분류**: 기존 변수 그대로 활용 (의미만 재매핑)
- **2종 분류**: `--gold` + `--blue` 또는 `--red` + `--green` 사용
- **5종 이상**: 변수 추가 (`--t1` ~ `--t5`)

클래스 작명은 도메인 중립적으로 (예: 결투 특화 `umb`/`hrn`/`mnd` 대신 `t1`/`t2`/`t3`).

### 6단계 — Confluence 업로드 (선택, 두 페이지 생성)

두 파일 생성 후 사용자에게 업로드 여부 확인. 동의 시:

1. **HTML 페이지 먼저 생성** — `mcp__wiki__wiki_create_page(title="{원본 제목} HTML 기획서", body=<HTML 매크로 wrap>, parent_id, space_key)` → 새 pageId 받음.
2. **MD 본문에 링크 삽입** — 첫 H2 "HTML 기획서" 섹션의 placeholder를 위 HTML 페이지 URL로 교체.
3. **MD 페이지 생성** — `mcp__wiki__wiki_create_page(title="{원본 제목}", body=<MD>, parent_id, space_key)`.
4. **두 페이지 URL을 사용자에게 안내**.

기존 페이지 갱신 모드는 `wiki_update_page` 사용. 자세한 절차는 `references/confluence-upload.md`.

### 7단계 — 출력 및 안내

두 파일을 현재 작업 디렉토리에 저장하고 다음 안내를 응답 마지막에 추가:

```
- {name}.md   — Confluence 페이지 본문 (텍스트 위주)
- {name}.html — Confluence HTML 매크로 본문 (시각 mockup 포함)

두 파일은 별도 페이지로 분리해 게시하는 것을 권장합니다.
```

업로드를 진행했다면 두 페이지 URL도 함께 안내.

## 작업 원칙

- **영문 파일명만 사용** — Confluence URL 인코딩 이슈 회피 (예: `S1_DuelFestival_v018.md`)
- **두 페이지 분리 운영** — MD 페이지와 HTML 페이지를 한 페이지에 섞지 않음
- **HTML 탭 권장 5~9개** — 가독성 기준 (MD는 무제한)
- **두괄식·전문적·간결** — 결정-근거-실행 순서
- **게임 도메인 용어 그대로 사용** — Quest.Tb, ContentsChance, MultiEvent, 시즌 어픽스 등
- **MD에 이모지 0개** — Confluence 변환 에러 회피
- **HTML 매크로에 방어적 변환 자동 적용 안 함** — baseline 그대로 임베드. 사용자가 명시적으로 `--safe` 요청 시에만 변환.

## 자주 하는 실수와 회피 방법

| 실수 | 영향 | 회피 |
| --- | --- | --- |
| MD 본문에 mockup 인라인 플레이스홀더 삽입 | 두 페이지 분리 패턴 깨짐 / 본문 가독성 저하 | MD에는 mockup 표기 안 함. 첫 H2 "HTML 기획서" 섹션에 HTML 페이지 링크만. |
| MD에 이모지(📌, ✅, ⚠️ 등) 사용 | Confluence 마크다운 변환 에러 발생 | 모든 강조는 ASCII로 표기 (`**[mockup]**`, `**[TBD]**`, `**[주의]**` 등). HTML 매크로 안에는 이모지 사용 가능. |
| HTML 매크로용에 wrapper div 추가 | 사용자 실제 패턴과 불일치 / 불필요한 복잡도 | baseline HTML을 그대로 사용. 변환 자동 적용 안 함. |
| HTML 매크로용에 외부 폰트 CDN 제거 | 사용자 실제 패턴과 불일치 | `@import url('https://fonts.googleapis.com/...')` 그대로 유지. 사용자가 명시적으로 `--safe` 요청 시에만 제거. |
| MD에 인라인 HTML 다량 삽입 | Confluence 변환 깨짐 | 마크다운 문법 우선. |
| MD/HTML 두 페이지 제목이 같음 | Confluence가 자식 페이지 생성 거부 | HTML 페이지는 `... HTML 기획서` 접미사 붙임. |
| 한글 파일명 | URL 인코딩 깨짐 | 영문 + 언더스코어. |

## 필드파트 워크플로우 컨텍스트

본 스킬은 **넷마블네오 프로젝트T 필드파트**의 콘텐츠 기획 표준이다. 필드파트는 오픈월드 내 탐험 콘텐츠, 신규 콘텐츠, 권역 이벤트, 시즌 콘텐츠 등을 담당한다.

산출물은 PD / 팀장 / 협업 파트(전투/UX/시네마틱/아트/시스템)에게 공유되는 공식 기획서다. Confluence Wiki가 정식 게시 채널.

자주 등장하는 도메인 용어:
- 권역 이벤트 / MultiEvent / 멀티 인스턴스 월드
- 시즌 효과 / 시즌 어픽스 / 월드레벨 / 스케일링
- ContentsChance / 콘텐츠 티켓 / 보상 정책
- 데이터레이어 / 시퀀스 / 입장 패널 / 결과 화면
- Quest.Tb / QuestTask.Tb / TaskType / EQuestTaskType

콘텐츠별 특화 용어는 작성 문서에 따라 유연하게 사용 (예: 결투 축제·습격방어전·기억의 제단·심연의 제단·장벽너머원정 등).

## 참조 파일

- `references/components.md` — HTML 시각 컴포넌트 마크업 카탈로그
- `references/markdown-output.md` — MD 출력 형식 규칙 + "HTML 기획서" 섹션 작성법
- `references/confluence-conversion.md` — HTML 매크로 방어적 변환 절차 (옵션 사항, `--safe` 시에만 적용)
- `references/confluence-upload.md` — MCP를 통한 두 페이지 동시 업로드 절차
- `references/field-style-reference.html` — CSS baseline 전체 (필수 baseline)

## 검증된 실제 사례

본 스킬의 출력 패턴은 다음 운영 페이지를 baseline으로 검증됨:

- MD 페이지: `https://wiki.nmn.io/pages/viewpage.action?pageId=390250021` ([S1] 북부 기수 결투 축제 구현기획서)
- HTML 페이지: `https://wiki.nmn.io/pages/viewpage.action?pageId=390250468` ([S1] 북부 기수 결투 축제 구현 기획서 HTML 기획서)
