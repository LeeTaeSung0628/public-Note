# 🏛 ATMS - 모듈 간 호출 무한 루프(웹서버 경유 라우팅의 함정)

#프로젝트 #인프라 #WebtoB #라우팅 #무한루프 #트러블슈팅 #AI #ClaudeCode

---

<br>

지난 글에서는 폐쇄망에서 Gitea + Jenkins로 CI/CD를 다시 구성했다.

## ▶ [[🚀 ATMS - 폐쇄망 CICD 구성기(Gitea + Jenkins, 명령 고정 배포 키)]]

이번 글은 배포가 아니라 **요청이 서버 사이를 어떻게 흘러가는지**에 대한 이야기다. 모듈끼리 서로를 부르는 방식을 바꾸다가, 요청 하나가 **자기 자신에게 끝없이 되돌아오는 구조**가 숨어 있다는 걸 발견했다. 다행히 배포 전에 설계 단계에서 잡았는데, 요청 흐름을 그림으로 그려 보는 것만으로 찾아낼 수 있었던 문제라 흐름 그림 중심으로 정리해 둔다.

---

<br>

# <font color="#76923c">배경 — 모듈 간 호출을 웹서버 경유로 바꾸다</font>

<br>

ATMS 백엔드는 모듈 6개가 각자 서버(JVM)로 떠 있고, 몇몇 모듈은 서로를 HTTP로 부른다. 처음에는 **각 서버의 포트로 직접** 불렀다.

```c
graph TD
	W[web 서버 :8080]
	J[journal 서버 :8081]
	F[file 서버 :8083]
	I[if-internal 서버 :8084]

	W -->|http://10.0.20.15:8083/...| F
	F -->|http://10.0.20.15:8080/...| W
	J -->|http://10.0.20.15:8084/...| I
```

그런데 이 방식은 서버 주소나 포트가 바뀔 때마다 모든 모듈의 설정을 같이 고쳐야 했다. 마침 앞단의 웹서버(WebtoB)가 이미 **경로를 보고 어느 서버로 보낼지 고르는 규칙**을 갖고 있었기 때문에, 모듈 간 호출도 **웹서버를 거치게** 바꿨다.

```c
graph TD
	W[web 서버]
	WS[웹서버 WebtoB - 경로로 대상 서버 선택]
	J[journal 서버]
	F[file 서버]
	I[if-internal 서버]

	W -->|/api/file/...| WS
	J -->|/api/if/internal/...| WS
	WS -->|/api/file/| F
	WS -->|/api/if/internal/| I
```

이제 모듈은 **목적지 서버를 몰라도 된다.** 경로만 맞게 보내면 웹서버가 알아서 맞는 서버로 전달한다. 서버 주소가 바뀌어도 웹서버 설정 한 곳만 고치면 된다.

>[!info] 웹서버의 경로 규칙 (구체적인 경로가 위)
>|요청 경로|보내는 서버|
>|---|---|
>|`/api/agent/`, `/api/journal/`|journal 서버|
>|`/api/file/`|file 서버|
>|`/api/if/internal/`, `/api/if/external/`|if-internal / if-external 서버|
>|`/api/` (나머지)|web 서버|
>|`/atms/`, `/atmr/` (옛 에이전트 경로)|**web 서버**|

마지막 줄을 기억해 두자. 문제는 여기서 시작된다.

---

<br>

# <font color="#76923c">옛 경로와 중계 — 에이전트는 주소를 못 바꾼다</font>

<br>

ATM 기기에 설치된 에이전트(펌웨어)는 오래전 주소 체계 그대로 `/atms/agent/open.do` 같은 **옛 `.do` 경로**로 요청을 보낸다. 펌웨어는 쉽게 고칠 수 없어서, 이 옛 경로를 받아 주는 장치가 필요했다.

그 역할을 하던 것이 web 서버의 **중계 컨트롤러**다. 옛 경로로 들어온 요청을 실제 처리 로직이 있는 journal 서버로 그대로 넘겨 준다.

```c
graph TD
	A[ATM 에이전트 /atms/agent/open.do]
	W[web 서버 - 중계 컨트롤러]
	J[journal 서버 - 실제 처리]

	A --> W -->|같은 경로 그대로 전달| J
```

포트 직접 호출 시절에는 아무 문제가 없었다. 중계가 journal 서버의 포트로 **직접** 보냈으니까.

---

<br>

# <font color="#76923c">루프가 생기는 흐름</font>

<br>

