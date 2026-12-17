# 서버 스펙과 구조

업무 말투 변환기의 서버가 지금 어떻게 구성되어 있고 어떤 원리로 동작하는지 적은 문서다. 2026-12-18 기준 저장소의 코드와 설정 파일을 읽고 확인한 내용만 적었다. 만든 과정은 [GEMINI_CLI_BUILD_GUIDE.md](GEMINI_CLI_BUILD_GUIDE.md)에 있다.

## 1. 한눈에 보기

| 항목 | 값 | 근거 |
|---|---|---|
| 서버 형태 | Firebase Cloud Functions의 HTTP 함수 1개 | `functions/main.py` |
| 함수 이름 | `business_tone_converter` | `functions/main.py` |
| 런타임 | Python 3.12 (`python312`) | `firebase.json` |
| 리전 | `asia-northeast3` (서울) | `functions/main.py`의 `set_global_options` |
| 공개 경로 | `POST /convert` | `firebase.json`의 rewrites |
| 화면 배포 | Firebase Hosting, `public/` 폴더 | `firebase.json` |
| AI 호출 | Gemini API, `google-generativeai` 패키지 | `functions/requirements.txt` |
| 비밀값 | Firebase Secret `GEMINI_API_KEY` | `functions/main.py`의 `secrets=[...]` |
| Firebase 프로젝트 | `jemini-cli-1127-3b7cf` | `.firebaserc` |
| 필요한 요금제 | Blaze (종량제) | Functions와 Secret Manager가 요구 |

메모리, 제한 시간, 최대 인스턴스 수는 코드에서 지정하지 않았다. Firebase 기본값으로 동작한다.

데이터베이스, 로그인, 사용자별 저장 기능은 없다. 서버는 요청을 받아 Gemini에 넘기고 결과를 돌려주는 일만 한다.

## 2. 구조

```
브라우저
  │  ① GET /            화면 파일 요청
  │  ② POST /convert    { text, persona }
  ▼
Firebase Hosting  (public/ 폴더를 서비스)
  │  /convert 는 rewrites 규칙에 따라 함수로 전달
  │  그 밖의 경로는 index.html 로 응답
  ▼
Cloud Function: business_tone_converter  (functions/main.py)
  │  ③ Secret 에서 GEMINI_API_KEY 읽기
  │  ④ 받는 사람에 맞는 프롬프트 만들기
  │  ⑤ 모델을 차례로 시도
  ▼
Gemini API
```

구성 요소는 세 개다.

| 구성 요소 | 파일 | 하는 일 |
|---|---|---|
| 화면 | `public/index.html`, `style.css`, `script.js` | 문장과 받는 사람을 입력받아 `/convert`로 보내고 결과를 보여 준다 |
| 연결 | `firebase.json` | `/convert` 요청을 함수로 넘긴다 |
| 서버 | `functions/main.py` | 프롬프트를 만들고 Gemini API를 호출한다 |

## 3. 동작 원리

### 3-1. 화면과 서버를 같은 주소로 묶는다

`public/script.js`는 서버 주소를 적지 않고 `/convert`라는 상대 경로로 요청한다. Firebase Hosting이 이 경로로 온 요청을 함수로 넘겨 준다.

```json
"rewrites": [
  { "source": "/convert", "function": "business_tone_converter" },
  { "source": "**", "destination": "/index.html" }
]
```

이렇게 하면 얻는 것이 두 가지다.

- 함수를 다시 배포해 함수 주소가 바뀌어도 화면 코드를 고칠 필요가 없다.
- 화면과 서버가 같은 주소에 있으므로 브라우저의 교차 출처(CORS) 제한에 걸리지 않는다.

### 3-2. API 키는 서버에서만 읽는다

Gemini API 키는 코드에도 저장소에도 없다. Firebase Secret에 저장되어 있고, 함수가 실행될 때 환경 변수로 전달된다.

```python
@https_fn.on_request(secrets=["GEMINI_API_KEY"])     # 이 함수가 쓸 비밀값을 선언
def business_tone_converter(req):
    api_key = os.environ.get("GEMINI_API_KEY")       # 요청을 처리할 때 읽음
```

