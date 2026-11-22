# Day 5 배포 자료 정리: OpenClaw·Hermes 개인 PC 설치 가이드

> 참고 자료: [OpenClaw·Hermes 설치 가이드 PDF](../네이버클라우드_강의자료/Day-5_배포자료_OpenClaw-Hermes-설치가이드_v3_marp.pdf) · 원본 35쪽
>
> 기준: 강의 자료의 2026. 11. 14. 확인 내용. **수업 후 개인 PC·개인 계정·개인 비용으로 하는 선택 실습**이다.
>
> 아래는 강의 절차의 기록이다. 설치·모델명·요금·인증 방식의 현재 유효성을 보장하지 않으며, 실행 전 각 공식 설치 문서와 설치 버전의 도움말을 확인한다. 이 문서 작성 중 도구 설치·계정 연결·메시지 전송은 수행하지 않았다.

**학습 목표**: 에이전트와 모델을 구분하고, 같은 에이전트에서 모델을 바꾸며, Telegram 연결과 종료 절차를 이해한다.

## 1. 전체 흐름과 준비물

`공통 계정·키 준비 → OpenClaw → Hermes → 같은 질문 비교 → 게이트웨이 종료·키 정리`

| 구분 | 준비 |
| --- | --- |
| PC | Windows 10·11 또는 macOS, 개인 실습 환경 |
| 스마트폰 | Telegram 앱 |
| Claude 연결 | 개인 Anthropic API 계정·사용 한도 |
| 무료 모델 비교 | OpenRouter 계정·사용 가능한 모델 확인 |
| 메신저 | 개인 Telegram 봇과 본인의 숫자 User ID |
| 시간 | 강의 기준 도구당 약 40~60분 |

강의는 수업 팀 Claude 구독 로그인을 외부 에이전트에 재사용하지 않고 개인 API 키를 사용하도록 안내한다. API 과금과 구독 사용량을 혼동하지 않는다.

## 2. Part 1 — 공통 준비

### 2.1 API 키와 OAuth

| 방식 | 강의 설명 | 확인할 점 |
| --- | --- | --- |
| API 키 | 공급자에서 키 발급 후 도구에 등록 | 별도 사용량 과금·한도·보관 |
| OAuth | 브라우저에서 계정 로그인·연결 승인 | 어느 계정·권한·사용량을 연결하는지 |

개인 계정의 인증도 제공자가 허용하는 경로로만 연결한다. 모델에게 “어떤 모델이야?”라고 묻는 답만으로 설정을 확인하지 말고 설정 화면·모델 목록도 확인한다.

### 2.2 Anthropic·OpenRouter 준비

1. 개인 계정으로 공급자 콘솔에 로그인한다.
2. API 사용 결제·한도를 확인하고 테스트 키를 발급한다.
3. OpenRouter에서는 사용할 모델을 확인하고 모델 식별자를 기록한다.
4. 강의의 무료 모델 예시는 `회사/모델:free` 형식이다. 목록과 제한은 실행 시점에 확인한다.

키는 이 저장소·채팅·화면 캡처에 넣지 않는다. 개인 비밀 저장소에서 관리하고 비교표에는 키 대신 공급자·모델 이름만 적는다.

### 2.3 Telegram 봇과 숫자 ID

1. 공식 `@BotFather` 계정을 확인하고 `/newbot`으로 봇을 만든다.
2. 표시 이름과 봇 username을 구분한다. 강의 예시 username은 `_bot`으로 끝난다.
3. 발급된 봇 토큰을 안전하게 보관한다.
4. 강의에서 안내한 ID 조회 방법으로 본인의 **숫자 User ID**를 확인한다.
5. 본인 봇 대화에서 START를 누른다.

| 값 | 용도 |
| --- | --- |
| 봇 username | 봇을 찾아 대화를 열기 |
| 봇 토큰 | 프로그램이 봇 메시지를 주고받도록 인증 |
| 본인 숫자 User ID | 허용 사용자 제한 |

동일한 봇 토큰을 두 에이전트가 동시에 사용하지 않는다. 도구별 봇을 따로 만들거나 한쪽 게이트웨이를 종료하고 전환한다.

