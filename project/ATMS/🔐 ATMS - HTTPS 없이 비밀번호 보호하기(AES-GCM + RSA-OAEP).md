# 🔐 ATMS - HTTPS 없이 비밀번호 보호하기(AES-GCM + RSA-OAEP)

#프로젝트 #보안 #암호화 #RSA #AES #SpringBoot #Jackson #AI #ClaudeCode

---

<br>

지난 글에서는 개발 PC에서 빌드할 때마다 DB 계정이 잠기던 문제를 막았다.

## ▶ [[🔐 ATMS - 로컬 DB 계정 잠김 방지(빌드할 때마다 잠기던 계정)]]

이번 글은 화면과 서버 사이의 **비밀번호 보호** 이야기다. 보통이라면 "HTTPS 쓰면 되지"로 끝날 문제인데, 이번 환경에서는 **HTTPS를 적용하지 않는 것이 규칙**이었다. 그 상태에서 로그인 비밀번호가 네트워크에 평문으로 흘러가지 않게 만든 과정을 정리한다.

---

<br>

# <font color="#76923c">배경 — HTTPS가 없는 내부망</font>

<br>

- 운영 화면은 내부망에서 `http://`로만 열린다. 인증서·HTTPS는 적용하지 않기로 정해져 있었다.
- 그런데 로그인·비밀번호 변경·사용자 등록 요청에는 **비밀번호가 그대로** 실린다. 같은 망에서 패킷을 엿보면 그대로 보인다.
- 그래서 **브라우저 ↔ 서버 구간의 민감한 필드만** 앱에서 직접 암호화하기로 했다.

>[!warning] 먼저 한계부터 적어 두었다
> HTTPS 없이 하는 앱 단 암호화는 **엿보기(도청)는 막지만, 중간자 공격(MITM)은 막지 못한다.** 화면 JS와 공개키 자체가 HTTP로 오기 때문에, 중간에서 바꿔치기하면 무력화된다. 그래서 보안 검토 문서에는 "HTTPS 미적용 시 대체 통제: 민감필드 하이브리드 암호화 + 재전송 방지"로 적고, MITM은 내부망 통제(망분리·방화벽·접근통제)로 보완한다고 명시했다.

---

<br>

# <font color="#76923c">예전에 했던 RSA 방식과 무엇이 다른가</font>

<br>

예전 프로젝트에서도 로그인 비밀번호를 RSA로 암호화한 적이 있다. 그때는 **요청마다 키쌍을 새로 만들고**, 개인키는 UUID와 함께 Redis에 잠깐 보관했다가 복호화에 썼다.

- #### RSA 개념과 예전 적용 방식 ▶ [[🚨 RSA 암호화 방식의 이해와 적용 (feat.취약성점검)]]
- #### 그때 개인키를 Redis에 보관한 이유 ▶ [[🍎 Redis로 Key관리하기]]

이번에는 조건이 달랐다. 서버가 6개 모듈·2호기까지 여러 대로 나뉘어 있어 **요청마다 만든 키를 서버끼리 공유하기가 번거로웠고**, 비밀번호 말고도 앞으로 개인정보 필드까지 넓힐 계획이었다. 그래서 방식을 바꿨다.

>[!info] 예전 방식 vs 이번 방식
>|구분|예전 (RSA 단독)|이번 (하이브리드)|
>|---|---|---|
>|키|요청마다 새 키쌍, Redis 보관|**고정 키쌍 1개**, 서버 파일 (WAR 밖), `kid`로 버전 구분|
>|데이터 암호화|RSA로 평문 직접 암호화|**AES-256-GCM**으로 암호화, AES 키만 RSA로 감쌈|
>|길이 제한|RSA 키 크기만큼만 (긴 값 불가)|제한 없음 (AES)|
>|변조 검출|없음|GCM 인증 태그로 검출|
>|재전송(같은 암호문 다시 보내기)|막지 않음|**시각(ts) + 1회용 난수(n)** 로 막음|

---

<br>

# <font color="#76923c">동작 흐름</font>

<br>

```c
graph TD
	A[화면 - GET /api/auth/public-key]
	B[서버 - kid, 공개키 PEM, 서버 시각 응답]
	C[화면 - 평문 = v 비밀번호, ts 시각, n 난수]
	D[화면 - 임의 AES 키 K 로 AES-256-GCM 암호화]
	E[화면 - K 를 RSA-OAEP SHA-256 으로 감쌈]
	F[필드값 = ENC1.kid.감싼키.IV.암호문]
	G[서버 - 역직렬화 단계에서 자동 복호화]
	H[컨트롤러 - 평문 비밀번호만 봄]

	A --> B --> C --> D --> E --> F --> G --> H
```

