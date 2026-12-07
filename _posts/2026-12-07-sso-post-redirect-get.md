---
title: SSO 첫 진입만 404가 나던 문제, POST를 GET으로 돌려서 해결한 기록
date: 2026-12-07
categories: [Troubleshooting, Web]
tags: [sso, servlet, tomcat, redirect, prg, spring]
author: DAN
---

> 사내 웹 시스템에 상용 SSO를 운영 적용한 날 겪은 일입니다. 그룹웨어에서
> 시스템으로 처음 들어가면 **404**, 그 화면에서 주소창에 엔터를 한 번 더 치면 **정상**.
> 개발 서버에서는 멀쩡했던 흐름이었습니다. 세운 가설이 하나씩 무너지는 과정과,
> 결국 **"SSO가 돌려준 POST에서는 아무것도 하지 않고 같은 주소로 GET redirect"**
> 하는 몇 줄로 정리된 이야기를 남겨 둡니다.

## TL;DR

- **증상**: SSO 로그인 직후 SSO 서버가 돌려준 POST 요청만 404. 같은 URL을 GET으로 다시 부르면 정상.
- **404의 정체**: "페이지 없음"이 아니라 컨트롤러 예외였습니다. 오류 페이지 경로가 잘못 잡혀 있어서 404로 보였습니다.
- **로그로 확인한 사실**: 그 POST에서 SSO 에이전트가 사용자를 돌려줄 때, 응답은 이미 확정(`isCommitted() == true`) 상태였습니다.
- **가장 유력한 원인**: 확정된 응답 위에서 우리 코드가 세션 교체 후 `sendRedirect`를 한 번 더 호출 → `IllegalStateException`.
- **조치**: POST로 들어오면 세션 작업 없이 같은 URL로 GET redirect. 세션 생성과 화면 이동은 이어지는 GET에서. 흔히 쓰는 **Post/Redirect/Get(PRG)** 패턴입니다.

## 목차

1. 상황
2. 증상: 처음만 404
3. 가설 1: WAS 간 요청 분산 (기각)
4. 404의 정체: 예외가 404로 보였다
5. 결정적 단서: "다시 엔터 치면 된다"
6. 수정: POST면 GET으로 돌려보낸다
7. 배포 후 로그로 본 실제 흐름
8. POST를 GET으로 돌리는 PRG 패턴
9. 남은 의문: 개발 서버에서 재현되지 않은 이유 (미확인)
10. 마치며

> 이 글의 URL, 클래스·메서드명, SSO 제품 관련 내용은 모두 일반화한 예시입니다.
{: .prompt-info }

## 1. 상황

구성은 이렇습니다.

| 항목 | 내용 |
|------|------|
| 애플리케이션 | Spring MVC, Tomcat 9 |
| 운영 | WAS 2대 + L4, Tomcat 세션 복제(DeltaManager) 사용 |
| 개발 | WAS 1대, 세션 복제 없음 |
| SSO | 상용 SSO 솔루션의 Java 에이전트(jar). 쿠키 기반이고 `authn(request, response)` 한 번 호출로 인증 |
| 진입 경로 | 그룹웨어 → `/sso/entry.do` → SSO 로그인 → 시스템 메인 |

진입 컨트롤러는 대략 이런 모양이었습니다.

```java
@RequestMapping("/sso/entry.do")
public ModelAndView entry(HttpServletRequest request, HttpServletResponse response) throws Exception {
    // 미인증이면 에이전트가 SSO 로그인 페이지로 보내고 null 을 돌려준다.
    SSOUser ssoUser = SSOAuthn.authn(request, response);
    if (ssoUser == null) {
        return null;
    }

    String userId = ssoUser.getUserID();
    HttpSession session = request.getSession();
    if (!userId.equals(session.getAttribute("user_id"))) {
        // 다른 계정의 세션이 남아 있으면 그 계정으로 열리는 문제가 있어서 세션을 교체한다.
        session.invalidate();
        session = request.getSession(true);
        setLoginSession(request, userId);
    }
    response.sendRedirect(request.getContextPath() + "/main.do");
    return null;
}
```

