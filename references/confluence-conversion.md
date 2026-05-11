# Confluence HTML 매크로용 변환 절차 (옵션 사항)

## 중요 — 본 변환은 기본값에서 자동 적용되지 않음

사용자의 실제 운영 환경(`wiki.nmn.io`)에서는 Confluence HTML 매크로가 iframe sandbox로 동작하므로, 외부 폰트 import / 글로벌 CSS 셀렉터 / `position: sticky` / wrapper div 같은 "방어적 변환"이 **불필요**하다. 검증된 실제 운영 페이지(`pageId=390250468`)도 baseline HTML을 변환 없이 그대로 매크로 안에 사용 중이다.

따라서 `doc-to-wiki-field-style` 스킬의 **기본 동작은 본 변환을 적용하지 않는다**. baseline HTML(`field-style-reference.html`)을 그대로 매크로 안에 임베드한다.

본 문서의 5규칙은 다음과 같은 **예외 상황에서만** 적용한다:

- 사용자가 명시적으로 `--safe` 옵션 또는 "방어적 변환 적용해줘"라고 요청
- 다른 위키 시스템(iframe sandbox가 없는 환경)에 게시할 때
- HTML 매크로 권한이 없어 페이지 본문에 직접 임베드해야 할 때
- CSS 충돌이 실제로 관측됐을 때

## 기본 동작 (변환 미적용)

baseline `field-style-reference.html`의 `<style>` ... `</script>` 영역을 그대로 잘라 다음 Confluence storage format으로 감싼다:

```xml
<ac:structured-macro ac:name="html" ac:schema-version="1">
  <ac:plain-text-body><![CDATA[
<style>
[baseline CSS — 외부 폰트 import / 글로벌 셀렉터 / sticky 모두 유지]
</style>

<div class="doc-header">...</div>
<div class="tab-bar">...</div>
<div class="tab-content active" id="t01">...</div>
[...]
<div class="doc-footer">...</div>

<script>
[탭 전환 + 키보드 단축키]
</script>
  ]]></ac:plain-text-body>
</ac:structured-macro>
```

`<!DOCTYPE>`/`<html>`/`<head>`/`<body>` 태그만 제거. CSS·구조 변환 없음.

## 방어적 변환 5규칙 (옵션 사항)

`--safe` 옵션 시 또는 사용자 명시 요청 시에만 적용.

Confluence 페이지는 이미 자체 HTML 구조(`<html>`, `<head>`, `<body>`)를 가지고 있어서, 매크로 안에 다시 이 구조를 넣으면 페이지 전체가 깨진다. 또한 매크로 안의 CSS가 페이지 외부 영역(헤더, 사이드바, 댓글)까지 영향을 주지 않도록 격리해야 한다.

## 변환 규칙 5가지

### 규칙 1 — 문서 껍데기 태그 제거

다음 태그를 모두 제거한다 (시작/끝 태그 모두):

```
<!DOCTYPE html>
<html>, </html>
<head>, </head>  ← 단, 안의 <style>은 살림
<meta>           ← 모두 제거
<title>          ← 제거
<body>, </body>
```

결과 형태:

```
<style>
[모든 CSS]
</style>

<div class="field-doc-wrap">
[모든 본문 콘텐츠]
</div>

<script>
[모든 스크립트]
</script>
```

시작은 `<style>`, 끝은 `</script>`여야 한다.

### 규칙 2 — CSS 글로벌 셀렉터를 wrapper로 한정

다음 패턴을 변환한다:

**Before**:
```css
html, body {
  min-height: 100vh;
  background: var(--bg);
  color: var(--text);
  font-family: var(--ff-sans);
  font-size: 14px;
  line-height: 1.6;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

**After**:
```css
.field-doc-wrap {
  background: var(--bg);
  color: var(--text);
  font-family: var(--ff-sans);
  font-size: 14px;
  line-height: 1.6;
}

