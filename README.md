# SAEROI

폐소재가 수거·가공·생산을 거쳐 다시 제품이 되는 과정을 추적하고, 소비자가 상품의 순환 이력을 확인할 수 있도록 만든 순환 패션 플랫폼입니다.

2026.08–2026.09 · 6인 팀 · SSAFY 특화 프로젝트

![SAEROI 메인 화면](docs/images/hero.png)

## 프로젝트 개요

SAEROI는 소재 공급자, 가공 업체, 브랜드와 소비자를 하나의 흐름으로 연결합니다. 사업자가 등록한 소재 이동과 생산 단계는 제품 여정으로 정리되고, 소비자는 쇼핑몰에서 상품을 구매한 뒤 PRODUCT JOURNEY를 통해 제품이 만들어진 과정을 확인할 수 있습니다.

```text
소재 등록 → 운송 → 가공 → 브랜드 제작 → 상품 판매
                                         │
소비자 SHOP → 주문·결제 → PRODUCT PASSPORT / JOURNEY
```

## 주요 기능

| 사용자 | 기능 |
|---|---|
| 소비자 | 상품 탐색, 검색, 찜, 장바구니, 주문·결제, 배송 조회 |
| 브랜드 | 상품과 생산 정보 관리 |
| 소재·가공 업체 | 소재 등록, 운송과 가공 단계 기록 |
| 공통 | 제품 여정 조회, 단계별 증빙 확인, 온체인 이력 검증 |

<p align="center">
  <img src="docs/images/shop.png" width="48%" alt="SAEROI 상품 목록">
  <img src="docs/images/checkout.png" width="48%" alt="SAEROI 주문 확인">
</p>

<p align="center">
  <img src="docs/images/orders.png" width="48%" alt="SAEROI 주문 목록">
  <img src="docs/images/journey-map.png" width="48%" alt="SAEROI 제품 여정 지도">
</p>

PRODUCT JOURNEY는 같은 단계 데이터를 지도와 흐름도 두 방식으로 제공합니다. 사용자는 소재가 이동한 위치를 지도에서 확인하거나, 생산 단계와 증빙을 순서대로 살펴볼 수 있습니다.

![SAEROI 제품 여정 흐름도](docs/images/journey-flow.png)

## 담당 영역

소비자 프론트엔드를 중심으로 상품 탐색부터 구매 이후 제품 여정 확인까지의 흐름을 구현했습니다.

- React·TypeScript·Vite 프로젝트 기반과 인증 화면 구성
- SHOP, 상품 상세, 브랜드, 검색, 찜과 최근 본 상품 구현
- 장바구니, 배송지 확인, 묶음 주문과 결제 흐름 구현
- 주문 목록·상세, 배송 조회, 결제 취소 상태 연결
- PRODUCT JOURNEY의 지도와 Flow View 구현
- 일부 구매·결제·사용자 API를 프론트 요구사항에 맞게 연결
- Vitest와 Testing Library를 이용한 라우팅·상태·회귀 테스트 작성

### 주문 레코드를 결제 단위로 재구성

여러 브랜드의 상품을 한 번에 주문하면 서버에는 브랜드별 주문이 생성되지만 사용자는 한 번 결제합니다. API 응답을 그대로 목록으로 표시하면 같은 결제에 버튼이 여러 개 생길 수 있어, 화면 모델을 주문 묶음·브랜드 주문·상품 항목의 3단계로 나눴습니다. 결제와 전체 취소는 묶음당 한 번만 제공하고 배송 상태와 제품 여정은 각 항목에 유지했습니다.

### 서버 상태와 일치하는 결제 마감

클라이언트의 고정 시간만 사용하면 화면의 카운트다운과 실제 결제 마감이 달라질 수 있습니다. 서버가 내려주는 마감 시각과 잔여 시간을 함께 사용하고, 결제·취소 직전에 묶음 상태를 다시 조회했습니다. 복귀 URL을 다시 열었을 때 이미 결제된 주문을 중복 승인하지 않도록 상태별 흐름도 분리했습니다.

### PRODUCT JOURNEY 렌더링 안정화

경로 좌표가 준비되기 전에 마커가 `(0, 0)`에 나타나는 문제를 수정했습니다. 유효한 경로와 시작 좌표가 계산된 뒤에만 마커를 렌더하고, 지도와 Flow View가 같은 단계 순서·용어·색상 모델을 사용하도록 정리했습니다.

## 기술 구성

| 구분 | 기술 |
|---|---|
| Frontend | React 19, TypeScript, Vite, React Router |
| State | TanStack Query, Zustand, React Hook Form |
| Visualization | d3-geo, react-simple-maps, GSAP |
| Blockchain | Solidity, Hardhat, ethers.js |
| Backend | Spring Boot, JPA, MySQL |
| Test | Vitest, Testing Library, user-event |

## 저장소 구성

파트별 소스는 독립 브랜치로 관리했습니다.

| 브랜치 | 내용 |
|---|---|
| `frontend/master` | 소비자·사업자 웹 애플리케이션 |
| `backend/master` | API, 인증, 주문과 제품 여정 |
| `blockchain/master` | 스마트 컨트랙트와 배포 스크립트 |
| `ai/master` | OCR·AI 서버 |
| `deploy/master` | Nginx, Docker Compose, 배포 구성 |

전체 아키텍처와 실행 방법을 포함한 기존 팀 문서는 [PROJECT_README.md](docs/PROJECT_README.md)에 보존했습니다.
