# 시각 컴포넌트 마크업 가이드

본 문서는 doc-to-wiki-field-style 스킬에서 사용하는 모든 시각 컴포넌트의 HTML 마크업을 정리한다. 각 컴포넌트의 CSS는 `field-style-reference.html`에 baseline으로 정의되어 있으므로 마크업만 따라 작성하면 된다.

본 카탈로그는 HTML 출력(`{name}.html` — Confluence Wiki HTML 매크로용) 전용이다. MD 출력(`{name}.md`)에서 동일 위치에 들어갈 텍스트 플레이스홀더 규칙은 `markdown-output.md` 참조.

## 1. 기본 레이아웃

### 1.1 사이드바 + 메인 (필드파트 표준 레이아웃)

2026-05-12 이후 표준: **왼쪽 240px 사이드바** + 메인 콘텐츠. DRAFT 메타 태그는 상단에서 제거하고 footer에만 유지. 본문 폭 920px. 자세한 근거는 메모리 `feedback_field_style_sidebar_layout.md`.

```html
<button class="sidebar-toggle" aria-label="메뉴 토글">☰</button>

<aside class="doc-sidebar">
  <div class="sidebar-meta">
    <div class="doc-season">Season 1 · Asia Build</div>
    <div class="doc-title">[문서 제목]</div>
    <div class="meta-row">[부서명] · [작성자]</div>
    <div class="meta-row"><span class="ver">v0.X.X</span> · [작성일]</div>
  </div>
  <nav class="tab-bar">
    <button class="tab-btn active" data-tab="t01"><span class="tab-snum">S-01</span>탭1</button>
    <button class="tab-btn" data-tab="t02"><span class="tab-snum">S-02</span>탭2</button>
    <!-- 5~9개 탭 (사이드바라 그 이상도 가독성 유지 가능) -->
  </nav>
</aside>

<main class="doc-main">
  <!-- 탭 콘텐츠가 여기 -->
</main>
```

특징:
- **Sticky 사이드바** (`position:sticky;top:0;height:100vh`) — 스크롤해도 항상 보임
- **Active indicator** — 현재 탭에 왼쪽 골드 막대(4px) + 골드 배경
- **모바일 햄버거** — 720px 이하에서 사이드바가 토글 (기본 숨김 → 햄버거 버튼 클릭 시 표시)
- **본문 폭 920px** — `.pane{max-width:920px}` 한국어 가독성 최적

> 상단 가로탭 layout(이전 표준)은 폐기. 9개 이상 탭에서 가로 스크롤 발생 + 색상만으로 active 표시(색맹 비친화) 등 문제 있었음.

### 1.2 탭 콘텐츠 영역

```html
<div class="tab-content active" id="t01">
<div class="pane">

<div class="sec-hd">
  <div class="sec-code">S-01 · TAB IDENTIFIER</div>
  <div class="sec-title">탭 제목</div>
  <div class="sec-desc">탭 한 줄 설명.</div>
</div>

<!-- 콘텐츠 -->

</div>
</div>
```

### 1.3 sub heading

```html
<div class="sub-hd">대제목 (▶ 화살표 자동)</div>
<div class="sub-hd-2">중제목 (왼쪽 골드 보더)</div>
```

### 1.4 푸터 (모든 문서 공통)

```html
<div class="doc-footer">
<span class="conf">CONFIDENTIAL</span> &nbsp;·&nbsp; Netmarble Neo · Project T &nbsp;·&nbsp; Season 1 Asia Build &nbsp;·&nbsp; 작성: [이름] ([부서]) &nbsp;·&nbsp; v[버전] (DRAFT)
</div>
```

### 1.5 탭 전환 + 사이드바 토글 스크립트 (모든 문서 공통)

`</main>` 직후 문서 끝에 반드시 추가:

```html
<script>
document.querySelectorAll('.tab-btn').forEach(btn=>{
  btn.addEventListener('click',()=>{
    document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
    document.querySelectorAll('.tab-content').forEach(c=>c.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById(btn.dataset.tab).classList.add('active');
    // 모바일에서 탭 클릭 시 사이드바 자동 닫기
    if(window.innerWidth<=720){
      document.querySelector('.doc-sidebar').classList.remove('open');
    }
    window.scrollTo({top:0,behavior:'smooth'});
  });
});
// 모바일 햄버거 토글
const toggle=document.querySelector('.sidebar-toggle');
const sidebar=document.querySelector('.doc-sidebar');
if(toggle&&sidebar){
  toggle.addEventListener('click',()=>sidebar.classList.toggle('open'));
}
// 키보드 단축키 — 사이드바 세로 배치라 위/아래 우선, 좌/우도 동작
document.addEventListener('keydown',(e)=>{
  if(e.target.tagName==='INPUT'||e.target.tagName==='TEXTAREA')return;
  const tabs=Array.from(document.querySelectorAll('.tab-btn'));
  const cur=tabs.findIndex(b=>b.classList.contains('active'));
  if((e.key==='ArrowDown'||e.key==='ArrowRight')&&cur<tabs.length-1){tabs[cur+1].click();e.preventDefault();}
  if((e.key==='ArrowUp'||e.key==='ArrowLeft')&&cur>0){tabs[cur-1].click();e.preventDefault();}
});
</script>
```