## 3. Part 2 — OpenClaw

### STEP 2-1. 설치

강의의 Windows PowerShell 예시:

```powershell
Invoke-WebRequest -UseBasicParsing https://openclaw.ai/install.ps1 | Invoke-Expression
```

macOS 예시:

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

원격 스크립트를 즉시 실행하는 형태이므로 공식 출처·내용·권한을 먼저 확인한다. 위 명령은 실행 기록이 아니다. 설치 후 터미널을 새로 열고 확인한다.

```text
openclaw gateway status
```

### STEP 2-2. 개인 Claude API 연결

```text
openclaw onboard
openclaw models list --provider anthropic
```

마법사에서 강의의 `Anthropic API key` 방식을 선택한다. Claude CLI 로그인 재사용 항목으로 수업 계정을 가져오지 않는다. 공급자·모델 목록과 오류를 확인한다.

### STEP 2-3. OpenRouter로 전환

```text
openclaw onboard --auth-choice openrouter-api-key
openclaw models set openrouter/<회사>/<모델>:free
```

이 명령의 `<회사>`·`<모델>`은 실제 식별자로 바꿔야 하는 설명용 자리다. 강의에는 OpenRouter OAuth 대안도 있다.

```text
openclaw onboard --auth-choice openrouter-oauth
```

개인 Claude로 돌아갈 때는 `openclaw models set anthropic/<실제 모델명>`을 사용한다. 키 문자열을 모델명 위치에 넣지 않는다.

### STEP 2-4. Telegram 연결과 승인

강의의 토큰 등록 형태는 `openclaw channels add --channel telegram --token <봇 토큰>`이다. 토큰이 셸 기록·화면 공유에 남지 않도록 설치 버전이 제공하는 비밀 입력 경로를 사용한다.

```text
openclaw gateway install
openclaw gateway start
openclaw channels status --probe
openclaw pairing list telegram
```

1. 본인이 봇에게 시험 메시지를 보낸다.
2. 연결 요청이 본인 것인지 숫자 ID로 확인한다.
3. `openclaw pairing approve telegram <연결 코드>`로 승인한다.
4. 휴대폰 질문에 응답하는지 확인한다.

모르는 사용자의 요청은 승인하지 않는다. 강의 기준 연결 코드는 만료될 수 있으므로 오래된 코드는 새 요청으로 확인한다.

### STEP 2-5. 점검과 종료

```text
openclaw security audit
openclaw gateway status
openclaw gateway stop
```

강의의 관리 화면 명령은 `openclaw dashboard`다. 게이트웨이를 공개 인터넷에 노출하기 전 접근 범위와 격리를 확인한다.

## 4. Part 3 — Hermes Agent

### STEP 3-1. 설치

강의의 Windows PowerShell 예시:

```powershell
Invoke-Expression (Invoke-RestMethod https://hermes-agent.nousresearch.com/install.ps1)
```

