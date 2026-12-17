# 업무 말투 변환기 (Business Tone Converter)

하고 싶은 말을 거칠게 적으면 받는 사람에 맞는 업무용 말투로 바꿔 주는 웹 앱이다. 코드를 직접 짜지 않고 Gemini CLI에 말로 시켜서 만들고 Firebase에 배포했다.

| 입력 | 받는 사람 | 결과 예시 |
|---|---|---|
| 이거 안 됨. 다시 해줘. | 상사 | 현재 해당 사항에 진행이 어려운 부분이 있어, 재검토를 부탁드려도 될지 여쭙습니다. |

받는 사람은 상사, 타팀 동료, 고객 중에서 고른다.

## 구조

```
브라우저 (public/)
   │  POST /convert  { text, persona }
   ▼
Firebase Hosting ── rewrites ──▶ Cloud Function: business_tone_converter (functions/main.py)
                                      │  프롬프트 생성 + GEMINI_API_KEY로 호출
                                      ▼
                                 Gemini API
```

| 구분 | 사용한 것 |
|---|---|
| 화면 | HTML, CSS, JavaScript (프레임워크 없음) |
| 서버 | Python 3.12, Firebase Cloud Functions (리전 `asia-northeast3`, 서울) |
| AI | Gemini API (`google-generativeai` 패키지) |
| 배포 | Firebase Hosting + Functions |
| API 키 보관 | Firebase Secret (`GEMINI_API_KEY`) |

API 명세, 동작 원리, 운영 방법은 [SERVER_SPEC.md](SERVER_SPEC.md)에 있다.

## 파일 구성

| 경로 | 역할 |
|---|---|
| `public/` | 화면. 입력창, 받는 사람 버튼 3개, 변환 버튼, 결과와 복사 버튼 |
| `functions/main.py` | 서버. 프롬프트를 만들고 Gemini API를 호출하는 Cloud Function |
| `functions/requirements.txt` | 서버가 쓰는 Python 패키지 목록 |
| `firebase.json` | Hosting과 Functions 배포 설정, `/convert` 연결 규칙 |
| `.firebaserc` | 배포 대상 Firebase 프로젝트 |
| `GEMINI.md` | Gemini CLI에 주는 지침 (한국어 응답, 간결한 어조 등) |
| `gemini-cli-prac/` | Firebase가 만들어 준 연습용 기본 코드. 앱에서는 쓰지 않는다 |

## 문서

| 문서 | 내용 |
|---|---|
| [SERVER_SPEC.md](SERVER_SPEC.md) | 서버 스펙, 구조, 동작 원리, API 명세, 운영, 알려진 한계 |
| [GEMINI_CLI_BUILD_GUIDE.md](GEMINI_CLI_BUILD_GUIDE.md) | Gemini CLI로 만든 과정과 막혔던 지점 |
| [GEMINI_CLI_TUTORIAL.html](GEMINI_CLI_TUTORIAL.html) | 같은 과정을 따라 해 보는 실습 교안 |
| [GEMINI_CHAT_LOG.md](GEMINI_CHAT_LOG.md) | Gemini CLI에 입력한 메시지 원본 기록 |
| [outline.md](outline.md) | 처음에 잡은 기획. 서버가 Flask로 적혀 있어 현재 구조와 다르다 |
| [Google Docs 문서](https://docs.google.com/document/d/1SeZV4SlJQrldLENUxrlCCT_KjuKYi4j8lHjmF3qx_Rw/edit?usp=drivesdk) | 이전 README에 있던 링크 |

## 시작하기

필요한 것은 Node.js, Python 3.12, Google 계정, Gemini API 키, Firebase 프로젝트다.

Firebase 프로젝트는 Blaze(종량제) 요금제여야 한다. 무료 요금제(Spark)로는 Hosting만 쓸 수 있고, 이 앱의 서버가 쓰는 Cloud Functions와 Secret Manager는 쓸 수 없다. Blaze에도 무료 사용량이 포함되어 있다. 한도는 [Firebase 요금 페이지](https://firebase.google.com/pricing)에서 확인한다.

1. 도구를 설치한다.

   ```bash
   npm install -g firebase-tools
   ```

2. 저장소를 받고 Firebase에 로그인한다.

   ```bash
   git clone https://github.com/qooklab/Gemini_CLI_APP_Ex1.git
   cd Gemini_CLI_APP_Ex1
   firebase login
   ```

3. 배포할 Firebase 프로젝트를 고른다.

   ```bash
   firebase use --add
   ```

4. Gemini API 키를 Secret으로 저장한다. 키는 [Google AI Studio](https://aistudio.google.com/apikey)에서 발급받는다. 아래 명령을 글자 그대로 실행하고, 값을 묻는 입력 창이 뜨면 키를 붙여 넣는다.

   ```bash
   firebase functions:secrets:set GEMINI_API_KEY
   ```

5. 배포한다.

   ```bash
   firebase deploy
   ```

API 키 교체 방법과 자주 만나는 오류는 [SERVER_SPEC.md의 운영 항목](SERVER_SPEC.md#6-운영)에 있다.

## 현재 상태 (2026-12-18)

- 코드는 2026-03-19 이후 바뀌지 않았다. 모델은 `gemini-2.5-flash`, `gemini-2.0-flash`, `gemini-3.1-pro` 순서로 시도한다.
- Firebase 프로젝트 `jemini-cli-1127-3b7cf`의 결제가 꺼져 있다. 이 때문에 API 키 교체가 403 오류로 실패했고, 결제를 다시 켜기 전에는 함수 재배포도 할 수 없다.
- 배포되어 있는 앱이 지금 정상 동작하는지는 확인하지 않았다.

## 앞으로 할 일

- 서버의 알려진 한계 손보기. 목록은 [SERVER_SPEC.md](SERVER_SPEC.md#7-알려진-한계)에 있다.
- [outline.md](outline.md)의 확장 계획: 감정 옵션(정중하게, 단호하게), 메신저로 공유하기, 자주 쓰는 문구 저장. 아직 만들지 않았다.
