# 🏧 ATMS - 사용기록 자동화(메서드 이름이 곧 감사 로그)

#프로젝트 #SpringBoot #AOP #MyBatis #감사로그 #테스트 #AI #ClaudeCode

---

<br>

지난 글에서는 HTTPS 없이 화면과 서버 사이의 비밀번호를 보호했다.

## ▶ [[🏧 ATMS - HTTPS 없이 비밀번호 보호하기(AES-GCM + RSA-OAEP)]]

이번 글은 **"누가, 언제, 어느 화면에서, 무엇을 조회·등록·수정·삭제했는가"** 를 남기는 사용기록(감사 로그) 이야기다. 은행 시스템이라 모든 화면의 조회·변경 이력이 남아야 했는데, 화면이 수십 개라 화면마다 기록 코드를 넣는 방식은 처음부터 후보에서 뺐다.

---

<br>

# <font color="#76923c">요구사항 — 모든 화면, 빠짐없이, 업무는 방해하지 않게</font>

<br>

- **모든 화면**의 조회(R)·등록(C)·수정(U)·삭제(D)·엑셀(E)을 남긴다.
- 사용자·사무소·권한·IP·메뉴·URI·요청 파라미터, 그리고 **실제로 실행된 SQL**까지 남긴다.
- 성공뿐 아니라 **실패(권한 없음 포함)** 도 남긴다.
- 기록이 실패해도 **업무 응답은 정상**이어야 한다.
- 화면을 만드는 개발자는 **기록 코드를 한 줄도 쓰지 않는다.**

마지막 조건이 핵심이었다. 사람이 매번 넣어야 하는 코드는 언젠가 빠진다.

---

<br>

# <font color="#76923c">예전에도 AOP로 공통화한 적이 있다</font>

<br>

예전 프로젝트에서 페이지마다 JS로 하드코딩돼 있던 유입 통계를 **Spring AOP로 공통화**한 적이 있다. 그때 배운 것이 "관심사를 Aspect로 분리하면 핵심 로직을 건드리지 않고 공통 기능을 붙일 수 있다"였다.

- #### 통계 로직을 AOP로 공통화한 경험 ▶ [[👩‍👧‍👦 marketing Analytics 공통모듈 제작기]]
- #### AOP 용어(pointcut·advice·weaving) 정리 ▶ [[Spring AOP]]

그때는 컴파일 시점에 고정되는 `@Pointcut` 표현식과, 런타임 조건으로 대상을 고르는 **동적 포인트컷(Advisor + `DefaultAdvisorAutoProxyCreator`)** 을 비교해 동적 방식을 골랐다. 이번에는 반대로 **정적인 이름 규칙 하나**로 대상을 고르는 단순한 포인트컷을 택했다. 대상 조건이 "컨트롤러 메서드 이름이 무엇으로 시작하는가" 하나뿐이라 동적으로 바뀔 일이 없었고, 그 대신 **규칙을 어기는 코드를 빌드가 막도록** 했다(아래 "가장 중요한 장치").

---

<br>

# <font color="#76923c">설계 — 메서드 이름이 곧 정책</font>

<br>

컨트롤러의 API 메서드 이름을 접두어로 통일했다. 이름만 보면 무슨 작업인지 알 수 있고, 그 이름이 곧 기록 종류가 된다.

>[!info] 메서드 이름 → 기록 종류
>|메서드 이름|기록|예|
>|---|---|---|
>|`select…`|R 조회|`selectList`, `selectDetail`|
>|`insert…`|C 등록|`insertNotice`|
>|`update…`|U 수정|`updateMenu`, `updateBatch`|
>|`delete…`|D 삭제|`deleteCodes`|
>|`excel…`|E 엑셀|`excelList`|
>|`@ExcludeCrudLog("이유")`|기록 안 함|화면이 자동으로 부르는 콤보·메뉴 조회|

```java
// 대상 = 컨트롤러의 public 메서드 중 이름이 select·insert·update·delete·excel 로 시작하는 것
@Around("(execution(public * com.example.web..*Controller.select*(..))"
        + " || execution(public * com.example.web..*Controller.insert*(..))"
        + " || execution(public * com.example.web..*Controller.update*(..))"
        + " || execution(public * com.example.web..*Controller.delete*(..))"
        + " || execution(public * com.example.web..*Controller.excel*(..)))"
        + " && !@annotation(com.example.web.common.uselog.ExcludeCrudLog)"
        + " && !@within(com.example.web.common.uselog.ExcludeCrudLog)")
public Object around(ProceedingJoinPoint jp) throws Throwable { … }
```

