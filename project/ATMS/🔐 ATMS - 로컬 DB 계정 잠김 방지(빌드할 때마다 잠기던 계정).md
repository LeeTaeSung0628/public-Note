# 🔐 ATMS - 로컬 DB 계정 잠김 방지(빌드할 때마다 잠기던 계정)

#프로젝트 #트러블슈팅 #Oracle #SpringBoot #JUnit #DB #AI #ClaudeCode

---

<br>

지난 글에서는 모듈 간 호출을 웹서버 경유로 바꾸다 숨어 있던 무한 루프를 정리했다.

## ▶ [[🏛 ATMS - 모듈 간 호출 무한 루프(웹서버 경유 라우팅의 함정)]]

이번 글은 서버가 아니라 **개발자 PC**에서 생긴 문제다. 빌드를 돌리거나 앱을 재기동할 때마다 은행 개발 DB 계정이 잠겼고, 그때마다 담당 부서에 잠금 해제를 요청해야 했다. 코드 한 줄 안 고쳤는데 계정이 잠기는 이상한 상황이었다.

---

<br>

# <font color="#76923c">현상 — 빌드만 했는데 계정이 잠긴다</font>

<br>

- 개발 PC에서 `gradlew build`를 돌리거나 앱을 재기동하고 나면, 얼마 뒤 DB 계정이 **잠김(ORA-28000)** 상태가 됐다.
- 잠기면 그 계정으로는 아무것도 할 수 없고, 은행 DB 담당에게 **해제를 요청**해야 했다.
- 해제를 받고 다시 빌드하면 또 잠겼다.

>[!info] Oracle 계정 잠김
> Oracle은 로그인 실패(ORA-01017 — 아이디/비밀번호 틀림)가 일정 횟수 이상 쌓이면 계정을 잠근다(ORA-28000). 보안상 당연한 정책이지만, **사람이 로그인을 시도하지 않아도 프로그램이 대신 시도하면** 똑같이 쌓인다.

---

<br>

# <font color="#76923c">원인 — 사람 대신 로그인을 시도하는 것들</font>

<br>

로그인 실패가 어디서 쌓이는지 따라가 보니, 원인은 두 갈래였다.

**① 계정이 공용 설정 파일 한 곳에 있었다**

DB 접속 정보(주소·계정·비밀번호)가 저장소의 공용 설정 파일(`local-common.yml`) 하나에 들어 있었다. 그런데 개발자마다 **쓰는 DB 계정이 달랐다.** 결국 다른 PC에서는 **남의 계정이나 틀린 비밀번호로** 접속하게 됐다.

**② 빌드·기동이 알아서 DB에 붙었다**

```c
graph TD
	B[gradlew build]
	T[테스트 실행 - @SpringBootTest]
	S[앱 기동 - 시작 시 초기화 코드]
	D[(은행 개발 DB)]
	F[로그인 실패 ORA-01017 누적]
	L[계정 잠김 ORA-28000]

	B --> T --> D
	S --> D
	D --> F --> L
```

- `gradlew build`는 테스트를 같이 돌린다. 그중 `@SpringBootTest` 테스트 하나가 **스프링 컨텍스트를 통째로 띄우면서 실제 DB에 로그인**했다.
- 앱을 기동할 때도 시작 시 초기화 코드와 배치 모듈이 **바로 DB에 접속**했다.

즉 "빌드 한 번 = 로그인 시도 한 번 이상"이었다. 틀린 계정 정보로 빌드와 재기동을 몇 번 반복하는 것만으로 실패가 쌓여 계정이 잠긴 것이다.

>[!question] 비밀번호만 맞게 고치면 끝 아닌가?
> 일단은 그렇다. 하지만 비밀번호를 바꾸는 순간, 다른 PC에서 아직 옛 비밀번호로 빌드하는 사람이 있으면 다시 잠긴다. **"틀린 정보로도 계속 시도한다"는 구조 자체**를 막아야 했다.

---

<br>

# <font color="#76923c">해결 — 계정 분리 + 삼중 방지</font>

<br>

Claude Code와 "실패가 쌓이는 경로"를 하나씩 막는 방향으로 정리했다. 먼저 계정을 PC별로 나누고, 그다음 세 겹으로 막았다.

