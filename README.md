# TOEFL WORDLE — TOEFL 영단어 학습 웹앱

TOEFL 영단어 암기를 위한 개인용 웹앱. **FastAPI(백엔드) + React(프론트) + Excel(DB) + LangChain(LLM)**.

- 단어를 입력하면 LLM이 **한국어 뜻·영영 정의·IPA·예문(영/한)·동의어·연상법**을 자동 생성 (LangChain `with_structured_output`)
- **SM-2 간격 반복(SRS)** 기반 플래시카드로 외우기 (오늘 복습할 단어만 노출)
- **발음 듣기**: 무료 **Microsoft edge-tts 신경망 음성**(미/영/호주 선택, API 키 불필요), 실패 시 브라우저 TTS 자동 폴백
- 각 단어별 **AI 튜터 채팅** (LangGraph + SqliteSaver, 단어마다 독립 대화·기억)
- 다양한 유형의 **시험**(객관식/한↔영/빈칸/주관식) + 주관식은 **LLM 의미 채점**
- **설정 탭**에서 LLM 모델·프롬프트·SRS·TTS를 UI로 조정
- LLM provider **전환 가능** (`init_chat_model("provider:model")` — Google/Anthropic/OpenAI)

## 구조

```
backend/   FastAPI + LangChain
  app/
    main.py            FastAPI 앱 (+ 프로드 정적 서빙)
    config.py          .env 기본값 (루트 .env 로드)
    settings_store.py  data/settings.json 런타임 설정
    db/excel_store.py  Excel DB (openpyxl + filelock + 원자적 저장)
    srs.py             SM-2 간격 반복
    llm/               client(provider전환)/prompts/enrich/chat_graph/quiz
    routers/           words / study / chat / quiz / settings
frontend/  React + Vite (입력 / 외우기 / 시험 / 설정 4개 탭)
prompts/   사용자가 조정하는 프롬프트 YAML (enrichment / chat / quiz)
data/      Excel DB · settings.json · 대화 메모리 (gitignore)
.env       API 키 등 비밀값 (gitignore) — .env.example 참고
```

## 사전 준비

- Python 3.10+ (개발은 3.13), Node.js 20+
- LLM API 키 (테스트 기본값은 Google Gemini)

## 설정

1. **환경변수**: 루트의 `.env.example` 을 `.env` 로 복사해 키를 채운다.
   ```
   LLM_MODEL=google_genai:gemini-3.1-flash-lite
   GOOGLE_API_KEY=...        # 사용하는 provider 키만 채우면 됨
   # ANTHROPIC_API_KEY=...   # anthropic:claude-... 로 바꿀 때
   # OPENAI_API_KEY=...      # openai:gpt-... 로 바꿀 때
   ```
   `SESSION_SECRET` 도 `.env` 에 추가한다 (보안 랜덤 값):
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   # 출력 값을 .env 에 SESSION_SECRET=<값> 으로 추가
   ```

2. **백엔드** (가상환경 + 의존성):
   ```bash
   cd backend
   python -m venv .venv && source .venv/bin/activate   # 또는: uv venv .venv
   pip install -r requirements.txt                      # 또는: uv pip install -r requirements.txt
   ```

3. **계정 생성** (최소 1개 — 첫 계정이 기존 단어장을 물려받음):
   ```bash
   cd backend && ./.venv/bin/python -m app.auth add-user <아이디>
   ```
   > 첫 번째로 생성된 계정은 `data/vocabulary.xlsx` (레거시 단어장) 를 자동으로 물려받는다.

4. **프론트엔드**:
   ```bash
   cd frontend && npm install
   ```

## 실행

### 빠른 실행 (스크립트)
의존성 설치·실행을 한 번에 처리한다 (최초 실행 시 venv 생성·`npm install`·`.env` 준비 자동):
```bash
./run.sh          # 개발 모드: 백엔드(:8000)+프론트(:5173) → http://localhost:5173
./run.sh prod     # 프로드 모드: 빌드 후 단일 서버(:8000) → http://localhost:8000
./run.sh setup    # 의존성만 설치
```
종료는 `Ctrl+C` (두 프로세스 모두 정리됨). 아래는 수동 실행 방법.

### 개발 모드 (권장)
터미널 2개:
```bash
# 1) 백엔드 (포트 8000)
cd backend && ./.venv/bin/python -m uvicorn app.main:app --reload --port 8000

