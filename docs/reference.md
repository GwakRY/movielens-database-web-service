# MovieLens 데이터 구조와 실행 가이드

[프로젝트 개요와 시작 명령](../README.md) · [라우터](../api/movieLens/routers.py) · [조회 SQL](../api/movieLens/controllers.py) · [DB 연결](../api/database/connector.py)

## 데이터 구조

| 테이블 | 한 행의 의미 | 기본 키 | 주요 필드 |
| --- | --- | --- | --- |
| `movie` | 영화 한 편 | `movieId` | `movieTitle`, `releaseDate`, `videoReleaseDate`, `IMDbURL` |
| `user` | 데이터셋 사용자 한 명 | `userId` | `age`, `gender`, `occupation`, `ZIPCODE` |
| `ratings` | 한 사용자가 영화에 남긴 평가 한 건 | `ratingId` | `userId`, `movieId`, `ratingScore`, `timestamp` |
| `movie_genres` | 영화 한 편과 장르 하나의 연결 | `mgenreId` | `movieId`, `genre` |

`ratings`는 `userId`와 `movieId`로 사용자와 영화에 연결되고, `movie_genres`는 `movieId`로 영화에 연결됩니다. 키 관계는 [기본 테이블 정의](../mysql/ml-100k-csv/movielens_DDL.sql#L14-L52)에서 볼 수 있습니다. Compose로 실행할 때는 [덤프 파일](../mysql/db/dump.sql)로 초기화합니다.

FastAPI 라우터가 요청을 받고 컨트롤러에서 질의별로 SQL과 파라미터를 전달합니다. [DatabaseConnector](../api/database/connector.py#L27-L58)는 PyMySQL의 `DictCursor`를 사용합니다. `query_get`은 조회 행을 반환하고 `query_put`은 변경을 커밋합니다.

## 조회 API

모든 경로는 `GET` 방식입니다. 실행 후 [FastAPI 문서](http://localhost:8001/v1/docs)에서도 요청할 수 있습니다.

| 경로 | 반환 내용 |
| --- | --- |
| `/v1/movie` | 영화 목록. `limit`과 `offset`으로 범위를 지정합니다. |
| `/v1/movie/before1950` | 1950년 이전 영화 |
| `/v1/movie/{movie_id}` | 영화 정보, 평균 평점, 장르. `user_id`가 있으면 개인 평가도 조회합니다. |
| `/v1/movie/{movie_id}/rating` | 해당 영화의 개별 평가 목록 |
| `/v1/search` | [제목 부분 검색](../api/movieLens/controllers.py#L125-L143). `query`가 비어 있으면 영화 목록을 반환합니다. |
| `/v1/user` | 사용자 목록 |
| `/v1/user/{user_id}` | 사용자 정보 |
| `/v1/user/{user_id}/rated` | 사용자가 평가한 영화와 평점 |
| `/v1/user/{user_id}/same_occupation_movies` | 같은 직업을 가진 사용자의 평가 행 |
| `/v1/user/{user_id}/same_age_movies` | 나이가 같은 사용자의 평가 행 |
| `/v1/user/{user_id}/algorithm_1` | 1번 사용자 기준 후보와 요청 사용자의 평가가 겹치는 영화 |
| `/v1/genre` | 장르 연결 목록 |
| `/v1/genre/{genre_id}` | 연결 ID(`mgenreId`)에 해당하는 영화와 장르 |
| `/v1/rating` | 평가 목록 |
| `/v1/rating/{rating_id}` | 특정 평가 한 건 |
| `/v1/user/{user_id}/movie/{movie_id}/rating` | 특정 사용자의 영화 한 편에 대한 평가 |

### 영화 상세 응답 비교

한 영화에 평점을 남긴 두 사용자를 골라 `GET /v1/movie/{movie_id}?user_id={user_id}`에서 사용자 ID만 바꿔 봅니다. 데이터가 그대로라면 `avgRating`은 같아야 합니다. 각 응답의 `ratingScore`와 `timestamp`는 해당 사용자의 개별 평가와 대조합니다. 평가가 없는 사용자라면 두 필드가 생략됩니다.

## 로컬 환경

[Compose 구성](../docker-compose.yml)은 DB, API, 웹 화면을 별도 컨테이너로 실행합니다. Windows에서는 세 폴더의 `local.env.example`을 각각 `local.env`로 복사해도 됩니다. 예시 값은 로컬 데모에만 사용하고 실제 설정 파일은 커밋하지 마세요.

| 설정 파일 | 확인할 값 |
| --- | --- |
| [mysql/local.env 예시](../mysql/local.env.example) | DB 이름과 사용자 계정, 비밀번호를 API 설정과 맞춥니다. |
| [api/local.env 예시](../api/local.env.example) | `DATABASE_HOST=mysql`, `DATABASE_PORT=3306`과 `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `DATABASE`를 사용합니다. |
| [frontend/local.env 예시](../frontend/local.env.example) | 브라우저가 접근할 주소 `REACT_APP_API_BASE_URL=http://localhost:8001`을 사용합니다. |

호스트에서 DB에 접속할 때는 `127.0.0.1:3307`을 씁니다. MySQL 컨테이너는 빈 데이터 볼륨의 첫 기동 때만 덤프를 읽습니다. 네 테이블에 대한 조회가 모두 성공하면 API가 시작됩니다. 웹 화면의 User ID는 데이터셋에서 사용자를 선택하는 값입니다.

### 검증 방법

DB와 API가 실행 중일 때 저장소 최상위에서 `python3 tests/check_live_api.py`를 실행합니다. [실제 API 확인 스크립트](../tests/check_live_api.py)는 영화 목록과 상세 응답, 평균 필드 존재 여부, 검색, 사용자와 평가 영화, 404 응답, OpenAPI 경로를 읽기 전용으로 확인합니다. 평균의 정확성이나 추천 순위는 별도로 비교해야 합니다.

DB 없이 [오프라인 테스트](../tests/test_api_offline.py)를 실행하려면 Python 가상 환경에서 아래 명령을 사용합니다.

```bash
python3 -m pip install -r api/requirements.txt -r tests/requirements.txt
python3 tests/test_api_offline.py
```

오프라인 테스트에서는 MySQL 쿼리가 실행되지 않습니다. 2026년 10월 4일에 확인한 React 프로덕션 빌드 환경은 Node 24.19.0과 npm 11.9.0입니다.

### 실행 문제 해결

| 증상 | 확인 순서 |
| --- | --- |
| 환경변수 오류 | 각 폴더의 `local.env`가 있는지 확인하고 `docker compose config -q`를 실행합니다. |
| DB가 `unhealthy`이거나 API가 500을 반환 | `docker compose logs -f mysql api`로 초기 적재와 접속 오류를 확인합니다. `Ctrl+C`로 로그 보기를 종료합니다. |
| 포트 충돌 | 호스트 포트를 바꾼 뒤 API 주소가 바뀌었다면 프런트엔드 설정도 바꾸고 다시 시작합니다. |
| 영화 목록이 비어 있음 | [검색 요청](http://localhost:8001/v1/search?query=Toy)의 응답과 브라우저의 API 주소를 비교합니다. 포스터는 외부 이미지 호스트의 상태에도 영향을 받습니다. |

`docker compose down`을 실행해도 `movie_db` 볼륨은 유지됩니다. 이미 적재한 DB의 비밀번호는 환경변수 파일만 바꿔서는 변경되지 않습니다. **`docker compose down -v`는 데이터 볼륨까지 삭제합니다.** 로컬 데이터를 모두 지우고 다시 적재하려는 경우에만 사용하세요.