---

<br>

# <font color="#76923c">흐름 — 맨 바깥에서 감싼다</font>

<br>

```c
graph TD
	A[요청]
	B{로그인 사용자가 있는가}
	C[인자 JSON 미리 떠 둠 - 비밀번호류 키는 *** 로]
	D[SQL 모으기 시작]
	E[컨트롤러 실행 - 권한 검사 포함]
	F[성공 Y / 예외면 N + 오류코드, 예외는 그대로 다시 던짐]
	G[SQL 모으기 끝]
	H[별도 트랜잭션으로 기록 INSERT - 실패해도 업무 응답은 그대로]

	A --> B
	B -->|No| E
	B -->|Yes| C --> D --> E --> F --> G --> H
```

- Aspect의 순서를 **가장 바깥**(`HIGHEST_PRECEDENCE`)으로 두었다. 그래서 컨트롤러 안의 권한 검사에서 403이 나도 **실패 기록**으로 남는다.
- 인자는 컨트롤러가 값을 바꾸기 전에 **미리** JSON으로 떠 둔다. `password`·`token` 같은 키는 값을 `***`로 지운다. 앞 글에서 암호화한 비밀번호가 기록에 평문으로 남으면 안 되기 때문이다.
- 입력값 검사(`@Valid`)에서 실패한 요청은 컨트롤러에 들어오기 전이라 기록되지 않는다. 이 점은 문서에 그대로 적어 두었다.

---

<br>

# <font color="#76923c">실행된 SQL까지 남기기 — MyBatis 플러그인</font>

<br>

"무엇을 조회했는가"를 정확히 남기려면 파라미터만으로는 부족했다. 그래서 **실제로 실행된 SQL을 값까지 끼워 넣은 형태**로 남겼다. MyBatis의 `Executor`를 가로채는 플러그인을 만들고, 컨트롤러가 실행되는 동안에만 SQL을 모은다.

```java
@Intercepts({
    @Signature(type = Executor.class, method = "update", args = {MappedStatement.class, Object.class}),
    @Signature(type = Executor.class, method = "query",
               args = {MappedStatement.class, Object.class, RowBounds.class, ResultHandler.class})
})
public class ExecutedSqlCapture implements Interceptor {
    @Override
    public Object intercept(Invocation inv) throws Throwable {
        Object ret = inv.proceed();                 // 먼저 실행 — 감사 컬럼까지 채워진 값을 읽기 위해
        if (CrudLogContext.active() != null) {      // 사용기록 대상 요청일 때만
            MappedStatement ms = (MappedStatement) inv.getArgs()[0];
            if (!ms.getId().startsWith(SKIP_PREFIX)) {   // 권한 검사·사용자 조회 같은 공통 SQL 은 뺌
                CrudLogContext.add(render(ms.getConfiguration(), ms.getBoundSql(inv.getArgs()[1]), inv.getArgs()[1]));
            }
        }
        return ret;
    }
}
```

- `?` 자리를 MyBatis가 값을 찾는 순서 그대로 따라가며 **실제 값으로 바꿔** 사람이 읽을 수 있는 SQL로 만든다.
- SQL을 **실행한 뒤에** 읽는 이유는, INSERT·UPDATE 때 인터셉터가 자동으로 채우는 감사 컬럼(등록자·등록일시)까지 기록에 보이게 하려는 것이다.
- 잡기에 실패해도 경고 로그만 남기고 업무 SQL은 그대로 진행된다.

---

<br>

# <font color="#76923c">기록이 업무를 막지 않게 — 트랜잭션 분리</font>

