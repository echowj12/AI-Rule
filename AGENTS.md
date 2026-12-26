# 프로젝트 작업 지침

## 항상 적용
- 작업 전 요청 범위와 완료 조건을 확인하고, 필요한 파일만 읽어 토큰과 변경 범위를 아낀다.
- 사용자와 확정하지 않은 기술·패턴·정책은 임의로 선택하지 말고 `[TBD: ...]`로 표시하거나 질문한다.
- 기존 구조와 규칙을 우선한다. 요청하지 않은 리팩터링, 파일 삭제, 커밋은 하지 않는다.
- 변경 후 해당 범위의 테스트·검증을 실행하고 결과와 미실행 사유를 보고한다.
- 제어문·조건문은 운영 가독성 우선: 최신 축약 문법(중첩 삼항, 복잡한 reduce/컴프리헨션) 대신 평이한 `for`·`if` 블록을 쓰고, 업무 흐름을 커스텀 데코레이터/어노테이션 뒤에 숨기지 않는다(`docs/architecture.md` 참고).

## 확정된 기술 방향
- 프런트엔드: React
- 백엔드: Python, FastAPI
- 데이터베이스: MSSQL
- 패턴/연동: MVC, React ↔ FastAPI, FastAPI ↔ MSSQL (하이브리드: SQLAlchemy 2.0 + pyodbc)
- 단순 CRUD·트랜잭션·커넥션 풀은 SQLAlchemy, 복잡 조회·통계·배치는 `queries/*.sql` 분리 후 `text()` 바인딩 실행, 스키마 변경은 Alembic 관리.

## 디렉터리 안내
- `docs/architecture.md`: 아키텍처, 패턴, 계층, 네이밍 규칙
- `docs/methodology.md`: 작업 순서, Git 규칙, 완료 기준
- `templates/`: 고객·팀 합의용 산출물 양식
- `.agents/skills/create-feature/SKILL.md`: 새 기능 구현 절차
- `backend/`: FastAPI 백엔드 소스 (Python 3.12+)
- `frontend/`: React + Vite 프런트엔드 소스
- `queries/`(예정): 복잡 조회·통계·배치용 `*.sql` 네이티브 SQL
- `alembic/`(예정): 스키마·인덱스 마이그레이션

## 작업 유형별 참고
- 새 기능: `.agents/skills/create-feature/SKILL.md`를 따른다.
- 구조·패턴·네이밍 판단: `docs/architecture.md`를 읽는다.
- UI·화면 스타일 판단: `docs/design-system.md`를 읽는다.
- 프런트엔드 구현·폴더 구조 판단: `docs/frontend.md`를 읽는다.
- DB·쿼리·스키마 작업: 먼저 `docs/db-overview.md`만 읽고, 해당 도메인 파일(`docs/db/<domain>.md`)만 추가로 연다. 전체 테이블을 한 번에 스캔하지 않는다.
- 작업 순서·브랜치·완료 판단: `docs/methodology.md`를 읽는다.
- 산출물 작성: 관련 `templates/*.md`만 읽고 복사해 작성한다.
- 단순 수정은 관련 규칙만 확인하고 불필요한 문서를 모두 읽지 않는다.

## 금지 및 확인
- TBD를 임의의 결정으로 바꾸거나 미확정 선택을 사실처럼 문서화하지 않는다.
- 문서에 없는 외부 라이브러리, 레이어, 브랜치 정책을 근거 없이 추가하지 않는다.
- 확인되지 않은 명령을 실행 명령으로 제시하지 않는다.

## 빌드·테스트 명령
- 프런트엔드 설치/빌드: `cd frontend && npm install && npm run build`
- 백엔드 설치/실행: `cd backend && uvicorn app.main:app --reload`
- 테스트: `pytest`
- 정적 분석/포맷: `ruff check . && ruff format --check .` (프런트: `cd frontend && npm run lint`)