지켜야 할 조건이 두 가지다.

- 함수에 `secrets=["GEMINI_API_KEY"]` 선언이 있어야 한다. 선언하지 않은 비밀값은 Secret에 저장해 두어도 함수에 전달되지 않는다.
- 키는 요청을 처리하는 함수 안에서 읽는다. 파일 맨 위에서 읽으면 값이 비어 있을 수 있다.

화면에서 Gemini를 직접 부르지 않고 서버를 거치는 이유가 이것이다. 브라우저에서 직접 부르면 키가 누구에게나 보인다.

### 3-3. 받는 사람에 따라 프롬프트를 바꾼다

화면이 보낸 `persona` 값을 한국어 표현으로 바꿔 프롬프트에 넣는다.

| `persona` 값 | 프롬프트에 들어가는 표현 |
|---|---|
| `boss` | 직장 상사 |
| `colleague` | 타 부서 동료 |
| `client` | 중요한 외부 고객사 담당자 |
| 그 밖의 값 | 사람 |

프롬프트는 Gemini에게 한국어 비즈니스 커뮤니케이션 전문가 역할을 주고 세 가지를 요구한다. 원본의 핵심 의미를 유지할 것, 정중하고 부드러운 어조를 쓸 것, 서론 없이 변환된 메시지만 답할 것.

### 3-4. 모델을 차례로 시도한다

모델 하나가 사라지거나 실패해도 서비스가 멈추지 않게 여러 모델을 순서대로 시도한다.

```python
model_names = ['gemini-2.5-flash', 'gemini-2.0-flash', 'gemini-3.1-pro']
```

1. 첫 모델로 호출한다. 응답에 내용이 있으면 바로 돌려준다.
2. 오류가 나거나 응답 내용이 비어 있으면 다음 모델로 넘어간다.
3. 모두 실패하면 마지막 오류 메시지와 현재 쓸 수 있는 모델 목록을 함께 돌려준다.

2026년 3월에 `gemini-1.5-flash` 제공이 끝나 앱이 404 오류로 멈춘 적이 있다. 이 구조는 그때 추가되었다.

## 4. API 명세

### `POST /convert`

요청 본문은 JSON이다.

| 필드 | 형식 | 필수 | 설명 |
|---|---|---|---|
| `text` | 문자열 | 예 | 변환할 원본 문장 |
| `persona` | 문자열 | 아니오 | `boss`, `colleague`, `client` 중 하나. 생략하면 `boss` |

```json
{ "text": "이거 안 됨. 다시 해줘.", "persona": "boss" }
```

응답은 다음과 같다.

| 상황 | 상태 코드 | 본문 |
|---|---|---|
| 성공 | 200 | `{"transformed_text": "변환된 문장"}` |
| 함수에 API 키가 전달되지 않음 | 500 | `{"error": "API Key missing"}` |
| 모든 모델이 실패 | 500 | `{"error": "모든 모델 호출 실패: ...", "available_models": [...]}` |
| 그 밖의 오류 (JSON 본문 없음 등) | 500 | `{"error": "오류 메시지"}` |

### `OPTIONS /convert`

CORS 사전 요청에 상태 코드 204로 답한다.

### 공통 응답 헤더

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: POST, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

### 화면이 오류를 다루는 방식

`public/script.js`는 응답 상태가 200번대가 아니면 본문을 읽지 않고 "변환 중 오류가 발생했습니다. 잠시 후 다시 시도해 주세요."만 보여 준다. 서버가 보낸 오류 메시지와 `available_models`는 화면에 나오지 않는다. 브라우저 개발자 도구의 네트워크 탭이나 Functions 로그에서 확인해야 한다.

## 5. 의존 패키지

`functions/requirements.txt`의 내용이다.

| 패키지 | 버전 지정 | 코드에서 사용 |
|---|---|---|
| `firebase-functions` | 없음 | 사용 |
| `google-generativeai` | 없음 | 사용 |
| `firebase-admin` | 없음 | `main.py`에서 직접 쓰지 않음 |
| `Flask` | 3.0.0 | `main.py`에서 직접 쓰지 않음 |
| `Flask-Cors` | 없음 | `main.py`에서 직접 쓰지 않음 |