필드 하나에 필요한 것을 모두 담았다. 서버는 `kid`로 어떤 키인지 알고, 개인키로 AES 키를 풀고, 그 키로 GCM 복호화를 한다. 중간에 한 글자라도 바뀌면 GCM 태그 검사에서 실패한다.

```text
password = "ENC1.<kid>.<base64(감싼 AES 키)>.<base64(IV)>.<base64(암호문)>"
```

---

<br>

# <font color="#76923c">화면 — crypto.subtle을 쓸 수 없었다</font>

<br>

브라우저 내장 암호 기능(Web Crypto, `crypto.subtle`)을 먼저 떠올렸지만, 설계 단계에서 확인해 보니 이 기능은 **HTTPS나 localhost에서만** 열린다. `http://` 운영 주소에서는 `crypto.subtle`이 아예 없다.

>[!bug] 개발 PC에서는 되고 운영 주소에서는 안 되는 함정
> 개발 PC의 `localhost`에서는 잘 동작하기 때문에, 그대로 만들었다면 운영 주소에서 처음 터졌을 함정이다. HTTPS를 안 쓰기로 한 환경이니, 처음부터 **순수 JS 라이브러리(node-forge)** 로 가기로 했다. 폐쇄망이라 이 라이브러리 하나를 들여오는 것도 반입 절차가 필요했다.

```ts
// 화면: 공개키로 AES 키를 감싸고, AES-GCM 으로 평문을 암호화
const key = forge.random.getBytesSync(32);          // AES-256 키
const iv = forge.random.getBytesSync(12);           // GCM IV
const cipher = forge.cipher.createCipher('AES-GCM', key);
cipher.start({ iv, tagLength: 128 });
cipher.update(forge.util.createBuffer(forge.util.encodeUtf8(JSON.stringify({ v: value, ts, n }))));
cipher.finish();

const wrapped = publicKey.encrypt(key, 'RSA-OAEP', {
  md: forge.md.sha256.create(),
  mgf1: { md: forge.md.sha256.create() },           // ← 이 줄이 다음 함정의 원인
});
```

---

<br>

# <font color="#76923c">서버 — Java와 node-forge가 서로 못 알아들을 뻔했다</font>

<br>

서버는 추가 라이브러리 없이 JDK 표준(JCA)으로 복호화했다. 여기서 설계할 때 Claude Code와 함께 짚어 둔 함정이 하나 있었다.

>[!failure] 같은 RSA-OAEP SHA-256 인데 복호화가 실패하는 경우
> 원인은 **MGF1의 해시 알고리즘**이다. Java에서 `RSA/ECB/OAEPWithSHA-256AndMGF1Padding`만 지정하면, 이름과 달리 **MGF1은 기본값 SHA-1**을 쓴다. 반면 화면(node-forge)은 MGF1도 SHA-256으로 맞춰 보냈다. 이름만 보고 같은 설정이라고 믿으면 안 되는 부분이었다.

그래서 `OAEPParameterSpec`으로 MGF1까지 **명시**했다.

```java
Cipher rsa = Cipher.getInstance("RSA/ECB/OAEPWithSHA-256AndMGF1Padding");
rsa.init(Cipher.DECRYPT_MODE, privateKey,
        new OAEPParameterSpec("SHA-256", "MGF1", MGF1ParameterSpec.SHA256, PSource.PSpecified.DEFAULT));
byte[] aesKey = rsa.doFinal(wrappedKey);

Cipher aes = Cipher.getInstance("AES/GCM/NoPadding");
aes.init(Cipher.DECRYPT_MODE, new SecretKeySpec(aesKey, "AES"), new GCMParameterSpec(128, iv));
byte[] plain = aes.doFinal(cipherText);   // 변조되면 여기서 AEADBadTagException
```

>[!tip] 테스트는 화면 코드로 만든 암호문으로
> 서버 단위 테스트에 Java로 만든 암호문만 넣으면 이 차이를 잡을 수 없다. 그래서 **화면의 실제 암호화 코드(node-forge)로 만든 암호문**을 테스트 자료로 고정해 두고, 서버가 그것을 풀 수 있는지 검사했다(영문·한글·특수문자 3종).

---

<br>

# <font color="#76923c">컨트롤러는 몰라도 되게 — 역직렬화에서 자동 복호화</font>

<br>

비밀번호를 쓰는 곳마다 복호화 코드를 넣으면 빠뜨리기 쉽다. 그래서 DTO 필드에 어노테이션만 붙이면 **Jackson이 JSON을 객체로 바꾸는 순간** 자동으로 복호화되게 했다. 컨트롤러와 서비스는 예전처럼 평문 비밀번호만 본다.

```java
public class LoginRequest {
    private String userId;

    @EncryptedField          // ENC1.… 이면 역직렬화 단계에서 복호화 + 재전송 검사
    private String password;
}
```