macOS 예시:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.zshrc
```

설치 출처·실행 환경을 확인하고 터미널을 새로 연다.

```text
hermes doctor
```

설치 경고가 발생하면 원인·출처를 확인한다. 보안 프로그램을 일괄 해제하지 않는다.

### STEP 3-2. 기존 로그인 가져오기 끄기

```text
hermes config set auth.adopt_external_logins false
hermes model
```

강의의 순서는 자동 로그인 가져오기를 끈 뒤 `Anthropic → API key`를 선택하는 것이다. 명령을 지원하지 않으면 공식 설정 문서에서 동일한 옵션을 확인한다.

| 환경 | 강의의 설정 위치 |
| --- | --- |
| macOS | ~/.hermes/ |
| Windows | %LOCALAPPDATA%/hermes/ |

`config.yaml`, `.env`는 개인 설정이다. 키 파일을 Git에 추가하지 않는다.

### STEP 3-3. OpenRouter 전환

`hermes model`에서 OpenRouter와 사용할 모델을 고른다. 강의에는 `hermes auth add openrouter --type oauth` 대안도 안내되어 있다. 무료 모델이라고 무제한이라고 가정하지 않는다.

**확인**: 선택된 공급자·모델, 응답 여부, 사용 한도. 대화 질문에 대한 자기소개만으로 모델 확인을 끝내지 않는다.

### STEP 3-4. Telegram

```text
hermes gateway setup
hermes gateway
```

마법사에 본인 봇 토큰과 숫자 User ID를 입력한다. 강의의 환경변수 이름은 `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS`이며 값은 개인 비밀 저장소에서 관리한다.

상주 실행이 필요할 때의 강의 명령:

```text
hermes gateway install
hermes gateway start
hermes gateway status
```

연결 요청은 본인 것만 확인해 승인한다. 모두 허용하는 설정이나 승인 생략 모드는 쓰지 않는다.

### STEP 3-5. 점검과 종료

```text
hermes status
hermes doctor
hermes pairing list
hermes gateway stop
```

기본 게이트웨이는 관리자·root 권한으로 실행하지 않는다는 강의 안내를 따른다. 이 개인 실습과 [Day 7의 실제 프로젝트 운영 구성](../Day7/Day7_프로젝트_만들기_정리.md)은 별도 환경이다.

## 5. Part 4 — 같은 질문으로 비교

다음은 가상의 일정·예산 요청이다.

1. 경주 1박 2일, 8명, 1인 7만 원의 시간표 요청.
2. 같은 일정의 1인 예산표와 예산 초과 시 조정 요청.
3. 비가 올 때 바꿀 장소 2곳을 이어서 요청.

| 비교 | OpenClaw+Claude | OpenClaw+비교 모델 | Hermes+Claude | Hermes+비교 모델 |
| --- | --- | --- | --- | --- |
| 정확성·계산 | 직접 기록 | 직접 기록 | 직접 기록 | 직접 기록 |
| 앞 대화 연결 | 직접 기록 | 직접 기록 | 직접 기록 | 직접 기록 |
| 응답 시간 | 직접 기록 | 직접 기록 | 직접 기록 | 직접 기록 |
| 실제 사용량·비용 | 직접 기록 | 직접 기록 | 직접 기록 | 직접 기록 |

총예산 56만 원과 1인 예산 7만 원을 구분한다. 장소·영업 정보의 실제 유효성은 별도로 확인한다. 결과를 미리 채워 특정 모델이 낫다고 단정하지 않는다.

## 6. 종료 체크리스트

- [ ] 두 도구의 게이트웨이를 종료하고 상태를 확인했다.
- [ ] 더 쓰지 않는 개인 Anthropic·OpenRouter 테스트 키를 폐기했다.
- [ ] 필요 없는 Telegram 봇 토큰을 BotFather에서 폐기·갱신했다.
- [ ] 키를 적은 임시 메모·화면 캡처를 정리했다.
- [ ] 저장소에 .env·키·로그인 정보가 없는지 확인했다.

개인 테스트 키만 대상으로 한다. 운영 중인 뉴쓱 프로젝트의 키나 봇은 이 체크리스트를 이유로 정리하지 않는다.

## 7. FAQ와 공식 자료

| 증상 | 확인 |
| --- | --- |
| 명령을 찾지 못함 | 터미널 재시작·설치 로그·실행 경로 |
| 크레딧 부족 | 연결 계정·API 사용 한도 |
| 비교 모델 응답 제한 | 공급자 상태·모델 지원·사용 제한 |
| 봇 무응답 | START·게이트웨이·허용 사용자·연결 승인 |
| Telegram 401 | 토큰 오타·폐기 여부 |
| Telegram 409 | 같은 봇 토큰의 중복 실행 |
| 허용되지 않은 사용자 | @username 대신 숫자 User ID인지 확인 |
| Hermes가 수업 로그인 사용 | 외부 로그인 가져오기 옵션·선택 계정 확인 |

원본이 안내하는 공식 자료:

- [OpenClaw 설치](https://docs.openclaw.ai/install), [소스](https://github.com/openclaw/openclaw)
- [Hermes 문서](https://hermes-agent.nousresearch.com/docs), [소스](https://github.com/NousResearch/hermes-agent)

[전체 정리 현황](../README.md) · [Day 5 이론](Day5_이론_정리.md)
