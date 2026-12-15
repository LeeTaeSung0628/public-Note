# 🏛 ATMS - PUT·DELETE가 막힌 서버에서 REST 설계

#프로젝트 #REST #HTTP #SpringBoot #API설계 #AI #ClaudeCode

---

<br>

지난 글에서는 포트 없이 프로세스와 로그만으로 재기동 성공 여부를 판단하게 만들었다.

## ▶ [[🚀 ATMS - 포트 없이 재기동 확인하기(프로세스 + 로그)]]

이번 글은 API 설계 이야기다. 개발이 한창이던 중에 **서버 정책상 HTTP PUT·DELETE를 쓸 수 없다**는 걸 알게 됐다. 이미 PUT·DELETE로 만든 API가 여러 개 있는 상태에서, 앞으로의 규칙과 기존 API를 어떻게 정리했는지 기록한다.

---

<br>

# <font color="#76923c">배경 — GET·POST만 통과한다</font>

<br>

- 은행 서버 쪽 정책으로 **PUT·DELETE 요청이 막혀 있었다.** (PATCH도 쓰지 않기로 했다)
- 담당 부서와 협의한 결론은 **"GET과 POST만 쓴다"** 였다.
- 그런데 그때까지 만든 API 중에는 수정을 PUT, 삭제를 DELETE로 만든 것이 8곳 있었다. 공지사항, 즐겨찾기, 권한관리, 코드관리 같은 관리 화면들이다.

>[!question] "Get 말고는 다들 비슷한데 왜 나누지?"
> 예전에 HTTP 메서드별 매핑을 정리하면서 이런 메모를 남긴 적이 있다 — *"Get말고는 다들 비슷한 기능같은데 나누는 이유가 무었인지?? 메서드를 명시적으로 작성할 수 있기 때문에 가독성이 높아지는 장점이 있지 않을까"*. 이번에 그 질문을 반대 방향에서 다시 만났다. **메서드로 의미를 나눌 수 없게 되면, 그 의미를 어디에 담을 것인가.**
> - 예전에 정리한 HTTP 메서드 매핑 ▶ [[HTTP Method - Mapping]]

---

<br>

# <font color="#76923c">선택지 비교</font>

<br>

Claude Code와 선택지를 놓고 하나씩 따져 봤다.

>[!info] 고려한 방법들
>|방법|예|판단|
>|---|---|---|
>|메서드 덮어쓰기 헤더|POST + `X-HTTP-Method-Override: PUT`|**제외** — 정책을 우회하는 것으로 보일 수 있다|
>|폼 숨은 필드 + 필터|`_method=PUT` + `HiddenHttpMethodFilter`|**제외** — 위와 같은 이유|
>|동사를 경로 맨 앞에|`POST /api/web/update/menu-mgt/menus/{id}`|제외 — 경로 앞부분이 바뀌면 웹서버 라우팅 규칙이 흔들린다|
>|**동사를 경로 끝에**|`POST /api/web/menu-mgt/menus/{id}/update`|**채택**|

메서드 덮어쓰기는 기술적으로는 가장 깔끔하다. 기존 API를 거의 그대로 둘 수 있으니까. 하지만 **정책이 막은 것을 헤더로 다시 여는 셈**이라, 보안 점검에서 "우회"로 지적받을 수 있다고 봤다. 정책은 지키는 게 맞다.

---

<br>

# <font color="#76923c">규칙 — 같은 경로 끝에 동사</font>

<br>

>[!info] 새 규칙
>|작업|이전|이후|
>|---|---|---|
>|조회|`GET /items`|`GET /items` (그대로)|
>|등록|`POST /items`|`POST /items` (그대로)|
>|수정|`PUT /items/{key}`|**`POST /items/{key}/update`**|
>|삭제|`DELETE /items/{key}`|**`POST /items/{key}/delete`** 또는 여러 건이면 **`POST /items/delete`** (본문에 키 목록)|

- **키는 그대로 경로에**, 본문 모양도 그대로 둔다. 바뀌는 건 메서드와 경로 끝 한 단어뿐이다.
- 여러 건을 한 번에 지우는 화면(메뉴관리 등)은 원래부터 **본문에 키 목록**을 받는 `POST …/delete`였다. 예전에 정리했듯 DELETE는 요청 본문을 쓰지 않는 게 일반적이라, 여러 건 삭제는 어차피 DELETE로 깔끔하게 표현하기 어려웠다.

```java
// 이전
@PutMapping("/api/web/menu-mgt/menus/{menuId}")
public ApiResponse<MenuMgtRow> updateMenu(@PathVariable String menuId, @RequestBody @Valid MenuMgtSave body) { … }

// 이후 — 같은 경로 끝에 /update
@PostMapping("/api/web/menu-mgt/menus/{menuId}/update")
public ApiResponse<MenuMgtRow> updateMenu(@PathVariable String menuId, @RequestBody @Valid MenuMgtSave body) { … }

@PostMapping("/api/web/menu-mgt/menus/delete")
public ApiResponse<MenuMgtDeleteResult> deleteMenus(@RequestBody @Valid MenuMgtDeleteRequest body) { … }
```

