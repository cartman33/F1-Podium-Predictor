# F1 Podium Predictor : Frontend

F1 Podium Predictor의 DApp 프론트엔드와 배포용 API(Cloudflare Pages Functions)입니다. 프로젝트 전체 소개는 [루트 README](../README.md)를 참고하세요.

## 기술 스택

TypeScript, React 19, Vite, Tailwind CSS 4, React Router 7, ethers.js v6, Axios

## 실행

```bash
npm install
cp .dev.vars.example .dev.vars    # SEPOLIA_RPC_URL 입력
npm run build
npx wrangler d1 execute f1-predict-db --local --file=../backend/database/d1-schema.sql
npx wrangler pages dev dist
```

화면만 개발할 때는 `npm run dev`로 Vite 개발 서버를 띄울 수 있습니다. 이 경우 `/api` 요청은 응답하지 않습니다.

## 구조

```text
src/
├── App.tsx                  # 화면 구성, 마감 카운트다운
├── context/Web3Context.tsx  # 지갑 연결, 네트워크 확인, 컨트랙트 호출
├── components/
│   ├── PredictionForm.tsx   # 1 ~ 3위 예측 제출
│   ├── ResultsCard.tsx      # 결과 확인, 보상 청구
│   ├── DriverTable.tsx      # 드라이버 목록과 픽 비율
│   └── AdminPanel.tsx       # 경기 시작, 마감, 결과 확정
├── services/api.ts          # REST 클라이언트
└── constants/contract.ts    # 컨트랙트 주소와 ABI
functions/api/[[path]].js    # Cloudflare Pages Functions (API)
```

## 설정

- 컨트랙트 주소: `src/constants/contract.ts`의 `CONTRACT_ADDRESS`
- D1 데이터베이스: `wrangler.toml`
- RPC 주소(`SEPOLIA_RPC_URL`): 로컬은 `.dev.vars`, 배포 환경은 Cloudflare Pages 비밀값
