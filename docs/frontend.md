# 프런트엔드 표준

`React` 기반 프런트엔드의 확정 스택, 폴더 구조, 호출 규칙을 정의한다. 화면 스타일은 `docs/design-system.md`, 레이어·네이밍·제어문 규칙은 `docs/architecture.md`를 따른다.

## 확정 스택

| 영역 | 기술 | 용도·규칙 |
| --- | --- | --- |
| 언어·빌드 | `React` + `Vite` + `TypeScript` | `strict` 모드 고정. `any` 타입 금지 |
| 스타일 | `Tailwind CSS` + `shadcn/ui` | New York 스타일 / Zinc 팔레트, `docs/design-system.md` 토큰만 사용 |
| 서버 상태 | `TanStack Query` + `Axios` | 조회·캐시·재조회는 TanStack Query, HTTP 호출은 단일 Axios 인스턴스(`src/shared/lib/apiClient.ts`)로만 |
| 전역 상태 | `Zustand` | 로그인 사용자·권한·사이드바 열림 등 UI 상태만 최소한으로. 서버 데이터 저장 금지 |
| 라우팅 | `React Router` | 라우트 정의는 `src/app/router.tsx`에 모은다 |
| 폼·검증 | `React Hook Form` + `Zod` | 폼 입력 상태와 검증 스키마(`schemas/*.ts`)를 분리 |
| 아이콘 | `lucide-react` | 단일 라인 아이콘 세트만 사용(이모지·다른 아이콘 세트 혼용 금지) |

## 폴더 구조 (기능별 `src/features/<domain>/`)

```text
frontend/src/
├── app/                        # 라우터·전역 Provider·레이아웃
│   ├── router.tsx              # React Router 라우트 정의
│   ├── providers.tsx           # QueryClientProvider 등 전역 Provider
│   └── layouts/                # 공통 레이아웃(헤더·사이드바·인증 가드)
├── shared/                     # 여러 도메인이 함께 쓰는 공통 영역
│   ├── ui/                     # shadcn/ui 공통 컴포넌트(Button, Input, DataTable 등)
│   ├── lib/
│   │   └── apiClient.ts        # Axios 단일 인스턴스·인터셉터
│   ├── utils/                  # 날짜·숫자 포맷 등 순수 함수
│   └── types/                  # 도메인 공통 타입
└── features/
    └── orders/                 # 도메인 단위 폴더(소문자 복수형)
        ├── pages/              # 라우트에 연결되는 화면 컴포넌트
        ├── components/         # 해당 도메인 전용 컴포넌트
        ├── hooks/              # TanStack Query 훅·화면 상태
        ├── api/                # Axios 호출 함수(API Client)
        ├── schemas/            # Zod 검증 스키마
        └── types.ts            # 백엔드 JSON(camelCase) 타입 정의
```

- 새 화면·기능은 `src/features/<domain>/` 아래에 만든다. 도메인 폴더끼리 직접 import하지 않고, 공통으로 쓰면 `src/shared/`로 올린다.
- `src/app/`과 `src/shared/`에는 업무 로직을 두지 않는다.
- 경로 별칭 `@/`는 `src/`를 가리킨다(`vite.config.ts`의 `resolve.alias`, `tsconfig.json`의 `paths`에 설정).

## 책임·호출 규칙

호출은 `Page/Component` → `Hook` → `api/*.ts` → `apiClient` 한 방향으로만 흐른다.

| 계층 | 위치 | 책임 | 금지 |
| --- | --- | --- | --- |
| Page/Component | `features/<domain>/pages/`, `components/` | 화면 렌더링, props 전달 | `axios`/`fetch` 직접 호출, URL 하드코딩, 업무 계산 |
| Hook | `features/<domain>/hooks/` | TanStack Query 조회·변경, 로딩·오류 상태 관리 | URL 문자열 직접 작성 |
| API | `features/<domain>/api/` | Axios 호출 함수만 | React 훅·화면 상태 사용 |

- 모든 요청은 `src/shared/lib/apiClient.ts`의 단일 Axios 인스턴스만 사용한다. `baseURL`(`/api/v1`)과 인터셉터(요청 공통 헤더, 응답 오류 정규화)는 이 파일 한 곳에만 정의한다.
- 컴포넌트·훅은 `axios`, `fetch`, `apiClient`를 직접 import하지 않고 `api/*.ts`의 함수만 호출한다.
- 요청 경로·쿼리 파라미터는 `api/*.ts` 안에서만 작성한다. 경로는 `docs/architecture.md`의 `/api/v1/...` 복수형 `kebab-case` 규칙을 따른다.
- 응답 타입은 백엔드 JSON의 `camelCase` 필드를 그대로 `features/<domain>/types.ts`에 명시한다. `any` 금지, 타입 단언(`as`)으로 우회하지 않는다.