세션 교체는 일부러 넣은 기능입니다. SSO 로그인(쿠키)과 시스템 로그인(HttpSession)은
따로 관리되기 때문에, 브라우저에 다른 계정의 세션이 남아 있으면 그 계정으로 열려 버리는
문제가 있었거든요.

## 2. 증상: 처음만 404

운영에 올리고 시크릿 창으로 들어가 보니 매번 똑같았습니다. 그룹웨어에서 시스템 버튼을
누르면 404, 그 화면에서 주소창에 엔터를 치면 멀쩡히 메인이 열립니다.

운영 access 로그도 매번 같은 순서였습니다.

```
GET  /sso/entry.do  302       ← SSO 로그인으로 이동
POST /sso/entry.do  200 1597  ← SSO가 로그인 결과를 돌려줌 (1차)
GET  /sso/entry.do  302       ← 다시 SSO로
POST /sso/entry.do  404 -     ← 사용자가 본 404 (2차, 1초 안에)
GET  /sso/entry.do  302       ← 손으로 다시 엔터
GET  /main.do       200       ← 성공
```

우연히 생기는 문제가 아니라 **흐름 자체의 문제**라는 건 분명했습니다.

> 사실 이 404에는 원인이 하나 더 섞여 있었습니다. SSO 관리 화면에 "로그인 시 호출할
> EndPoint"로 운영에 없는 JSP 경로가 들어가 있었는데, 그걸 빼고 나서도 404는 그대로였습니다.
{: .prompt-info }

## 3. 가설 1: WAS 간 요청 분산 (기각)

처음 떠올린 건 "서버가 바뀌어서 그런 거 아냐?"였습니다. 운영은 WAS가 2대이고, L4가
요청을 번갈아 보내고 있었습니다. SSO 에이전트가 첫 GET에서 만든 값을 그 서버에만 들고
있는데, 돌아온 POST가 다른 서버로 갔다면 실패할 수 있겠다 싶었죠. 맞다면 L4에 sticky
session만 걸면 끝나는 일이었습니다.

그런데 두 서버의 access 로그를 시각으로 맞춰 보니 **한 서버 안에서도** 같은 순서로
실패하고 있었습니다. 에이전트 jar를 열어 봐도 HttpSession은 아예 쓰지 않고 쿠키만 씁니다.
첫 가설은 여기서 접었습니다.

## 4. 404의 정체: 예외가 404로 보였다

다음으로 앱 로그에서 실패한 요청과 성공한 요청을 나란히 놓고 봤습니다.

```
[성공]                          [실패]
entry() Start                   entry() Start
SSO 사용자 확인                 SSO 사용자 확인
세션 생성(setLoginSession)      (여기서 끝)
프로필 조회 → main.do
```

SSO 인증은 통과했는데 **세션 교체부터 redirect 사이 어딘가에서** 끝나 버렸습니다.
그런데 예외 로그는 한 줄도 없었습니다. 이유를 따라가 보니 이랬습니다.

1. 컨트롤러에서 예외가 나면 `SimpleMappingExceptionResolver`가 공통 오류 화면으로 넘깁니다.
2. 그 과정이 실패하면 `web.xml`의 `<error-page>`로 갑니다.
3. 그런데 `<error-page>`에 적힌 경로는 `/views/COMMON/error.jsp`, 실제 파일은 `/WEB-INF/views/` 아래에 있었습니다.
4. 결과는 본문 없는 404. access 로그의 응답 크기도 `-`였습니다.

사용자가 본 404는 "페이지가 없다"가 아니라 **"서버 안에서 예외가 났다"**는 뜻이었던 겁니다.