## 2. 콘텐츠 컴포넌트

### 2.1 표 (tbl-wrap)

```html
<div class="tbl-wrap"><table>
<thead><tr><th>컬럼1</th><th>컬럼2</th></tr></thead>
<tbody>
<tr><td>값1</td><td>값2</td></tr>
</tbody>
</table></div>
```

### 2.2 인포 카드 그리드 (card-grid + ic)

```html
<div class="card-grid">
  <div class="ic">
    <div class="ic-lbl">레이블</div>
    <div class="ic-val">값</div>
  </div>
  <div class="ic">
    <div class="ic-lbl">레이블</div>
    <div class="ic-val gd">강조 값 (골드)</div>
  </div>
</div>
```

### 2.3 콜아웃 박스 (cl-* — 4종)

```html
<!-- 일반 강조 (골드) -->
<div class="cl cl-g">
<div class="cl-lbl">label</div>
콘텐츠
</div>

<!-- 정보 (블루) -->
<div class="cl cl-b">콘텐츠</div>

<!-- 경고 / 위험 (레드) -->
<div class="cl cl-r">콘텐츠</div>

<!-- 주의 / TBD (앰버) -->
<div class="cl cl-a">콘텐츠</div>
```

선택 기준:
- **cl-g (골드)**: 일반 정보 / 컨셉 / positioning
- **cl-b (블루)**: 정보 / 참고 / 보충 설명
- **cl-r (레드)**: 위험 / 어뷰징 / 보안 / critical 결정
- **cl-a (앰버)**: TBD / 미정 / 협의 필요

### 2.4 ASCII 흐름도

```html
<div class="ascii-flow">[월드 인게임]
    │
    ▼
[다음 단계]
    │
    ▼
[종료]</div>
```

### 2.5 코드 블록 (JSON 컬러링 포함)

```html
<pre><code>{
  <span class="json-key">"key"</span>: <span class="json-str">"value"</span>,
  <span class="json-com">// comment</span>
}</code></pre>
```

### 2.6 공식 블록 (다크 배경 + 골드)

```html
<div class="formula">
<span class="var">최종 점수</span>     = 월드레벨 가중치 × Σ(라운드별 점수)
<span class="var">변수1</span>         = ...
</div>
```

## 3. 게임 도메인 특화 컴포넌트

### 3.1 진행 카드 그리드 (3~5개 단계 — 라운드/웨이브/페이즈)

```html
<div class="round-grid">
  <div class="round-card r1">
    <div class="rc-num">ROUND 01</div>
    <div class="rc-name">라운드 이름</div>
    <div class="rc-detail">상세 설명</div>
    <div class="rc-meta">
      <span class="rc-chip score">점수</span>
      <span class="rc-chip pool">풀 정보</span>
    </div>
  </div>
  <div class="round-card r2"><!-- 동일 구조 --></div>
  <div class="round-card r3"><!-- 동일 구조 --></div>
</div>
```

색상 자동 적용: r1=그레이, r2=골드, r3=레드

**용도 예시**:
- 라운드 (1R / 2R / 3R)
- 웨이브 (Wave 1 / 2 / 3)
- 페이즈 (Phase 1 / 2 / 3)
- 난이도 단계 (Easy / Normal / Hard)

5단계 콘텐츠는 클래스를 `r1`~`r5`로 확장하거나, 의미에 맞는 새 클래스명(`p1`~`p5` 등)을 사용한다.

### 3.2 분류 카드 그리드 (3개 분류 — 가문/타입/계열 등)

```html
<div class="type-grid">
  <div class="tc t1">
    <div class="tc-name">분류명 1</div>
    <div class="tc-line">설명 라인 1<br>설명 라인 2</div>
  </div>
  <div class="tc t2">
    <div class="tc-name">분류명 2</div>
    <div class="tc-line">설명</div>
  </div>
  <div class="tc t3">
    <div class="tc-name">분류명 3</div>
    <div class="tc-line">설명</div>
  </div>
</div>
```

색상 자동 적용: t1=갈색, t2=녹색, t3=청색