전환 기간을 위해 `required` 설정도 두었다. 처음에는 `required: false`로 평문과 암호문을 모두 받고, 화면 배포가 끝나면 `true`로 바꿔 평문 요청은 400으로 거부한다.

---

<br>

# <font color="#76923c">재전송 공격 — 암호문을 그대로 다시 보내면?</font>

<br>

암호화만 해서는 끝이 아니다. 누군가 암호문을 **그대로 복사해서 다시 보내면**, 비밀번호를 몰라도 로그인된다. 그래서 평문 안에 두 값을 같이 넣었다.

- `ts` — 보낸 시각. 서버 시각과 **±120초**를 넘으면 거부한다. (화면은 공개키 응답의 서버 시각으로 PC 시계 차이를 보정한다)
- `n` — 16바이트 1회용 난수. 서버가 120초 동안 기억해 두고, **같은 값이 두 번 오면** 거부한다.

>[!question] "같은 요청이 두 번 온다"는 문제, 예전에도 있었다
> 예전에 외부 기관이 같은 전문을 한 번 더 보내 데이터가 덮어써진 이슈를 다룬 적이 있다. 그때는 업무 데이터의 중복이었고, 이번에는 보안상의 재전송이라는 점이 다르지만 **"같은 것이 다시 올 수 있다"를 전제로 설계해야 한다**는 교훈은 같았다.
> - 같은 전문이 두 번 왔던 이슈 ▶ [[🍧 JPA의 영속성 상태와 데이터 Log 이슈]]

공개키 API는 로그인 전에 불러야 하므로 보안 필터에서 허용 경로로 열어 두었다. 필터 체인에서 막혀 로그도 없이 403이 났던 경험이 있어서, 이번에는 처음부터 허용 목록에 넣었다.
- #### 필터 체인에서 막혔던 경험 ▶ [[🚀 ATMS - CICD 트러블슈팅(CORS 403편)]]

>[!info] 오류 코드 (모두 400)
>|코드|뜻|
>|---|---|
>|`CRYPTO_REQUIRED`|평문 거부 (`required: true`)|
>|`CRYPTO_FORMAT`|`ENC1.` 형식 오류|
>|`CRYPTO_KID`|키 버전 불일치 (서버 키 교체) → 화면이 공개키를 다시 받아 1회 재시도|
>|`CRYPTO_DECRYPT`|변조·키 불일치|
>|`CRYPTO_EXPIRED`|시각 ±120초 초과|
>|`CRYPTO_REPLAY`|재전송|

---

<br>

# <font color="#76923c">키 관리 — WAR 밖, 서버 파일로</font>

<br>

- 키쌍은 `openssl`로 만들어 **서버 파일**로 둔다. WAR·저장소·CI 어디에도 넣지 않는다.
- 파일 권한은 640, WAS 실행 계정의 그룹만 읽을 수 있게 했다.
- 키 파일이 없으면 화면 모듈이 **기동하지 않는다** — 암호화 없이 조용히 뜨는 것보다 낫다고 판단했다.
- 로컬 개발 PC는 서버 키를 복사하지 않고, 키 파일이 없으면 **메모리에 임시 키**를 만든다(재기동마다 바뀌지만 화면이 매번 공개키를 다시 받으므로 문제없음).
- 교체는 새 `kid`로 키를 하나 더 만들고 설정만 바꾼 뒤 재기동한다. 화면 소스는 바꿀 필요가 없다.

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out field-k202611.key.pem
openssl pkey -in field-k202611.key.pem -pubout -out field-k202611.pub.pem
chmod 640 field-k202611.key.pem field-k202611.pub.pem
```

---

<br>

**<font color="#76923c">결론</font>**
- HTTPS 없이도 완벽하게 안전하다 X
- 비밀번호를 RSA로만 감싸면 충분하다 X
- <u>**하이브리드 암호화(AES-GCM + RSA-OAEP) + 재전송 방지 + 한계(MITM)를 명시하고 망 통제로 보완 O**</u>

이번 작업에서 가장 기억에 남는 건 **"같은 이름이면 같은 설정일 것"이라는 믿음이 위험하다**는 점이었다. `OAEPWithSHA-256AndMGF1Padding`이라는 이름 안에 SHA-1이 숨어 있다. 서로 다른 언어·라이브러리가 만나는 경계에서는 **한쪽에서 만든 실제 결과물로 다른 쪽을 테스트해야** 한다는 걸 다시 배웠다.

---

<br>

다음에는 화면에서 일어나는 조회·등록·수정·삭제를 **코드 한 줄 없이 자동으로 기록**하게 만든 사용기록 이야기를 정리해보겠다.
