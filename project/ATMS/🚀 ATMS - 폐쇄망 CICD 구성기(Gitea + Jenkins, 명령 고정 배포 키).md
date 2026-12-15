# 🚀 ATMS - 폐쇄망 CICD 구성기(Gitea + Jenkins, 명령 고정 배포 키)

#프로젝트 #인프라 #CICD #Jenkins #Gitea #Podman #폐쇄망 #AI #ClaudeCode

---

<br>

지난 글에서는 6개 모듈을 은행 WAS(JEUS) 위에 어떻게 올릴지, 매니지드 서버 6개로 구성을 정리했다.

## ▶ [[🏛 ATMS - JEUS 매니지드 서버 6개 구성기(게이트웨이를 걷어낸 이유)]]

서버 구성이 정해지자 다음 문제가 남았다 — **"이걸 매번 누가, 어떻게 배포하지?"** 업체 개발 서버에서는 GitLab + Jenkins로 CI/CD를 이미 한 번 만들었지만, 은행 개발 서버에서는 그 구성을 거의 그대로 쓸 수 없었다.

---

<br>

# <font color="#76923c">배경 — 인터넷이 없는 서버에서 CI/CD 다시 짜기</font>

<br>

>[!info] 업체 개발 서버 vs 은행 개발 서버
>|구분|업체 개발 서버 (이전 구성)|은행 개발 서버 (이번 구성)|
>|---|---|---|
>|소스 저장소|GitLab|**Gitea** (컨테이너 하나, SQLite)|
>|빌드|서버에서 `docker compose build`|**Jenkins 컨테이너 안에서 오프라인 빌드**|
>|네트워크|인터넷 가능|**폐쇄망** — 레지스트리·Maven·npm 접근 불가|
>|권한|root 사용 가능|**root 없음** — 일반 계정 + rootless Podman|
>|배포 대상|같은 서버의 컨테이너|WAS 서버(JEUS) + 별도 웹서버(WebtoB)|
>|서버 접속|자유로움|접근통제 솔루션 경유 — 금지 명령을 치면 세션이 잠긴다|

제약을 정리하면 이렇다.

1. **설치 시점에 아무것도 내려받을 수 없다.** Jenkins 플러그인, Gradle 배포판, npm 패키지까지 전부 인터넷 PC에서 미리 만들어 반입해야 한다.
2. **root 없이 돌아가야 한다.** Docker 데몬은 쓸 수 없어서 Gitea·Jenkins 모두 rootless Podman으로 띄웠다.
3. **서버 간 배포도 최소 권한이어야 한다.** Jenkins가 다른 서버에 SSH로 들어가 배포하는 순간, 그 키가 곧 "서버 열쇠"가 되기 때문이다.

>[!tip] 이번에도 Claude Code와 함께 설계했다
> 서버에서 직접 타이핑해야 하는 환경이라, 명령 한 줄을 잘못 쳐도 세션이 잠길 수 있었다. 그래서 **"어떤 명령을 칠지"보다 "결과를 어떻게 확인할지"를 먼저** Claude Code와 정하고, 결과 화면을 공유하며 한 단계씩 진행했다.

---

<br>

# <font color="#76923c">전체 그림</font>

<br>

```c
graph TD
	A[개발 PC git push]
	B[Gitea - 소스 저장소]
	C[Jenkins - 웹훅으로 빌드 시작]
	D[오프라인 빌드 - npm 캐시 / Gradle 캐시]
	E[산출물 + sha256 보관]
	F[SSH - 명령이 고정된 배포 키]
	G[대상 서버 배포 스크립트 - 검증 / 교체 / 확인]
	H[실패하면 자동 되돌림]

	A --> B --> C --> D --> E --> F --> G
	G -->|확인 실패| H
```

- 저장소는 하나지만 `Frontend/`와 `Backend/`가 나뉘어 있어서, **Jenkins 잡도 화면용·백엔드용 두 개**로 나눴다.
- 화면은 웹서버의 정적 파일 폴더로, 백엔드는 WAS 서버의 WAR 폴더로 배포된다.
- 두 경우 모두 Jenkins는 **배포 스크립트를 "호출"만** 한다. 실제 교체·확인·되돌림은 대상 서버의 스크립트가 맡는다.

---

<br>

# <font color="#76923c">1. Gitea와 Jenkins가 서로를 못 찾는다</font>

<br>

Gitea와 Jenkins를 각자 컨테이너로 띄우고 웹훅을 걸었는데, Gitea에서 Jenkins로 요청 자체가 가지 않았다.

