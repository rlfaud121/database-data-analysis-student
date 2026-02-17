# 데이터베이스 데이터 분석 실습 환경

MySQL과 Python(Jupyter Notebook)을 활용한 데이터 분석 실습 환경입니다.
Docker를 사용하여 별도의 설치 없이 바로 실습을 시작할 수 있습니다.

---

## 목차

- [사전 준비](#사전-준비)
- [실행 방법](#실행-방법)
- [MySQL 접속 방법](#mysql-접속-방법)
- [Jupyter Notebook 접속 방법](#jupyter-notebook-접속-방법)
- [한글 깨짐 방지](#한글-깨짐-방지)
- [데이터베이스 소개](#데이터베이스-소개)
- [실습 가능한 내용](#실습-가능한-내용)
- [자주 묻는 질문](#자주-묻는-질문)

---

## 사전 준비

**Docker Desktop**이 설치되어 있어야 합니다.

- Windows: https://docs.docker.com/desktop/setup/install/windows-install/
- Mac: https://docs.docker.com/desktop/setup/install/mac-install/

Docker Desktop을 설치한 후 실행하고, 하단 상태바에 "Docker Desktop is running"이 표시되는지 확인하세요.

---

## 실행 방법

### 1. 저장소 클론

```bash
git clone -b student https://github.com/mhso-dev/database-data-analysis.git
cd database-data-analysis
```

### 2. Docker 컨테이너 실행

```bash
docker-compose up -d
```

처음 실행 시 이미지 다운로드와 데이터베이스 초기화에 몇 분이 걸릴 수 있습니다.

### 3. 실행 확인

```bash
docker-compose ps
```

`mysql`과 `python` 서비스가 모두 `Up` 상태인지 확인하세요.

### 4. 종료 방법

```bash
docker-compose down
```

데이터를 완전히 초기화하고 싶다면:

```bash
docker-compose down -v
```

> `-v` 옵션은 MySQL 데이터 볼륨까지 삭제합니다. 다음 실행 시 데이터가 처음부터 다시 생성됩니다.

---

## MySQL 접속 방법

### 접속 정보

| 항목 | 값 |
|------|------|
| Host | `localhost` (외부 접속) 또는 `mysql` (Jupyter 내부) |
| Port | `3306` |
| Username | `user` |
| Password | `1111` |

> Root 계정: `root` / `1111` (관리 목적)

### Jupyter Notebook에서 접속 (Python)

```python
import pymysql

conn = pymysql.connect(
    host='mysql',
    port=3306,
    user='user',
    password='1111',
    charset='utf8mb4',
    cursorclass=pymysql.cursors.DictCursor
)
```

### SQLAlchemy 사용 시

```python
from sqlalchemy import create_engine

engine = create_engine('mysql+pymysql://user:1111@mysql:3306/classicmodels?charset=utf8mb4')
```

### 외부 도구에서 접속 (DBeaver, DataGrip 등)

- Host: `localhost`
- Port: `3306`
- User: `user`
- Password: `1111`

> DBeaver 사용 시 `allowPublicKeyRetrieval=true`, `useSSL=false` 설정이 필요할 수 있습니다.
> Driver properties에서 해당 값을 추가하거나, JDBC URL에 `?allowPublicKeyRetrieval=true&useSSL=false`를 붙여주세요.

---

## Jupyter Notebook 접속 방법

Docker 컨테이너 실행 후 웹 브라우저에서 아래 주소로 접속합니다.

```
http://localhost:8888
```

> 별도의 토큰이나 비밀번호 없이 바로 접속됩니다.

### 새 노트북 만들기

1. Jupyter Lab 좌측 상단의 `+` 버튼 클릭
2. **Notebook** 섹션에서 **Python 3** 선택
3. `notebooks` 폴더에 저장하면 로컬에서도 파일을 확인할 수 있습니다

### 설치된 패키지

| 패키지 | 용도 |
|--------|------|
| `pandas` | 데이터 분석 및 조작 |
| `numpy` | 수치 연산 |
| `matplotlib` | 기본 차트/그래프 |
| `seaborn` | 통계 시각화 |
| `plotly` | 인터랙티브 시각화 |
| `pymysql` | MySQL 연결 드라이버 |
| `sqlalchemy` | SQL ORM / 엔진 |

---

## 한글 깨짐 방지

### Matplotlib 한글 폰트 설정

Python 컨테이너에는 **나눔 폰트**가 미리 설치되어 있습니다.
노트북에서 차트에 한글을 표시하려면 아래 코드를 먼저 실행하세요.

```python
import matplotlib.pyplot as plt

# 나눔고딕 폰트 설정
plt.rcParams['font.family'] = 'NanumGothic'
plt.rcParams['axes.unicode_minus'] = False
```

> `axes.unicode_minus = False`는 마이너스(-) 기호가 깨지는 것을 방지합니다.

### MySQL 한글 데이터

MySQL은 `utf8mb4` 인코딩으로 설정되어 있습니다.
연결 시 `charset='utf8mb4'`를 지정하면 한글 데이터를 정상적으로 읽고 쓸 수 있습니다.

```python
conn = pymysql.connect(
    host='mysql',
    user='user',
    password='1111',
    charset='utf8mb4'
)
```

### Seaborn 한글 설정

```python
import seaborn as sns

sns.set_theme(font='NanumGothic')
```

---

## 데이터베이스 소개

실행 시 아래 2개의 데이터베이스가 자동으로 생성됩니다.

### 1. `classicmodels` - 자동차 모형 판매 데이터

클래식 자동차 모형을 판매하는 가상 회사의 데이터입니다.

**테이블 구조 (8개 테이블):**

```
productlines   ── 제품 라인 (카테고리)
  └── products       ── 제품 정보 (이름, 가격, 재고)

offices        ── 지사/사무실 정보
  └── employees      ── 직원 정보 (이름, 직급, 상사)
        └── customers      ── 고객 정보 (담당 영업사원)
              ├── payments       ── 결제 내역
              └── orders         ── 주문 내역
                    └── orderdetails   ── 주문 상세 (제품별 수량, 가격)
```

**주요 테이블 설명:**

| 테이블 | 설명 | 주요 컬럼 |
|--------|------|-----------|
| `productlines` | 제품 카테고리 | productLine, textDescription |
| `products` | 제품 목록 | productCode, productName, buyPrice, MSRP |
| `offices` | 지사 정보 | officeCode, city, country |
| `employees` | 직원 정보 | employeeNumber, firstName, lastName, jobTitle, reportsTo |
| `customers` | 고객 정보 | customerNumber, customerName, country, creditLimit |
| `payments` | 결제 내역 | customerNumber, paymentDate, amount |
| `orders` | 주문 정보 | orderNumber, orderDate, status, customerNumber |
| `orderdetails` | 주문 상세 | orderNumber, productCode, quantityOrdered, priceEach |

### 2. `mydata` - 의류 리뷰 데이터

여성 의류 이커머스 사이트의 고객 리뷰 데이터입니다.

**테이블: `dataset2`**

| 컬럼 | 설명 |
|------|------|
| `review_id` | 리뷰 고유 ID |
| `clothing_id` | 의류 상품 ID |
| `age` | 리뷰어 나이 |
| `title` | 리뷰 제목 |
| `review_text` | 리뷰 본문 |
| `rating` | 평점 (1~5) |
| `recommended_ind` | 추천 여부 (0/1) |
| `positive_feedback_count` | 도움이 됐다고 응답한 수 |
| `division_name` | 사업부 |
| `department_name` | 부서 (Dresses, Tops, Bottoms 등) |
| `class_name` | 세부 분류 (Dresses, Knits, Blouses 등) |

---

## 실습 가능한 내용

### SQL 기초

- **SELECT / WHERE / ORDER BY**: 데이터 조회 및 필터링
- **GROUP BY / HAVING**: 그룹별 집계 (매출 합계, 평균 평점 등)
- **JOIN**: 여러 테이블 결합 (주문 + 고객 + 제품)
- **서브쿼리**: 중첩 질의를 활용한 분석

### classicmodels 활용 실습 예시

| 주제 | 설명 |
|------|------|
| 매출 분석 | 제품별/기간별/지역별 매출 집계 |
| 고객 분석 | 우수 고객 식별, 고객별 주문 패턴 |
| 제품 분석 | 재고 현황, 인기 제품, 마진율 계산 |
| 직원 분석 | 영업사원별 실적, 조직 구조 조회 |
| 주문 분석 | 주문 상태 추적, 배송 지연 분석 |

**예시 쿼리 - 제품 라인별 매출 Top 5:**

```sql
SELECT p.productLine,
       SUM(od.quantityOrdered * od.priceEach) AS total_sales
FROM classicmodels.orderdetails od
JOIN classicmodels.products p ON od.productCode = p.productCode
GROUP BY p.productLine
ORDER BY total_sales DESC
LIMIT 5;
```

### mydata 활용 실습 예시

| 주제 | 설명 |
|------|------|
| 평점 분석 | 부서별/카테고리별 평균 평점 |
| 리뷰 분석 | 긍정/부정 리뷰 비율, 리뷰 길이와 평점 관계 |
| 연령 분석 | 연령대별 구매 패턴, 선호 카테고리 |
| 추천 분석 | 추천 비율과 평점 상관관계 |

**예시 쿼리 - 부서별 평균 평점과 추천 비율:**

```sql
SELECT department_name,
       COUNT(*) AS review_count,
       ROUND(AVG(rating), 2) AS avg_rating,
       ROUND(AVG(recommended_ind) * 100, 1) AS recommend_pct
FROM mydata.dataset2
GROUP BY department_name
ORDER BY avg_rating DESC;
```

### Python + MySQL 연동 분석

Jupyter Notebook에서 SQL 결과를 Pandas DataFrame으로 불러와 분석할 수 있습니다.

```python
import pandas as pd
from sqlalchemy import create_engine

engine = create_engine('mysql+pymysql://user:1111@mysql:3306/classicmodels?charset=utf8mb4')

df = pd.read_sql('SELECT * FROM customers', engine)
df.head()
```

---

## 프로젝트 구조

```
database-data-analysis/
├── docker-compose.yml          # Docker Compose 설정
├── python/
│   ├── Dockerfile              # Python 환경 설정
│   └── requirements.txt        # Python 패키지 목록
├── mysql/
│   ├── init.d/
│   │   └── 01_grants.sql       # 사용자 권한 설정
│   ├── 01_car/
│   │   └── schema_with_data.sql    # classicmodels DB 스키마 + 데이터
│   └── 02_product_review/
│       └── schema_with_data.sql    # mydata DB 스키마 + 데이터
├── notebooks/                  # 노트북 작업 폴더 (비어 있음)
└── data/                       # 데이터 파일 폴더
```

---

## 자주 묻는 질문

### Q: `docker-compose up` 시 에러가 발생합니다

Docker Desktop이 실행 중인지 확인하세요. 또한 3306, 8888 포트가 다른 프로그램에 의해 사용되고 있지 않은지 확인하세요.

```bash
# Mac/Linux - 포트 사용 확인
lsof -i :3306
lsof -i :8888

# Windows - 포트 사용 확인
netstat -ano | findstr :3306
netstat -ano | findstr :8888
```

### Q: MySQL에 접속이 안 됩니다

MySQL 컨테이너가 완전히 시작될 때까지 약간의 시간이 필요합니다. 처음 실행 시 10~20초 정도 기다린 후 다시 시도하세요.

```bash
# MySQL 컨테이너 로그 확인
docker-compose logs mysql
```

"ready for connections"이 표시되면 접속이 가능합니다.

### Q: Jupyter에서 한글이 깨집니다

노트북 상단에 한글 폰트 설정 코드를 먼저 실행하세요. [한글 깨짐 방지](#한글-깨짐-방지) 섹션을 참고하세요.

### Q: 데이터를 초기 상태로 되돌리고 싶습니다

```bash
docker-compose down -v
docker-compose up -d
```

`-v` 옵션으로 볼륨을 삭제하면 다음 실행 시 데이터가 처음부터 다시 생성됩니다.

### Q: 추가 Python 패키지를 설치하고 싶습니다

Jupyter 노트북 셀에서 직접 설치할 수 있습니다:

```python
!pip install 패키지명
```

> 단, 컨테이너를 재시작하면 설치한 패키지가 사라집니다.
> 영구적으로 추가하려면 `python/requirements.txt`에 패키지명을 추가한 후 이미지를 다시 빌드하세요:
> ```bash
> docker-compose build python
> docker-compose up -d
> ```