모듈 간 호출을 웹서버 경유로 바꾸면 중계의 목적지도 웹서버가 된다. 이때 중계가 **옛 경로를 그대로** 넘기면 어떻게 될까. 흐름을 한 단계씩 따라가 보면 이렇다.

```c
graph TD
	A[ATM 에이전트 /atms/agent/open.do]
	W[web 서버 - 중계 컨트롤러]
	WS[웹서버 - /atms/ 는 web 서버로]

	A --> W
	W -->|1. journal 로 보내려고 웹서버에 /atms/agent/open.do 전달| WS
	WS -->|2. 규칙상 /atms/ 는 web 서버| W
	W -->|3. 다시 중계 - 같은 경로를 웹서버로| WS
```

1. 중계는 journal로 보낼 생각으로 **웹서버**에 `/atms/agent/open.do`를 보낸다.
2. 웹서버는 규칙대로 `/atms/`를 **web 서버**로 보낸다.
3. web 서버는 다시 그 요청을 중계로 받아 웹서버로 보낸다. 이후 2와 3이 반복된다.

요청이 journal 서버에는 **한 번도 닿지 못하고**, web 서버 ↔ 웹서버 사이를 계속 돈다.

>[!tip] 설계 단계에서 잡은 방법
> 호출 방식을 바꾸는 설계를 하면서, Claude Code와 함께 **모듈 간 호출 하나하나를 "출발 경로 → 웹서버 규칙 → 도착 서버"로 표에 적어 봤다.** 대부분은 도착 서버가 목적지와 같았는데, 중계가 보내는 옛 경로만 **도착 서버가 출발 서버 자신**이었다. 출발과 도착이 같은 줄이 곧 루프였다.

>[!warning] 그대로 배포했다면 보였을 증상
> 운영 매뉴얼에는 예상 증상을 미리 적어 두었다.
> - 에이전트의 옛 `.do` 요청이 **응답 없이 시간 초과**
> - 웹서버 접근 로그에 **같은 `/atms/…` 요청이 끝없이 반복**
> - 요청 하나가 돌 때마다 web 서버의 스레드를 하나씩 더 붙잡아서, 결국 **web 서버 전체가 느려지거나 멈출 수 있음**
>
> 에러가 바로 터지는 게 아니라 "느려지다 멈추는" 형태라, 실제로 겪었다면 원인을 찾기까지 꽤 걸렸을 것이다.

---

<br>

# <font color="#76923c">해결 1 — 모듈 간 호출은 /api/ 새 경로만</font>

<br>

근본 원인은 **옛 경로(`/atms/`, `/atmr/`)가 웹서버 규칙상 web 서버로 간다**는 점이었다. 그래서 같은 처리를 `/api/...` 새 경로로도 받게 하고, **모듈끼리 부를 때는 새 경로만** 쓰기로 했다. 옛 경로는 에이전트 호환용으로만 남긴다.

>[!info] 옛 경로 → 새 경로
>|처리|옛 경로 (에이전트 호환용)|새 경로 (모듈 간 호출용)|도착 서버|
>|---|---|---|---|
>|에이전트 개시|`/atms/agent/open.do`|`/api/agent/legacy/open`|journal|
>|에이전트 종료|`/atms/agent/exit.do`|`/api/agent/legacy/exit`|journal|
>|저널 모드 변경|`/atms/remote-exec/put.jnl.mode.do`|`/api/agent/legacy/put-jnl-mode`|journal|
>|원격 전문 송신|`/atmf/snd.msg.do`|`/api/file/remote/snd-msg`|file|
>|원격 응답 수신|`/atms/remote-exec/put.msg.resp.do`|`/api/remote-exec/put-msg-resp`|web|

새 경로는 모두 웹서버 규칙상 **목적지 서버로 바로** 간다. 출발 서버로 돌아오는 경로가 하나도 없다.

---

<br>

# <font color="#76923c">해결 2 — 중계는 표로 바꾸고, 표에 없으면 404</font>

<br>

중계 컨트롤러도 바꿨다. 받은 옛 경로를 그대로 넘기지 않고, **변환 표로 새 경로를 찾아** 넘긴다. 핵심은 마지막 줄이다 — **표에 없는 경로는 아예 전달하지 않고 404로 끊는다.** 모르는 경로를 그대로 보내면 언제든 다시 루프가 될 수 있기 때문이다.