```bash
podman exec atms-gitea curl -sS -m 5 -o /dev/null http://10.0.20.15:8090/login
curl: (7) Failed to connect ... Could not connect to server
```

서버에서 직접 `127.0.0.1:8090`을 부르면 200이 나오는데, 컨테이너 안에서 **서버 IP**로 부르면 연결이 거부됐다.

>[!bug] 원인 — rootless Podman의 기본 네트워크(pasta)
> rootless Podman의 기본 네트워크 모드에서는 컨테이너가 서버 IP를 **자기 자신의 주소**로 갖는다. 그래서 컨테이너 안에서 서버 IP로 요청하면 바깥 서버가 아니라 컨테이너 자기 자신에게 가고, 거기엔 Jenkins가 없으니 연결이 거부된 것이다.

해결은 두 컨테이너를 **같은 사용자 정의 네트워크**에 넣고, IP 대신 **컨테이너 이름**으로 부르는 것이었다.

```bash
podman network exists atms-net || podman network create atms-net
podman network inspect atms-net --format '{{.DNSEnabled}}'   # true 여야 이름으로 찾을 수 있다
podman run -d --name atms-jenkins --network atms-net -p 8090:8080 ...
podman exec atms-gitea curl -s -o /dev/null -w "%{http_code}\n" http://atms-jenkins:8080/login   # 200
```

이렇게 하면 서버 IP가 바뀌어도 컨테이너끼리의 연결에는 영향이 없다. 이후 규칙도 하나 정했다 — **컨테이너끼리는 절대 서버 IP로 부르지 않는다.**

---

<br>

# <font color="#76923c">2. 웹훅 — GET이면 414, 저장소 주소가 다르면 무시</font>

<br>

Jenkins 잡은 주기적으로 저장소를 확인(폴링)하지 않고, **push가 올 때만** 새 커밋을 확인하게 했다. Jenkins git 플러그인의 `notifyCommit` 주소를 Gitea 웹훅으로 부르는 방식이다.

```groovy
// 일정 없는 pollSCM = 웹훅(notifyCommit)이 올 때만 새 커밋 확인
triggers { pollSCM('') }

// 저장소는 하나 — 백엔드 잡은 Backend/ 아래가 바뀐 push 에만 빌드
checkout([$class: 'GitSCM',
  branches: [[name: "*/main"]],
  userRemoteConfigs: [[url: env.GITEA_REPO, credentialsId: 'gitea-jenkins-bot']],
  extensions: [[$class: 'PathRestriction', includedRegions: 'Backend/.*', excludedRegions: '']]])
```

여기서 두 번 막혔다.

>[!failure] 막힌 지점 1 — 웹훅이 414 URI Too Long
> 웹훅의 HTTP 메서드를 GET으로 두었더니, Gitea가 **push 내용 전체를 URL 뒤에 붙여** 보내면서 Jenkins(Jetty)가 `414 URI Too Long`을 돌려줬다. 메서드를 **POST**(`application/json`)로 바꾸자 바로 200이 나왔다.

>[!failure] 막힌 지점 2 — 200인데 빌드가 안 돈다
> 응답은 200인데 본문이 `No git jobs using repository: …`였다. `notifyCommit?url=` 에 넣은 저장소 주소가 Jenkinsfile의 저장소 주소와 **글자 하나까지 같아야** 잡을 찾는다. 컨테이너 이름 기준 주소(`http://atms-gitea:3000/…`)로 양쪽을 맞추고, 잡을 한 번 수동으로 실행해 저장소를 등록하자 해결됐다.

---

<br>

# <font color="#76923c">3. 오프라인 빌드 — 캐시가 없으면 아무것도 못 한다</font>

<br>

폐쇄망에서 빌드가 되려면 **필요한 모든 것을 미리 캐시로 들고 와야** 한다.

>[!info] 반입해서 마운트한 캐시
>|빌드|캐시|빌드 명령|
>|---|---|---|
>|화면 (React + Vite)|인터넷 PC에서 만든 **npm 캐시 폴더**|`npm ci --offline --cache /cache/npm`|
>|백엔드 (Gradle)|**Gradle 캐시**(배포판 + 라이브러리)|`./gradlew bootWar -Pjeus --offline`|

처음 백엔드 자동 빌드는 Gradle이 배포판을 인터넷에서 받으려다 `UnknownHostException`으로 실패했다. 컨테이너에 캐시 경로가 지정되지 않았던 것이다. 그래서 Jenkinsfile에 캐시 위치를 고정하고, **gradlew를 부르기 전에 캐시부터 확인**해 원인을 먼저 알려 주게 했다.