> 오류 페이지 경로가 틀려 있으면 500이 404로 둔갑합니다. 원인을 매핑이나 정적 파일,
> 프록시 같은 엉뚱한 곳에서 찾게 되니, `<error-page>` 경로는 한 번쯤 실제로 열어 확인해 두세요.
{: .prompt-tip }

## 5. 결정적 단서: "다시 엔터 치면 된다"

브라우저 개발자 도구의 Network 탭에서도 흐름이 그대로 보였습니다.

```
그룹웨어  /login/authn       302
시스템    /sso/entry.do      302   (GET → SSO로)
SSO       /sso/...           200   (결과를 시스템으로 POST하는 페이지)
시스템    /sso/entry.do      404   ← SSO가 돌려준 POST
```

그리고 그 404 화면에서 같은 주소로 엔터를 치면 정상입니다. 여기서 실마리가 잡혔습니다.

- **SSO가 돌려준 POST** 안에서 세션 교체를 하면 실패한다.
- **같은 URL의 GET** 안에서는 같은 코드가 끝까지 돈다.

솔직히 이때도 "왜 GET으로 하면 되지?"는 설명하지 못했습니다. 예외 이름도 몰랐고요.
그래도 사용자가 손으로 하던 "다시 엔터"를 서버가 대신 하면 된다는 것만큼은 분명했습니다.

## 6. 수정: POST면 GET으로 돌려보낸다

`authn()` 바로 뒤에 몇 줄을 넣었습니다.

```java
SSOUser ssoUser = SSOAuthn.authn(request, response);
if (ssoUser == null) {
    return null;
}
// SSO 는 로그인 결과를 이 URL 로 POST 해서 돌려준다.
// POST 요청에서는 세션 작업을 하지 않고, 같은 URL 로 GET redirect 한다.
if ("POST".equalsIgnoreCase(request.getMethod())) {
    log.info("SSO POST 응답 -> GET 으로 다시 진입 (committed={})", response.isCommitted());
    if (!response.isCommitted()) {
        response.sendRedirect(request.getRequestURI());
    }
    return null;
}
// ... 이하 세션 비교·교체, main.do 로 redirect (기존 그대로)
```

`session.invalidate()`도 이미 무효화된 세션에서 터지지 않게 `try/catch`로 감쌌습니다.
그리고 원인을 확인하려고 `committed=` 로그를 일부러 남겼습니다. 이 한 줄이 나중에 꽤 큰 역할을 합니다.

수정 전후를 그림으로 보면 이렇습니다.

```
[수정 전]
SSO ──POST──▶ /sso/entry.do
              ├ 에이전트: 로그인 결과 검증, 쿠키 발급
              └ 세션 교체 → sendRedirect(main)   ✗ 예외 → 404

[수정 후]
SSO ──POST──▶ /sso/entry.do
              ├ 에이전트: 로그인 결과 검증, 쿠키 발급
              └ 세션은 건드리지 않고 끝 (302)
브라우저 ──GET──▶ /sso/entry.do   (방금 받은 SSO 쿠키를 들고 옴)
              ├ 에이전트: 쿠키로 인증
              └ 세션 교체 ✓ → main.do
```

세션 교체 기능은 그대로 남아 있습니다. 교체하는 시점만 POST에서 바로 다음 GET으로 옮겼을 뿐입니다.
한 번의 진입 안에서 끝나니, 막으려던 "다른 계정으로 열림"도 그대로 막힙니다.

배포 후 시크릿 창으로 여러 번 들어가 보니 404 없이 한 번에 메인까지 갔고, access 로그의
두 번째 POST도 `404`에서 `302`로 바뀌었습니다.

## 7. 배포 후 로그로 본 실제 흐름

심어 둔 로그 덕분에 흐름이 더 정확히 보였습니다.

