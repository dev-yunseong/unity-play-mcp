# Unity Play MCP

![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-387D35?style=flat-square&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 프로젝트 개요

코딩 에이전트가 실행 중인 Unity 게임을 조작하고 게임 상태를 읽을 수 있도록 Unity 패키지와 MCP 서버를 만들었습니다.

### 핵심 특징

- **가상 입력** — 게임 안에서 입력을 보내므로 개발자는 테스트 중에도 마우스와 키보드를 계속 사용할 수 있습니다.
- **결과 확인** — 입력 전후의 장면과 오브젝트 상태를 비교하고 화면을 캡처합니다.
- **게임별 확장** — 게임 프로젝트에 C# 액션을 추가하면 에이전트가 이름으로 호출할 수 있습니다.

[아키텍처](#아키텍처) · [동작 예시](#시작-버튼-입력과-로비-진입-확인) · [게임별 확장](#게임-전용-액션-등록과-실행) · [설치](#설치) · [에이전트 연결](#에이전트-연결) · [도구 목록](docs/observe-act-loop.md) · [문제 해결](#문제-해결)

## 아키텍처

![코딩 에이전트와 MCP 서버는 표준 입출력으로, MCP 서버와 게임 안의 Unity 패키지는 WebSocket으로 요청과 결과를 주고받습니다.](docs/architecture.svg)

[MCP 서버](mcp/src/index.ts#L27-L29)는 에이전트의 도구 호출을 받아 실행 중인 게임 안의 [Unity 패키지](Packages/dev.yunseong.unityplaymcp/Runtime/AgentWebSocketServer.cs#L61-L73)에 [WebSocket](mcp/src/connection.ts#L113-L119)으로 명령을 보냅니다.<br>
Unity 패키지는 가상 입력을 처리하고 장면과 오브젝트 상태를 MCP 서버에 돌려줍니다.

## 사용 예시

### 시작 버튼 입력과 로비 진입 확인

> 시작 버튼을 누르고 로비에 방 만들기 버튼이 나타나는지 확인해 줘.

```mermaid
sequenceDiagram
    participant A as 코딩 에이전트
    participant M as MCP 서버
    participant U as Unity
    A->>M: observe
    M->>U: 현재 장면 조회
    U-->>M: 화면 상태
    M-->>A: 시작 버튼 정보
    A->>M: act_and_observe
    M->>U: 시작 버튼 클릭 후 장면 조회
    U-->>M: 입력 처리 내역과 화면 상태
    M-->>A: 클릭 처리 여부와 방 만들기 버튼 관찰 결과
```

에이전트는 방 만들기 버튼이 보이지 않으면 시작 버튼을 다시 누르지 않고 `observe`로 화면을 다시 확인할 수 있습니다.

## 게임별 기능 확장

### 게임 전용 액션 등록과 실행

![Unity 패키지가 게임 프로젝트의 액션을 찾아 등록하고 MCP 서버의 요청에 따라 실행하는 과정](docs/project-actions.svg)

[Unity 패키지](Packages/dev.yunseong.unityplaymcp/Runtime/Actions/ActionRegistry.cs)가 게임 프로젝트의 `IUnityAction` 구현체를 찾아 등록합니다.<br>
에이전트는 `get_play_capabilities`로 액션 목록을 조회하고 [`perform_actions`](mcp/src/tools.ts#L1175-L1182)로 실행합니다.

### 예시) 테스트 씬 열기

SDK와 MCP 서버를 수정할 필요 없이 게임 프로젝트에 `Assets/LoadTestSceneAction.cs`를 추가합니다.

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityPlayMcp;
using UnityPlayMcp.Protocol.Dto;

[UnityAction("load_test_scene", "Load a scene included in Build Settings.", "[scene: string]")]
public sealed class LoadTestSceneAction : IUnityAction
{
    public IEnumerator Execute(int id, List<object> parameters, Action<ActionResultDto> completed)
    {
        if (parameters.Count != 1 || !(parameters[0] is string scene)
            || string.IsNullOrWhiteSpace(scene) || !Application.CanStreamedLevelBeLoaded(scene))
        {
            completed(ActionResultDto.Failure(id, "Pass a scene name from Build Settings."));
            yield break;
        }

        yield return SceneManager.LoadSceneAsync(scene, LoadSceneMode.Single);
        completed(ActionResultDto.Success(id, SceneManager.GetActiveScene().name));
    }
}
```

Build Settings에 등록된 `Lobby` 씬을 여는 `perform_actions` 호출 예시입니다.

```json
{
  "actions": [
    { "method": "unity_action", "name": "load_test_scene", "params": ["Lobby"] }
  ]
}
```

[실행기](Packages/dev.yunseong.unityplaymcp/Runtime/ActionExecutor.cs#L55)가 `Execute`를 호출하면 씬 로딩이 끝난 뒤 활성 씬 이름을 반환합니다.

[게임 전용 액션 만들기](docs/project-actions.md) · [기본 액션 목록과 교체 방법](docs/project-actions.md#기본-액션-목록)

## 테스트 전략

[![MCP 서버 테스트](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/mcp-tests.yml/badge.svg?branch=develop)](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/mcp-tests.yml)
[![Unity 테스트](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/unity-tests.yml/badge.svg?branch=develop)](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/unity-tests.yml)

[MCP 서버 워크플로](.github/workflows/mcp-tests.yml)는 Node.js 22에서 서버를 빌드하고 테스트합니다.<br>
Unity에서는 Edit Mode와 Play Mode 테스트를 실행합니다.

[IL2CPP 빌드 테스트](.github/workflows/unity-tests.yml#L202-L262)에서는 빌드한 게임에 연결해 [전용 액션을 찾아 실행하고 반환값을 검사합니다](mcp/test/player-action-smoke.mjs).

## 시작하기

### 설치

- Unity 2022.3 이상과 Node.js 22.14 이상이 필요합니다.
- Claude Code, Cursor, Visual Studio Code, Codex를 지원합니다.

Unity에서 **Window > Package Manager**를 열고 **Add package from git URL**을 선택합니다.<br>
아래 주소를 입력하세요.

```text
https://github.com/dev-yunseong/unity-play-mcp.git?path=Packages/dev.yunseong.unityplaymcp#latest
```

Unity 패키지는 Git 태그로 설치하고 MCP 서버는 npm에서 받습니다. [릴리스 워크플로](.github/workflows/publish-mcp.yml)에서 두 패키지의 호환 버전을 확인합니다.

특정 버전이 필요하면 주소 끝의 `latest`를 해당 릴리스 태그로 바꾸세요. [릴리스 목록](https://github.com/dev-yunseong/unity-play-mcp/releases)

### 에이전트 연결

1. Unity에서 **Edit > Project Settings > Unity Play MCP**를 엽니다.
2. **Configuration scope**에서 프로젝트에만 등록하려면 **Project**, 사용자 설정에 등록하려면 **User**를 고릅니다.
3. 사용하는 에이전트 옆의 **Add**를 누릅니다. **Configured**가 표시되면 에이전트를 다시 시작합니다.
4. Unity에서 Play Mode를 시작하고 에이전트에게 “현재 장면을 읽어 줘”라고 요청합니다.

Codex를 기본 설정으로 실행한다면 **User**를 고르세요.<br>
**Project** 설정을 쓰려면 `CODEX_HOME`을 프로젝트의 `.codex` 폴더로 지정하고 Codex를 실행해야 합니다.

연결을 해제하려면 등록할 때 고른 범위에서 **Remove**를 누르세요.

## 문제 해결

- **처음 연결할 때** `npx`가 MCP 서버를 내려받으므로 인터넷 연결이 필요합니다.
- **Unity에 연결되지 않을 때** Unity가 Play Mode인지, 에이전트가 Unity와 같은 컴퓨터에서 실행 중인지 확인하세요.
- **Update required가 표시될 때** Unity Play MCP 설정에서 **Update CLI**를 누른 뒤 에이전트를 다시 시작하세요.

## 기여하기

[기여 가이드](CONTRIBUTING.md)

## 라이선스

MIT
