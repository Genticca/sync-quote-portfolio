<div align="center">

# SyncQuote

**업비트와 바이낸스의 코인 시세를 실시간으로 보여 주는 조회 서비스**

멋쟁이사자처럼 AWS Cloud Engineering 과정 팀 프로젝트 · 2026.06 ~ 2026.07<br>
5인 팀 · 팀장 · 길상현 ([@Genticca](https://github.com/Genticca))

![Java](https://img.shields.io/badge/Java_21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

</div>

## 소개

거래소에서 받은 시세를 Redis와 MySQL에 저장하고 화면의 현재가와 차트를 새로고침 없이 갱신하는 서비스입니다.
VMware 가상 머신에 Kubernetes를 구성해 배포했고 외부에서 접속해 시연했습니다.

저는 팀장으로 업무를 나누면서 Spring Boot 조회 API를 맡았습니다. 팀원이 만든 Kubernetes 배포 설정과 시세 수집기를 함께 고쳤고 이미지 게시 워크플로우와 모니터링 설정을 추가했습니다.

이 저장소는 포트폴리오 정리용입니다. 코드는 아래 두 저장소에 있고 설명마다 해당 커밋을 연결했습니다.

| 저장소 | 내용 |
|---|---|
| [SyncQuote](https://github.com/Genticca/SyncQuote) | Spring Boot 조회 API, 실시간 전송(SSE), 이미지 게시 워크플로우 |
| [SyncQuote_Infra](https://github.com/Genticca/SyncQuote_Infra) | Kubernetes 배포 설정, Go 시세 수집기, 모니터링, 가상 머신 구성 스크립트 |

Vue 3로 만든 화면은 [SyncQuote_Front](https://github.com/Genticca/SyncQuote_Front)에 따로 두었습니다. 커밋이 섞이지 않도록 저장소를 셋으로 나눴습니다.

## 한눈에 보기

| 저장소 | 작업 | 내용 |
|---|---|---|
| 공통 | [시연 전 멈춘 시세](#incident) | 읽는 Redis, 메모리 한도, 읽기 시작점을 차례로 고쳐 시세가 다시 갱신되게 했다 |
| SyncQuote | [시세 조회 API](#api) | 1초봉은 Redis, 1분봉은 MySQL에서 읽고 새 시세는 SSE로 보낸다 |
| SyncQuote | [배포 대기로 막힌 테스트](#ci) | 배포할 서버가 없어도 테스트와 이미지 게시는 끝나게 했다 |
| SyncQuote_Infra | [배포 구성](#deploy) | 배포 설정을 계층별로 나누고 Redis와 MySQL은 클러스터 밖에 두었다 |
| SyncQuote_Infra | [시세 수집기 오류](#collector) | 바이낸스 가격이 다른 값으로 바뀌는 문제와 수집기가 종료되는 문제를 고쳤다 |
| SyncQuote_Infra | [모니터링](#monitoring) | 서버, MySQL, Redis의 지표를 Prometheus로 모아 Grafana에서 볼 수 있게 했다 |

> [!NOTE]
> 현재가 API의 첫 구현과 SSE 연결 관리([9785cca](https://github.com/Genticca/SyncQuote/commit/9785cca)), Go 시세 수집기([5d49768](https://github.com/Genticca/SyncQuote_Infra/commit/5d49768)), 초기 Kubernetes 배포 설정([23f0c6f](https://github.com/Genticca/SyncQuote_Infra/commit/23f0c6f))은 팀원이 만들었습니다.

## 아키텍처

```mermaid
flowchart LR
    EX["업비트 · 바이낸스"]
    USER["브라우저"]

    subgraph K8S["Kubernetes"]
        COL["Collector<br/>시세 수집"]
        ARC["Archiver<br/>1분봉 집계와 저장"]
        ING["NGINX Ingress"]
        FRONT["화면<br/>Vue 3"]
        API["조회 API<br/>Spring Boot"]
    end

    subgraph DB["클러스터 밖 가상 머신"]
        REDIS[("Redis")]
        MYSQL[("MySQL")]
    end

    EX -->|WebSocket| COL
    COL -->|실시간 시세| REDIS
    REDIS --> ARC
    ARC -->|1분봉과 최신 시세| MYSQL
    REDIS --> API
    MYSQL --> API
    USER --> ING
    ING -->|"/"| FRONT
    ING -->|"/api/v1"| API
```

- **수집**: Collector가 거래소 WebSocket에서 받은 시세를 Redis에 씁니다.
- **저장**: Archiver가 60초마다 Redis의 1초봉을 1분봉으로 묶어 MySQL에 저장합니다. 종목별 최신 시세도 함께 저장합니다.
- **조회**: 첫 화면은 MySQL에 저장된 최신 시세로 채우고 그 뒤로는 API가 Redis에서 읽은 새 시세를 SSE로 보냅니다.

---

<a id="incident"></a>

## 시연 전 멈춘 시세

시연을 앞두고 화면의 가격이 예전 값에 멈춰 있었습니다. 첫 화면은 MySQL에서 읽기 때문에 가격은 보였지만 그 뒤의 갱신이 오지 않는 상태였습니다.
수집기와 API의 로그를 따라가며 원인을 찾았고 하나를 고치면 다음 문제가 드러나 두 저장소를 오가며 고쳤습니다.

| 순서 | 원인 | 고친 내용 | 커밋 |
|:---:|---|---|---|
| 1 | 시세 키를 찾는 패턴에 자료형이 다른 키까지 걸려 조회가 중간에 끊김 | 해당 키를 조회 대상에서 제외 | SyncQuote [db8d7d7](https://github.com/Genticca/SyncQuote/commit/db8d7d7) |
| 2 | 수집기는 수집용 Redis에 쓰는데 API는 다른 Redis를 읽음 | API의 연결 주소를 수집용 Redis로 변경 | SyncQuote_Infra [5afe1db](https://github.com/Genticca/SyncQuote_Infra/commit/5afe1db) |
| 3 | 쌓인 시세를 처음부터 모두 읽다가 메모리 부족으로 API가 재시작을 반복 | 메모리 한도를 256Mi에서 1Gi로 올리고 JVM 힙 비율을 70%로 지정 | SyncQuote_Infra [6d547b2](https://github.com/Genticca/SyncQuote_Infra/commit/6d547b2) |
| 4 | 새로 접속하면 지난 가격부터 전송됨 | 마지막 기록 이후만 읽고 종목마다 최신 시세 한 건만 전송 | SyncQuote [1a0c480](https://github.com/Genticca/SyncQuote/commit/1a0c480) |

메모리 한도는 서버로 쓰던 노트북의 사양을 넘지 않는 선에서 올려 재시작부터 멈췄습니다.
그다음 읽기 시작점을 바꿨습니다. 실시간으로 시세를 보는 서비스라면 접속하자마자 최신 가격이 보여야 한다고 생각했기 때문입니다.

```diff
-    private static final String FIRST_RECORD_ID = "0-0";
...
-                String lastRecordId = lastRecordIds.getOrDefault(key, FIRST_RECORD_ID);
+                String lastRecordId = lastRecordIds.computeIfAbsent(key, tickerStreamRedisRepository::latestId);
...
+                TickerStreamRedisRepository.StreamEntry latest = entries.get(entries.size() - 1);
+                lastRecordIds.put(latest.key(), latest.recordId());
```

고친 뒤 시연에서는 비트코인 가격이 계속 갱신됐습니다. 시세 기록이 Redis에 끝없이 쌓이지 않도록 종목별로 약 1,000건까지만 남기는 제한도 추가했습니다([7ae7a4a](https://github.com/Genticca/SyncQuote_Infra/commit/7ae7a4a)).

**코드** · [읽기 시작점과 최신 시세 전송](https://github.com/Genticca/SyncQuote/blob/a9ced783dc9972f3647df4714ef275fc1970864c/src/main/java/com/syncquote/ticker/stream/TickerStreamConsumer.java#L39-L62) · [조회 대상에서 제외한 키](https://github.com/Genticca/SyncQuote/blob/a9ced783dc9972f3647df4714ef275fc1970864c/src/main/java/com/syncquote/ticker/redis/TickerStreamRedisRepository.java#L33-L46) · [API 메모리와 Redis 주소](https://github.com/Genticca/SyncQuote_Infra/blob/0656bb8e2b0a40ed07d6150a19a9c6dc3cd1f937/web/api-deployment.yaml#L39-L78)

---

## SyncQuote

<a id="api"></a>

### 시세 조회 API

| 요청 | 내용 | 읽는 곳 |
|---|---|---|
| `GET /api/v1/markets` | 거래소별 종목 목록 | Redis, 없으면 MySQL |
| `GET /api/v1/tickers` | 종목별 최신 시세 | MySQL |
| `GET /api/v1/candles` | 차트용 봉 데이터 | 1초봉은 Redis, 1분봉은 MySQL |
| `GET /api/v1/stream/tickers` | 현재가 실시간 전송 (SSE) | Redis |
| `GET /api/v1/stream/candles` | 1초봉 실시간 전송 (SSE) | Redis |

- **프로젝트 뼈대와 종목, 봉 API를 만들었습니다.** 종목, 봉, 현재가를 도메인별로 나누고 Redis 키와 공통 설정을 둘 자리를 먼저 잡았습니다.
- **현재가 API는 팀원의 구현을 이어받아 고쳤습니다.** 수집기가 쓰는 필드 이름과 API가 읽는 이름이 달라 등락 표시와 52주 고가, 저가가 비어 있던 문제를 맞췄습니다.
- **없는 경로가 서버 오류로 보이지 않게 했습니다.** 정의되지 않은 경로와 메서드가 500으로 응답되던 것을 404와 405로 구분하고 같은 오류 형식으로 돌려줍니다.

**코드** · [프로젝트 구조 a23bcbe](https://github.com/Genticca/SyncQuote/commit/a23bcbe) · [종목 API d1d1a55](https://github.com/Genticca/SyncQuote/commit/d1d1a55) · [봉 API와 SSE d278ff5](https://github.com/Genticca/SyncQuote/commit/d278ff5) · [52주 고가와 저가 0ed342d](https://github.com/Genticca/SyncQuote/commit/0ed342d) · [404와 405 구분 3e9b551](https://github.com/Genticca/SyncQuote/commit/3e9b551)

<a id="ci"></a>

### 배포 대기로 막힌 테스트

테스트와 이미지 게시는 GitHub이 제공하는 러너에서, 클러스터 배포는 직접 등록한 러너에서 실행하도록 워크플로우를 구성했습니다.
그런데 배포용 러너를 아직 등록하지 않아 배포 작업이 계속 대기했습니다. 워크플로우를 한 번에 하나씩 실행하도록 설정해 둔 탓에 다음 커밋은 테스트조차 시작하지 못했습니다.

러너가 준비됐을 때만 배포 작업이 실행되도록 조건을 추가했습니다. 아래는 주석을 뺀 발췌입니다.

```yaml
  deploy:
    name: Deploy to Kubernetes
    if: ${{ vars.DEPLOY_ENABLED == 'true' }}
    runs-on: [self-hosted, linux, x64]
    needs: build-and-push
```

조건을 추가한 뒤에는 테스트와 이미지 게시가 배포를 기다리지 않고 끝났습니다. 시세 수집기의 워크플로우에도 같은 조건을 넣었습니다.
자동 배포는 프로젝트가 끝날 때까지 켜지 않았고 시연 환경에는 수동으로 배포했습니다.

**코드** · [워크플로우 추가 75fff0c](https://github.com/Genticca/SyncQuote/commit/75fff0c) · [배포 조건 c54f092](https://github.com/Genticca/SyncQuote/commit/c54f092) · [수집기 배포 조건 b08961e](https://github.com/Genticca/SyncQuote_Infra/commit/b08961e) · [실행 기록](https://github.com/Genticca/SyncQuote/actions)

---

## SyncQuote_Infra

<a id="deploy"></a>

### 배포 구성

팀원이 만든 배포 설정을 웹, 데이터, MySQL 계층으로 나누고 Kustomize로 한 번에 적용할 수 있게 정리했습니다.

- **Redis와 MySQL은 클러스터 밖 가상 머신에 두었습니다.** API나 수집기를 다시 배포해도 데이터베이스는 영향을 받지 않습니다. Pod는 Service 이름으로 접속하고 실제 주소는 Endpoints에서 관리합니다.
- **수집과 저장을 따로 실행합니다.** 같은 이미지를 실행 모드만 바꿔 Collector와 Archiver로 나눴습니다. 두 컨테이너는 root가 아닌 계정과 읽기 전용 파일 시스템으로 실행합니다.
- **API 자동 확장에 속도 제한을 두었습니다.** CPU 사용률 70%를 기준으로 Pod를 2개에서 4개까지 늘립니다. 노드가 하나뿐이라 Pod가 한꺼번에 늘지 않도록 확장은 60초에 1개, 축소는 120초에 1개로 제한했습니다.

**코드** · [계층별 정리 aafa6c9](https://github.com/Genticca/SyncQuote_Infra/commit/aafa6c9) · [Redis 연결 설정](https://github.com/Genticca/SyncQuote_Infra/blob/0656bb8e2b0a40ed07d6150a19a9c6dc3cd1f937/data/redis-collector.yaml#L30-L59) · [자동 확장 속도 18600c4](https://github.com/Genticca/SyncQuote_Infra/commit/18600c4)

<a id="collector"></a>

### 시세 수집기 오류

팀원이 Go로 만든 수집기에서 두 가지 문제를 고쳤습니다.

- **바이낸스 가격이 다른 값으로 바뀌었습니다.** 바이낸스는 현재가를 `c`, 통계 종료 시각을 `C`로 보냅니다. Go의 JSON 변환은 정확히 맞는 필드가 없으면 대소문자를 구분하지 않아 `C`의 시각 값이 현재가를 덮어썼습니다. 대문자 키를 받을 필드를 따로 만들어 해결했습니다.
- **연결이 잠시 조용하면 수집기가 종료됐습니다.** 1초 동안 메시지가 없으면 이미 실패한 연결을 반복해서 다시 읽다가 오류로 종료됐습니다. 대기 시간을 60초로 늘리고 읽기에 실패하면 새로 연결하도록 바꿨습니다.

**코드** · [바이낸스 가격 4ea421f](https://github.com/Genticca/SyncQuote_Infra/commit/4ea421f) · [수집기 재연결 7ae7a4a](https://github.com/Genticca/SyncQuote_Infra/commit/7ae7a4a) · [컨테이너와 상태 확인 c21a726](https://github.com/Genticca/SyncQuote_Infra/commit/c21a726)

<a id="monitoring"></a>

### 모니터링

Prometheus가 가상 머신과 MySQL, Redis의 지표를 15초마다 모으고 Grafana에서 볼 수 있게 설정했습니다.

- **Redis와 MySQL이 살아 있는지 확인했습니다.** 읽기와 쓰기, CPU 사용량도 함께 봤습니다.
- **1초봉이 밀리는지 볼 수 있게 했습니다.** Archiver가 처리하지 못한 1초봉이 Redis에 얼마나 쌓였는지도 수집합니다.
- **모니터링 화면은 외부에 열지 않았습니다.** Grafana와 Prometheus는 클러스터 안에서만 접근할 수 있고 필요할 때 포트 포워딩으로 접속합니다.

**코드** · [모니터링 구성 4a1725f](https://github.com/Genticca/SyncQuote_Infra/commit/4a1725f) · [1초봉 지연 지표 d176d92](https://github.com/Genticca/SyncQuote_Infra/commit/d176d92) · [외부 노출 제거 cf37045](https://github.com/Genticca/SyncQuote_Infra/commit/cf37045)

---

## 아쉬운 점과 다음 과제

- **부하 테스트를 하지 못했습니다.** 팀원의 초안을 바탕으로 [k6 스크립트](https://github.com/Genticca/SyncQuote_Infra/tree/main/loadtest)까지 준비했지만 일정 안에 측정하지 못했습니다. 자동 확장이 실제 부하에서 어떻게 동작하는지와 API 메모리 1Gi가 적정한지는 더 확인해야 합니다.
- **알람이 없습니다.** 지표는 볼 수 있지만 문제가 생겼을 때 알려 주지는 않습니다.
- **API 테스트가 부족합니다.** 지금은 애플리케이션이 정상적으로 뜨는지만 확인합니다. 시세를 읽고 보내는 과정을 검사하는 테스트가 필요합니다.
- **가상화 도구를 다시 고르고 싶습니다.** 당시에는 아는 도구가 VMware뿐이라 Ubuntu 위에 VMware Workstation을 설치해 썼는데 호환성 문제가 많았습니다. 다음에는 KVM이나 물리 서버에 직접 구성하는 방법부터 검토하려고 합니다.

## 기술 스택

| 영역 | 기술 |
|---|---|
| API | Java 21, Spring Boot 4, MyBatis, Server-Sent Events |
| 수집 | Go, WebSocket |
| 저장 | Redis, MySQL |
| 배포 | Docker, Kubernetes, Kustomize, NGINX Ingress, GitHub Actions, GitHub Container Registry |
| 모니터링 | Prometheus, Grafana |
| 서버 | Ubuntu Server, VMware Workstation |
