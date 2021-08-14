# System Desgin I
## 1. System Design  고려 할 점
- Reliability -(TCP/UDP)
- Availability
- Low Latency
- Performance
- Const Effective
## 2. Terms
- ### Accessing
  - eg. 1MB read
  - **Memory** : 0.25s
  - **SSD** : 1s
  - **HDD** : 20s
- ### Latency(지연시간)
  -  Total time : 요청 to 응답 
  -  Distance 반비례

- ### Throughput(처리율)
  - Task - Request
  - Latency 반비례  (Not Always)  
  - Multi-tasking enhance Throughput (The other way around)
- ### CDN(Content Delivery/Distribution Network)
  - 여러 Cach Server을 두고 저장해서 이를 가져오는 방식
  - CDN 제공 : AWS Cloudfront, Cloudflare 
## 3. Capacity 

## 4. Availablity(가용성)
- 사용 시간(Uptime)을 전체 사용 시간(Uptime + Downtime)으로 나눈 값
- HA(Highly Availability) : 99.999% (5min break / yr)(5 nines) 
- 5 breaks not even allowed in several cases
  => replica, redundency  
- 서비스 수준 목표
    - SLA(Service Level Agreement): IT 서비스를 제공하는 업체와 사용하는 업체 간의 협약을 의미한다. 제공하는 서비스의 성능과 가용성 등 일정한 서비스 수준을 보장하기 위해 맺는 업체 간 계약이다.
    - SLO(Service Level Object)