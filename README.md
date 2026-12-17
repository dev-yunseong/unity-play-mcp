# Unity Play MCP

![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-387D35?style=flat-square&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 📋 프로젝트 개요

코딩 에이전트가 실행 중인 Unity 게임을 조작하고 결과를 확인할 수 있도록 Unity 패키지와 MCP 서버를 연결합니다.

### 🎯 핵심 특징

- **가상 입력** — 게임 안에서 입력을 보내므로 개발자는 테스트 중에도 마우스와 키보드를 계속 사용할 수 있습니다.
- **결과 확인** — 입력 전후의 장면과 오브젝트 상태를 비교하고 화면을 캡처합니다.
- **게임별 확장** — 프로젝트에 작성한 C# 액션을 MCP 도구로 등록합니다.

[배포 구조](#deployment) · [동작 예시](#시작-버튼-입력과-로비-진입-확인) · [게임별 확장](#게임-전용-액션-등록과-검증) · [설치](#설치) · [에이전트 연결](#에이전트-연결) · [도구 목록](docs/observe-act-loop.md) · [문제 해결](#-문제-해결)

## 🛠 기술 스택

| 구성 요소 | 역할 |
| --- | --- |
| MCP 서버 · TypeScript, Node.js | 에이전트에 도구를 제공하고 WebSocket으로 Unity와 요청과 결과를 주고받습니다. |
| Unity 패키지 · C# | 실행 중인 게임에서 장면을 읽고 가상 입력을 처리합니다. |

## 🏗 게임 테스트 흐름

### 시작 버튼 입력과 로비 진입 확인

Unity가 클릭을 받아도 로딩이 끝나야 로비가 보입니다. Unity Play MCP는 **입력 처리 여부와 게임 상태의 변화를 따로 보고**합니다.

> 시작 버튼을 누르고 로비에 방 만들기 버튼이 나타나는지 확인해 줘. 결과 화면도 캡처해 줘.

| 단계 | 에이전트가 확인하는 내용 |
| --- | --- |
| `observe` | 현재 화면에서 시작 버튼을 찾습니다. |
| `act_and_observe` → `execution` | Unity가 버튼 입력을 받았는지 확인합니다. |
| `act_and_observe` → `outcome` | 방 만들기 버튼이 나타났는지 확인합니다. |

로딩 중이라면 시작 버튼을 다시 누르지 않고 `observe`로 화면을 다시 읽을 수 있습니다.

### 🎯 입력부터 결과 확인까지

```mermaid
sequenceDiagram
    participant A as 코딩 에이전트
    participant M as MCP 서버
    participant U as Unity
    A->>M: observe
    M->>U: 장면과 버튼 조회
    U-->>M: 화면 상태
    M-->>A: 버튼 정보
    A->>M: act_and_observe
    M->>U: 버튼 클릭 후 상태 조회
    U-->>M: 입력 처리 내역과 관찰 결과
    M-->>A: execution과 outcome
```

## 💡 입력 성공과 테스트 통과의 구분

버튼 클릭이 처리돼도 다음 장면을 관찰하지 못할 수 있습니다. 확인할 조건이나 입력 이후의 관찰 결과가 없으면 서버는 판정을 보류합니다.

```typescript
const hasExpectation = (prepared.expect.length > 0) || evidence.length > 0;
if (!hasExpectation || after === undefined) {
  return {
    status: "unknown",
    evidence,
    unmet: [...unmet, ...(hasExpectation ? [] : ["No expect or provider outcome predicate was given, so success cannot be judged."])],
  };
}
```

[결과 판정 · play-act.ts L593–600](https://github.com/dev-yunseong/unity-play-mcp/blob/1ce621eafe36a88bdfc706a727898db6444d6f7f/mcp/src/play-act.ts#L593-L600)

| 결과 | 해석 | 다음 확인 |
| --- | --- | --- |
| `confirmed` | 모든 확인 조건이 충족됨 | 관찰 근거 확인 |
| `unknown` | 판단에 필요한 정보 부족 | 조건을 지정하거나 장면 재조회 |
| `not_observed` | 기대한 변화가 관찰되지 않음 | 로딩 상태와 미충족 조건 확인 |

## 🔧 게임별 기능 확장

### 게임 전용 액션 등록과 검증

테스트 씬 열기처럼 특정 게임에서만 필요한 동작은 게임 프로젝트의 C# 클래스로 정의합니다. 클래스가 `IUnityAction`을 구현하고 `[UnityAction]`으로 이름과 인자를 선언하면 MCP 서버가 도구로 등록합니다. 액션을 추가할 때마다 SDK와 MCP 서버를 수정할 필요가 없습니다.

<a id="deployment"></a>

## 📦 배포 아키텍처

Unity 패키지는 Git 태그로 설치하고 MCP 서버는 npm에서 받습니다. 두 패키지의 버전이 다를 수 있어 릴리스 시 Unity가 요구하는 MCP 서버 버전을 함께 확인합니다.

```mermaid
flowchart TB
    A["GitHub Release 발행"] --> B["GitHub Actions · 태그와 호환 버전 검증"]
    B --> C{"MCP 코드 변경 여부"}
    C -->|변경| D["npm 패키지 무결성 확인 및 게시"]
    C -->|유지| E["기존 npm 버전 사용"]
    D --> F["latest 태그 갱신"]
    E --> F
    F -->|Git URL| G["Unity Package Manager"]
    H["npm 레지스트리"] --> I["로컬 MCP 서버"]
    D --> H
    G --> J["Unity 패키지"]
    J <-->|WebSocket| I
```

### 릴리스 검증

- **버전 확인** — 릴리스 태그와 Unity 패키지 버전을 대조하고, 에디터와 런타임에 지정된 서버 버전이 MCP 패키지 버전과 일치하는지 검사합니다.
- **중복 게시 방지** — 같은 버전이 npm에 있으면 패키지의 무결성 값을 비교합니다. 값이 같으면 기존 버전을 사용하고, 다르면 배포를 중단합니다.
- **수동 검증** — [릴리스 워크플로](.github/workflows/publish-mcp.yml)를 수동 실행하면 지정한 태그를 검사합니다. npm 게시와 `latest` 갱신은 릴리스 발행 시에만 수행합니다.

## ✅ 테스트 전략

[![MCP 서버 테스트](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/mcp-tests.yml/badge.svg?branch=develop)](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/mcp-tests.yml)
[![Unity 테스트](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/unity-tests.yml/badge.svg?branch=develop)](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/unity-tests.yml)

[MCP 서버 워크플로](.github/workflows/mcp-tests.yml)는 Node.js 22에서 서버를 빌드하고 테스트합니다. Unity에서는 Edit Mode와 Play Mode 테스트를 실행합니다.

[IL2CPP 빌드 테스트](.github/workflows/unity-tests.yml#L202-L262)에서는 빌드한 게임에 연결해 [전용 액션을 찾아 실행하고 반환값을 검사합니다](mcp/test/player-action-smoke.mjs).

## 🚀 시작하기

### 설치

- Unity 2022.3 이상과 Node.js 22.14 이상이 필요합니다.
- Claude Code, Cursor, Visual Studio Code, Codex를 지원합니다.

Unity에서 **Window > Package Manager**를 열고 **Add package from git URL**을 선택합니다. 아래 주소를 입력하세요.

```text
https://github.com/dev-yunseong/unity-play-mcp.git?path=Packages/dev.yunseong.unityplaymcp#latest
```

특정 버전이 필요하면 주소 끝의 `latest`를 해당 릴리스 태그로 바꾸세요. [릴리스 목록](https://github.com/dev-yunseong/unity-play-mcp/releases)

### 에이전트 연결

1. Unity에서 **Edit > Project Settings > Unity Play MCP**를 엽니다.
2. **Configuration scope**에서 프로젝트에만 등록하려면 **Project**, 사용자 설정에 등록하려면 **User**를 고릅니다.
3. 사용하는 에이전트 옆의 **Add**를 누릅니다. **Configured**가 표시되면 에이전트를 다시 시작합니다.
4. Unity에서 Play Mode를 시작하고 에이전트에게 “현재 장면을 읽어 줘”라고 요청합니다.

Codex를 기본 설정으로 실행한다면 **User**를 고르세요. **Project** 설정을 쓰려면 `CODEX_HOME`을 프로젝트의 `.codex` 폴더로 지정하고 Codex를 실행해야 합니다.

연결을 해제하려면 등록할 때 고른 범위에서 **Remove**를 누르세요.

### 사용하기

Play Mode에서 확인할 동작과 기대 결과를 에이전트에게 알려 주세요. 게임 상태를 읽기만 하거나, 입력을 보낸 뒤 상태가 어떻게 바뀌는지 확인할 수 있습니다. [MCP 도구 설명](docs/observe-act-loop.md)

게임 전용 액션을 등록했다면 Play Mode에서 에이전트에게 해당 액션을 실행해 달라고 요청하세요. [게임 전용 액션 만들기](docs/project-actions.md) · [기본 액션 목록과 교체 방법](docs/project-actions.md#기본-액션-목록)

## 💡 문제 해결

- **처음 연결할 때** `npx`가 MCP 서버를 내려받으므로 인터넷 연결이 필요합니다.
- **Unity에 연결되지 않을 때** Unity가 Play Mode인지, 에이전트가 Unity와 같은 컴퓨터에서 실행 중인지 확인하세요.
- **Update required가 표시될 때** Unity Play MCP 설정에서 **Update CLI**를 누른 뒤 에이전트를 다시 시작하세요.

## 🤝 기여하기

[기여 가이드](CONTRIBUTING.md)

## 📄 라이선스

MIT
