## 1. Before
<img src="https://github.com/user-attachments/assets/f9c6afff-85cb-436b-94a8-31661110524b" width="800"><br>
- 기존에는 리뷰 통계를 **식당별 개별 호출**로 처리했으나, 효율성을 위해 **배치형 API**로 전환
- Redis의 **MGET**과 **pipelining** 기능을 통해, N건의 통계를 **1회의 네트워크 요청**으로 처리 가능하도록 개선

## 2. After

**1) 성능 향상**
- API 호출 횟수와 Redis round trip 횟수를 대폭 줄여 응답 속도 개선
- 데이터 접근 병목 현상 완화

**2) 확장성 확보**
- 다수의 식당에 대한 통계를 한 번에 조회 가능
- 추천 시스템, 랭킹 필터 등 다양한 기능에 통합 활용 가능

**3) 유지보수 용이성**
- 통계를 projection 형태로 반환하여 entity 노출 없이도 정보 제공 가능
- 응답 포맷이 단순하여 클라이언트에서 처리하기 쉬움

### 🔨 향후 개선 방향

**1. Redis 부하 방지**
- 통계 캐시 TTL 만료 시, 대량 요청이 Redis에 직접 들어갈 수 있음
- 해결 방안: ** background cache warmup 전략 도입**

**2. 모니터링 고도화**
- Prometheus + Grafana를 활용하여 캐시 조회량 및 성능 부하를 실시간 시각화 필요
