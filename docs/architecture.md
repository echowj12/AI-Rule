# 아키텍처 및 코드 규칙

## 확정된 방향
- 프런트엔드: React
- 백엔드: Python + FastAPI
- 데이터베이스: MSSQL
- 전체 설계 패턴: MVC
- 프런트엔드와 백엔드는 FastAPI로 연동한다.
- 백엔드와 데이터베이스(MSSQL) 연동은 하이브리드 방식을 사용한다. 드라이버는 `SQLAlchemy 2.0` + `pyodbc`(MS ODBC Driver 18 for SQL Server) 하나로 통일한다.
  - 단순 CRUD·트랜잭션·커넥션 풀: `SQLAlchemy 2.0` 모델·세션
  - 복잡 조회·통계·대용량 배치·리포트: `queries/*.sql`에 네이티브 SQL로 분리 작성 후 `text()`와 바인드 파라미터(`:param`)로 실행 (문자열 조합으로 SQL 생성 금지)
  - 스키마·인덱스 변경 이력: `Alembic` 마이그레이션

## 디자인 패턴
- 기본 패턴: MVC (프런트엔드·백엔드 분리형).
- MVC 구성요소의 책임과 프런트엔드/백엔드별 적용 범위:
  - 백엔드(FastAPI): `Router(Controller)`(요청 수신·입력 검증·응답 반환) → `Service`(업무 규칙·트랜잭션 제어) → `Repository`(Java의 Mapper/DAO 역할: `SQLAlchemy 2.0` 및 `queries/*.sql`로 DB 접근) + `SQLAlchemy 모델`(Entity) / `Pydantic Schema`(JSON View·DTO)
  - 프런트엔드(React): `Page/Component`(View, 화면 렌더링) → `Hook/State`(상태·화면 제어) → `API Client`(백엔드 API 호출 전담)
- 추가 패턴 도입 기준 및 허용 목록: 엄격 적용한다. 기본 MVC + `Service`/`Repository` 외 별도 디자인 패턴(Factory·Observer·Strategy 등)은 임의로 도입하지 않으며, 필요 시 매번 사전 승인을 받는다.

## 레이어 분리
- 프런트엔드 레이어와 백엔드 레이어의 책임: 위 MVC 구성요소의 책임 기준과 동일하다.
- FastAPI 라우터, 비즈니스 로직, 데이터 접근 계층의 경계: `Router(Controller)`는 HTTP 입출력·검증만, `Service`는 업무 규칙·트랜잭션만, `Repository`는 DB 조회·저장만 담당한다.
- 계층 간 호출·데이터 전달 규칙: `Controller → Service → Repository` 한 방향 호출을 엄격히 지킨다. `Controller → Repository` 직접 호출을 금지한다. `SQLAlchemy` DB 모델을 API 응답으로 그대로 노출하지 않고 반드시 `Pydantic Schema`(DTO)로 변환해 반환한다.
- MSSQL 스키마/쿼리 소유 위치: 스키마·인덱스 변경은 `Alembic`(`alembic/`), 단순 CRUD·트랜잭션은 `SQLAlchemy 2.0` 모델·세션, 복잡 조회·통계·대용량 배치·리포트는 `queries/*.sql`(`text()` + `:param` 바인딩)이 소유한다.
- 트랜잭션 세부 규칙:
  - 롤백 단위: `Service` 메서드 단위로 1트랜잭션을 사용하고, 예외 발생 시 전체 롤백한다.
  - `Repository` 내부에서 `commit()`을 호출하지 않는다.
  - 기본 격리 수준: MSSQL 기본인 `READ COMMITTED`를 사용한다(동시 조회 락 이슈가 크면 DBA와 협의해 `RCSI`를 검토한다).
  - 예외: 대량 배치·집계 작업만 청크 단위 커밋을 명시적으로 허용한다.

## 네이밍 컨벤션
- Python 모듈·함수·클래스·상수: 모듈·함수·변수는 `snake_case`, 클래스는 `PascalCase`, 상수는 `UPPER_SNAKE_CASE`.
- React 컴포넌트·파일·변수: 컴포넌트와 컴포넌트 파일은 `PascalCase`, 변수·함수·훅(`use*`)은 `camelCase`.
- API 경로·요청/응답 필드: 경로는 `/api/v1/...` 복수형 `kebab-case`, JSON 요청/응답 필드는 프런트엔드에 맞춘 `camelCase`(`Pydantic` `alias_generator` 활용).
- MSSQL 테이블·컬럼·인덱스: 테이블·컬럼은 `UPPER_SNAKE_CASE`(예: `TB_ORDER`, `USER_ID`), 인덱스·제약조건은 접두어 `PK_` / `FK_` / `IX_`를 사용한다.

## 허용 예시
- 합의된 MVC 책임 안에서 코드를 배치한다. 구체 사례: `OrderRouter(Controller)`(요청 검증) → `OrderService`(업무 규칙·트랜잭션) → `OrderRepository`(단순 CRUD는 `SQLAlchemy`, 복잡 조회는 `queries/order_summary.sql`을 `text()` + `:param` 바인딩으로 실행).
- 합의된 레이어 경계를 통해 의존성을 전달한다. 구체 사례: `Service`가 `SQLAlchemy` 모델을 `OrderResponse(BaseModel)`(`camelCase` alias)로 변환해 반환하고, React는 `api/orders.ts` 같은 API Client 모듈로만 백엔드를 호출한다.

## 금지 예시
- 라우터, 화면 컴포넌트 등 한 계층에 책임을 무단으로 집중하지 않는다. 구체 기준: 아래 항목을 금지한다.
  - `Router(Controller)` 안에 업무 규칙·SQL 쿼리·`commit()`을 직접 작성하는 것.
  - `Repository` 내부에서 `commit()`을 호출하거나 `Router → Repository`를 직접 호출하는 것.
  - `SQLAlchemy` DB 모델을 API 응답으로 그대로 반환하는 것.
  - f-string·문자열 결합으로 SQL을 조립하는 것(SQL 인젝션 위험).
  - React `Page`/`Component` 안에서 `fetch`/`axios`로 API URL을 직접 하드코딩하는 것.
  - 사전 승인 없이 Factory·Observer·Strategy 등 추가 디자인 패턴을 임의로 도입하는 것.
- 합의 없이 새 패턴·계층·데이터 접근 방식을 추가하지 않는다.
- TBD로 남은 구현 선택을 임의로 확정하지 않는다.
