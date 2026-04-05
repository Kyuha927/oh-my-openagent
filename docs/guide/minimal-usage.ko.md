# 최소 적용 사용법

이 문서는 `oh-my-openagent`를 **처음 도입할 때 꼭 필요한 부분만** 남긴 안내서입니다.

## 브랜치 전략

- 기본 브랜치에서 바로 넓게 손대지 않는다.
- 최소 적용만 별도 브랜치에서 관리한다.
- 이 브랜치에서는 설치, 연결, 검증, 실행만 우선 확인한다.

## 처음에 필요한 것

1. `OpenCode`가 설치되어 있어야 한다.
2. `oh-my-opencode` 패키지를 설치해야 한다.
3. OpenCode 설정에 플러그인을 등록해야 한다.
4. `doctor`로 상태를 점검해야 한다.
5. `run` 또는 `ultrawork`로 실제 작업을 시작한다.

## 가장 짧은 설치 흐름

```bash
bunx oh-my-opencode install
```

설치 후에는 안내에 따라 인증과 모델 연결을 마친다.

## 최소 설정 포인트

설정 파일에서 먼저 확인할 것은 플러그인 이름이다.

- 새 이름: `oh-my-openagent`
- 이전 이름: `oh-my-opencode`

설정은 가능하면 새 이름으로 맞춘다.
레거시 이름은 이전 설치 호환용으로만 본다.

## 검증 순서

```bash
bunx oh-my-opencode doctor
```

점검에서 확인할 항목은 다음이다.

- 설치가 정상인지
- 플러그인 로딩이 되는지
- 모델 설정이 깨지지 않았는지
- 레거시 이름 경고가 있는지

## 실제 사용 순서

가장 단순한 사용법은 둘 중 하나다.

```bash
bunx oh-my-opencode run "작업 지시"
```

또는 OpenCode 안에서:

```text
ultrawork
```

## 처음에는 건드리지 않아도 되는 것

최소 적용 단계에서는 아래 항목을 생략해도 된다.

- 커스텀 agent 추가
- hook 세부 조정
- tool 확장
- MCP 추가
- 고급 model 매핑
- background task 튜닝

이 항목들은 기본 흐름이 안정된 뒤에 붙인다.

## 코드에서 봐야 할 파일

- `src/index.ts`
- `src/cli/cli-program.ts`
- `src/plugin-interface.ts`
- `docs/guide/installation.md`
- `docs/guide/overview.md`

## 한 줄 요약

이 프로젝트를 처음 적용할 때는
**설치 -> 플러그인 등록 -> doctor -> run/ultrawork**
순서만 잡으면 된다.