```bash
# 캐시가 없으면 gradlew 가 인터넷에서 배포판을 받으려다 실패한다 → 원인을 먼저 알려 줌
ls -d "${GRADLE_USER_HOME}"/wrapper/dists/gradle-8.14.4-bin >/dev/null 2>&1 \
  || { echo "Gradle 캐시 없음: 컨테이너에 캐시 폴더가 마운트됐는지 확인"; exit 1; }
```

>[!warning] 패키지를 하나 추가해도 반입이 필요하다
> 개발자가 `package.json`에 새 패키지를 넣고 바로 push하면, Jenkins는 캐시에 없는 패키지라 `ENOTCACHED`로 실패한다. 그래서 **의존성 변경은 "인터넷 PC에서 캐시 다시 만들기 → 반입 → push" 순서**로 하도록 규칙을 정했다. 그리고 npm 캐시는 패키지 파일(tgz)만으로는 안 된다. 패키지 정보(packument)까지 들어 있는 **캐시 폴더째** 들고 와야 `--offline` 설치가 된다.

---

<br>

# <font color="#76923c">4. 명령 고정 배포 키 — 키가 할 수 있는 일을 3가지로</font>

<br>

Jenkins는 다른 서버에 SSH로 접속해 배포한다. 문제는 이 개인키가 유출되면 **그 서버의 셸을 통째로 내주는 것**과 같다는 점이었다. 그래서 대상 서버의 `authorized_keys`에서 키 자체에 제한을 걸었다.

```text
restrict,from="10.0.20.15",command="/home/deploy/deploy/bin/deploy-front.sh" ssh-ed25519 AAAA... jenkins-deploy
```

>[!info] authorized_keys 옵션
>|옵션|효과|
>|---|---|
>|`command="…deploy-front.sh"`|이 키로 접속하면 **무엇을 요청하든 이 스크립트만** 실행된다|
>|`from="10.0.20.15"`|Jenkins가 있는 서버에서 온 접속만 허용|
>|`restrict`|터미널·포트 포워딩·에이전트 포워딩 금지|

Jenkins가 보낸 명령은 실행되지 않고, 환경변수 `SSH_ORIGINAL_COMMAND`로 스크립트에 넘어온다. 스크립트는 **`deploy` / `rollback` / `status` 세 가지만** 받고 나머지는 거부·기록한다.

```bash
# 호출 방식: SSH 고정 명령이면 SSH_ORIGINAL_COMMAND, 서버에서 직접 실행하면 인자
if [[ -n "${SSH_ORIGINAL_COMMAND:-}" ]]; then
  read -r -a ARGS <<< "${SSH_ORIGINAL_COMMAND}"
  CALLER="ssh:${SSH_CLIENT:-?}"; CALLER="${CALLER%% *}"
else
  ARGS=("$@")
  CALLER="local"
fi
CMD="${ARGS[0]:-}"
```

Jenkins 쪽에서는 산출물을 **표준입력**으로 흘려보낸다. 그래서 `scp`는 쓰지 않는다 (명령이 고정된 키와 함께 쓸 수 없다).

```bash
ssh deploy@10.0.20.16 "deploy 20261021-15 <sha256> <커밋>" < atms-web-dist-20261021-15.tar.gz
```

>[!question] 서버끼리 SSH로 붙으면 접근통제 기록은?
> 사람의 서버 접속은 접근통제 솔루션을 거치지만, 서버 간 SSH는 거치지 않는다. 그래서 배포 스크립트가 **호출 IP·명령·결과를 자체 로그로 남기게** 했고, 이 구성을 보안 담당에게 공유하는 것을 권장 사항으로 기록해 두었다. 개인키는 Jenkins Credentials에만 두고, 키가 의심되면 `authorized_keys`의 그 한 줄만 지우면 즉시 차단된다.

---

<br>

# <font color="#76923c">5. 교체 → 확인 → 실패하면 자동 되돌림</font>

<br>

배포 스크립트는 받은 파일을 바로 덮어쓰지 않는다. 화면 배포를 예로 들면 순서는 이렇다.