```ts
// 화면 쪽 API 함수도 같은 모양으로
update: (menuId: string, body: MenuMgtSave) =>
  api.post<MenuMgtRow>(`/menu-mgt/menus/${encodeURIComponent(menuId)}/update`, body),
remove: (menuIds: string[]) =>
  api.post<MenuMgtDeleteResult>('/menu-mgt/menus/delete', { menuIds }),
```

---

<br>

# <font color="#76923c">왜 경로 끝인가 — 웹서버 라우팅</font>

<br>

동사를 경로 **끝**에 붙인 데는 이유가 있다. 이 시스템은 앞단 웹서버가 **경로 앞부분**을 보고 요청을 어느 서버로 보낼지 정한다. `/api/web/…`은 화면 서버로, `/api/journal/…`은 저널 서버로 가는 식이다.

```c
graph TD
	A[POST /api/web/menu-mgt/menus/M01/update]
	B[웹서버 - 경로 앞부분 /api/web/ 로 대상 서버 선택]
	C[화면 서버]

	A --> B --> C
```

경로 끝에 단어를 붙이면 앞부분은 그대로라 **라우팅 규칙을 하나도 고칠 필요가 없다.** 앞에서 경로 규칙 하나 때문에 요청이 자기 자신에게 끝없이 돌아오는 일을 겪고 나서, 경로 앞부분은 함부로 건드리지 않는다는 원칙이 생겼다.
- #### 경로 규칙 하나가 만든 무한 루프 ▶ [[🏛 ATMS - 모듈 간 호출 무한 루프(웹서버 경유 라우팅의 함정)]]

---

<br>

# <font color="#76923c">사용기록은 영향이 없었다</font>

<br>

HTTP 메서드를 바꾸면 감사 로그의 "수정·삭제" 구분이 깨지지 않을까 걱정했지만, 사용기록은 HTTP 메서드가 아니라 **컨트롤러 메서드 이름**(`update…`·`delete…`)으로 종류를 정한다. 메서드 이름은 그대로라서 POST로 바꿔도 기록은 여전히 U·D로 남는다.
- #### 메서드 이름이 곧 기록 종류인 이유 ▶ [[🔐 ATMS - 사용기록 자동화(메서드 이름이 곧 감사 로그)]]

>[!tip] 의미를 HTTP 메서드 하나에만 싣지 않은 덕분
> HTTP 메서드는 정책이나 인프라 사정으로 바뀔 수 있다. 의미를 **메서드 이름과 경로 끝 동사**에도 함께 담아 두었기 때문에, 전송 방식이 바뀌어도 코드의 의미와 감사 기록은 흔들리지 않았다.

---

<br>

# <font color="#76923c">기존 8곳은 — 한 번에 바꾸지 않는다</font>

<br>

이미 만든 PUT·DELETE API 8곳을 한꺼번에 바꾸는 방법도 있었다. 하지만 폐쇄망이라 **바뀐 파일을 하나하나 반입**해야 했고, 화면을 개발 중인 다른 사람의 작업과 겹칠 위험도 있었다. 그래서 이렇게 정했다.

- 새로 만드는 API는 처음부터 GET·POST만 쓴다. `@PutMapping`·`@DeleteMapping`·`@PatchMapping`, 화면의 `http.put`·`http.delete`는 쓰지 않는다.
- 기존 8곳은 **목록으로 기록해 두고, 그 화면을 다음에 손댈 때 바꾼다.** 발견하면 바로 알린다.
- 바꿀 때는 **컨트롤러 + API 계약 문서 + 화면 API 함수**를 한 번에 같이 바꾼다. 셋 중 하나만 바뀌면 화면이 404를 받는다.
- 첫 번째로 바꾼 곳은 메뉴관리의 수정 API였다.

>[!warning] 한 번에 다 바꾸지 않은 대가
> 당분간은 PUT·DELETE를 쓰는 옛 API가 남아 있다. 서버 정책상 운영 서버에서는 막힐 수 있으므로, 8곳의 경로를 **개발 규칙 문서에 목록으로** 남겨 두고 그 화면을 손댈 때 빠뜨리지 않고 전환하게 했다.

---

<br>

**<font color="#76923c">결론</font>**
- 메서드 덮어쓰기 헤더로 정책을 우회한다 X
- 경로 앞부분을 바꿔 라우팅까지 손본다 X
- <u>**GET·POST만 + 같은 경로 끝에 동사(/update·/delete) + 기존 API는 손댈 때 함께 전환 O**</u>

예전에 "왜 메서드를 나누지?"라고 적었던 질문에, 이번에는 이렇게 답할 수 있게 됐다. HTTP 메서드는 의미를 드러내는 좋은 도구지만 **유일한 도구일 필요는 없다.** 이름과 경로에 의미를 함께 담아 두면, 메서드를 쓸 수 없는 환경에서도 API는 여전히 읽기 쉽고, 감사 기록도 정확하게 남는다.
