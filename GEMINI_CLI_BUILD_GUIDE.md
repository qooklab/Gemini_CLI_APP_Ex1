# Gemini CLI로 만든 "업무 말투 변환기" 개발 기록

코드를 직접 짜지 않고 Gemini CLI에 말로 시켜서 웹 앱을 만들고 배포한 과정을 정리한 문서다. 같은 방식으로 만들어 보려는 사람이 무엇을 시켰고, 어디서 막혔고, 어떻게 풀렸는지 따라갈 수 있게 썼다.

- 대상 독자: Gemini CLI 같은 AI 코딩 도구로 작은 웹 앱을 만들어 보려는 사람
- 원본 대화 기록: [GEMINI_CHAT_LOG.md](GEMINI_CHAT_LOG.md)
- 기획 문서: [outline.md](outline.md)

## 이 문서의 한계

Gemini CLI는 사용자가 입력한 메시지만 PC에 남겼고 Gemini의 답변은 저장하지 않았다. 그래서 아래 내용은 두 가지를 맞춰서 재구성한 것이다.

- **내가 입력한 메시지**: 기록에 그대로 남아 있다.
- **Gemini가 한 일**: 같은 시기의 git 커밋에서 실제로 바뀐 코드를 보고 적었다.

앱을 처음 만든 2025년 12월의 대화는 기록이 없다. 그 부분은 첫 커밋에 들어 있는 파일로만 설명한다.

---

## 1. 무엇을 만들었나

하고 싶은 말을 거칠게 적으면 받는 사람에 맞는 업무용 말투로 바꿔 주는 웹 앱이다.

| 입력 | 받는 사람 | 결과 예시 |
|---|---|---|
| 이거 안 됨. 다시 해줘. | 상사 | 현재 해당 사항에 진행이 어려운 부분이 있어, 재검토를 부탁드려도 될지 여쭙습니다. |

받는 사람은 상사, 타팀 동료, 고객 세 가지 중에서 고른다.

## 2. 어떻게 동작하나

```
브라우저 (public/)
   │  POST /convert  { text, persona }
   ▼
Firebase Hosting ── rewrites ──▶ Cloud Function: business_tone_converter (functions/main.py)
                                      │  프롬프트 생성 + GEMINI_API_KEY로 호출
                                      ▼
                                 Gemini API
```

1. 사용자가 문장을 입력하고 받는 사람을 고른 뒤 "변환하기"를 누른다.
2. `public/script.js`가 `/convert`로 POST 요청을 보낸다.
3. Firebase Hosting이 `firebase.json`의 rewrites 규칙에 따라 이 요청을 Cloud Function으로 넘긴다.
4. `functions/main.py`가 받는 사람에 맞는 프롬프트를 만들어 Gemini API를 호출한다.
5. 변환된 문장을 JSON으로 돌려주고, 화면에 표시한다.

### 파일 구성

| 경로 | 역할 |
|---|---|
| `public/index.html`, `style.css`, `script.js` | 화면. 입력창, 받는 사람 버튼 3개, 변환 버튼, 결과와 복사 버튼 |
| `functions/main.py` | 서버. 프롬프트를 만들고 Gemini API를 호출하는 Cloud Function |
| `functions/requirements.txt` | 서버가 쓰는 Python 패키지 목록 |
| `firebase.json` | Hosting과 Functions 배포 설정, `/convert` 연결 규칙 |
| `.firebaserc` | 배포 대상 Firebase 프로젝트 |
| `GEMINI.md` | Gemini CLI에 주는 지침 (한국어 응답, 간결한 어조 등) |
| `outline.md` | 처음에 잡은 기획 |
| `gemini-cli-prac/` | Firebase가 만들어 준 연습용 기본 코드. 앱에서는 쓰지 않는다 |

### 기술 구성

| 구분 | 사용한 것 |
|---|---|
| 화면 | HTML, CSS, JavaScript (프레임워크 없음) |
| 서버 | Python 3.12, Firebase Cloud Functions (리전 `asia-northeast3`, 서울) |
| AI | Gemini API (`google-generativeai` 패키지) |
| 배포 | Firebase Hosting + Functions |
| API 키 보관 | Firebase Secret (`GEMINI_API_KEY`) |

기획 단계에서는 서버를 Flask로 만들 계획이었고 첫 버전도 Flask였다. 뒤에서 설명하는 API 키 문제를 고치면서 Flask를 걷어내고 Cloud Function이 요청을 직접 처리하게 바뀌었다.

---

## 3. 만든 과정

### 3-1. 첫 버전 (2025-12-03)

대화 기록은 없고 첫 커밋만 남아 있다. 이때 이미 화면 3개 파일, Flask 기반 서버, Firebase 설정, `GEMINI.md`, `outline.md`가 모두 들어 있었다.

눈여겨볼 점은 `GEMINI.md`와 `outline.md`를 먼저 만들어 두었다는 것이다. Gemini CLI는 실행할 때마다 프로젝트 폴더의 `GEMINI.md`를 읽어서 지침으로 삼는다. 응답 언어와 어조를 여기에 적어 두면 매번 다시 말할 필요가 없다.

