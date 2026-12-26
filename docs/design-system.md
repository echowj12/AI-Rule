# 디자인 시스템

## 기본 철학
- 베이스: `shadcn/ui` New York 스타일 / Zinc 중성 팔레트.
- 고객사 교체: 고객사 CI·메인 컬러 **1색**만 교체한다. 기본값은 KRDS Blue `#256EF4`.
- 시각 톤: 그림자 최소화, 1px 중성 보더(`#E4E4E7`), 여백 중심의 절제된 화면.
- 금지: 과장된 그라데이션, 네온, AI풍 장식(글로우·반짝임·장식용 일러스트).
- 색은 의미 토큰으로만 사용한다. 컴포넌트·화면 코드에서 Hex 값을 직접 쓰지 않는다.

## 컬러 토큰
모든 색상은 `:root`의 CSS 변수로 정의하고, 컴포넌트는 변수만 참조한다.

```css
:root {
  /* 표면 */
  --canvas: #FAFAFA;       /* 페이지 배경 */
  --surface: #FFFFFF;      /* 카드·패널 표면 */
  --border: #E4E4E7;       /* 1px 중성 보더 */

  /* 텍스트 */
  --fg: #09090B;           /* 제목·본문 */
  --muted: #71717A;        /* 보조 설명·캡션 */

  /* 브랜드 (고객사 CI 교체 지점) */
  --primary: #256EF4;
  --primary-fg: #FFFFFF;   /* --primary 위 텍스트 */
  --primary-hover: #1D4ED8;
  --primary-soft: #ECF2FE; /* 옅은 브랜드 배경 */

  /* 상태 */
  --danger: #DC2626;       /* 위험 액션(삭제 등)·Danger 버튼 */
  --ok: #047857;           /* 성공·완료 */
  --wait: #B45309;         /* 대기·진행 중 */
  --err: #B91C1C;          /* 실패·오류 */
}
```

- 고객사 커스터마이징은 `--primary`, `--primary-hover`, `--primary-soft` **3개만** 교체한다. 나머지 토큰은 유지한다.
- 상태 색(`--danger`, `--ok`, `--wait`, `--err`)은 상태 배지·알림에만 쓰고, 일반 강조나 장식에 쓰지 않는다.
- Tailwind·shadcn/ui 설정을 쓰는 경우에도 색상 값은 위 CSS 변수를 참조하도록 매핑한다.

## 타이포그래피
- 기본 폰트: `Pretendard, -apple-system, BlinkMacSystemFont, sans-serif`
- 숫자 컬럼·금액: `font-variant-numeric: tabular-nums`
- 코드·식별자: `'JetBrains Mono', monospace`

| 역할 | 크기 / 굵기 | 용도 |
| --- | --- | --- |
| Page Title | `20px` / `700` | 페이지 최상단 제목 |
| Section | `15px` / `600` | 섹션 제목 |
| Card Title | `13px` / `700` | 카드·패널 제목 |
| Body / Table | `13~13.5px` / `400~500` | 본문, 테이블 셀 |
| Label / Caption | `11.5~12px` / `600` | 폼 라벨, 캡션, 배지 |

```css
body {
  font-family: Pretendard, -apple-system, BlinkMacSystemFont, sans-serif;
  font-size: 13.5px;
  line-height: 1.5;
  color: var(--fg);
  background: var(--canvas);
}
.num { font-variant-numeric: tabular-nums; }
.mono { font-family: 'JetBrains Mono', monospace; }
```

## 간격·그리드·반경·그림자
- 간격은 4px/8px 배수만 사용한다: `4 / 8 / 12 / 16 / 24 / 32`.
- 페이지 좌우 여백과 섹션 간 간격: `12~16px`.
- 카드 내부 패딩: `16px`.
- Radius: Card `8px`, Input·Button `6px`, Badge는 pill `999px`.
- Shadow: `0 1px 2px rgba(0, 0, 0, 0.04)` 수준만 허용한다. 그 이상의 그림자는 쓰지 않는다.

## 핵심 컴포넌트 규격

### Button
- 높이: 기본 `36px`, `sm` `32px`, `lg` `40px`. Radius `6px`.
- 변형: Primary / Outline / Soft / Danger / Ghost.

| 변형 | 배경 | 텍스트 | 비고 |
| --- | --- | --- | --- |
| Primary | `--primary` | `--primary-fg` | hover 시 `--primary-hover` |
| Outline | `--surface` + 1px `--border` | `--fg` | hover 시 옅은 중성 배경 |
| Soft | `--primary-soft` | `--primary` | 보조 액션 |
| Danger | `--danger` | 흰색 텍스트(고정) | 삭제·되돌릴 수 없는 액션 |
| Ghost | 없음 | `--fg` | hover 시 옅은 중성 배경 |

### Input / Select
- 높이 `36px`, Radius `6px`, 배경 `--surface`, 보더 1px `--border`.
- 포커스 링: `--primary` 15% 투명도.

```css
.input:focus-visible {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--primary) 15%, transparent);
}
```

### Data Table
- 헤더 높이 `38px`, 행 높이 `44px`.
- 고밀도 ERP·원가 화면 예외 시 행 높이 `38px` 허용(아래 `고밀도 어드민 예외` 참조).
- 숫자 컬럼은 헤더·셀 모두 우측 정렬하고 `tabular-nums`를 적용한다.
- 모바일에서는 테이블 래퍼에 `overflow-x: auto`를 적용한다.

### Status Badge
- 높이 `22px`, pill Radius `999px`, **점 + 텍스트** 구성.
- 배경은 상태색을 옅게(10~15% 톤) 깔고, 텍스트는 상태색을 쓴다.
- 상태 매핑: 성공 `--ok`, 대기 `--wait`, 실패 `--err`, 위험 `--danger`.

### Alert Banner
- 1px 테두리 + 옅은 배경 + 좌측 아이콘 구성.
- 색은 상태 토큰(`--ok`, `--wait`, `--err`, `--danger`)을 사용한다.

### Pagination
- 버튼 높이 `32px`(`sm` 버튼과 동일), 페이지 번호는 `tabular-nums`.
- 현재 페이지: `--primary-soft` 배경 + `--primary` 텍스트. 나머지 페이지: Ghost.

## 구현·검수 금지 사항
- 임의 Hex 색상 하드코딩 금지 — 토큰(CSS 변수)만 사용한다.
- 1개 화면에 Primary 버튼 남발 금지 — **핵심 액션 1개 원칙**.
- 카드 안의 카드(둥근 카드 중첩)는 최소화한다.
- 아이콘은 `lucide-react` 등 **단일 라인 아이콘 세트**만 사용한다. 세트 혼용·이모지 아이콘 금지.
- 모바일(`375px`)에서 가로 오버플로가 생기면 안 된다. 테이블은 내부 `overflow-x: auto`로 처리한다.
- 그라데이션·네온·과한 그림자로 장식하지 않는다.

## 고밀도 어드민 예외
- 제조·원가·MES 등 다컬럼 화면에 한해 `sm` 밀도 전환을 허용한다.
  - 컨트롤(Button·Input·Select) 높이 `32px`
  - Data Table 행 높이 `38px`
- 예외 적용 시 문서와 PR 설명에 사유를 명시한다.
- 예외는 해당 화면 단위로만 적용하며 전역 기본값을 바꾸지 않는다.