첫 버전은 Flask 서버였고, API 키 문제를 고치면서 Cloud Function이 요청을 직접 처리하게 바뀌었다. `Flask`와 `Flask-Cors`는 그때 목록에서 지우지 않은 것이다.

`google-generativeai`는 구버전 SDK다. Google은 후속 패키지인 `google-genai`로 옮기라고 안내한다.

## 6. 운영

### 배포

```bash
firebase deploy                    # 화면과 서버 모두
firebase deploy --only functions   # 서버만
firebase deploy --only hosting     # 화면만
```

### API 키 교체

1. [Google AI Studio](https://aistudio.google.com/apikey)에서 새 키를 발급받는다.
2. 아래 명령을 글자 그대로 실행한다. `GEMINI_API_KEY`는 비밀값의 이름이므로 바꾸지 않는다. 값을 묻는 입력 창이 뜨면 거기에 새 키를 붙여 넣는다.

   ```bash
   firebase functions:secrets:set GEMINI_API_KEY
   ```

3. 함수를 다시 배포한다. Secret은 버전으로 관리되고, 이미 배포된 함수는 예전 버전을 계속 쓰기 때문이다.

   ```bash
   firebase deploy --only functions
   ```

4. 앱에서 변환이 되는지 확인한 뒤 AI Studio에서 예전 키를 삭제한다.

키 값을 명령의 인자로 넣으면 안 된다. 터미널 기록과 오류 메시지에 키가 남는다.

### 자주 만나는 오류

| 증상 | 원인 | 조치 |
|---|---|---|
| CLI에서 `HTTP Error: 401 ... invalid authentication credentials` | Firebase CLI 로그인이 만료됨 | `firebase login --reauth` |
| CLI에서 `HTTP Error: 403 ... requires billing to be enabled` | 프로젝트에 결제 계정이 연결되어 있지 않음 | Firebase 콘솔에서 Blaze 요금제와 결제 계정 확인 |
| 응답이 `API Key missing` | 함수에 비밀값이 전달되지 않음 | `secrets=["GEMINI_API_KEY"]` 선언과 Secret 등록 여부 확인 |
| 응답이 `모든 모델 호출 실패: 404 ...` | 목록의 모델이 더 이상 제공되지 않음 | 응답의 `available_models`를 보고 `model_names` 수정 |

### 현재 상태 (2026-12-18)

- API 키를 교체하려고 `secrets:set`을 실행했으나 403 오류로 실패했다. 프로젝트 `jemini-cli-1127-3b7cf`의 결제가 꺼져 있다.
- 결제를 다시 켜기 전에는 키 교체와 함수 재배포를 할 수 없다.
- 배포되어 있는 앱이 지금 정상 동작하는지는 확인하지 않았다.

## 7. 알려진 한계

코드를 읽으며 확인한 것들이다.

- **누구나 호출할 수 있다.** 로그인과 호출 횟수 제한이 없고 CORS가 모든 출처에 열려 있다. 주소를 아는 사람은 이 앱의 Gemini 사용량을 쓸 수 있다. 최대 인스턴스 수도 지정하지 않았다.
- **서버가 입력을 검사하지 않는다.** 빈 문장은 화면에서만 막는다. `text` 없이 직접 호출하면 빈 내용이 그대로 프롬프트에 들어간다. 입력 길이 제한도 없다.
- **POST 외의 요청을 따로 거르지 않는다.** JSON 본문이 없는 요청은 500으로 끝난다.
- **요청마다 모델 목록을 조회한다.** 실패했을 때만 쓰는 정보인데 매번 조회해서 응답이 느려진다.
- **응답이 비어 있을 때 오류 메시지가 부정확하다.** 모든 모델이 예외 없이 빈 응답을 주면 `모든 모델 호출 실패: None`이 나온다.
- **패키지 버전이 고정되어 있지 않다.** 배포할 때마다 그 시점의 최신 버전이 설치되므로, 같은 코드가 다르게 동작할 수 있다.
- **쓰지 않는 패키지가 남아 있다.** 5장 참고.