.field-doc-wrap * {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

변경 사항:
- `html, body` → `.field-doc-wrap`
- `min-height: 100vh` 제거 (iframe 안에서 의미 없음)
- `*` → `.field-doc-wrap *`

`:root { --변수명 }` 정의는 그대로 유지 (CSS 변수는 글로벌이라도 안전).

### 규칙 3 — 본문 전체를 wrapper div로 감싸기

`<style>` 직후, 모든 본문 콘텐츠를 `<div class="field-doc-wrap">...</div>`로 감싼다.

```html
<style>
[CSS]
</style>

<div class="field-doc-wrap">    ← 여기 시작
<div class="doc-header">...</div>
<div class="tab-content">...</div>
<!-- 모든 본문 -->
<div class="doc-footer">...</div>
</div>                          ← 여기 종료

<script>
[스크립트]
</script>
```

스크립트는 wrapper 밖에 둔다 (탭 전환 querySelectorAll이 wrapper 안의 요소를 찾을 수 있음).

### 규칙 4 — `position: sticky` 제거

iframe 환경에서 sticky positioning은 viewport 기준이 맞지 않아 깨진다. 다음 변환을 적용한다:

**Before**:
```css
.doc-header {
  background: var(--bg2);
  border-bottom: 2px solid var(--gold-border);
  padding: 20px 40px 0;
  position: sticky;
  top: 0;
  z-index: 200;
  box-shadow: 0 2px 12px rgba(0,0,0,.08);
}
```

**After**:
```css
.doc-header {
  background: var(--bg2);
  border-bottom: 2px solid var(--gold-border);
  padding: 20px 40px 0;
  box-shadow: 0 2px 12px rgba(0,0,0,.08);
}
```

`position`, `top`, `z-index` 모두 제거.

### 규칙 5 — 외부 폰트 import 제거 (오프라인용도 동일)

이 규칙은 매크로용/오프라인용 둘 다 적용된다. 회사 네트워크에서 외부 CDN이 차단될 수 있다.

**제거 대상**:
```css
@import url('https://fonts.googleapis.com/...');
```

**대체 — CSS 변수에 시스템 폰트 폴백 체인**:
```css
:root{
  --ff-sans: 'Noto Sans KR', 'Malgun Gothic', '맑은 고딕', '나눔고딕', AppleSDGothicNeo, '애플 SD 산돌고딕 Neo', sans-serif;
  --ff-serif: 'Noto Serif KR', 'NanumMyeongjo', '나눔명조', 'Batang', '바탕', serif;
  --ff-mono: 'JetBrains Mono', Consolas, 'Courier New', 'D2Coding', monospace;
  --ff-deco: 'Cinzel', 'Times New Roman', Georgia, serif;
}
```

이후 모든 `font-family` 선언에서 `var(--ff-sans)` 같은 변수 사용.

## 자동 변환 절차 (Python 스니펫)

오프라인 HTML에서 매크로용 HTML로 변환할 때 사용 가능한 변환 로직:

```python
import re

def convert_to_macro(offline_html: str, wrapper_class: str = "field-doc-wrap") -> str:
    """오프라인용 HTML을 Confluence 매크로용으로 변환."""
    content = offline_html
    
    # 1. DOCTYPE 제거
    content = re.sub(r'<!DOCTYPE\s+html>\s*', '', content, flags=re.IGNORECASE)
    
    # 2. <html> 태그 제거
    content = re.sub(r'<html[^>]*>\s*', '', content, flags=re.IGNORECASE)
    content = re.sub(r'\s*</html>', '', content, flags=re.IGNORECASE)
    
    # 3. <head> 안의 <meta>, <title> 제거하고 <style>만 살림
    head_match = re.search(r'<head[^>]*>(.*?)</head>', content, re.DOTALL | re.IGNORECASE)
    if head_match:
        head_content = head_match.group(1)
        head_content = re.sub(r'<meta[^>]*>\s*', '', head_content, flags=re.IGNORECASE)
        head_content = re.sub(r'<title[^>]*>.*?</title>\s*', '', head_content, flags=re.IGNORECASE | re.DOTALL)
        head_content = re.sub(r'\n\s*\n', '\n', head_content).strip()
        content = content.replace(head_match.group(0), head_content)
    
    # 4. <body> 태그 제거
    content = re.sub(r'<body[^>]*>\s*', '', content, flags=re.IGNORECASE)
    content = re.sub(r'\s*</body>', '', content, flags=re.IGNORECASE)
    
    # 5. CSS 글로벌 셀렉터를 wrapper로 한정
    content = content.replace(
        'html,body{min-height:100vh;',
        f'.{wrapper_class}{{'
    )
    content = content.replace(
        'html, body{min-height:100vh;',
        f'.{wrapper_class}{{'
    )
    # 유니버설 셀렉터를 wrapper 하위로 한정
    content = content.replace(
        '*{margin:0;padding:0;box-sizing:border-box;}',
        f'.{wrapper_class} *{{margin:0;padding:0;box-sizing:border-box;}}'
    )
    
    # 6. position: sticky 제거 (header)
    content = re.sub(
        r'(\.doc-header\{[^}]*?)position:sticky;top:0;z-index:\d+;',
        r'\1',
        content
    )
    
    # 7. 본문을 wrapper div로 감싸기
    # </style> 직후에 wrapper 시작
    content = content.replace(
        '</style>',
        f'</style>\n\n<div class="{wrapper_class}">',
        1  # 첫 번째 </style>만
    )
    # </script> 끝에 wrapper 닫기 (마지막 </script> 다음)
    last_script_end = content.rfind('</script>')
    if last_script_end != -1:
        # </script> 자체는 wrapper 밖에 있어야 하므로, 그 직전에 </div> 삽입
        # 다만 wrapper는 본문만 감싸고 script는 밖에 있어야 하므로
        # 마지막 </div> 다음 줄에 </script>가 오도록 처리
        # 실제로는 <script> 시작 직전에 </div>를 넣음
        last_script_start = content.rfind('<script>')
        if last_script_start != -1:
            content = content[:last_script_start] + '</div>\n\n' + content[last_script_start:]
    
    return content.strip()
```

## 검증 체크리스트

변환 후 다음을 확인한다:

- [ ] `<!DOCTYPE` 없음
- [ ] `<html` 없음
- [ ] `<head>` 없음
- [ ] `<body>` 없음
- [ ] `<meta` 없음
- [ ] `<title>` 없음
- [ ] `<style>`로 시작
- [ ] `</script>` 또는 `</div>`로 끝
- [ ] CSS에 `html, body { ... }` 없음 (wrapper 클래스로 변환됨)
- [ ] CSS에 `*{ ... }` 없음 (wrapper 하위로 한정됨)
- [ ] `position: sticky` 없음
- [ ] `@import url('https://...')` 없음
- [ ] wrapper div가 본문을 감싸고 있음

## 사용자 안내 메시지 템플릿

매크로용 파일 제공 시 다음과 같이 안내:

```
{filename}_for_wiki.html — Confluence wiki HTML 매크로에 그대로 붙여넣는 용도

사용 방법:
1. Confluence 페이지 편집 모드 진입
2. 본문에 { 입력 → HTML 매크로 검색 → 선택
3. 매크로 안에 위 파일 내용 전체 복사 → 붙여넣기
4. 저장 후 새로고침
```
