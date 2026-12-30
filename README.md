# Trapkit

여행지와 여행 목적을 입력하면 AI가 준비물 체크리스트를 만들어 주고, 항공사별 수화물 규정까지 확인해 주는 웹 서비스입니다. 화면에서는 **Tripkit**이라는 이름을 씁니다.

## 구조

![Trapkit 구조](docs/images/architecture.png)

1. 화면에서 여행지, 목적, 기간, 출발 월, 동행을 입력합니다.
2. 백엔드가 GLM API로 준비물과 주의사항을 만들고, 진행 상황을 SSE로 화면에 보냅니다.
3. 만든 여행은 PostgreSQL에 저장되고, 준비물 체크와 메모를 계속 고칠 수 있습니다.
4. 수화물 체크는 항공사와 제품 크기를 받아 기내 반입과 위탁 가능 여부를 판정합니다.

## 주요 기능

| 화면 | 기능 |
|---|---|
| `/` | 여행 정보 입력, AI 준비물 생성 |
| `/trip` | 카테고리별 체크리스트, 주의사항, 메모 |
| `/trips` | 저장한 여행 목록 |
| `/baggage` | 항공사별 수화물 규정 체크 |
| `/login` | 회원가입, 로그인 |

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| 프론트엔드 | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| 백엔드 | Python 3.12, FastAPI, SQLAlchemy 2, Alembic, Pydantic, JWT, pytest |
| 데이터 | PostgreSQL, Redis |
| AI | GLM (zhipuai) |
| 배포 | Vercel, Render, Docker Compose |

준비물 생성은 GLM을 씁니다. Gemini 클라이언트 코드도 있지만 현재 생성 API에서는 쓰지 않습니다.

## 폴더 구조

```text
├─ frontend/
│  ├─ app/            화면 (/, /trip, /trips, /baggage, /login)
│  ├─ components/     공통 컴포넌트
│  └─ lib/api/        백엔드 호출 (auth, trips, memos, baggage)
├─ backend/
│  ├─ app/            앱 진입점, 인증, 도메인 모델과 서비스
│  ├─ interfaces/     v1 API 라우터
│  ├─ infrastructure/ DB 저장소, AI·Redis 클라이언트
│  ├─ alembic/        DB 마이그레이션
│  └─ tests/
├─ docs/              PRD, 화면 목업 문서
└─ render.yaml        Render 배포 설정
```

## 실행 방법

백엔드에는 Python 3.12 이상과 PostgreSQL이 필요합니다. `backend/.env`에 아래 값을 넣습니다.

| 변수 | 설명 |
|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://...` 형식의 연결 주소 |
| `JWT_SECRET` | 32자 이상의 임의 문자열 |
| `GLM_API_KEY` | 준비물 생성에 사용 |
| `REDIS_URL` | 캐시 주소 (선택) |

```bash
cd backend
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

```bash
cd frontend
npm install
npm run dev
```

프론트엔드는 `http://localhost:3000`, API 문서는 `http://localhost:8000/docs`에서 열립니다. 백엔드 주소가 다르면 `NEXT_PUBLIC_API_URL`로 지정합니다.

백엔드의 자세한 설명은 [backend/README.md](backend/README.md), 기획은 [docs/PRD.md](docs/PRD.md)에 있습니다.

## 원본 저장소

팀 프로젝트 [yohan-is/Trapkit](https://github.com/yohan-is/Trapkit)의 포크입니다.