### 3-2. 배포 설정 수정 (2026-03-17 00:31, 커밋 `830fca5`)

이때의 대화 기록도 없다. 커밋에서 바뀐 것은 두 가지다.

**화면에서 서버를 부르는 주소를 상대 경로로 바꿨다.**

```diff
- fetch('https://business-tone-converter-....a.run.app/convert', {
+ fetch('/convert', {
```

서버 주소를 코드에 직접 적어 두면 서버를 다시 배포해 주소가 바뀔 때마다 화면 코드도 고쳐야 한다. `/convert`로만 적으면 Firebase Hosting이 알아서 함수로 연결해 준다. 같은 주소에서 오는 요청이 되므로 브라우저의 교차 출처(CORS) 제한에도 걸리지 않는다.

**`firebase.json`의 함수 설정을 고쳤다.** 비밀값 항목 이름을 `secrets`에서 `secretEnvironmentVariables`로 바꾸고, 함수 진입점(`entryPoint`)으로 `business_tone_converter`를 지정했다.

### 3-3. API 키 오류와 모델 404 오류 (2026-03-17 02:32~03:31, 커밋 `ccc59b8`)

대화 기록이 남아 있는 구간이다. 한 시간 동안 메시지 10개를 주고받았다.

| 시각 | 내가 입력한 내용 | 상황 |
|---|---|---|
| 02:32 | api key 관련 부분에서 서버에서 설정 실패하고 있어 python 코드 바꾼거 확인해봐 | 서버가 API 키를 못 읽음 |
| 02:38 | 배포 까지 니가 해 | 수정 후 배포를 맡김 |
| 02:44 | firebase 배포 해달라고 | 배포가 안 돼서 다시 요청 |
| 02:54 | AI 모델과 통신 중 내부 오류가 발생했습니다. | 앱 화면에 뜬 오류를 붙여넣음 |
| 02:58 | 넵 | Gemini의 확인 질문에 답함 |
| 03:01 | 배포 까지 한거야? | 배포 여부 확인 |
| 03:17 | …404 models/gemini-1.5-flash is not found… | 모델을 찾을 수 없다는 오류 |
| 03:26 | (같은 오류) | 고쳐도 같은 오류 |
| 03:27 | …404 models/gemini-1.5-flash-latest is not found… | 모델명을 바꿔도 같은 오류 |
| 03:31 | Gemini 2 Flash 로 바꿔죠 | 모델을 직접 지정 |

문제는 두 개였고, 커밋에서 각각 이렇게 풀렸다.

**문제 1. 서버가 API 키를 읽지 못했다.**

수정 전 코드는 파일이 불려 올 때 맨 위에서 API 키를 한 번 읽었고, 함수에는 어떤 비밀값을 쓸지 적혀 있지 않았다.

```python
# 수정 전
GEMINI_API_KEY = os.environ.get("GEMINI_API_KEY")   # 파일 맨 위에서 읽음

@https_fn.on_request()                               # 비밀값 선언 없음
def business_tone_converter(req): ...
```

```python
# 수정 후
@https_fn.on_request(secrets=["GEMINI_API_KEY"])     # 이 함수가 쓸 비밀값을 선언
def business_tone_converter(req):
    api_key = os.environ.get("GEMINI_API_KEY")       # 요청을 처리할 때 읽음
```

Firebase는 함수에 `secrets=[...]`로 선언한 비밀값만 넣어 준다. 선언이 없으면 Secret에 키를 저장해 두어도 함수 안에서는 보이지 않는다.

같은 수정에서 함께 바뀐 것들이다.

- Flask와 Flask-Cors를 걷어내고 Cloud Function이 요청을 직접 처리하게 했다. CORS 헤더도 직접 붙인다.
- 서버가 뜰 때 환경 변수 전체를 로그에 찍던 디버깅 코드를 지웠다. 이 코드는 API 키까지 로그에 남길 수 있어서 지우는 게 맞다.

**문제 2. `gemini-1.5-flash` 모델을 찾을 수 없었다 (404).**

첫 버전을 만들 때 쓰던 모델이 석 달 사이에 더 이상 제공되지 않게 되었다. 모델명 뒤에 `-latest`를 붙여도 마찬가지였다. 결국 모델을 직접 지정해서 풀었고, 수정된 코드는 한 걸음 더 나아가 여러 모델을 차례로 시도한다.

```python
model_names = ['gemini-2.0-flash', 'gemini-1.5-flash', 'gemini-1.5-flash-latest']
for m_name in model_names:
    try:
        ...  # 성공하면 바로 결과를 돌려줌
    except Exception as e:
        continue  # 실패하면 다음 모델로
```

모두 실패하면 오류 메시지와 함께 지금 쓸 수 있는 모델 목록을 돌려준다. 다음에 같은 일이 생겼을 때 어떤 이름으로 바꿔야 하는지 바로 알 수 있다.

### 3-4. 모델 목록 갱신 (2026-03-19, 커밋 `887b101`)

