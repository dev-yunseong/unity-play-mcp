# Unity Play MCP

![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![uGUI](https://img.shields.io/badge/uGUI-333333?style=flat-square&logo=unity&logoColor=white)
![TextMesh Pro](https://img.shields.io/badge/TextMesh%20Pro-333333?style=flat-square&logo=unity&logoColor=white)
![Newtonsoft.Json](https://img.shields.io/badge/Newtonsoft.Json-512BD4?style=flat-square&logo=dotnet&logoColor=white)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-387D35?style=flat-square&logo=nodedotjs&logoColor=white)
![MCP SDK](https://img.shields.io/badge/MCP%20SDK-222222?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-35495E?style=flat-square)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 프로젝트 개요

**Unity Play MCP** — 코딩 에이전트가 실행 중인 Unity 게임을 조작하고 상태를 읽는 도구

### 핵심 특징

- **가상 입력** — 게임 안에서 클릭과 키 입력을 처리해 테스트 중에도 개발자가 마우스와 키보드 사용 가능
- **화면 상태 확인** — 현재 장면의 GameObject 계층과 활성 상태 조회, 화면 캡처
- **게임별 확장** — 게임 프로젝트에 C# 클래스를 추가해 전용 액션 등록

[아키텍처](#아키텍처) · [동작 예시](#사용-예시) · [게임별 확장](#게임별-기능-확장) · [설치](#설치) · [에이전트 연결](#에이전트-연결) · [도구 목록](docs/observe-act-loop.md) · [문제 해결](#문제-해결)

## 아키텍처

![코딩 에이전트와 MCP 서버는 표준 입출력으로, MCP 서버와 게임 안의 Unity 패키지는 WebSocket으로 통신합니다.](docs/architecture.svg)

- [MCP 서버](mcp/src/index.ts#L27-L29) — 에이전트의 도구 호출을 [WebSocket](mcp/src/connection.ts#L113-L119)으로 게임 안의 [Unity 패키지](Packages/dev.yunseong.unityplaymcp/Runtime/AgentWebSocketServer.cs#L61-L73)에 전달

## 사용 예시
<a id="시작-버튼-입력과-로비-진입-확인"></a>

> 시작 버튼을 누르고 로비에 방 만들기 버튼이 나타나는지 확인해 줘.

![에이전트가 observe로 시작 버튼을 찾고 act_and_observe로 클릭한 뒤 로비 화면을 조회하는 과정](docs/architecture/unity-observe.svg)
<a id="게임-전용-액션-등록과-실행"></a>

## 게임별 기능 확장

![Unity 패키지가 게임 프로젝트의 액션을 찾아 등록하고 MCP 서버의 요청에 따라 실행하는 과정](docs/project-actions.svg)

- **액션 선언** — 게임 프로젝트에서 `IUnityAction`을 구현하고 `[UnityAction]`에 이름과 인자 설명 지정
- **자동 등록** — [Unity 패키지](Packages/dev.yunseong.unityplaymcp/Runtime/Actions/ActionRegistry.cs)가 구현체를 찾아 등록하고 액션 정보를 MCP 서버에 전달
- **조회와 실행** — `get_play_capabilities`로 목록 조회 후 [`perform_actions`](mcp/src/tools.ts#L1175-L1182)로 호출

### 예시) 테스트 씬 열기

`Assets/LoadTestSceneAction.cs`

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

- **호출 예시** — Build Settings에 등록된 `Lobby` 씬 지정

```json
{
  "actions": [
    { "method": "unity_action", "name": "load_test_scene", "params": ["Lobby"] }
  ]
}
```

- **반환값** — [실행기](Packages/dev.yunseong.unityplaymcp/Runtime/ActionExecutor.cs#L55)가 로딩 완료 후 활성 씬 이름 반환

[게임 전용 액션 만들기](docs/project-actions.md) · [기본 액션 목록과 교체 방법](docs/project-actions.md#기본-액션-목록)

## 테스트 전략

[![MCP 서버 테스트](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/mcp-tests.yml/badge.svg?branch=develop)](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/mcp-tests.yml)
[![Unity 테스트](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/unity-tests.yml/badge.svg?branch=develop)](https://github.com/dev-yunseong/unity-play-mcp/actions/workflows/unity-tests.yml)

- [MCP 서버 워크플로](.github/workflows/mcp-tests.yml) — Node.js 22에서 빌드 및 테스트
- **Unity 패키지** — Edit Mode와 Play Mode 테스트 실행
- [IL2CPP 빌드 테스트](.github/workflows/unity-tests.yml#L202-L262) — 빌드한 게임에 연결해 [전용 액션을 찾아 실행하고 반환값 검사](mcp/test/player-action-smoke.mjs)

## 시작하기

### 설치

- **실행 환경** — Unity 2022.3 이상, Node.js 22.14 이상
- **지원 도구** — Claude Code, Cursor, Visual Studio Code, Codex
- **Unity** — **Window > Package Manager > Add package from git URL**에서 아래 주소 입력

```text
https://github.com/dev-yunseong/unity-play-mcp.git?path=Packages/dev.yunseong.unityplaymcp#latest
```

- **버전 호환성** — Unity 패키지는 Git 태그, MCP 서버는 npm으로 설치. [릴리스 워크플로](.github/workflows/publish-mcp.yml)에서 호환 버전 확인
- **버전 고정** — URL 끝의 `latest`를 원하는 태그로 변경 · [릴리스 목록](https://github.com/dev-yunseong/unity-play-mcp/releases)

### 에이전트 연결

1. Unity에서 **Edit > Project Settings > Unity Play MCP** 열기
2. **Configuration scope**에서 프로젝트별 설정은 **Project**, 사용자별 설정은 **User** 선택
3. 에이전트 옆 **Add** 클릭 후 **Configured**가 표시되면 에이전트 재시작
4. Unity Play Mode에서 에이전트에게 현재 장면 조회 요청

- **Codex** — 기본 설정은 **User** 사용. **Project** 선택 시 `CODEX_HOME`을 프로젝트의 `.codex` 폴더로 지정한 뒤 실행
- **연결 해제** — 등록한 범위에서 **Remove** 클릭

## 문제 해결

- **최초 연결** — `npx`로 MCP 서버를 내려받기 위해 인터넷 연결 필요
- **연결 실패** — Unity Play Mode 실행 여부와 에이전트가 같은 컴퓨터에서 실행 중인지 확인
- **Update required** — Unity Play MCP 설정에서 **Update CLI** 클릭 후 에이전트 재시작

## 기여하기

[기여 가이드](CONTRIBUTING.md)

## 라이선스

MIT