# 2) 프론트엔드 (포트 5173, /api 는 8000으로 프록시)
cd frontend && npm run dev
```
브라우저에서 **http://localhost:5173** 접속 후 생성한 계정으로 로그인한다.

### 프로덕션 모드 (단일 서버)
프론트를 빌드하면 FastAPI가 정적 파일까지 서빙한다:
```bash
cd frontend && npm run build         # frontend/dist 생성
cd backend && ./.venv/bin/python -m uvicorn app.main:app --port 8000
```
브라우저에서 **http://localhost:8000** 접속.

## Docker 배포 + Cloudflare Tunnel

단일 컨테이너(빌드된 SPA + FastAPI)를 명명 볼륨에 데이터를 영속하며 실행하고, **Cloudflare Tunnel** 로 도메인에 공개한다(포트 개방·공인 IP 불필요, HTTPS 자동 종단). 단일 인스턴스로만 운영한다(파일락 직렬화 — 수평 확장 X).

### 1) `.env` 준비
루트 `.env` (`.env.example` 참고):
```
SESSION_SECRET=<python -c "import secrets;print(secrets.token_hex(32))" 출력값>
GOOGLE_API_KEY=...            # 사용하는 provider 키
SESSION_HTTPS_ONLY=true       # Cloudflare 가 HTTPS 종단 → 세션 쿠키 Secure
CLOUDFLARE_TUNNEL_TOKEN=      # 아래 2) 에서 발급한 토큰
```

### 2) Cloudflare 터널 생성 (대시보드에서 1회 — 사용자 계정 작업)
Cloudflare **Zero Trust → Networks → Tunnels → Create a tunnel** (cloudflared 방식):
- 터널 이름을 정하고, 화면에 표시되는 **토큰**을 복사해 `.env` 의 `CLOUDFLARE_TUNNEL_TOKEN` 에 넣는다.
- **Public Hostname** 추가: `<your-subdomain>.example.com` → Type `HTTP` → URL `app:8000`.
  - 사용할 도메인이 Cloudflare 에서 DNS 관리 중이어야 하며, DNS(CNAME) 레코드는 터널이 자동 생성한다.
  - 서브도메인은 자유롭게 정하면 된다.

### 3) 실행
```bash
docker compose up -d --build
docker compose exec app python -m app.auth add-user <아이디>   # 첫 계정이 기존 단어장 상속
```
→ 브라우저에서 **https://<your-subdomain>.example.com** 접속 후 로그인.

### 데이터 / 운영
- 데이터는 볼륨 `toefl-data`(`/app/data`) 에 영속 — 재배포에도 유지.
- **기존 단어장 이전**(로컬 `data/` → 볼륨): 컨테이너 기동 후
  ```bash
  docker compose cp ./data/. app:/app/data/
  docker compose exec -u root app chown -R appuser:appuser /app/data
  docker compose restart app
  ```
- **백업**: `toefl-data` 볼륨을 주기적으로 백업.
- 로컬 점검이 필요하면 `docker-compose.yml` 의 `app` 포트 주석을 잠깐 해제(`127.0.0.1:8000:8000`).

## LLM provider / 모델 전환

- **설정 탭**에서 `모델` 값을 `anthropic:claude-sonnet-4-6`, `openai:gpt-4o` 등으로 변경 → 다음 호출부터 즉시 적용.
- 또는 `.env` 의 `LLM_MODEL` 변경 후 재기동.
- 해당 provider의 API 키가 `.env` 에 있어야 한다.

## 프롬프트 튜닝

모든 프롬프트는 `prompts/*.yaml` 에 모여 있다.
- `enrichment.yaml` — 단어 데이터 생성
- `chat.yaml` — 단어별 튜터
- `quiz.yaml` — 주관식 채점

파일을 직접 수정하거나 **설정 탭의 프롬프트 편집기**로 바꾸면 다음 호출부터 반영된다(서버가 매 호출마다 다시 읽음).

## 데이터

계정 시스템 도입 이후 데이터는 **유저별**로 격리된다.

| 경로 | 내용 | 범위 |
|------|------|------|
| `data/users.json` | 계정 목록 (아이디 + PBKDF2 해시·salt) | 글로벌 |
| `data/users/<uid>/vocabulary.xlsx` | 단어 + SRS 상태 | 유저별 |
| `data/users/<uid>/chat_memory.sqlite` | 단어별 AI 튜터 대화 기억 | 유저별 |
| `data/settings.json` | 런타임 설정 (모델/SRS/TTS 등) | 글로벌 |
| `prompts/*.yaml` | LLM 프롬프트 템플릿 | 글로벌 |

> `data/vocabulary.xlsx` (레거시) 가 있으면 첫 번째 계정 생성 시 자동으로 해당 유저 디렉터리로 이전된다.
