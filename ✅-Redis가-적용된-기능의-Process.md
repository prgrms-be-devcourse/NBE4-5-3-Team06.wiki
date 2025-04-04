## ✅ Redis가 적용된 기능의 Process

### Redis가 적용된 기능들의 프로세스 설명

---

### 1. 입찰 시스템 (BidService)

#### 입찰 프로세스
1. 사용자가 경매에 입찰 요청을 보냄  
2. Redis에서 현재 최고가 조회 (없으면 경매 시작가로 설정)  
3. 입찰 금액 유효성 검증 (최소 입찰 단위, 현재 최고가보다 높은지 확인)  
4. Redis에 새로운 입찰 정보 갱신 (금액, 사용자 UUID)  
5. DB에 입찰 기록 저장 (낙찰용 로그)  

`BidService`의 `createBid` 메서드에서는 다음과 같은 Redis 활용 패턴이 보입니다:  
- **키 형식**: `"auction:" + auctionId`  
- **Redis Hash 구조**로 경매별 최고 입찰가와 입찰자 정보 저장  
- 입찰 시 Redis에서 현재 최고가를 조회하고, 새 입찰가가 더 높으면 갱신  

---

### 2. JWT 블랙리스트 관리 (JwtBlacklistService)

#### 로그아웃 프로세스
1. 사용자 로그아웃 요청  
2. 토큰의 남은 유효 시간 계산  
3. Redis에 토큰을 블랙리스트로 등록 (TTL 설정)  
4. 이후 해당 토큰으로 요청 시 블랙리스트 확인하여 거부  

`JwtBlacklistService`에서는:  
- **키 형식**: `BLACKLIST_PREFIX + token`  
- 토큰 무효화를 위해 Redis에 저장하고 TTL 설정  
- 토큰 검증 시 Redis에서 블랙리스트 여부 확인  

---

### 3. 메시징 시스템 (Redis Pub/Sub)

#### 메시지 발행/구독 프로세스
1. 발행자(RedisMessagePublisher)가 특정 토픽에 메시지 발행  
2. Redis가 해당 토픽을 구독 중인 모든 구독자에게 메시지 전달  
3. 구독자(RedisMessageSubscriber)가 메시지 수신 및 처리  

`RedisMessagePublisher`와 `RedisMessageSubscriber`를 통해:  
- **Redis Pub/Sub 기능**을 활용한 비동기 메시징 구현  
- **실시간 이벤트 전파** (예: 경매 상태 변경 알림)  

---

### 4. 경매 시작가 관리

#### 경매 시작 프로세스
1. 경매 상태가 'Upcoming'에서 'Ongoing'으로 변경될 때  
2. DB에 저장된 경매 시작가(startPrice)를 Redis에 저장  
3. 초기 입찰 시 이 시작가를 비교군으로 활용  
4. 경매 종료 시간에 맞춰 TTL 설정하여 자동 삭제  

이 기능은 TODO 및 설계 문서에 명시되어 있으며:  
- 경매 시작 시 자동으로 Redis에 시작가 저장  
- 첫 입찰 시 Redis에서 조회한 시작가와 비교  
- TTL을 활용한 데이터 자동 만료 처리  

---

### 5. Redis 공통 기능 (RedisCommon)

`RedisCommon` 클래스는 Redis 작업을 추상화한 유틸리티 클래스로:  

#### 주요 기능
- 데이터 저장/조회: 객체의 직렬화/역직렬화를 통한 Redis 데이터 관리  
- 해시 작업: 객체를 해시 형태로 저장/조회 (`putInHash`, `getFromHash`)  
- 리스트 작업: 리스트 형태의 데이터 관리 (`addToListLeft`, `getAllList`)  
- 정렬 집합: 순위 및 랭킹 기능 구현 (`addToSortedSet`, `getTopNFromSortedSet`)  
- TTL 관리: 데이터 만료 시간 설정 및 조회 (`setExpireAt`, `getTTL`)  

---

### 6. 스케쥴링

- 1분마다 Redis의 모든 키를 조회  
- 각 키의 TTL 확인  
- 비즈니스 로직에 의해 종료된 경매 특정  
- `낙찰가`, `낙찰자`, `경매Id`, `낙찰시간`을 Winner Table에 저장  

---

### 📦 정리

이 프로젝트에서 Redis는 주로 아래와 같은 역할로 사용됨:  
1. **실시간 입찰 정보 관리**: 빠른 읽기/쓰기가 필요한 경매 최고가 정보  
2. **토큰 블랙리스트**: 로그아웃된 JWT 토큰 관리  
3. **메시징 시스템**: 실시간 이벤트 전파를 위한 Pub/Sub 구현  
4. **임시 데이터 캐싱**: TTL을 활용한 자동 만료 데이터 관리  