```java
/** 옛 경로의 마지막 부분 → journal 서버의 새 경로 */
private static final Map<String, String> JOURNAL_PATHS = Map.of(
        "open.do", "/api/agent/legacy/open",
        "exit.do", "/api/agent/legacy/exit",
        "put.jnl.mode.do", "/api/agent/legacy/put-jnl-mode",
        "put.jnl.data.do", "/api/agent/legacy/put-jnl-data");

/** 옛 경로 → 새 경로. 모르는 경로는 null (→ 404, 루프 방지) */
static String toJournalPath(String legacyPath) {
    if (legacyPath == null) return null;
    if (!(legacyPath.startsWith("/atms/agent/") || legacyPath.startsWith("/atmr/agent/")
            || legacyPath.startsWith("/atms/remote-exec/"))) {
        return null;
    }
    String last = legacyPath.substring(legacyPath.lastIndexOf('/') + 1);
    return JOURNAL_PATHS.get(last);
}
```

이 변환이 루프 방지의 핵심이라 테스트로도 못 박아 두었다.

```java
@Test
void unknownPathsAreNotForwarded() {
    // 표에 없는 경로를 그대로 보내면 웹서버가 다시 web 서버로 돌려보내 루프가 된다
    assertThat(LegacyAgentGatewayController.toJournalPath("/atmr/agent/ping.do")).isNull();
    assertThat(LegacyAgentGatewayController.toJournalPath("/api/agent/legacy/open")).isNull();
}
```

바뀐 흐름은 이렇다.

```c
graph TD
	A[ATM 에이전트 /atms/agent/open.do]
	W[web 서버 - 중계 컨트롤러]
	T{변환 표에 있는가}
	WS[웹서버 - /api/agent/ 는 journal 로]
	J[journal 서버 - 처리]
	N[404 - 전달하지 않음]

	A --> W --> T
	T -->|Yes - /api/agent/legacy/open| WS --> J
	T -->|No| N
```

---

<br>

# <font color="#76923c">후속 — 이번엔 루프 대신 404</font>

<br>

얼마 뒤 web 서버에 올라가는 앱이 **새로 만든 공통 앱**으로 바뀌었다. 화면 API만 가진 가벼운 앱이라, 예전 web 앱에 있던 **중계 컨트롤러가 없었다.** 그러자 웹서버를 거쳐 들어온 옛 에이전트 경로가 이번에는 404가 났다.

```c
graph TD
	A[옛 경로 /atms/agent/open.do]
	WS[웹서버 - /atms/ 는 web 서버로]
	W[web 서버 - 새 공통 앱, 중계 없음]
	E[404]

	A --> WS --> W --> E
```

루프는 사라졌지만, 이번엔 **받아 줄 곳이 없어진** 것이다. 옛 경로를 실제로 처리하는 곳은 journal 서버뿐이었으니, 해결은 웹서버 규칙 두 줄이었다.

>[!info] 웹서버 규칙 변경
>|요청 경로|변경 전|변경 후|
>|---|---|---|
>|`/atms/`|web 서버|**journal 서버**|
>|`/atmr/`|web 서버|**journal 서버**|

이제 옛 경로는 웹서버에서 **처리하는 서버로 바로** 간다. 중계를 한 번 더 거칠 일이 없으니, 앞에서 본 루프가 생길 구조 자체가 사라졌다. (ATM 에이전트의 본래 진입 경로는 웹서버를 거치지 않고 내부 L4에서 journal 서버로 직접 들어오기 때문에, 이 변경의 영향을 받지 않았다.)

---

<br>

**<font color="#76923c">결론</font>**
- 모듈 간 호출을 웹서버 경유로 바꾸는 것 자체의 문제 X
- 중계 컨트롤러 코드의 버그 X
- <u>**경로 기반 라우팅에서 "출발 서버로 되돌아오는 경로"가 남아 있었던 것 O**</u>

경로로 목적지를 고르는 라우팅은 편하지만, **어떤 경로가 어디로 가는지 전체 표로 보지 않으면** 자기 자신에게 돌아오는 길이 숨어 있을 수 있다. 이번에는 모듈 간 호출을 하나씩 "출발 → 규칙 → 도착"으로 적어 본 것만으로 배포 전에 루프를 찾았다. 그리고 루프를 막는 마지막 안전장치는 **"모르는 경로는 보내지 않는다"** 는 단순한 규칙이었다.

---

<br>

다음에는 개발 PC에서 빌드할 때마다 은행 DB 계정이 잠기던 문제를 어떻게 막았는지 정리해보겠다.
