# DatabaseSecurity_Renewal

데이터 유형(텍스트 / 이미지)과 데이터베이스 시스템(MySQL / SQLite)에 따라
암호 시스템(AES / RSA / 하이브리드)의 **암호화·복호화 시간**과 **메모리 사용량**을 비교하는 Java 벤치마크 프로젝트입니다.

## 비교 조건

| 구분 | 항목 |
|---|---|
| 데이터 유형 | 텍스트 데이터, 이미지 데이터(BLOB, 1MB 이하) |
| 데이터베이스 | MySQL, SQLite |
| 암호 방식 | AES, RSA, 하이브리드(AES + RSA) |

총 **2 × 2 × 3 = 12가지** 조합을 각각의 벤치마크 클래스로 측정합니다.

### 암호 방식 설정

| 방식 | 알고리즘 / 모드 | 키 길이 |
|---|---|---|
| AES | `AES/CBC/PKCS5Padding` | 128bit |
| RSA | `RSA/ECB/PKCS1Padding` | 2048bit (한 번에 최대 245바이트) |
| 하이브리드 | 데이터는 AES로 암호화하고, AES 키와 IV는 RSA로 암호화합니다. 이미지 버전은 `SHA256withRSA` 서명을 함께 사용합니다. | AES 128bit + RSA 2048bit |

### 측정 방식

- 워밍업 **50회** 실행 후 본 측정 **1,000회** 반복
- 암호화·복호화 시간: `System.nanoTime()`으로 측정한 평균 (ms)
- 메모리 사용량: `MemoryMXBean`의 힙 사용량 변화 (MB)

## 프로젝트 구조

```
DatabaseSecurity_Renewal/
├─ src/
│  └─ org/example/
│     ├─ textfile/                 # 텍스트 데이터 벤치마크
│     │  ├─ AESCipher.java
│     │  ├─ RSACipher.java
│     │  ├─ HybridCipher.java
│     │  ├─ MySQLConnection.java
│     │  ├─ SQLiteConnection.java
│     │  ├─ MySQLAESBenchmark.java      ▶ 실행
│     │  ├─ MySQLRSABenchmark.java      ▶ 실행
│     │  ├─ MySQLHybridBenchmark.java   ▶ 실행
│     │  ├─ SQLiteAESBenchmark.java     ▶ 실행
│     │  ├─ SQLiteRSABenchmark.java     ▶ 실행
│     │  └─ SQLiteHybridBenchmark.java  ▶ 실행
│     └─ imagefile/                # 이미지 데이터 벤치마크 (파일 구성 동일)
├─ .gitignore
└─ README.md
```

- `*Cipher.java`: 암호화·복호화 구현
- `*Connection.java`: DB 연결 및 테이블 생성
- `*Benchmark.java`: `main` 메서드가 있는 실행 클래스

## 실행 환경

- **JDK 21**
- **IntelliJ IDEA**
- **MySQL 8.x** (MySQL 벤치마크 실행 시)
- **JDBC 드라이버**
  - `com.mysql:mysql-connector-j`
  - `org.xerial:sqlite-jdbc`

## 실행 방법

### 1. 프로젝트 가져오기

```bash
git clone https://github.com/Eojinn/DatabaseSecurity_Renewal.git
```

IntelliJ에서 폴더를 연 뒤 다음을 설정합니다.

1. **File → Project Structure → Project**에서 SDK를 JDK 21로 지정합니다.
2. **Modules → Sources**에서 `src` 폴더를 **Sources**로 지정합니다.
3. **Libraries → `+` → From Maven…**에서 위의 JDBC 드라이버 두 개를 추가합니다.

### 2. 환경 설정 변경 (필수)

코드에는 예시 값이 들어 있으므로, 실행 전에 본인 환경에 맞게 수정해야 합니다.

| 항목 | 위치 | 예시 값 |
|---|---|---|
| MySQL 주소 / DB 이름 | `MySQLConnection.java`, `MySQL*Benchmark.java` | `jdbc:mysql://localhost:3306/example_db` |
| MySQL 계정 / 비밀번호 | 위와 동일 | `sample_user` / `sample_password` |
| SQLite DB 파일 경로 | `SQLiteConnection.java`, `SQLite*Benchmark.java` | `jdbc:sqlite:/path/to/example_db.db` |
| 테이블 / 컬럼 이름 | `imagefile` 패키지의 SQL 문 | `테이블 이름`, `튜플 이름` |
| 이미지 데이터셋 경로 | `imagefile` 패키지 | 본인 데이터셋 위치 |

> ⚠️ 실제 DB 비밀번호를 넣은 상태로 커밋하지 마세요.

### 3. 벤치마크 실행

원하는 `*Benchmark.java` 파일을 열고 `main` 메서드 옆의 ▶ 버튼을 누릅니다.
실행이 끝나면 콘솔에 평균 암호화·복호화 시간과 메모리 사용량이 출력됩니다.

## 개선 방향

