# 주문(Order) 도메인

> `docs/db-overview.md`의 샘플을 바탕으로 만든 도메인 상세 예시다. 프로젝트 스키마에 맞게 고쳐 쓴다.

## 테이블

### `TB_PO_HEADER` — 발주 헤더
- PK: `PO_NO` `VARCHAR(20)` (`PO-YYMM-XXXX` 형식)
- 주요 컬럼
  - `VENDOR_CD` `VARCHAR(20)` — 거래처 코드
  - `REQ_USER_ID` `VARCHAR(30)` — 요청자 (`TB_CM_USER.USER_ID`)
  - `TOT_AMT` `DECIMAL(18, 2)` — 발주 총액
  - `STATUS_CD` `VARCHAR(10)` — 상태 (`WAIT` 대기 / `APPR` 승인 / `REJ` 반려 / `DONE` 완료)
  - `CLOSE_DT` `DATE` — 마감일
  - `DEL_YN` `CHAR(1)` — 삭제 여부, 기본값 `'N'` (`'Y'`면 삭제됨)
  - 감사 컬럼: `REG_ID`, `REG_DT`, `MOD_ID`, `MOD_DT`
- 인덱스: `IX_PO_HEADER_STATUS_DT (STATUS_CD, CLOSE_DT)`

### `TB_PO_DETAIL` — 발주 상세
- PK: `(PO_NO, SEQ_NO)`
- 주요 컬럼
  - `PO_NO` `VARCHAR(20)` — `TB_PO_HEADER.PO_NO`
  - `SEQ_NO` `INT` — 행 번호
  - `ITEM_CD` `VARCHAR(20)` — 품목 코드
  - `QTY` `INT` — 수량
  - `UNIT_AMT` `DECIMAL(18, 2)` — 단가
  - `LINE_AMT` `DECIMAL(18, 2)` — 행 금액 (`QTY * UNIT_AMT`)
  - 감사 컬럼: `REG_ID`, `REG_DT`, `MOD_ID`, `MOD_DT`
- 인덱스: `IX_PO_DETAIL_ITEM (ITEM_CD)`

## 쿼리 규칙
- 조회에는 기본적으로 `DEL_YN = 'N'` 조건을 넣는다.
- `STATUS_CD` 값은 문자열을 하드코딩하지 말고 `TB_CM_CODE`의 `PO_STATUS` 그룹을 참조한다.
- 목록·통계·배치 SQL은 `queries/order/*.sql`에 두고 `text()` + `:param` 바인딩으로 실행한다. 문자열 조합으로 SQL을 만들지 않는다.