| 요청 | 응답 | 앱 로그 | 해석 |
|------|------|---------|------|
| 1차 POST | 200, 1597바이트 | `Start`만 | `authn()`이 SSO 결과만 확인하고 null을 돌려줌. 에이전트가 응답 페이지를 씀. 1초 안에 SSO를 한 번 더 거쳐 2차 POST가 옴 |
| 2차 POST | 302 | **`committed=true`** | `authn()`이 사용자를 돌려줄 때 응답이 **이미 확정**된 상태 |
| GET | 302 → main | 세션 생성 | 여기서 정상 로그인 |

눈여겨볼 건 2차 POST입니다. `committed=true`라서 우리 코드는 `sendRedirect`를 부르지
않았는데도 브라우저는 302를 받았습니다. 그러니 이 302는 **에이전트가 보낸 것**입니다.
에이전트가 이미 "같은 URL로 다시 오라"는 응답을 예약해 둔 상태였던 거죠.

이렇게 보면 수정 전 404도 설명이 됩니다. 다만 예외 이름을 로그로 직접 본 건 아니어서,
지금까지 나온 것 중 **가장 잘 맞는 설명**이라고만 해 두겠습니다.

1. 2차 POST에서 에이전트가 302를 예약합니다. Tomcat은 `sendRedirect`가 불리면 실제로 보내기 전이라도 `isCommitted()`가 true가 됩니다.
2. 우리 코드는 그 위에서 세션을 교체하고 `sendRedirect(main)`를 **한 번 더** 부릅니다.
3. 서블릿 규칙상 확정된 응답에 `sendRedirect`를 부르면 `IllegalStateException`이 납니다.
4. 예외 처리로 넘어가고, 오류 페이지 경로가 없어서 404가 나갑니다.

그러니까 "POST라서 실패했다"기보다 **"에이전트가 응답을 끝낸 요청에서 우리가 또 응답하려다
실패했다"**가 정확합니다. 그렇다면 조건도 메서드보다 응답 상태로 거는 게 실제 동작에 더 맞습니다.

```java
SSOUser ssoUser = SSOAuthn.authn(request, response);
if (ssoUser == null || response.isCommitted()) {
    return null;   // 에이전트가 이미 응답했으면 손대지 않는다
}
```

## 8. POST를 GET으로 돌리는 PRG 패턴

### 8-1. 찾아보니 이름까지 있는 패턴이었습니다

고쳐 놓고 나서도 "POST로 받은 걸 GET으로 다시 받는다"는 게 영 임시방편 같아서 찜찜했습니다.
이게 원래 이렇게들 하는 건지 찾아봤는데, **Post/Redirect/Get(PRG)** 이라는 이름까지 붙은
꽤 오래된 패턴이더군요. 흐름은 단순합니다.

```
브라우저 ──POST──▶ 서버   (뭔가를 처리)
브라우저 ◀──302───  서버   Location: /결과화면
브라우저 ──GET───▶ 서버   (화면은 여기서 그림)
```

막상 알고 보니 매일 쓰던 것들이 대부분 이렇게 동작하고 있었습니다.

**예시 1. 쇼핑몰 주문**

주문 버튼을 누르면 POST가 가고, 서버는 주문을 저장한 뒤 화면을 바로 그리지 않고 주문 완료
페이지로 보냅니다.

```
POST /orders               → 주문 저장
302  Location: /orders/123
GET  /orders/123           → 주문 완료 화면
```

주문 완료 화면에서 새로고침을 해도 다시 나가는 건 `GET /orders/123`뿐이라 **주문이 두 번
들어가지 않습니다.** 만약 POST 응답으로 화면을 바로 그렸다면, 새로고침할 때 브라우저가
"양식을 다시 제출하시겠습니까?"라고 묻고, 확인을 누르면 주문이 한 번 더 들어갑니다.
PRG가 처음 나온 이유가 바로 이 중복 제출 문제라고 합니다.

Spring MVC로 쓰면 이런 모양입니다. 컨트롤러에서 흔히 보던 `redirect:`가 바로 PRG였습니다.