1. **검증** — 크기 제한 확인 후, Jenkins가 보낸 sha256과 받은 파일의 sha256을 비교한다. 다르면 중단한다 (화면은 그대로).
2. **교체** — 새 폴더에 풀고 그룹·권한을 기존 폴더와 맞춘 뒤, 기존 폴더는 백업으로, 새 폴더를 서비스 폴더로 **이름만 바꾼다**. 화면이 비는 시간은 순간적이다. 백업은 최근 5개만 남긴다.
3. **확인** — 웹서버의 `/`가 200인지, 웹서버가 실제로 내주는 `index.html`이 방금 배포한 파일과 같은지 비교한다.
4. **자동 되돌림** — 확인에 실패하면 직전 버전으로 되돌리고 **종료코드 1**로 끝낸다. 그 종료코드가 그대로 Jenkins 빌드 실패가 된다.

>[!tip] 되돌리는 방법도 세 단계로 나눴다
>|상황|방법|
>|---|---|
>|방금 배포한 화면이 이상함|Jenkins `MODE=rollback` → 직전 백업으로, 몇 초|
>|특정 이전 빌드로|Jenkins `MODE=redeploy` + 빌드 번호 (최근 10개 빌드 산출물 보관)|
>|소스 자체를 되돌림|`git revert` → push → 웹훅으로 자동 빌드·배포 (기록이 남는 정석)|

---

<br>

# <font color="#76923c">6. 바뀐 모듈만 배포하기 — 그리고 기준 커밋의 함정</font>

<br>

백엔드는 push가 오면 빌드·배포·재기동까지 자동으로 하게 했다. 그런데 `atms-web` 한 줄만 고친 push에도 **6개 서버가 전부 재기동**됐다. 그래서 잡 파라미터에 `MODULE=auto`를 추가해, 바뀐 모듈만 고르게 했다.

```groovy
// auto = 기준 커밋 이후 Backend/atms-api 에서 바뀐 모듈 폴더만
//   공통 모듈·루트 빌드 파일 등 모듈 폴더 밖이 바뀌면 6개 전부 (공통을 함께 쓰므로)
sh(returnStdout: true, script: "git diff --name-only ${base} HEAD -- Backend/atms-api").trim().split('\n').each { f ->
  def p = f.split('/')
  if (!f) { return }
  if (p.size() > 3 && ALL.split(' ').contains(p[2])) { mods << p[2] } else { every = true }
}
env.TARGETS = every ? ALL : mods.unique().join(' ')
```

처음에는 비교 기준(`base`)으로 Jenkins가 주는 `GIT_PREVIOUS_SUCCESSFUL_COMMIT`(직전 성공 빌드의 커밋)을 썼다. 여기에 함정이 있었다.

>[!bug] "성공한 빌드"가 "배포에 성공한 빌드"는 아니다
> 배포가 실패한 뒤 누군가 `status`(상태 조회만 하는 실행)를 한 번 돌리면, 그 실행도 **성공한 빌드**라서 기준 커밋이 앞으로 넘어가 버린다. 그러면 배포에 실패했던 모듈이 다음 push의 "바뀐 모듈" 목록에서 **조용히 빠진다.**

그래서 기준을 직접 남기기로 했다. 배포까지 성공한 빌드에만 빌드 설명에 `deployed=<커밋>`을 붙이고, 다음 빌드는 지난 빌드들 중 **결과가 SUCCESS이고 그 표시가 있는 가장 최근 빌드**를 기준으로 삼는다. 찾지 못하면 안전하게 6개 전부를 배포한다.

```groovy
@NonCPS
String deployedCommitOf(String desc) {
  def m = (desc ?: '') =~ /deployed=([0-9a-f]{7,40})/
  return m.find() ? m.group(1) : ''
}
```

---

<br>

**<font color="#76923c">결론</font>**
- 업체 환경의 CI/CD 구성을 그대로 옮기기 X
- Jenkins에 대상 서버의 셸 권한 주기 X
- <u>**오프라인 캐시 + 컨테이너 이름 기반 네트워크 + 명령 고정 배포 키 + 대상 서버의 검증·자동 되돌림 O**</u>

폐쇄망 CI/CD에서 가장 크게 배운 건, **"자동화"보다 "자동화가 실패했을 때 어디서 멈추는가"를 먼저 설계해야 한다**는 점이었다. 배포 키는 세 가지 명령만 할 수 있고, 배포 스크립트는 확인에 실패하면 스스로 되돌리고, 빌드는 캐시가 없으면 원인을 먼저 알려 준다. 사람이 서버에 들어가기 어려운 환경일수록 이런 "멈춤 지점"이 사람 대신 일을 해 줬다.

---

<br>

다음에는 모듈 간 호출을 웹서버 경유로 바꾼 뒤, 옛 경로가 자기 자신에게 돌아와 **끝없이 반복된 무한 루프** 트러블슈팅을 정리해보겠다.