>[!info] 한눈에 보기
>|단계|내용|막는 것|
>|---|---|---|
>|계정 분리|각 PC의 `D:\local-db.yml`에 **본인 계정**만 (저장소·배포 파일에 없음)|남의 계정으로 접속|
>|① 테스트 제외|DB에 붙는 테스트는 `@Tag("db")`로 표시하고 **빌드 기본 제외**|빌드할 때마다 로그인|
>|② 파일 없으면 중단|계정 파일이 없거나 비어 있으면 **DB 접속 없이** 기동 중단|빈 계정으로 접속|
>|③ 실패 기록·차단|로그인 실패를 기록해 두고 **같은 계정·비밀번호로는 다시 접속 안 함**|틀린 비밀번호 반복 시도|

---

<br>

# <font color="#76923c">계정 분리 — 설정 파일 밖으로</font>

<br>

공용 설정 파일에서 계정·비밀번호 줄을 빼고, 대신 **PC마다 있는 파일**을 불러오게 했다. `optional:` 을 붙였기 때문에 파일이 없어도 설정 로딩 자체는 실패하지 않는다(그 경우는 ②에서 막는다).

```yaml
spring:
  config:
    # PC별 계정 파일 (Git 밖): D:\local-db.yml
    import: optional:file:D:/local-db.yml
  datasource:
    url: jdbc:oracle:thin:@//10.0.20.30:1521/DEVDB
    # 계정·비번은 여기 적지 않는다 → local-db.yml 이 덮어씀
    username: ""
    password: ""
    hikari:
      initialization-fail-timeout: 1   # 접속 실패 시 재시도 없이 바로 실패
```

- 각 PC의 `D:\local-db.yml`에는 `spring.datasource.username`·`password` 두 줄만 둔다.
- 서버 배포용 WAR를 만들 때는 이 로컬 설정 파일 자체를 빼도록 빌드에서 제외했다. 서버는 WAS의 데이터소스(JNDI)를 쓰기 때문에 WAR 안에는 DB 비밀번호가 한 글자도 없다.

>[!warning] YAML은 Tab 들여쓰기를 받지 않는다
> 실제로 PC에 적용하다가 `D:\local-db.yml`을 Tab으로 들여써서 `ScannerException … TAB` 오류가 났다. 다행히 DB 접속 **전 단계**에서 난 오류라 잠김과는 상관없었고, 스페이스로 다시 써서 해결했다.

---

<br>

# <font color="#76923c">① DB 테스트는 빌드 기본 제외</font>

<br>

실제 DB에 붙는 테스트에는 태그를 붙이고, 빌드할 때는 그 태그를 **기본으로 빼도록** 했다. 정말 돌려야 할 때만 `-PdbTest`를 붙인다.

```groovy
tasks.named('test') {
    // 실제 DB 에 접속하는 테스트(@Tag("db"))는 기본 제외 — 로컬 계정 잠김 방지. 돌리려면 -PdbTest
    useJUnitPlatform {
        if (!project.hasProperty('dbTest')) {
            excludeTags 'db'
        }
    }
}
```

```java
@Tag("db")   // 실제 DB 에 로그인하는 테스트 — gradlew build 기본 제외
@SpringBootTest
class AtmsWebApplicationTests {
    @Test
    void contextLoads() { }
}
```

이것만으로 **"빌드 = 로그인 시도"** 라는 연결이 끊긴다.

---

<br>

# <font color="#76923c">② ③ 앱 기동 단계의 가드 — DataSource를 감싼다</font>

<br>

남은 건 앱을 기동할 때의 접속이다. 여기서는 스프링의 `BeanPostProcessor`로 **DataSource 빈이 만들어지는 순간에 끼어들어** 두 가지를 검사하게 했다. 로컬 프로파일(`@Profile("local")`)에서만 동작하므로 서버에는 영향이 없다.

```c
graph TD
	A[DataSource 빈 생성]
	B{계정 파일에 계정·비번이 있는가}
	C{이 계정·비번으로 실패한 기록이 있는가}
	D[감싼 DataSource 로 교체 - 접속 시 실패를 지켜봄]
	E[기동 중단 - DB 접속 시도 0회]
	F[기동 중단 - 비번을 고치라는 안내]
	G{로그인 실패 ORA-01017 / 28000}
	H[실패 기록 - 해시만 저장, 이후 재접속 차단]

	A --> B
	B -->|No| E
	B -->|Yes| C
	C -->|Yes| F
	C -->|No| D --> G
	G -->|Yes| H
```

