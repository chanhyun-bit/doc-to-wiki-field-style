# Confluence 자동 업로드 절차 (MCP, 두 페이지 분리 운영)

두 파일(`{name}.md`, `{name}.html`) 생성 후, 사용자가 동의하면 Confluence Wiki MCP를 통해 **두 페이지를 자동 생성**한다 — 본 스킬의 기본 패턴은 MD와 HTML을 자매 페이지로 분리한다.

## 사용 가능한 MCP 도구

로컬 환경의 wiki(Confluence) MCP가 제공하는 핵심 도구:

| 도구 | 용도 |
| --- | --- |
| `mcp__wiki__get_confluence_status` | 연결 상태 확인 |
| `mcp__wiki__wiki_list_spaces` | 사용 가능한 스페이스 목록 |
| `mcp__wiki__wiki_search` | CQL 검색 (부모 페이지 찾기) |
| `mcp__wiki__wiki_get_page` | 페이지 본문 / 메타 조회 |
| `mcp__wiki__wiki_get_page_by_title` | 제목으로 페이지 조회 |
| `mcp__wiki__wiki_get_children` | 자식 페이지 목록 |
| `mcp__wiki__wiki_create_page` | 신규 페이지 생성 |
| `mcp__wiki__wiki_update_page` | 기존 페이지 갱신 (version 자동 처리) |
| `mcp__wiki__wiki_add_attachment` | 파일 첨부 |

## 사전 점검 — MCP 가용성

다음 조건이 충족되어야 자동 업로드 가능:

- `mcp__wiki__*` 계열 도구가 현재 세션에서 호출 가능
- (선택) `get_confluence_status` 호출 시 정상 응답

MCP 미연결 시 안내:

```
Confluence MCP가 연결되어 있지 않아 자동 업로드는 건너뜁니다.
생성된 두 파일을 직접 Confluence에 두 페이지로 분리해 게시해 주세요:

1. {name}.md  → 텍스트 위주 페이지의 본문에 붙여넣기
   (Confluence는 마크다운을 자동 변환)
2. {name}.html → 별도 HTML 페이지 생성 → HTML 매크로 안에 붙여넣기

권장: MD 페이지의 첫 H2 "HTML 기획서" 섹션에 HTML 페이지 링크 수동 추가.
```

## 단계 1 — 사용자 확인 + 부모 페이지 결정

파일 산출 직후 사용자에게 질문:

```
두 파일 생성이 완료되었습니다.
- {name}.md   ({byte_count} bytes)
- {name}.html ({byte_count} bytes)

Confluence에 두 페이지로 자동 업로드할까요?
- 예 → 부모 페이지 URL 또는 page ID를 알려주세요
- 아니오 → 파일만 사용
```

사용자가 동의하면 다음 정보를 수집:

| 항목 | 수집 방법 |
| --- | --- |
| 부모 페이지 ID | URL의 `pageId=` 또는 짧은 URL (`/x/XXXX`) 또는 직접 숫자 |
| MD 페이지 제목 | 기본값 = 원본 H1 |
| HTML 페이지 제목 | 기본값 = `{원본 H1} HTML 기획서` |
| 스페이스 키 | 부모 페이지에서 자동 조회 |

부모 페이지 ID 검증:

```python
mcp__wiki__wiki_get_page(page_id=<부모ID>)
```

404가 나면 사용자에게 ID 재확인 요청.

## 단계 2 — HTML 페이지 먼저 생성

HTML 페이지를 먼저 만들어야 그 페이지의 ID를 MD 본문에 링크로 삽입할 수 있다.

**HTML 페이지 본문 형식** — `{name}.html`을 HTML 매크로로 감싼다:

```xml
<ac:structured-macro ac:name="html" ac:schema-version="1">
  <ac:plain-text-body><![CDATA[
{HTML 본문 전체 — <style>로 시작 </script>로 끝}
  ]]></ac:plain-text-body>
</ac:structured-macro>
```

호출:

```python
result = mcp__wiki__wiki_create_page(
    parent_id="<부모 page id>",
    space_key="<스페이스 키>",  # 자동 추론 가능 시 생략
    title="<원본 H1> HTML 기획서",
    body=<위 매크로 wrap XHTML>,
)
new_html_page_id = result.page_id
new_html_page_url = result.url  # 또는 f"https://wiki.nmn.io/pages/viewpage.action?pageId={new_html_page_id}"
```

## 단계 3 — MD 본문 첫 H2 섹션 치환

`{name}.md` 파일의 첫 H2 "HTML 기획서" 섹션에 있는 placeholder를 위에서 받은 HTML 페이지 URL로 교체.

**Before** (`{name}.md` 안의 placeholder):
```markdown
## HTML 기획서

`{name}.html` 파일을 별도 Confluence 페이지의 HTML 매크로에 붙여넣어 게시. ...
```

**After** (URL 삽입):
```markdown
## HTML 기획서

[HTML 기획서 페이지 보기](<new_html_page_url>) — 시각 mockup·UX 플로우·UI 시안이 포함된 HTML 버전.

> 본 문서는 텍스트 위주의 본문이며, 시각 자료는 HTML 기획서 페이지를 참조하세요.
```

## 단계 4 — MD 페이지 생성

**MD 페이지 본문 형식** — Confluence가 마크다운을 자동 인식하므로 마크다운 매크로 또는 직접 변환:

```xml
<ac:structured-macro ac:name="markdown">
  <ac:plain-text-body><![CDATA[
{치환된 MD 본문}
  ]]></ac:plain-text-body>
</ac:structured-macro>
```

호출:

```python
result = mcp__wiki__wiki_create_page(
    parent_id="<부모 page id>",
    space_key="<스페이스 키>",
    title="<원본 H1>",
    body=<위 마크다운 wrap XHTML>,
)
new_md_page_id = result.page_id
new_md_page_url = result.url
```

## 단계 5 — 검증 + 사용자 안내

두 페이지 생성 후 `wiki_get_page`로 본문에 매크로가 정상 포함됐는지 확인.

성공 시 사용자에게 안내:

```
[OK] Confluence 두 페이지가 생성되었습니다.

- MD 페이지: {new_md_page_url}
- HTML 페이지: {new_html_page_url}

MD 페이지의 첫 H2 "HTML 기획서" 섹션에서 HTML 페이지로 이동할 수 있습니다.

확인 사항:
1. 두 페이지 새로고침하여 렌더링 확인
2. HTML 페이지에서 매크로가 텍스트로 출력되면 → 스페이스 어드민에 HTML 매크로 활성화 요청
3. MD 페이지에서 표·코드블록 정상 변환 확인
```

실패 시:

```
[FAIL] 업로드 실패: {에러 메시지}

생성된 파일은 그대로 사용 가능합니다:
- {name}.md   → Wiki 페이지 본문에 직접 붙여넣기
- {name}.html → 별도 페이지의 HTML 매크로에 붙여넣기

권장: 두 페이지로 분리해서 게시하고, MD 페이지의 첫 H2 섹션에 HTML 페이지 링크 수동 추가.
```

## 기존 페이지 갱신 모드

원본 기획서가 수정되어 다시 변환하는 경우, 이미 있는 두 페이지를 갱신:

```python
# HTML 페이지 갱신 먼저
mcp__wiki__wiki_update_page(
    page_id="<기존 HTML page id>",
    title="<원본 H1> HTML 기획서",
    body=<HTML 매크로 wrap XHTML>,
)

# MD 페이지 갱신 (HTML URL은 동일하므로 placeholder 재사용)
mcp__wiki__wiki_update_page(
    page_id="<기존 MD page id>",
    title="<원본 H1>",
    body=<마크다운 wrap XHTML>,
)
```

version은 MCP 도구가 자동 처리. 충돌 시 사용자에게 재시도 여부 질문.

## 안전 가드

업로드 전에 반드시 확인:

- [ ] 사용자가 명시적으로 "예"라고 동의 (자동 업로드 금지)
- [ ] 부모 페이지 ID가 유효
- [ ] 갱신 모드 시 기존 페이지를 정말 덮어써도 되는지 (제목·작성자 표시 후 재확인)
- [ ] 동일 제목 자식 페이지가 이미 있는지 확인 (`wiki_get_children`)

동일 제목 페이지가 이미 있으면 사용자에게 명시:

```
같은 제목의 페이지가 이미 존재합니다:
- "{기존 제목}" (ID {기존ID}, 마지막 수정 {날짜}, by {작성자})

다음 중 어떻게 할까요?
1. 기존 페이지 갱신 (덮어쓰기)
2. 새 자식 페이지로 생성 (제목 끝에 v0.X 등 버전 표기)
3. 업로드 취소
```

## 단일 페이지 모드 (예외 — 사용자가 명시적으로 요청 시)

기본은 두 페이지 분리이지만, 사용자가 "한 페이지에 합쳐서 올려줘"라고 명시하면:

```xml
<ac:structured-macro ac:name="markdown">
  <ac:plain-text-body><![CDATA[
{MD 본문 — 단, 첫 H2 "HTML 기획서" 섹션은 제거하거나 "본문 하단의 HTML 기획서 매크로 참조"로 변경}
  ]]></ac:plain-text-body>
</ac:structured-macro>

<hr/>

<ac:structured-macro ac:name="html" ac:schema-version="1">
  <ac:plain-text-body><![CDATA[
{HTML 본문 전체}
  ]]></ac:plain-text-body>
</ac:structured-macro>
```

이 경우 한 페이지에 두 매크로가 공존하지만, 페이지 길이가 폭증하고 본문 검색이 어려워지므로 권장하지 않음.

## CQL 검색 예시 (참고)

부모 페이지를 찾을 때 `wiki_search`에 사용 가능한 CQL:

```
type = "page" AND space = "PROJT" AND title = "필드파트 콘텐츠 기획"
type = "page" AND space = "PROJT" AND ancestor = "{부모ID}"
type = "page" AND title ~ "S1_Duel*"
```

`title ~` 와일드카드는 토큰 단위.

## 검증된 실제 사례

본 절차의 두 페이지 분리 패턴은 다음 운영 페이지로 검증됨:

- MD 페이지: `wiki.nmn.io/pages/viewpage.action?pageId=390250021` — `[S1] 북부 기수 결투 축제 구현기획서`
- HTML 페이지: `wiki.nmn.io/pages/viewpage.action?pageId=390250468` — `[S1] 북부 기수 결투 축제 구현 기획서 HTML 기획서`

두 페이지는 같은 부모(`시즌 기획서`) 아래 자매 페이지로 운영되며, MD 페이지의 첫 H2 섹션에서 HTML 페이지로 연결되어 있다.