```java
@PostMapping("/orders")
public String create(OrderForm form, RedirectAttributes ra) {
    Long id = orderService.save(form);
    ra.addFlashAttribute("message", "주문이 완료되었습니다.");
    return "redirect:/orders/" + id;   // 화면은 GET 에서
}
```

**예시 2. 로그인 폼 (Spring Security)**

Spring Security 기본 로그인도 같은 구조입니다. 아이디·비밀번호를 `POST /login`으로 보내면,
인증과 세션 생성까지만 하고 원래 가려던 페이지(없으면 기본 페이지)로 302를 보냅니다.

```
POST /login   (username, password)  → 인증, 세션 생성
302  Location: /mypage              → 로그인 전에 가려던 곳
GET  /mypage                        → 화면
```

**예시 3. SSO 로그인 (SAML, OpenID Connect)**

이번 건과 가장 가까운 예시입니다. SAML이나 OpenID Connect의 `form_post` 방식은 로그인 결과를
서비스로 **POST해서** 돌려줍니다. 브라우저에는 결과를 담은 폼이 자동으로 제출되는 페이지가
내려오고, 그 폼이 서비스의 콜백 주소로 POST됩니다.

```
SSO 서버   → 브라우저: 결과를 담은 자동 제출 폼(HTML)
브라우저   ──POST──▶ 서비스 /callback   (로그인 결과 검증, 세션 생성)
서비스     ──302───▶ Location: 원래 가려던 화면
브라우저   ──GET───▶ 원래 가려던 화면
```

Spring Security의 SAML2 지원이나 ASP.NET Core의 OpenID Connect 처리도 콜백 POST에서는
인증만 처리하고, 화면은 원래 요청했던 주소로 redirect해서 엽니다. 이번에 우리 로그에 찍힌
"1차 POST 200(1597바이트) → 2차 POST → 302"도 이런 흐름의 일부였을 것으로 짐작합니다.
1597바이트 페이지의 내용을 직접 열어 본 건 아니라서 짐작으로만 남겨 둡니다.

정리하면 PRG를 쓰는 이유는 이렇습니다.

- 새로고침해도 POST가 다시 전송되지 않습니다("양식 다시 제출" 경고가 안 뜸).
- 뒤로 가기, 즐겨찾기, 주소 복사가 정상으로 동작합니다.
- **인증 결과를 받는 일**과 **세션을 만들고 화면을 여는 일**이 요청 단위로 나뉩니다. 이번처럼 에이전트가 응답을 먼저 써 버려도 서로 부딪히지 않습니다.
- 다른 사이트에서 넘어온 POST에는 브라우저가 쿠키를 제한해서 싣기도 합니다(SameSite). 세션 작업은 GET에서 하는 쪽이 안전합니다. 이번 건의 원인은 아니었습니다. 시크릿 창 첫 진입이라 애초에 세션 쿠키가 없었으니까요.

돌아보면 이번 수정은 POST를 GET으로 "바꿨다"기보다, **에이전트가 하려던 PRG를 우리 코드가
방해하지 않게 비켜 준 것**에 가깝습니다.

### 8-2. 콜백 주소 분리 방식과 비교

"그럼 인증받는 페이지와 화면으로 보내는 페이지를 처음부터 나눴어야 했나?"라는 생각도 들었습니다.

| | A. 한 주소로 처리 (지금) | B. 콜백 주소 분리 |
|---|---|---|
| 흐름 | 진입 URL이 SSO 결과 POST도 받고 화면 이동도 함 | `/sso/callback`에서 인증 확인 → 원래 가려던 화면으로 GET redirect |
| 장점 | 주소 하나, SSO에 등록할 것도 하나 | 역할이 분명함. 입구가 여러 개여도 인증은 한 곳 |
| 주의할 점 | POST(인증)와 GET(진입)을 코드에서 구분해야 함 | 콜백 주소를 따로 등록하고, 돌아갈 주소를 넘기고 검증해야 함(open redirect 방지) |