<br>

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void write(CrudLogEntry e) {
    if (e.getHistId() == null) e.setHistId(ids.next());
    mapper.insert(e);
}
```

>[!question] 왜 REQUIRES_NEW 인가?
> 업무가 실패해서 롤백될 때 기록까지 같이 롤백되면 **"실패한 시도"가 사라진다.** 감사 로그에서 가장 중요한 게 실패 기록인데 말이다. 그래서 기록은 **별도 트랜잭션**으로 저장하고, 반대로 기록 저장이 실패하면 그 예외를 삼켜 업무 응답에는 영향을 주지 않게 했다.

이력번호는 `시각(14자리) + 서버번호(1자리) + 초당 일련번호(4자리)`로 만들었다. 서버가 여러 대여도 겹치지 않는다.

---

<br>

# <font color="#76923c">가장 중요한 장치 — 이름을 어기면 빌드가 깨진다</font>

<br>

"이름이 곧 정책"에는 치명적인 약점이 하나 있다. 누군가 메서드 이름을 `getList`처럼 지으면 **에러도 없이 조용히 기록이 빠진다.** 감사 로그가 빠졌다는 사실은 보통 사고가 난 뒤에야 알게 된다.

그래서 이 약점을 **테스트로 막았다.** 모든 `@RestController`의 API 메서드를 훑어서, 접두어가 아니고 `@ExcludeCrudLog`도 없는 메서드가 하나라도 있으면 빌드를 실패시킨다.

```java
@Test
void 컨트롤러_API_메서드는_접두어_또는_제외표시() throws Exception {
    ClassPathScanningCandidateComponentProvider scanner = new ClassPathScanningCandidateComponentProvider(false);
    scanner.addIncludeFilter(new AnnotationTypeFilter(RestController.class));
    List<String> bad = new ArrayList<>();
    for (BeanDefinition bd : scanner.findCandidateComponents("com.example.web")) {
        Class<?> c = Class.forName(bd.getBeanClassName());
        boolean classExcluded = c.isAnnotationPresent(ExcludeCrudLog.class);
        for (Method m : c.getDeclaredMethods()) {
            if (!Modifier.isPublic(m.getModifiers()) || !AnnotatedElementUtils.hasAnnotation(m, RequestMapping.class)) continue;
            if (classExcluded || m.isAnnotationPresent(ExcludeCrudLog.class)) continue;
            if (CrudLogRules.cudTypeOf(m.getName()) == null) bad.add(c.getSimpleName() + "." + m.getName());
        }
    }
    assertThat(bad).as("이름을 select·insert·update·delete·excel 로 시작하게 하거나 @ExcludeCrudLog 를 붙이세요").isEmpty();
}
```

>[!tip] 규칙은 사람이 아니라 빌드가 지키게
> 이 테스트 덕분에 새 화면을 만드는 사람은 규칙을 외울 필요가 없다. 이름을 잘못 지으면 빌드가 실패하고, 실패 메시지가 고칠 방법을 알려 준다. 기록하지 않을 API는 `@ExcludeCrudLog("이유")`에 **이유를 반드시 적게** 해서, 나중에 보는 사람도 왜 빠졌는지 알 수 있게 했다.

---

<br>

# <font color="#76923c">조회 화면은 읽기만</font>

<br>

기록을 보는 사용기록조회 화면은 **읽기 전용**이다.

- 기간은 필수, 최대 31일, 서버 페이징.
- 관리자는 전체, 그 밖의 사용자는 **자기 권한 사무소의 기록만** 본다.
- 행을 두 번 누르면 파라미터와 **실행된 SQL**이 상세 팝업에 나온다([복사] 버튼).
- 이 화면의 조회 API도 이름이 `select…`라서, **사용기록을 본 기록도 다시 사용기록에 남는다.**

---

<br>

**<font color="#76923c">결론</font>**
- 화면마다 기록 코드를 넣는다 X
- 어노테이션을 붙이는 걸 사람이 기억한다 X
- <u>**메서드 이름 = 정책 + AOP 자동 기록 + 이름을 어기면 빌드 실패 O**</u>

예전에 AOP로 통계를 공통화할 때는 "공통 기능을 붙이는 법"을 배웠다면, 이번에는 **"공통 기능이 빠지지 않게 지키는 법"** 을 배웠다. 자동화는 만드는 것보다 **조용히 빠지는 경우를 막는 것**이 더 중요했다. 그 역할을 사람의 기억이 아니라 빌드에 맡긴 것이 이번 설계의 핵심이다.

---

<br>

다음에는 WAS 담당에게 포트를 받지 못한 상황에서 **프로세스와 로그만으로 재기동 성공 여부를 판단**하게 만든 이야기를 정리해보겠다.
