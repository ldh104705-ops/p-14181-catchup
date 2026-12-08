# p-14181-catchup

스프링부트 인증·인가 강의(1부 API KEY) **1강 ~ 24강**을 직접 따라 구현한 리포지터리입니다.

- 1~17강: 글 작성 API를 `apiKey`로 인증하는 단계까지
- 18~24강: 회원가입·로그인 API를 만들고, 로그인으로 받은 `apiKey`를 `Authorization` 헤더에 담아 보내는 단계까지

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
