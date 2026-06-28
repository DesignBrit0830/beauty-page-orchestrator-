# 16개 섹션 HTML/CSS 컴포넌트 라이브러리

오로라랩 검증 패턴을 코드화. 복사 + 컬러 변수만 교체하면 즉시 사용 가능.

## 공통 베이스 (페이지 시작)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{브랜드} | {제품명}</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;600;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #XXXXXX;
      --secondary: #XXXXXX;
      --bg: #XXXXXX;
      --text: #2A2A2A;
      --text-sub: #6E6E6E;
      --accent: #XXXXXX;
      --dark: #1A1A1A;
      --gold: #C8923D;
      --pain-bg: #2C2C2C;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Noto Sans KR', sans-serif;
      background: var(--bg);
      color: var(--text);
      max-width: 430px;
      margin: 0 auto;
      -webkit-font-smoothing: antialiased;
    }
    section { padding: 80px 24px; }
    .label-mini {
      display: inline-block;
      font-size: 12px; font-weight: 600;
      letter-spacing: 3px;
      color: var(--accent);
      text-transform: uppercase;
      margin-bottom: 12px;
    }
    h1 { font-size: 32px; font-weight: 900; line-height: 1.3; letter-spacing: -0.8px; }
    h2 { font-size: 19px; font-weight: 600; line-height: 1.5; margin: 8px 0; }
    p  { font-size: 14px; line-height: 1.7; color: var(--text-sub); }
    .stat-num {
      font-size: 72px; font-weight: 900;
      color: var(--accent); line-height: 1;
      letter-spacing: -3px;
    }
    .stat-label { font-size: 13px; color: var(--text-sub); margin-top: 8px; font-weight: 500; }
    .img-ph {
      width: 100%; border-radius: 16px;
      background: var(--secondary);
      display: flex; align-items: center; justify-content: center;
      color: var(--accent); font-size: 13px; font-weight: 500;
      text-align: center;
    }
    .footnote { font-size: 10px; color: #999; margin-top: 12px; line-height: 1.5; }
  </style>
</head>
<body>
```

---

## A-1. 모바일 목업 인트로 (선택)

```html
<section class="mobile-intro" style="background: var(--primary); padding: 60px 24px; text-align: center;">
  <div style="
    width: 240px; height: 480px;
    margin: 0 auto;
    background: white;
    border-radius: 36px;
    border: 6px solid var(--dark);
    position: relative;
    box-shadow: 0 16px 48px rgba(0,0,0,0.3);
    padding: 16px;
  ">
    <!-- 노치 -->
    <div style="
      width: 80px; height: 24px;
      background: var(--dark);
      border-radius: 0 0 16px 16px;
      position: absolute; top: 0; left: 50%;
      transform: translateX(-50%);
    "></div>
    <div class="img-ph" style="
      height: 100%;
      background: linear-gradient(135deg, var(--secondary), var(--primary));
      border-radius: 24px;
    ">[목업 화면 — 제품 메인]</div>
  </div>
</section>
```

## A-2. 히어로 비주얼 (필수)

```html
<section class="hero" style="
  background: linear-gradient(180deg, var(--secondary) 0%, var(--primary) 100%);
  color: white;
  text-align: center;
  padding: 80px 24px 64px;
">
  <div class="img-ph" style="height: 360px; background: rgba(255,255,255,0.18); color: white; margin-bottom: 36px; backdrop-filter: blur(2px);">
    [제품 메인 비주얼]
  </div>
  <p class="label-mini" style="color: rgba(255,255,255,0.85);">{BRAND}</p>
  <h1 style="color: white; margin: 12px 0 8px; font-size: 34px;">{히어로 H1}</h1>
  <h2 style="color: rgba(255,255,255,0.9); font-size: 14px; font-weight: 500; letter-spacing: 1px; margin-bottom: 20px;">{H2 영문 부제}</h2>
  <p style="color: rgba(255,255,255,0.85); font-size: 14px;">{서브카피 줄1}<br>{서브카피 줄2}</p>
</section>
```

## B-1. 다크 트러스트 섹션 (필수)

```html
<section class="trust-dark" style="background: var(--dark); color: white; text-align: center;">
  <div style="display: flex; justify-content: center; gap: 8px; margin-bottom: 28px; flex-wrap: wrap;">
    <span style="
      background: linear-gradient(135deg, var(--gold), #A6791F);
      border-radius: 50px; padding: 10px 20px;
      font-size: 12px; font-weight: 700; color: white;
      box-shadow: 0 4px 12px rgba(200,146,61,0.35);
    ">🏆 {뱃지 1}</span>
    <span style="
      background: linear-gradient(135deg, var(--accent), #8B2A45);
      border-radius: 50px; padding: 10px 20px;
      font-size: 12px; font-weight: 700; color: white;
    ">🥇 {뱃지 2}</span>
  </div>
  <h1 style="color: white;">{H1 누적 신뢰}</h1>
  <p style="color: rgba(255,255,255,0.7); margin-top: 12px;">{서브 1줄, 구체 수치}</p>
  <div class="img-ph" style="height: 240px; background: rgba(255,255,255,0.05); color: rgba(255,255,255,0.5); margin-top: 32px;">
    [어워즈 트로피 / 인증서 사진]
  </div>
</section>
```

## B-2. Made in Korea / 인증 마크 (선택)

```html
<section class="trust-mini" style="background: white; text-align: center;">
  <p class="label-mini">Made in Korea</p>
  <h2>{제조 시설 한 줄}</h2>
  <div class="img-ph" style="height: 180px; margin: 24px 0;">[제조 시설 실사]</div>
  <div style="display: flex; justify-content: center; gap: 16px; margin-top: 16px;">
    <div style="text-align: center;">
      <div style="width: 56px; height: 56px; border-radius: 50%; background: var(--bg); display: flex; align-items: center; justify-content: center; margin: 0 auto 8px; border: 2px solid var(--accent); color: var(--accent); font-weight: 900; font-size: 14px;">KC</div>
      <p style="font-size: 11px;">KC 인증</p>
    </div>
    <!-- 인증 아이콘 반복 -->
  </div>
</section>
```

## C-1. 흑백 페인 섹션 (필수)

```html
<section class="pain" style="background: var(--pain-bg); color: white; text-align: center;">
  <p class="label-mini" style="color: rgba(255,255,255,0.5);">PAIN POINT</p>
  <h1 style="color: white; font-style: italic;">"{큰 따옴표 헤드}"</h1>
  <div class="img-ph" style="height: 280px; margin: 32px 0; background: rgba(255,255,255,0.05); filter: grayscale(100%); color: rgba(255,255,255,0.4);">
    [흑백 페인 사진]
  </div>
  <div style="text-align: left; max-width: 320px; margin: 0 auto;">
    <p style="color: rgba(255,255,255,0.85); margin-bottom: 12px; padding-left: 24px; position: relative;">
      <span style="position: absolute; left: 0;">☐</span> {페인 1}
    </p>
    <p style="color: rgba(255,255,255,0.85); margin-bottom: 12px; padding-left: 24px; position: relative;">
      <span style="position: absolute; left: 0;">☐</span> {페인 2}
    </p>
    <p style="color: rgba(255,255,255,0.85); margin-bottom: 12px; padding-left: 24px; position: relative;">
      <span style="position: absolute; left: 0;">☐</span> {페인 3}
    </p>
  </div>
</section>
```

## C-2. 추천 대상 체크리스트 (선택)

```html
<section class="recommend" style="background: var(--secondary); text-align: center;">
  <p class="label-mini">For Whom</p>
  <h1>이런 분들께 추천드려요</h1>
  <div style="margin-top: 32px;">
    <div style="background: white; border-radius: 16px; padding: 16px; margin-bottom: 12px; display: flex; align-items: center; gap: 16px;">
      <div style="width: 48px; height: 48px; background: var(--bg); border-radius: 12px; display: flex; align-items: center; justify-content: center; color: var(--accent); font-size: 22px;">✓</div>
      <p style="text-align: left; color: var(--text); font-size: 14px; font-weight: 500;">{페르소나 한 줄}</p>
    </div>
    <!-- 반복 × 3~5개 -->
  </div>
</section>
```

## D-1. Point 섹션 (필수)

```html
<section class="point" style="background: white; text-align: center;">
  <p class="label-mini">Point {N}</p>
  <h1>{기술명 H1}</h1>
  <h2 style="color: var(--accent); margin-top: 12px;">{소비자 혜택 H2}</h2>
  <div class="img-ph" style="height: 280px; margin: 28px 0; background: linear-gradient(135deg, var(--secondary), var(--primary)); color: white;">
    [기술/성분 클로즈업]
  </div>
  <div style="background: var(--bg); border-radius: 24px; padding: 36px 24px; margin: 24px 0;">
    <div class="stat-num">{수치}<span style="font-size: 32px;">{단위}</span></div>
    <div class="stat-label">{수치 라벨}</div>
  </div>
  <p>{본문 설명 2~3줄}</p>
  <p class="footnote">*{출처/시험 기관/기간/표본}</p>
</section>
```

## D-2. 레이어 단면도 (선택)

```html
<section class="layer" style="background: var(--secondary); text-align: center;">
  <p class="label-mini">Layer System</p>
  <h1>총 {N}단계로 완성된<br>{시스템명}</h1>
  <div style="background: white; border-radius: 20px; padding: 24px; margin-top: 32px;">
    <div class="img-ph" style="height: 320px; margin-bottom: 24px;">[레이어 단면 다이어그램]</div>
    <div style="text-align: left;">
      <div style="display: flex; align-items: center; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--bg);">
        <div style="width: 32px; height: 32px; background: var(--accent); color: white; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700;">1</div>
        <div>
          <div style="font-size: 14px; font-weight: 600;">{레이어명}</div>
          <div style="font-size: 12px; color: var(--text-sub);">{한 줄 설명}</div>
        </div>
      </div>
      <!-- 반복 × N -->
    </div>
  </div>
</section>
```

## D-3. 비교표 (선택)

```html
<section class="compare" style="background: white;">
  <p class="label-mini" style="text-align: center; display: block;">VS</p>
  <h1 style="text-align: center;">다른 {카테고리}와<br>무엇이 다를까요</h1>
  <table style="width: 100%; margin-top: 32px; border-collapse: collapse;">
    <thead>
      <tr>
        <th style="padding: 12px; font-size: 13px;"></th>
        <th style="padding: 16px 12px; background: var(--accent); color: white; border-radius: 12px 12px 0 0; font-size: 14px; font-weight: 700;">{자사}</th>
        <th style="padding: 12px; font-size: 13px; color: var(--text-sub);">{타사 일반}</th>
      </tr>
    </thead>
    <tbody>
      <tr style="border-bottom: 1px solid var(--bg);">
        <td style="padding: 14px 12px; font-size: 13px; font-weight: 600;">{비교 항목 1}</td>
        <td style="padding: 14px 12px; text-align: center; background: var(--bg); color: var(--accent); font-weight: 700;">✓</td>
        <td style="padding: 14px 12px; text-align: center; color: #BBB;">✗</td>
      </tr>
      <!-- 4~6행 반복 -->
    </tbody>
  </table>
</section>
```

## E-1. 수치 증거 섹션 (필수)

```html
<section class="proof-stat" style="background: linear-gradient(180deg, var(--bg) 0%, var(--secondary) 100%); text-align: center;">
  <p class="label-mini">Clinical Result</p>
  <h2 style="color: var(--text); margin-bottom: 8px;">{H2 무엇을 측정한 결과}</h2>
  <h1>{H1 결과 카피}</h1>
  <div class="img-ph" style="height: 280px; background: rgba(255,255,255,0.6); margin: 32px 0;">
    [모델 사용컷 또는 수치 인포그래픽]
  </div>
  <div style="font-size: 80px; font-weight: 900; color: var(--accent); line-height: 1; letter-spacing: -3px;">
    {수치}<span style="font-size: 36px;">%</span> <span style="font-size: 48px;">↑</span>
  </div>
  <p style="margin-top: 12px; color: var(--text-sub); font-size: 13px;">{수치 라벨}</p>
  <p class="footnote">*{출처/기관/기간/표본}</p>
</section>
```

## E-2. Before/After (선택)

```html
<section class="before-after" style="background: white; text-align: center;">
  <p class="label-mini">Before / After</p>
  <h1>한 번 써보면 알게되는<br>{N}% 만족의 이유</h1>
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 32px;">
    <div>
      <div class="img-ph" style="height: 200px; filter: grayscale(50%);">[Before]</div>
      <p style="margin-top: 8px; font-size: 13px; color: var(--text-sub);">Before</p>
      <p style="font-size: 14px; font-weight: 600;">{Before 상태}</p>
    </div>
    <div>
      <div class="img-ph" style="height: 200px;">[After]</div>
      <p style="margin-top: 8px; font-size: 13px; color: var(--accent); font-weight: 700;">After</p>
      <p style="font-size: 14px; font-weight: 600;">{After 상태}</p>
    </div>
  </div>
  <div style="margin-top: 24px; font-size: 32px; font-weight: 900; color: var(--accent);">{변화 수치}</div>
</section>
```

## E-3. 라이프스타일 2x2 그리드 (필수)

```html
<section class="lifestyle" style="background: white; text-align: center;">
  <p class="label-mini">Anytime, Anywhere</p>
  <h1>{H1 섹션 제목}</h1>
  <h2 style="color: var(--accent); margin-top: 12px;">{H2 부제}</h2>
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 32px;">
    <div>
      <div class="img-ph" style="height: 160px; border-radius: 14px; background: linear-gradient(135deg, var(--secondary), var(--primary));">{이모지}</div>
      <p style="margin-top: 10px; font-size: 14px; font-weight: 600; color: var(--text);">{상황 라벨 1}</p>
    </div>
    <!-- 반복 × 4 -->
  </div>
</section>
```

## F-1. 사이즈/스펙 다이어그램 (선택)

```html
<section class="spec" style="background: var(--bg); text-align: center;">
  <p class="label-mini">Specifications</p>
  <h1>{제품명} 스펙</h1>
  <div class="img-ph" style="height: 280px; background: white; margin: 32px 0; padding: 24px; box-sizing: border-box;">[측면도 + 치수 표기 다이어그램]</div>
  <div style="background: white; border-radius: 16px; padding: 20px; text-align: left;">
    <div style="display: flex; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid var(--bg);">
      <span style="color: var(--text-sub); font-size: 13px;">가로</span>
      <span style="font-weight: 600; font-size: 14px;">{값} mm</span>
    </div>
    <!-- 반복 -->
  </div>
</section>
```

## F-2. 옵션 매트릭스 (선택)

```html
<section class="options" style="background: white; text-align: center;">
  <p class="label-mini">Choose Yours</p>
  <h1>내 취향에 맞는 옵션</h1>
  <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 32px;">
    <div style="background: var(--bg); border-radius: 12px; padding: 16px;">
      <div class="img-ph" style="height: 120px; margin-bottom: 8px;">{옵션 이미지}</div>
      <p style="font-size: 13px; font-weight: 600;">{옵션명}</p>
    </div>
    <!-- 반복 × N (4, 8, 16) -->
  </div>
</section>
```

## F-3. 성분 카드 (선택)

```html
<section class="ingredient" style="background: var(--secondary);">
  <p class="label-mini" style="text-align: center; display: block;">Key Ingredients</p>
  <h1 style="text-align: center;">엄선된 핵심 성분</h1>
  <div style="margin-top: 32px;">
    <div style="background: white; border-radius: 16px; padding: 20px; margin-bottom: 12px; display: flex; gap: 16px; align-items: center;">
      <div class="img-ph" style="width: 80px; height: 80px; border-radius: 50%; flex-shrink: 0;">{성분}</div>
      <div>
        <div style="font-size: 12px; color: var(--text-sub); font-style: italic;">{원어명}</div>
        <div style="font-size: 16px; font-weight: 700; color: var(--accent); margin: 2px 0;">{한글명}</div>
        <div style="font-size: 13px; color: var(--text-sub);">{효능 1줄}</div>
      </div>
    </div>
    <!-- 반복 -->
  </div>
</section>
```

## G-1. 안전성 3종 세트 + 공식 판매처 보증 (필수)

```html
<section class="safety" style="background: var(--bg); text-align: center;">
  <p class="label-mini">{BRAND}'S SAFETY</p>
  <h1>{H1 안전 약속}</h1>
  <div style="display: flex; justify-content: space-around; gap: 16px; margin: 36px 0 24px; flex-wrap: wrap;">
    <div style="flex: 1; min-width: 90px;">
      <div style="width: 80px; height: 80px; border-radius: 50%; background: white; display: flex; align-items: center; justify-content: center; margin: 0 auto 12px; box-shadow: 0 4px 16px rgba(0,0,0,0.08); font-size: 28px; font-weight: 900; color: var(--accent);">無</div>
      <p style="font-size: 13px; color: var(--text); font-weight: 500; line-height: 1.4;">{블록 1 라벨}</p>
    </div>
    <!-- 25 FREE / ✓ 반복 -->
  </div>
  <div style="background: white; border: 2px solid var(--secondary); border-radius: 16px; padding: 24px; margin-top: 32px; text-align: left;">
    <span style="display: inline-block; background: var(--accent); color: white; font-size: 12px; font-weight: 700; padding: 6px 14px; border-radius: 50px; margin-bottom: 12px;">공식판매처</span>
    <h2 style="font-size: 17px; margin-bottom: 8px;">{브랜드} 공식 판매처</h2>
    <p style="font-size: 13px;">{정품 보증 안내}</p>
  </div>
</section>
```

## G-2. FAQ (선택)

```html
<section class="faq" style="background: white;">
  <p class="label-mini" style="text-align: center; display: block;">FAQ</p>
  <h1 style="text-align: center;">자주 묻는 질문</h1>
  <div style="margin-top: 32px;">
    <details style="background: var(--bg); border-radius: 12px; padding: 16px; margin-bottom: 8px;">
      <summary style="font-size: 14px; font-weight: 600; cursor: pointer;">Q. {질문}</summary>
      <p style="margin-top: 12px; font-size: 13px;">{답변}</p>
    </details>
    <!-- 반복 -->
  </div>
</section>
```

## H-1. 라인업/루틴 제안 (필수)

```html
<section class="routine" style="background: white;">
  <p class="label-mini" style="text-align: center; display: block;">{LINEUP/ROUTINE}</p>
  <h1 style="text-align: center;">{H1 라인업명}</h1>
  <h2 style="color: var(--accent); margin-top: 12px; text-align: center;">{H2 부제}</h2>
  <div style="margin-top: 32px;">
    <div style="display: flex; gap: 16px; padding: 16px; background: var(--bg); border-radius: 16px; margin-bottom: 12px; align-items: center;">
      <div style="width: 56px; height: 56px; border-radius: 14px; background: var(--secondary); display: flex; align-items: center; justify-content: center; flex-shrink: 0; font-size: 24px;">🌅</div>
      <div>
        <div style="font-size: 14px; font-weight: 700; color: var(--accent); margin-bottom: 2px;">{시간/순서}</div>
        <div style="font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: 2px;">{제품명}</div>
        <div style="font-size: 12px; color: var(--text-sub); line-height: 1.4;">{역할}</div>
      </div>
    </div>
    <!-- 반복 × 3~5 -->
  </div>
</section>
```

## H-3. CTA 섹션 (필수)

```html
<section class="cta" style="background: linear-gradient(180deg, var(--primary) 0%, var(--accent) 100%); text-align: center; padding: 80px 24px; color: white;">
  <h1 style="color: white; margin-bottom: 12px;">{H1 메인 문구}</h1>
  <p style="color: rgba(255,255,255,0.9); margin-bottom: 28px; font-size: 15px;">{서브 문구}</p>
  <button style="
    background: white; color: var(--accent);
    border: none; border-radius: 50px;
    padding: 18px 56px;
    font-size: 16px; font-weight: 700;
    cursor: pointer; min-height: 52px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.15);
  ">{버튼 텍스트}</button>
  <div style="display: inline-block; margin-top: 24px; background: rgba(255,255,255,0.2); color: white; padding: 8px 20px; border-radius: 50px; font-size: 12px; font-weight: 500;">⏰ {한정성 태그}</div>
</section>
```

---

## 페이지 마무리

```html
</body>
</html>
```