```ts
// src/shared/lib/apiClient.ts
import axios from 'axios';

export interface ApiError {
  status: number;
  message: string;
}

export const apiClient = axios.create({
  baseURL: '/api/v1',
  timeout: 10000,
});

apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    const response = error.response;
    const apiError: ApiError = {
      status: response?.status ?? 0,
      message: response?.data?.message ?? '요청을 처리하지 못했습니다.',
    };
    return Promise.reject(apiError);
  },
);
```

```ts
// src/features/orders/api/orders.ts — Axios 호출만 담당한다.
import { apiClient } from '@/shared/lib/apiClient';
import type { OrderDetail, OrderListResponse } from '../types';

export async function fetchOrders(keyword: string): Promise<OrderListResponse> {
  const response = await apiClient.get<OrderListResponse>('/orders', {
    params: { keyword },
  });
  return response.data;
}

export async function fetchOrderDetail(orderNo: string): Promise<OrderDetail> {
  const response = await apiClient.get<OrderDetail>(`/orders/${orderNo}`);
  return response.data;
}
```

```ts
// src/features/orders/hooks/useOrders.ts — TanStack Query로 서버 상태를 관리한다.
import { useQuery } from '@tanstack/react-query';
import { fetchOrders } from '../api/orders';

export function useOrders(keyword: string) {
  return useQuery({
    queryKey: ['orders', keyword],
    queryFn: () => fetchOrders(keyword),
  });
}
```

## UI·폼·에러 처리

- 색상·간격·타이포·컴포넌트 규격은 `docs/design-system.md`의 토큰만 사용한다. Hex 직접 작성, 임의 색·그림자 금지.
- 공통 UI는 `src/shared/ui/`의 shadcn/ui 컴포넌트를 우선 사용하고, 도메인 전용 UI는 `features/<domain>/components/`에 둔다.
- 폼은 `React Hook Form`으로 입력 상태를 관리하고, 검증 규칙은 `schemas/<domain>.ts`의 `Zod` 스키마로 작성한다. 컴포넌트에 검증 로직을 직접 쓰지 않는다.
- 폼 제출 중에는 버튼을 비활성화해 중복 제출을 막고, 서버 검증 오류는 해당 필드 메시지로 표시한다.
- 서버 조회 화면은 **로딩·오류·빈 데이터** 3상태를 항상 명시적으로 렌더링한다.
  - 로딩: 스켈레톤 또는 "불러오는 중" 표시(화면을 비워 두지 않는다)
  - 오류: `--err` 토큰의 Alert Banner + 재시도 버튼
  - 빈 데이터: "조회된 데이터가 없습니다" 안내 문구
- 변경(등록·수정·삭제) 실패 시 오류를 알림 배너·토스트로 알리고, 성공 시 관련 TanStack Query 캐시를 무효화한다.
- 상태 표시는 `docs/design-system.md`의 Status Badge 매핑(성공 `--ok`, 대기 `--wait`, 실패 `--err`)을 따른다.

```tsx
// src/features/orders/pages/OrderListPage.tsx — 로딩·오류·빈 데이터 3상태를 항상 분기한다.
import { useOrders } from '../hooks/useOrders';
import { OrderTable } from '../components/OrderTable';
import { AlertBanner } from '@/shared/ui/AlertBanner';

export function OrderListPage() {
  const { data, isPending, isError, refetch } = useOrders('');

  if (isPending) {
    return <div>불러오는 중...</div>;
  }
  if (isError) {
    return <AlertBanner message="주문 목록을 불러오지 못했습니다." onRetry={refetch} />;
  }
  if (data.items.length === 0) {
    return <div>조회된 주문이 없습니다.</div>;
  }
  return <OrderTable items={data.items} />;
}
```

## 제어문·가독성

- `docs/architecture.md`의 `가독성·제어문 표준 (운영 이관 기준)`을 따른다. 중첩 삼항·한 줄 조건문·복잡한 `reduce` 대신 `if`/`for` 블록을 쓴다.
- 업무 흐름을 커스텀 데코레이터·래퍼 함수 뒤에 숨기지 않는다.

## 완료 확인

프런트엔드 변경 후 아래를 모두 확인한다.

- [ ] `cd frontend && npm run lint` 통과
- [ ] `cd frontend && npm run build` 통과(TypeScript 오류 0)
- [ ] 모바일 `375px` 너비에서 가로 오버플로 없음(테이블은 래퍼 `overflow-x: auto`)
- [ ] 화면마다 로딩·오류·빈 데이터 3상태가 구현되어 있음
- [ ] 컴포넌트 안에 `axios`/`fetch` 직접 호출·URL 하드코딩이 없음
- [ ] `any` 타입, 임의 Hex 색상, `docs/design-system.md`에 없는 아이콘 세트가 없음