**용도 예시**:
- 가문 분류 (엄버/혼우드/맨덜리)
- 클래스 분류 (전사/마법사/도적)
- 진영 분류 (북부/남부/이방)
- 타입 분류 (공격형/방어형/지원형)

baseline reference HTML에는 결투 축제용으로 `hc.umb/hrn/mnd` 클래스가 정의되어 있다. 다른 콘텐츠 작성 시 baseline의 가문 색상 변수(`--umber`/`--horn`/`--mand`)를 의미에 맞게 재매핑하거나, `--t1`/`--t2`/`--t3` 변수를 새로 정의해 사용한다.

### 3.3 인게임 HUD 시안

```html
<div class="mock-wrap">
  <div class="mock-cap">인게임 HUD 시안</div>
  <div class="hud-mock">
    <div class="hud-top">
      <div class="hud-round-ind">
        <span class="hud-dot done"></span>
        <span class="hud-dot cur"></span>
        <span class="hud-dot"></span>
        <span class="hud-round-lbl">ROUND 2 / 3</span>  <!-- 또는 WAVE 2 / 3, PHASE 2 / 3 등 -->
      </div>
      <div class="hud-timer">02:47</div>
    </div>
    <div class="hud-opp">
      <div class="hud-opp-row">
        <div class="hud-opp-name">
          <span class="hud-opp-crest"></span>
          상대 이름
        </div>
        <div class="hud-opp-hp">HP 78%</div>
      </div>
      <div class="hud-bar"><div class="hud-bar-fill"></div></div>
    </div>
    <div class="hud-toast">토스트 메시지</div>
  </div>
</div>
```

### 3.4 월드맵 마커 시안

```html
<div class="mock-wrap">
  <div class="mock-cap">월드맵 마커 시안</div>
  <div class="map-mock">
    <div class="map-region">REGION · LOCATION</div>
    <div class="map-marker-area">
      <div class="map-pin"></div>
      <div class="map-marker-info">
        <div class="map-marker-title">콘텐츠 이름</div>
        <div class="map-marker-time">종료까지 <span class="clock">00:24:18</span></div>
      </div>
    </div>
  </div>
</div>
```

### 3.5 참여 확인 패널 시안

```html
<div class="mock-wrap">
  <div class="mock-cap">참여 확인 패널 시안</div>
  <div class="panel-mock">
    <div class="panel-hd">
      <div class="panel-crest"></div>
      <div class="panel-title">콘텐츠 이름</div>
    </div>
    <div class="panel-body">
      <div class="panel-section">
        <div class="panel-lbl">콘텐츠 정보</div>
        <div class="panel-text">설명</div>
      </div>
      <div class="panel-section">
        <div class="panel-lbl">보상 미리보기</div>
        <div class="panel-rewards">
          <div class="panel-reward-slot">◆</div>
          <div class="panel-reward-slot">●</div>
          <div class="panel-reward-slot">★</div>
          <div class="panel-reward-slot">▲</div>
        </div>
      </div>
      <div class="panel-section">
        <div class="panel-meta-row">
          <span class="panel-meta-k">잔여 도전 기회</span>
          <span class="panel-meta-v">1 / 1</span>
        </div>
        <div class="panel-meta-row">
          <span class="panel-meta-k">유효 시간</span>
          <span class="panel-meta-v warn">00:24:18</span>
        </div>
      </div>
    </div>
    <div class="panel-buttons">
      <div class="btn-mock secondary">거절</div>
      <div class="btn-mock primary">참여</div>
    </div>
  </div>
</div>
```

### 3.6 결과 화면 시안

```html
<div class="mock-wrap">
  <div class="mock-cap">결과 화면 시안</div>
  <div class="result-mock">
    <div class="result-hd">
      <div class="result-rank">GOLD</div>
      <div class="result-sub">CLEAR</div>
    </div>
    <div class="result-body">
      <div class="result-rounds">
        <div class="result-round-row">
          <div class="result-round-num">ROUND 1</div>
          <div class="result-round-opp">대상 이름<br><span class="opp-house">분류 라벨</span></div>
          <div class="result-round-time">01:23 <span class="result-icon-w">✓</span></div>
          <div class="result-round-score">+157</div>
        </div>
        <!-- 추가 단계 행 (라운드/웨이브/페이즈 등) -->
      </div>
      <div class="result-total">
        <div class="result-total-lbl">FINAL SCORE</div>
        <div class="result-total-val">1,118</div>
      </div>
      <div class="result-rewards">
        <div class="result-rewards-lbl">REWARDS</div>
        <div class="result-rewards-grid">
          <div class="result-reward">
            <div class="result-reward-icon">◆</div>
            <div class="result-reward-qty">×1</div>
          </div>
          <!-- 추가 보상 -->
        </div>
      </div>
    </div>
    <div class="result-buttons">
      <div class="btn-mock secondary">나가기</div>
      <div class="btn-mock primary">보상 받기</div>
    </div>
  </div>
</div>
```

