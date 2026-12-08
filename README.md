# F1 Podium Predictor

> 참가비 예치, 마감 타임락, 상금 분배를 스마트 컨트랙트에 맡긴 F1 포디움(1 ~ 3위) 예측 DApp

## 소개

기존 스포츠 예측 서비스는 자금 보관과 정산을 운영 서버가 독점합니다. 사용자는 정산이 맞게 됐는지 검증할 수 없습니다. 예측에 필요한 드라이버 · 레이스 데이터도 서비스 밖에서 따로 찾아봐야 합니다.

F1 Podium Predictor는 참가비(0.01 Sepolia ETH) 예치부터 결과 확정, 상금 청구까지를 Ethereum Sepolia의 컨트랙트로 옮겼습니다. 조회가 잦은 레이스 일정, 드라이버 정보, 픽 통계만 오프체인 DB에 캐싱합니다.

| 항목 | 내용 |
|:---|:---|
| 기간 | 2026.05 ~ 2026.06 |
| 형태 | 개인 프로젝트 (컨트랙트, 백엔드, 프론트엔드, 배포) |
| 네트워크 | Ethereum Sepolia 테스트넷 |
| 컨트랙트 | [`0x128C8305E5B2172F9129727f210B2f42F23EcB4A`](https://sepolia.etherscan.io/address/0x128C8305E5B2172F9129727f210B2f42F23EcB4A) |

## 주요 기능

- **지갑 연동**: MetaMask 계정 연결, 체인 ID 확인 후 Sepolia로 전환 유도
- **예측 제출**: 1 ~ 3위 드라이버를 고르고 0.01 ETH와 함께 `placeBet` 호출. 마감 시각, 중복 참여, 중복 드라이버를 컨트랙트에서 검증
- **점수와 상금**: 1위 적중 5점, 2위 3점, 3위 2점. 결과가 확정되면 `내 점수 × 상금 풀 / 전체 점수 합`만큼 직접 청구
- **레이스 데이터**: 다음 그랑프리 일정, 드라이버 로스터, 드라이버별 픽 비율
- **관리자 패널**: 경기 시작, 조기 마감, 결과 확정, 온체인 상태 강제 동기화, 적중자가 없을 때 풀 회수

## 아키텍처

```text
┌─────────────────────────────────┐        ┌──────────────────────────────────┐
│      Web Frontend (DApp)        │  REST  │           Backend API            │
│  React + ethers.js v6 + Vite    │ <────> │  Cloudflare Pages Functions      │
└────────────────┬────────────────┘        └────────────────┬─────────────────┘
                 │ JSON-RPC                                 │
                 ▼                                          ▼
┌─────────────────────────────────┐  Event ┌──────────────────────────────────┐
│    Ethereum Sepolia Testnet     │ ─────> │  Cloudflare D1 (SQLite)          │
│      F1Betting.sol              │        │  Jolpica(Ergast) / OpenF1 API    │
└─────────────────────────────────┘        └──────────────────────────────────┘
```

처음에는 백엔드를 Express + MySQL로 만들었고(`backend/server.js`), 배포 단계에서 Cloudflare Pages Functions + D1으로 옮겼습니다(`frontend/functions/api`). 두 구현이 모두 저장소에 남아 있습니다.

### 컨트랙트 상태 머신

```mermaid
stateDiagram-v2
    [*] --> IDLE : 컨트랙트 배포
    IDLE --> ACTIVE : startRace(round, deadline)
    ACTIVE --> PAUSED : pauseBetting()
    ACTIVE --> ENDED : resolveRace(results, totalWinnerScores)
    PAUSED --> ENDED : resolveRace(...)
    ENDED --> ACTIVE : startRace (다음 라운드)
```

### 상태 변경 흐름

모든 상태 변경은 한 방향으로만 흐릅니다.

```text
프론트엔드 (트랜잭션) → 스마트 컨트랙트 (이벤트 발행) → 백엔드 (이벤트 반영, DB 갱신)
```

## 기술 스택

| 영역 | 기술 |
|:---|:---|
| Smart Contract | Solidity 0.8.20, Hardhat, OpenZeppelin 5 (Ownable, ReentrancyGuard) |
| Frontend | TypeScript, React 19, Vite, Tailwind CSS 4, React Router 7, ethers.js v6, Axios |
| Backend (배포) | Cloudflare Pages Functions, Cloudflare D1 |
| Backend (초기 구현) | Node.js, Express 5, MySQL, Hono |
| External API | Jolpica F1 API(Ergast 호환), OpenF1 API |
| Wallet | MetaMask |

## 설계에서 해결한 문제

### 1. 정산 트랜잭션의 가스 한도

- **문제**: 결과를 확정할 때 컨트랙트가 모든 참여자를 순회하며 점수를 계산했습니다. 참여자가 늘면 트랜잭션이 가스 한도를 넘어 실패할 수 있었습니다.
- **해결**: 총 승자 점수(`totalWinnerScores`)는 백엔드가 DB의 픽과 공식 결과를 비교해 미리 계산하고, 컨트랙트는 그 값 하나만 저장합니다. 개인 점수는 사용자가 `claimReward`를 호출할 때 온체인에서 다시 계산합니다.
- **결과**: `resolveRace`의 비용이 참여자 수와 무관해졌습니다. 오프체인에서 넘어온 값은 `참여자 수 × 10` 이하인지 컨트랙트가 검증합니다.

### 2. 프론트엔드 API 호출과 이벤트 처리의 충돌

- **문제**: 관리자가 특정 그랑프리로 베팅을 열었는데 분석 화면에는 다른 경기가 활성으로 표시됐습니다.
- **원인**: 프론트엔드가 REST로 DB를 직접 고치는 경로와 백엔드가 컨트랙트 이벤트로 고치는 경로가 함께 있었고, 이벤트 처리가 `raceId`를 쓰지 않고 날짜가 가장 가까운 경기를 활성화했습니다.
- **해결**: 직접 고치는 API를 없애고 컨트랙트 이벤트의 `raceId`만 기준으로 삼았습니다. 새 경기가 활성화되면 기존 활성 경기는 대기 상태로 되돌립니다.

### 3. 두 F1 API의 식별자 불일치와 시간대

- **문제**: 결과 확정 시 총점이 0으로 계산돼 보상 지급이 실패했고, 마감 타이머가 환경에 따라 어긋나거나 `NaN`으로 표시됐습니다.
- **원인**: Ergast 계열 API는 문자열 `driverId`, 컨트랙트는 숫자 드라이버 번호를 씁니다. 시간 값에는 시간대 표기가 없었습니다.
- **해결**: 온체인 상호작용은 드라이버 번호로 통일하고 백엔드에 번호와 ID의 매핑을 뒀습니다. 시간은 `Z`를 붙여 UTC로 파싱합니다.

### 4. 컨트랙트 방어 로직

- 상금 인출(`claimReward`)과 풀 회수(`recoverPool`)에 `ReentrancyGuard` 적용
- 적중자가 한 명도 없으면 상금이 컨트랙트에 묶이므로 관리자가 회수할 수 있는 `recoverPool` 제공
- 마감 시각이 지난 예측, 금액이 다른 예측, 같은 주소의 중복 예측을 `require`로 거부

## 시작하기

### 스마트 컨트랙트

```bash
cd smart-contracts
npm install
npx hardhat test          # 단위 테스트 8건
```

Sepolia에 배포하려면 `.env`에 아래 값을 넣습니다.

```properties
SEPOLIA_RPC_URL=
PRIVATE_KEY=
ETHERSCAN_API_KEY=
```

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

배포 후 출력된 주소를 `frontend/src/constants/contract.ts`와 `wrangler.toml`의 `CONTRACT_ADDRESS`에 반영합니다.

### 프론트엔드와 API (Cloudflare Pages)

```bash
cd frontend
npm install
cp .dev.vars.example .dev.vars    # SEPOLIA_RPC_URL에 본인의 RPC 주소 입력
npm run build
npx wrangler d1 execute f1-predict-db --local --file=../backend/database/d1-schema.sql
npx wrangler pages dev dist
```

프론트엔드는 같은 출처의 `/api`를 호출하므로 Pages Functions와 함께 띄워야 합니다.

RPC 주소에는 제공자의 API 키가 들어가므로 저장소에 적지 않습니다. 배포 환경에는 아래 명령이나 Cloudflare 대시보드로 등록합니다.

```bash
npx wrangler pages secret put SEPOLIA_RPC_URL --project-name f1-podium-predictor
```

### Express 백엔드 (초기 구현)

`backend/.env`에 아래 값을 넣고 MySQL에 `backend/database/schema.sql`을 적용합니다.

```properties
PORT=3001
DB_HOST=
DB_USER=
DB_PASSWORD=
DB_NAME=
SEPOLIA_RPC_URL=
CONTRACT_ADDRESS=
```

```bash
cd backend
npm install
npm run dev
```

## 폴더 구조

```text
.
├── smart-contracts/
│   ├── contracts/F1Betting.sol     # 예측, 정산, 상금 청구 컨트랙트
│   ├── test/F1Betting.test.js      # Hardhat 단위 테스트
│   └── scripts/deploy.js
├── frontend/
│   ├── src/
│   │   ├── context/Web3Context.tsx # 지갑, 컨트랙트 상태 관리
│   │   ├── components/             # PredictionForm, ResultsCard, DriverTable, AdminPanel
│   │   └── services/api.ts         # REST 클라이언트
│   └── functions/api/              # Cloudflare Pages Functions (배포용 API)
├── backend/
│   ├── src/                        # Express 라우트, 컨트롤러, 오라클 서비스
│   └── database/                   # MySQL, D1 스키마
└── F1 Podium Predictor PRD,SRS,구현계획서.md
```

## 한계와 개선 계획

- **관리자 API 인증**: `/api/admin/*` 경로에 인증이 없습니다. 테스트넷 데모 용도이며, 컨트랙트 소유자 서명 검증을 추가할 계획입니다.
- **오프체인 총점 신뢰**: `totalWinnerScores`는 관리자가 넣는 값입니다. 상한 검증만 하고 있어, 오라클 네트워크 도입이 필요합니다.
- **테스트 범위**: 컨트랙트 단위 테스트만 있습니다. 백엔드와 프론트엔드 테스트는 없습니다.
- **메인넷 미배포**: 실제 자금을 다루지 않는 학습 목적의 테스트넷 프로젝트입니다.

## 문서

- [PRD · SRS · 화면 설계 · 구현 계획 · 패치 기록](F1%20Podium%20Predictor%20PRD%2CSRS%2C%EA%B5%AC%ED%98%84%EA%B3%84%ED%9A%8D%EC%84%9C.md) : 요구사항부터 v1.3 ~ v1.16 패치 내역까지
- [MySQL 스키마](backend/database/schema.sql) · [D1 스키마](backend/database/d1-schema.sql)
