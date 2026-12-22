---
title: 채팅창에서 말로 브라우저를 조종한다 - Playwright MCP 도입기
date: 2026-08-21
categories: [AI, Testing]
tags: [playwright, mcp, ai, testing, kiro, browser-automation]
author: DAN
---

> 화면 하나 고칠 때마다 브라우저를 열고, 값을 넣고, 버튼을 누르고, 눈으로 확인합니다.
> 이 반복을 채팅 한 번으로 넘기고 싶어서 Kiro에 Playwright MCP를 붙였습니다.

공개 데모 사이트로 예를 들면, Kiro 채팅창에 이렇게 시키면 됩니다.

```text
https://demo.playwright.dev/todomvc/ 열어줘.
할 일에 "주문 화면 확인", "저장 버튼 확인"을 추가하고,
첫 번째를 완료 처리한 다음 Active 필터를 눌러서 뭐가 남는지 알려줘.
```

| 같은 화면을 다시 확인할 때 | 직접 할 때 | Playwright MCP |
|---|---|---|
| 조작 | 매번 클릭하고 입력 | "이 시나리오 다시 해봐" |
| 결과 확인 | 눈으로 보고 판단 | 화면 구조를 텍스트로 받아 확인 |
| 호출된 API, 콘솔 에러 | 개발자 도구를 따로 열어 확인 | 채팅에서 이어서 질문 |
| 테스트 코드 | 없음 | 없음 (정식 E2E는 별도) |

## 붙이는 방법

Node.js 18 이상과 Kiro IDE가 필요합니다. Kiro 채팅창에 아래를 그대로 붙여 넣으세요.

```text
.kiro/settings/mcp.json에 아래 MCP 서버를 추가해줘. 기존 설정은 유지해줘.

{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"],
      "autoApprove": [
        "browser_navigate",
        "browser_snapshot",
        "browser_take_screenshot",
        "browser_console_messages",
        "browser_network_requests"
      ]
    }
  }
}
```

MCP 상태 표시줄에 `playwright`가 연결되면 맨 위의 데모 프롬프트로 시험해 보세요.

> 페이지 이동과 조회 도구만 자동 승인했습니다. **클릭과 입력은 매번 확인**하는 편이
> 안전합니다. 저장이나 삭제 버튼을 잘못 누를 수 있기 때문입니다.
{: .prompt-warning }

자주 쓰는 옵션은 `args`에 추가합니다.

| 옵션 | 용도 |
|------|------|
| `--headless` | 브라우저 창을 띄우지 않고 실행 |
| `--browser firefox` | 사용할 브라우저 지정 |
| `--device "iPhone 15"` | 모바일 기기로 확인 |

`args`에는 `"--browser", "firefox"`처럼 옵션과 값을 따로 적습니다.

## 어떻게 버튼을 정확히 찾을까

스크린샷을 보고 좌표를 찍는 방식이 아닙니다. 화면의 **접근성 트리**를 텍스트로 읽습니다.
위 데모 사이트에서 첫 번째 할 일을 완료 처리한 뒤 실제로 받은 내용의 일부입니다.

```yaml
- listitem [ref=e19]:
  - generic [ref=e20]:
    - checkbox "Toggle Todo" [checked] [active] [ref=e21]
    - generic [ref=e22]: 주문 화면 확인
    - button "Delete" [ref=e37]: ×
```

AI는 `e21` 같은 번호로 요소를 지목합니다. 그래서 이미지를 해석하는 모델이 없어도
동작합니다. 조작할 때마다 실행한 Playwright 코드도 함께 돌려줍니다.

```js
await page.getByRole('listitem').filter({ hasText: '주문 화면 확인' }).getByLabel('Toggle Todo').click();
```

나중에 정식 E2E 테스트를 만들 때 이 코드를 출발점으로 삼을 수 있습니다.

## 실무에서는 이렇게 씁니다

제가 맡은 프로젝트에는 엔터프라이즈 웹 프레임워크로 만든 그리드와 팝업 화면이 많습니다.
특히 쓸모 있었던 세 가지입니다. 화면 이름과 값은 가상의 예시입니다.

**입력 검증**

```text
주문 등록 화면에서 주문번호를 빈칸으로 두고 저장 버튼을 눌러봐.
필수값 에러 메시지가 뜨는지 확인해줘.
```

**여러 단계 시나리오**

```text
1. http://localhost:8080/orders 열어줘
2. 조회 버튼 클릭
3. 그리드에 데이터 나오면 첫 번째 행 클릭
4. 상세 팝업이 열리는지 확인
5. 팝업 안의 주문번호 값을 알려줘
```

**API 호출 확인**

```text
저장 버튼을 누를 때 어떤 API가 호출되는지 네트워크 요청 목록을 보여줘
```

## 이럴 때는 맞지 않습니다

- **CI에서 돌릴 회귀 테스트:** 대화하며 확인하는 용도입니다. 정식 E2E 테스트를 대신하지 못합니다.
- **복잡한 커스텀 컴포넌트:** 접근성 트리에 이름이 없으면 요소를 못 찾기도 합니다.
  이때는 "현재 화면 스냅샷을 보여줘"로 어떤 이름으로 보이는지 먼저 확인합니다.
- **아주 긴 시나리오:** 세션이 끊기면 처음부터 다시 해야 하니 몇 단계로 나눕니다.
- **운영 계정이 필요한 화면:** 테스트 계정만 쓰고, 채팅창에 비밀번호를 남기지 않습니다.

## 어디까지 맡기고 계신가요?

저는 개발 중에 "이거 한번 확인해볼까?" 싶은 순간에 주로 씁니다. 다만
**접근성 트리에 잘 안 잡히는 커스텀 컴포넌트**는 여전히 까다롭습니다. 비슷한 화면을
다루고 계신다면 어떻게 하시는지 댓글로 알려 주세요.

*(데모는 Playwright MCP 0.0.88로 확인했습니다. 옵션과 출력은 버전에 따라 달라질 수 있습니다.)*

## 참고 링크

- [Playwright MCP 공식 GitHub](https://github.com/microsoft/playwright-mcp)
- [Kiro MCP 설정 가이드](https://kiro.dev/docs/mcp/configuration/)
- [Playwright 공식 문서](https://playwright.dev/)
