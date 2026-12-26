# DB 개요 지도 (샘플 템플릿)

> 새 프로젝트에 복사해 프로젝트 스키마에 맞게 고치는 **샘플·템플릿**이다. 아래 테이블·컬럼은 예시이며, 실제 정의는 `schema.sql`과 `alembic/`의 Alembic 모델·마이그레이션을 확인한다.

## 기본 원칙
- **진실의 원천(Source of Truth)**: `schema.sql`과 `alembic/`의 Alembic 모델·마이그레이션이다.
- 이 문서와 `docs/db/<domain>.md`는 AI가 필요한 테이블을 빠르게 찾도록 돕는 **가벼운 탐색 지도**다. 문서와 스키마가 다르면 스키마를 따르고 문서를 갱신한다.

## 공통 규칙 (MSSQL)
- 식별자: 테이블·컬럼·인덱스는 `UPPER_SNAKE_CASE`. 인덱스·제약조건 접두어는 `PK_` / `FK_` / `IX_`.
- 금액·수량: 금액·단가는 `DECIMAL(18, 2)`, 수량은 `INT`. `FLOAT`은 쓰지 않는다.
- 일시: `DATETIME2`. 저장은 UTC 기준, 화면 표시는 KST로 변환한다.
- 삭제: 소프트 삭제만 허용한다. `DEL_YN = 'Y'`로 표시하고 물리 `DELETE`는 하지 않는다(기본값 `'N'`).
- 감사 컬럼: 업무 테이블에는 `REG_ID`, `REG_DT`, `MOD_ID`, `MOD_DT`를 둔다.

## 도메인별 테이블 지도
| 도메인 | 대표 테이블 | 상세 문서 |
| --- | --- | --- |
| 공통(Common) | `TB_CM_CODE`(공통 코드), `TB_CM_USER`(사용자) | `docs/db/common.md` (필요할 때 생성) |
| 주문(Order) | `TB_PO_HEADER`(발주 헤더), `TB_PO_DETAIL`(발주 상세) | `docs/db/order.md` |
| 정산(Settlement) | `TB_ST_CLOSE`(정산 마감), `TB_ST_LEDGER`(정산 원장) | `docs/db/settlement.md` (필요할 때 생성) |

## 핵심 관계
- `TB_PO_HEADER (1) -- (N) TB_PO_DETAIL` : `PO_NO`
- `TB_PO_HEADER (N) -- (1) TB_CM_USER` : `REQ_USER_ID`

## 토큰 절약 규칙
- 모든 컬럼을 이 파일에 몰아넣지 않는다. 이 파일에는 도메인·테이블 목록과 관계만 두고, 컬럼 상세는 도메인별 `docs/db/<domain>.md`에만 적는다.
- 작업할 때는 이 파일을 먼저 읽고, 해당 도메인 파일 하나만 추가로 연다. 다른 도메인 파일은 열지 않는다.
- 컬럼·인덱스 정의는 DDL(`schema.sql`, Alembic 마이그레이션)에서 생성·갱신하는 방식을 우선한다.
