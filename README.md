# MovieLens Database Web Service

영화 검색과 평점 조회를 제공하는 웹 서비스입니다. **같은 영화의 전체 평균은 유지하면서 사용자가 남긴 평점만 바뀌도록** MySQL 조회 조건을 나누고 FastAPI 응답을 React 화면에 연결했습니다.

2024.03–2024.06 · 데이터베이스 전공 개인 프로젝트 · Python, FastAPI, PyMySQL, MySQL, React

[영화 상세 API](api/movieLens/routers.py#L54-L67) · [SQL 구현](api/movieLens/controllers.py) · [테이블과 API 목록](docs/reference.md) · [실행 문제 해결](docs/reference.md#실행-문제-해결)

## 전체 평균과 개인 평점을 분리한 이유

영화 상세 화면에서 평균을 계산할 때 사용자 조건까지 걸면 다른 사람의 평가가 집계에서 빠집니다. 화면에 필요한 값에 따라 평가 행을 고르는 기준을 나눴습니다.

| 응답 필드 | 조회 조건 | 처리 방식 |
| --- | --- | --- |
| [`avgRating`](api/movieLens/controllers.py#L90-L104) | 영화 ID | 전체 사용자의 평점을 `AVG`로 집계합니다. |
| [`ratingScore`와 `timestamp`](api/movieLens/controllers.py#L441-L458) | 영화 ID와 사용자 ID | 해당 사용자의 평가가 있을 때만 점수와 평가 시각을 응답에 추가합니다. |

프로젝트 당시 같은 영화에서 사용자 ID를 바꾸며 전체 평균이 유지되는지, 개인 평점이 각 사용자의 평가와 일치하는지 확인했습니다.

## 추천 쿼리의 한계

- [직업별·나이별 조회](api/movieLens/controllers.py#L212-L282)는 요청 사용자와 직업 또는 나이가 같은 사람들의 **평가를 각각 최대 10건** 가져옵니다. 영화별로 묶거나 평점순으로 정렬하지 않아 같은 영화가 여러 번 나올 수 있습니다.
- [평점 비교 쿼리](api/movieLens/controllers.py#L285-L355)는 후보를 고를 때 사용자 ID를 `1`로 고정하고 마지막에 요청 사용자의 평가와 조인합니다. 결과에는 1번 사용자와 요청 사용자가 모두 평가한 영화만 남습니다.

## 로컬 실행

Docker Compose v2가 필요합니다. 저장소 최상위에서 처음 실행할 때만 예시 파일을 복사합니다. 기존 `local.env`는 덮어쓰지 않습니다.

```bash
cp -n mysql/local.env.example mysql/local.env
cp -n api/local.env.example api/local.env
cp -n frontend/local.env.example frontend/local.env
docker compose config -q
docker compose up --build -d
docker compose ps
```

[웹 화면](http://localhost:3001) · [API 문서](http://localhost:8001/v1/docs) · [영화 목록 예시](http://localhost:8001/v1/movie?limit=2)

처음에는 빈 DB에 [덤프](mysql/db/dump.sql)를 적재하므로 시간이 걸립니다. 종료할 때는 `docker compose down`을 사용합니다. [환경 설정과 검증 방법](docs/reference.md#로컬-환경)에서 로그와 데이터 유지 방법을 확인할 수 있습니다.

## 구현과 검증 범위

기본 구조와 화면 일부는 기존 오픈소스 코드를 활용했습니다. [MIT 라이선스와 원저작자 표기](LICENSE)를 유지합니다.

2026년 10월에 실행 설정을 정리하고 React 빌드를 확인했습니다. [오프라인 API 테스트](tests/test_api_offline.py)는 DB를 모의 객체로 대체합니다. 당시 Docker Compose 기동, 실제 MySQL 연동과 브라우저 동작은 재검증하지 않았습니다.