**② 계정이 없으면 접속하지 않고 멈춘다**

```java
if (isBlank(ds.getUsername()) || isBlank(ds.getPassword())) {
    throw new IllegalStateException("[DB-GUARD] 로컬 DB 계정이 없습니다. "
            + ACCOUNT_FILE + " 에 spring.datasource.username / password 를 적으세요. (DB 접속은 시도하지 않았습니다)");
}
```

**③ 실패한 조합은 다시 시도하지 않는다**

DB 주소·계정·비밀번호를 이어 붙여 **SHA-256 해시**를 만들고, 로그인에 실패하면 그 해시를 `D:\db-login-failed` 파일에 남긴다. 다음 기동 때 같은 해시가 있으면 **접속 자체를 하지 않는다.** 파일에는 해시만 남고 비밀번호는 남지 않는다.

```java
private static String fingerprint(String url, String user, String password) {
    byte[] h = MessageDigest.getInstance("SHA-256")
            .digest((url + "\n" + user + "\n" + password).getBytes(StandardCharsets.UTF_8));
    return HexFormat.of().formatHex(h);
}

// 감싼 DataSource: 로그인 오류면 기록하고, 이후 이 프로세스에서도 다시 시도하지 않는다
@Override
public Connection getConnection() throws SQLException {
    if (blocked != null) {
        throw new SQLException("[DB-GUARD] 로그인 실패 후 재접속 차단: " + blocked.getMessage(), blocked);
    }
    try {
        return super.getConnection();
    } catch (SQLException e) {
        Integer code = loginErrorCode(e);   // ORA-01017, ORA-28000 만
        if (code != null) {
            blocked = e;
            record(key, code, username);
        }
        throw e;
    }
}
```

>[!tip] 비밀번호를 고치면 자동으로 풀린다
> 해시에 비밀번호가 들어가 있으니, `D:\local-db.yml`의 비밀번호를 **고치는 순간 해시가 달라져** 자동으로 한 번 다시 시도한다. 비밀번호는 맞는데 잠김 해제만 받은 경우에만 `D:\db-login-failed` 파일을 지우면 된다. 네트워크 오류처럼 로그인과 상관없는 실패는 기록하지 않는다.

>[!bug] 감싸진 DataSource 안쪽까지 봐야 했다
> 화면 모듈은 SQL 로그를 찍기 위해 p6spy가 DataSource를 한 번 **감싸고** 있었다. 그래서 겉의 빈만 보면 커넥션 풀(Hikari)인지 알 수 없었다. `isWrapperFor` / `unwrap`으로 **안쪽의 Hikari를 꺼내서** 계정을 검사하도록 했다.

---

<br>

# <font color="#76923c">검증</font>

<br>

>[!info] 확인한 것
>|상황|결과|
>|---|---|
>|`gradlew build`|빌드 성공, DB 테스트(`contextLoads`)는 제외됨|
>|계정 파일 없음|기동 중단, **DB 접속 시도 0회**|
>|실패 기록이 있는 계정|기동 중단, 접속 시도 0회|
>|로그인 실패 흉내(ORA-01017)|**1회** 실패 후 기록·차단|
>|네트워크 오류|기록하지 않음|

예전에는 틀린 정보로 빌드·재기동을 반복할 때마다 실패가 쌓였지만, 이제는 **틀린 조합 하나당 실패가 많아야 1번**이다. 계정 잠김 임계치에 닿을 일이 없다.

---

<br>

**<font color="#76923c">결론</font>**
- 개발자가 비밀번호를 잘못 입력한 문제 X
- Oracle의 잠김 정책 문제 X
- <u>**빌드·기동이 틀린 계정 정보로도 "알아서, 계속" 로그인을 시도하는 구조 O**</u>

계정 잠김은 결국 **"실패를 몇 번까지 허용하느냐"** 의 문제였다. 사람은 몇 번 틀리면 멈추지만 프로그램은 멈추지 않는다. 그래서 프로그램에도 사람처럼 **"이미 틀린 걸 또 시도하지 않는"** 기억을 붙여 준 것이 핵심이었다. 덤으로 비밀번호가 저장소에서 빠지면서 보안도 함께 좋아졌다. (예전에 저장소에 커밋됐던 계정은 이력에 남아 있으니 비밀번호 변경을 함께 검토했다.)