이 프로젝트는 논문 [「AES, RSA, Hybrid 기반 데이터베이스 암·복호화 성능 분석」](https://doi.org/10.33778/kcsa.2025.25.4.207) (융합보안논문지 제25권 제4호, 2025)의 실험 코드를 개선하는 리뉴얼 버전입니다.
[Legacy 버전](https://github.com/Eojinn/DatabaseSecurity_Legacy) 코드를 논문 내용과 대조해서 찾은 차이를 먼저 바로잡고, 그 뒤에 기능을 확장합니다. 완료된 항목은 체크 표시로 관리합니다.

### 논문과 Legacy 코드의 차이

| 논문 서술 | Legacy 코드 |
|---|---|
| JMH로 속도·메모리를 측정 (3.1.1) | JMH 없이 `System.nanoTime()` 반복문과 `MemoryMXBean`으로 측정 |
| FIFA, Top5, GTSRB, Chest_xray 데이터셋 사용 (3.2) | 데이터셋을 DB에 적재하는 코드가 없음. 텍스트는 샘플 5건을 자동 삽입 |
| MySQL이 느린 원인을 네트워크·커넥션 설정 비용으로 해석 (4.2) | 커넥션 연결과 DB 조회가 시간 측정 구간 밖에 있음. `encrypt()`/`decrypt()`만 측정 |
| 이미지 Hybrid는 JPEG 압축 해제 때문에 암호화가 더 느리다고 해석 (4.3) | 이미지를 디코딩하지 않고 `byte[]` 그대로 암호화 |
| 이미지 RSA 결과를 다른 방식과 나란히 비교 (표 3) | 이미지마다 앞 245바이트만 암호화하므로, 이미지 크기가 아니라 개수에 비례해 시간이 늘어남 |

### 1단계: 기준선 만들기
- [x] 텍스트·이미지 코드를 `org.example.textfile`, `org.example.imagefile` 패키지로 분리
- [x] `.gitignore` 추가 (`.idea/`, `*.iml`, `out/`, `*.class`, `*.db`)
- [ ] Maven 또는 Gradle 빌드 파일을 추가해서 JDBC 의존성과 실행 방법을 고정
- [ ] DB URL, 계정, 테이블·컬럼명을 `config.properties`나 환경 변수로 분리
- [ ] 4개 Kaggle 데이터셋(FIFA, Top5, GTSRB, Chest_xray)을 MySQL·SQLite에 적재하는 코드 작성
- [ ] 측정 로직을 바꾸기 전, 현재 방식으로 실행한 결과를 CSV로 저장해서 리뉴얼 전후 비교의 기준선으로 사용

### 2단계: 측정 방식 바로잡기
- [ ] [JMH](https://github.com/openjdk/jmh)로 벤치마크를 다시 작성해서 논문의 서술과 코드를 일치시킴
- [ ] DB 조회 시간과 암·복호화 시간을 따로 측정해서 MySQL·SQLite 성능 차이의 원인을 검증
- [ ] 메모리 측정을 `MemoryMXBean` 힙 차이에서 JMH `-prof gc`의 연산당 할당량으로 변경
- [ ] 평균 외에 표준편차, 중앙값, p95/p99 출력
- [ ] 워밍업·측정·결과 출력 로직을 공통 벤치마크 템플릿으로 통합하고, 벤치마크 안에 중복으로 들어 있는 내부 클래스 제거
- [ ] `executeQuery()`에서 만든 `Statement`와 `ResultSet`을 try-with-resources로 닫기

### 3단계: 비교 조건 통일
- [ ] 이미지 RSA를 청크 단위로 바꿔 전체 데이터를 암호화
- [ ] 텍스트 AES도 RSA·Hybrid와 같은 입력을 사용하고, 문자열 구분자 통일 (SQLite Hybrid만 `|`, 나머지는 `" - "`)
- [ ] 1MB 초과 이미지 제외 조건을 모든 방식에 동일하게 적용하고, 제외된 건수 출력
- [ ] 텍스트 Hybrid에도 이미지 버전처럼 서명·무결성 검증을 추가해서 두 구현의 구조를 맞춤

### 4단계: 암호 구성 현대화
기존 방식은 그대로 두고 비교 대상으로 추가해서 논문 결과와 나란히 볼 수 있게 합니다.
- [ ] `AES/GCM/NoPadding` 추가 (암호화마다 새 IV 사용)
- [ ] RSA 패딩 `OAEPWithSHA-256AndMGF1Padding` 추가
- [ ] AES-128/256, RSA-2048/3072/4096 키 길이별 비교
- [ ] Java KeyStore 등을 이용한 키 저장·관리

### 5단계: 실험 범위 확장
- [ ] 데이터 크기 구간(1KB / 10KB / 100KB / 1MB)별 측정
- [ ] 암호문을 DB에 저장(`INSERT`)하고 다시 읽는(`SELECT`) 왕복 시간과 저장 공간 증가량 측정
- [ ] 논문 향후 연구 과제인 스트리밍·배치 암호화 적용
- [ ] PostgreSQL, MariaDB 등 DBMS 추가
- [ ] DB 내장 암호화(MySQL `AES_ENCRYPT()`·TDE, SQLCipher)와 애플리케이션 레벨 암호화 비교
- [ ] 멀티스레드 환경에서 처리량(throughput) 측정
- [ ] 실험 환경(CPU, 메모리, OS, JDK·DB 버전)과 결과 표·그래프를 README에 정리