대화 기록은 없다. 시도할 모델 목록에서 제공이 끝난 1.5 계열을 빼고 새 모델로 바꿨다.

```diff
- model_names = ['gemini-2.0-flash', 'gemini-1.5-flash', 'gemini-1.5-flash-latest']
+ model_names = ['gemini-2.5-flash', 'gemini-2.0-flash', 'gemini-3.1-pro']
```

### 3-5. 지침 파일 문의 (2026-04-25)

한 달쯤 지나 다시 열었을 때 처음에 어떻게 세팅했는지 기억이 나지 않아서 Gemini에게 물었다.

- instracution 어떤 파일 참조하고 있니?
- gemini.md 파일이 cli 사용할떄 표준인가?
- 아니 처음에 너 어떻게 만들었었는지 기억이 안나서 처음에 셋팅할때 가이드 같은게 있으면 좋을것 같아서

코드는 바뀌지 않았다. 이 문서를 쓰게 된 이유가 이 질문이다.

---

## 4. 해 보고 알게 된 것

**오류 메시지는 그대로 붙여넣는 것이 가장 빠르다.** 404 오류를 설명 없이 통째로 붙여넣었고, 그것만으로 원인을 찾았다. 오류를 말로 풀어서 전달하면 모델명 같은 결정적인 정보가 빠지기 쉽다.

**AI가 고른 모델명은 시간이 지나면 틀릴 수 있다.** AI 도구는 학습 시점에 알던 모델명을 쓴다. 이번에도 `gemini-1.5-flash`에서 `-latest`로 바꾸는 식으로 같은 계열 안에서만 맴돌았고, 사람이 "2 Flash로 바꿔"라고 지정한 뒤에 풀렸다. 모델 404가 나면 지금 제공되는 모델 목록을 직접 확인해서 알려주는 편이 낫다.

**배포는 "했다"는 말보다 결과로 확인한다.** "배포 까지 한거야?"를 물어야 했던 것처럼, 수정했다는 답과 실제 배포는 별개다. 배포 명령의 출력이나 앱 화면에서 직접 확인해야 한다.

**API 키는 코드에 적지 않고 Secret에 둔다.** 이 저장소에는 키가 들어 있지 않다. 다만 Secret에 저장하는 것으로 끝이 아니고, 함수에 `secrets=[...]` 선언이 있어야 함수가 그 값을 받는다. 이번 오류의 원인이 이것이었다.

**대화 기록은 따로 남겨야 한다.** Gemini CLI가 PC에 남긴 것은 내가 입력한 메시지뿐이었다. 과정을 나중에 다시 보려면 중요한 답변을 그때그때 파일로 저장하거나, 커밋 메시지에 무엇을 왜 바꿨는지 적어 두어야 한다.

**설정 파일과 기획 문서를 먼저 만든다.** `GEMINI.md`와 `outline.md`가 저장소에 있어서, 대화 기록이 없어도 처음 의도를 되짚을 수 있었다.

---

## 5. 직접 해 보려면

필요한 것은 Node.js, Python 3.12, Google 계정, Firebase 프로젝트(Functions를 쓰려면 Blaze 요금제), Gemini API 키다.

1. 도구를 설치한다.

   ```bash
   npm install -g @google/gemini-cli firebase-tools
   ```

2. 저장소를 받고 Firebase에 로그인한다.

   ```bash
   git clone https://github.com/qooklab/Gemini_CLI_APP_Ex1.git
   cd Gemini_CLI_APP_Ex1
   firebase login
   ```

3. `.firebaserc`의 프로젝트 ID를 자기 Firebase 프로젝트로 바꾼다.

   ```bash
   firebase use --add
   ```

4. Gemini API 키를 Secret으로 저장한다. 키는 [Google AI Studio](https://aistudio.google.com/apikey)에서 발급받는다.

   ```bash
   firebase functions:secrets:set GEMINI_API_KEY
   ```

5. 배포한다.

   ```bash
   firebase deploy
   ```

6. 고치고 싶은 것이 있으면 프로젝트 폴더에서 Gemini CLI를 실행하고 말로 시킨다.

   ```bash
   gemini
   ```

모델 404 오류가 나면 `functions/main.py`의 `model_names`를 현재 제공되는 모델로 바꾸면 된다. 오류 응답의 `available_models`에 쓸 수 있는 모델 목록이 들어 있다.

---

## 6. 남아 있는 손볼 곳

현재 코드를 읽으면서 확인한 것들이다. 동작에는 지장이 없다.

- `functions/requirements.txt`에 지금은 쓰지 않는 `Flask`, `Flask-Cors`가 남아 있다.
- 서버 쪽 빈 입력 검사가 Flask를 걷어낼 때 함께 빠졌다. 화면에서는 빈 입력을 막고 있다.
- 요청마다 사용 가능한 모델 목록을 조회한다. 실패했을 때만 조회하면 응답이 빨라진다.
- `outline.md`에는 서버가 Flask로 적혀 있어 현재 구조와 다르다.
- [outline.md](outline.md)의 향후 계획(감정 옵션, 공유 기능, 문구 저장)은 아직 만들지 않았다.