### 3.7 라운드 사이 버퍼 화면 시안

```html
<div class="mock-wrap">
  <div class="mock-cap">버퍼 화면 시안</div>
  <div class="buffer-mock">
    <div class="buffer-result">ROUND 1 VICTORY</div>  <!-- 또는 STAGE CLEAR, WAVE CLEAR 등 -->
    <div class="buffer-sub">소요 시간 01:23 · 라운드 점수 +157</div>
    <div class="buffer-hp-wrap">
      <div class="buffer-hp-lbl">
        <span>HP RECOVERY</span>
        <span>50% → 100%</span>
      </div>
      <div class="buffer-hp-bar"><div class="buffer-hp-fill"></div></div>
    </div>
    <div class="buffer-next">NEXT ROUND IN <span class="num">3</span></div>
  </div>
</div>
```

### 3.8 시퀀스 스토리보드 (cut row)

```html
<div class="sb-cut head">
  <div class="sb-cell cut-num">컷</div>
  <div class="sb-cell cut-len">길이</div>
  <div class="sb-cell">화면 구성</div>
  <div class="sb-cell">사운드</div>
  <div class="sb-cell">비고</div>
</div>
<div class="sb-cut">
  <div class="sb-cell cut-num">1</div>
  <div class="sb-cell cut-len">3초</div>
  <div class="sb-cell">컷 설명</div>
  <div class="sb-cell">사운드</div>
  <div class="sb-cell">비고</div>
</div>
```

## 4. 협업 / 결정 카드

### 4.1 변경 이력 행

```html
<div class="hist-row head">
  <div class="hist-cell">버전</div>
  <div class="hist-cell">작성일</div>
  <div class="hist-cell">작성자</div>
  <div class="hist-cell">변경 사항</div>
</div>
<div class="hist-row">
  <div class="hist-cell hist-ver">v0.1.0</div>
  <div class="hist-cell">2026-01-01</div>
  <div class="hist-cell">박찬현</div>
  <div class="hist-cell">변경 내역</div>
</div>
```

### 4.2 협업 카드 그리드

```html
<div class="collab-grid">
  <div class="collab crit">
    <div class="collab-tag">★★★ critical</div>
    <div class="collab-ttl">결정 항목</div>
    <div class="collab-meta">담당: 부서명<br>시한: 시점</div>
  </div>
  <div class="collab">
    <div class="collab-tag">major</div>
    <div class="collab-ttl">결정 항목</div>
    <div class="collab-meta">담당: 부서명<br>시한: 시점</div>
  </div>
</div>
```

`crit` 클래스: 빨간 보더 + 빨간 배경 (★★★ critical 우선도)
일반: 앰버 보더 (major / minor)

### 4.3 작업 상태 마커

```html
<span class="marker new">신규</span>
<span class="marker exist">기존 활용</span>
<span class="marker mod">수정</span>
```

### 4.4 인라인 배지

```html
<span class="b b-ok">완료</span>
<span class="b b-nw">신설</span>
<span class="b b-tbd">TBD</span>
<span class="b b-p1">★ 우선순위</span>
<span class="b b-c">참고</span>
```

## 5. 인라인 요소

### 5.1 코드

```html
<code>file_name.ext</code>
```

### 5.2 강조

```html
<strong>강조 텍스트</strong>
```

## 6. 컴포넌트 자동 선택 가이드

문서 변환 시 다음 매핑 기준으로 자동 컴포넌트 선택:

| 원본 패턴 | 적용 컴포넌트 |
| --- | --- |
| H2 (`##`) | 탭 | 
| H3 (`###`) | sub-hd |
| H4 (`####`) | sub-hd-2 |
| 표 (`|...|`) | tbl-wrap |
| 인용 블록 (`>`) — "협의" / "결정" / "TBD" 포함 | cl-a |
| 인용 블록 (`>`) — "위험" / "어뷰징" / "주의" 포함 | cl-r |
| 인용 블록 (`>`) — 일반 | cl-g |
| 코드 블록 (` ``` `) | pre/code |
| 코드 블록 — JSON | pre/code with span 컬러링 |
| 코드 블록 — 다이어그램/플로우 (`→`, `↓`, `│` 포함) | ascii-flow |
| 변경 이력 표 | hist-row |
| 협업/결정 항목 표 | collab-grid |
| 키-값 정보 (3~5개) | card-grid + ic |
| 단계별 정보 표 (1R/2R/3R, Wave 1/2/3 등) | round-grid + 표 병기 |
| 분류별 정보 (가문/클래스/타입 등 3종) | type-grid + 표 병기 |