입구가 하나뿐이면 A로 충분합니다. 이번 문제는 구조가 잘못돼서가 아니라 **"에이전트가
응답을 끝냈으면 손대지 않는다"는 조건 하나가 빠진 것**이었으니까요. 입구가 늘어나면 그때는
페이지를 따로 만들기보다 공통 Interceptor나 Filter에서 인증을 처리하는 B 쪽이 낫습니다.

## 9. 남은 의문: 개발 서버에서 재현되지 않은 이유 (미확인)

이건 아직 못 풀었습니다. 같은 코드인데 개발 access 로그에서는 SSO가 돌려준 POST가 `302`로
정상 처리돼 있었습니다.

| | 개발 | 운영 |
|---|---|---|
| SSO가 결과를 POST로 돌려줌 | 있음 | 있음 |
| 그 POST의 결과 | 302 (정상) | 404 (매번) |
| Tomcat 세션 복제 | 없음 | 있음 |

후보는 세 가지인데, 모두 아직 확인 전입니다.

1. **SSO 쪽 서비스 설정 차이**: 개발과 운영 서비스가 SSO에 따로 등록돼 있고, 운영에는 EndPoint 설정까지 들어가 있었습니다. 다른 정책도 다르다면 운영에서만 에이전트가 302를 직접 보낼 수 있습니다. 가장 유력하다고 봅니다.
2. **시험 조건 차이**: 개발은 SSO에 이미 로그인된 상태로 여러 번 시험했고, 운영은 시크릿 창으로 시험했습니다.
3. **세션 복제**: 404가 나던 시간대에 다른 WAS에서 `setAttribute: Session [...] has already been invalidated` 복제 오류가 있었습니다. 하지만 404 시각과 정확히 맞지 않고, 수정 후 GET에서도 같은 세션 교체를 하는데 성공하니 이것만으로는 설명이 안 됩니다.

같은 `committed=` 로그를 개발에도 올려서 시크릿 창으로 들어가 보면 1·2번은 바로 가려질 것 같습니다.
결과가 나오면 덧붙이겠습니다.

## 10. 마치며

처음엔 L4, 그다음엔 세션 복제를 의심했는데, 결국 실마리는 "다시 엔터 치면 된다"는 사용자
쪽 증상에 있었습니다. 실패하는 요청과 성공하는 요청이 무엇이 다른지를 나란히 놓고 보니,
고칠 방향은 원인을 확정하기 전에 먼저 나왔습니다.

그리고 원인을 확정하지 못한 채 배포할 때 **`committed=` 같은 로그 한 줄을 심어 두는 것**이
생각보다 큰 도움이 됐습니다. 그 한 줄 덕분에 "POST라서"가 아니라 "에이전트가 이미 응답해서"라는
걸 알 수 있었으니까요.

SSO 에이전트를 붙이신다면 `authn()` 같은 호출 뒤에는 `response.isCommitted()`부터 확인하고,
세션 작업은 GET에서 하시길 권합니다. 그리고 `<error-page>` 경로도 한 번 열어 보세요.
404가 404가 아닐 수도 있습니다.

*(이 글은 개인 경험을 정리한 것으로, SSO 에이전트의 동작은 제품과 버전에 따라 다를 수 있습니다.
실제 적용 시 사용하는 제품의 문서를 확인하세요.)*

## 참고 링크

- [Post/Redirect/Get - Wikipedia](https://en.wikipedia.org/wiki/Post/Redirect/Get)
- [OAuth 2.0 Form Post Response Mode](https://openid.net/specs/oauth-v2-form-post-response-mode-1_0.html)
- [Jakarta Servlet - HttpServletResponse.sendRedirect](https://jakarta.ee/specifications/servlet/6.0/apidocs/jakarta.servlet/jakarta/servlet/http/httpservletresponse#sendRedirect(java.lang.String))
