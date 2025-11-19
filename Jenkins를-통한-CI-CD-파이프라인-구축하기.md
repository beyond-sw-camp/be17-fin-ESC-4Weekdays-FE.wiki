# CI/CD 파이프라인

## 📖 목차
1. [개요](#1-개요)
2. [기술 스택](#2-기술-스택)
3. [아키텍처 설계](#3-아키텍처-설계)
4. [배포 전략](#4-배포-전략)
5. [파이프라인 구성](#5-파이프라인-구성)
6. [트러블 슈팅](#6-트러블-슈팅)
7. [기타](#7-기타)
8. [결과](#8-결과)

---

# 1. 개요
![CI_CD 아키텍처](https://github.com/beyond-sw-camp/be17-fin-ESC-4Weekdays-FE/blob/dev/docs/CI_CD/fourweek_days%20CI_CD%20%EC%8B%9C%EC%8A%A4%ED%85%9C%20%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98.png)
## 목표
실무 환경과 동일한 완전 자동화된 배포 파이프라인을 목표로 시작되었습니다. 

코드를 푸시하면 빌드부터 배포까지 모든 과정이 자동으로 진행되며, 사용자는 서비스 중단을 전혀 느끼지 못하는 무중단 배포 환경을 구축했습니다.

### 핵심 목표
| 목표 | 설명 |
|------|------|
| 배포 자동화 | GitHub Push만으로 프로덕션 배포 완료 |
| Zero Downtime | 사용자는 배포를 인지하지 못함 |
| 안정성 우선 | 배포 실패 시 자동으로 이전 버전 유지 |
| 빠른 롤백 | 문제 발생 시 즉시 이전 버전으로 복구 |


# 2. 기술 스택

## 애플리케이션
- **Backend**: JDK 17, Spring Boot 3.5.6, Gradle
- **Frontend**: Node.js 22, Vue3, Tailwind
- **Database**: MariaDB (Kubernetes StatefulSet)

## 인프라
- **Orchestration**: Kubernetes Cluster
- **CI/CD**: Jenkins Kaniko 컨테이너 기반
- **Image Build**: Kaniko (Daemonless)
- **Registry**: Docker Hub
- **Storage**: Longhorn (분산 스토리지)
- **Monitoring**: Discord Webhook

## 배포 도구
| 도구 | 역할 | 선택 이유 |
|------|------|----------|
| Jenkins | CI/CD 오케스트레이션 | 자체 인프라에 최적화, 자유로운 커스터마이징 |
| Kaniko | 컨테이너 이미지 빌드 | Docker Daemon 불필요, DinD를 피해 보안 강화 |
| Kubernetes | 컨테이너 오케스트레이션 | 오토 스케일링, 오토 힐링 |


# 3. 아키텍처 설계

## 인프라
```
┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
                                         Kubernetes Cluster (온프레미스)                     
└───────────────────────────────────────────────────────────────────────────────────────────────────┘

        ┌─────────────────────┐
        │  ingress-nginx      │         외부 트래픽 진입점
        │  Nginx Ingress      │
        │  Controller         │
        └──────────┬──────────┘
                   │
                   ↓
        ┌─────────────────────┐
        │ fourweekdays-front  │         프론트엔드 계층
        ├─────────────────────┤
        │ Frontend Service    │
        │ ┌─────────────────┐ │
        │ │ Blue (Vue x1)   │ │
        │ │ Green (Vue x1)  │ │
        │ └─────────────────┘ │
        └──────────┬──────────┘
                   │ Reverse Proxy
                   ↓
        ┌─────────────────────┐
        │ fourweekdays-back   │         백엔드 + DB 계층
        ├─────────────────────┤
        │ Backend Service     │
        │ ┌─────────────────┐ │
        │ │ Blue (Spring x1)│ │
        │ │ Green (Spring x1│ │
        │ └─────────────────┘ │
        │         ↓           │
        │ ┌─────────────────┐ │
        │ │ MariaDB         │ │
        │ │ (StatefulSet)   │ │
        │ │ + Longhorn PV   │ │
        │ └─────────────────┘ │
        └─────────────────────┘

┌───────────────────────────┐            ┌───────────────────────────┐
│ fourweekdays-jenkins      │            │ longhorn-system           │
├───────────────────────────┤            ├───────────────────────────┤
│ Jenkins Master            │            │ Distributed Storage       │
│ Kaniko 동적 Agent Pods    │            │ - PV/PVC MariaDB          │
│  • Gradle                 │            │                           │
│  • Node.js                │            │                           │
│  • Kaniko                 │            │                           │
└───────────────────────────┘            └───────────────────────────┘
      CI/CD 파이프라인                         스토리지 레이어
```

## 네임스페이스 구성
프로젝트는 역할별로 네임스페이스를 분리하여 리소스를 격리하고 관리합니다

| 네임스페이스 | 역할 | 주요 리소스 |
|--------------|------|-------------|
| **ingress-nginx** | 외부 트래픽 진입점 | Nginx Ingress Controller |
| **fourweekdays-front** | 프론트엔드 애플리케이션 | Vue.js Deployments (Blue/Green), Service |
| **fourweekdays-back** | 백엔드 애플리케이션 + DB | Spring Boot Deployments (Blue/Green), Service, MariaDB StatefulSet |
| **fourweekdays-jenkins** | CI/CD 파이프라인 | Jenkins Master, Dynamic Agent Pods |
| **longhorn-system** | 분산 스토리지 | Longhorn Manager, Drivers, PV/PVC |

## 네임스페이스 전략
애플리케이션과 CI/CD 도구를 분리하여 보안과 관리 효율성을 높였습니다.

- **fourweekdays-jenkins**: Jenkins 전용 공간
- **fourweekdays-back**: 백엔드 + DB
- **fourweekdays-front**: 프론트엔드


# 4. 배포 전략

## Blue-Green 배포 채택 배경

**고려했던 배포 전략들:**

| 전략 | 장점 | 단점 | 채택 여부 |
|------|------|------|----------|
| Canary | 점진적 배포 | 복잡한 구성 | ❌ |
| Blue-Green | 즉시 롤백 가능 | 2배 리소스 필요 | ✅ |

### Blue-Green을 선택한 이유
1. **러닝커브 감소**: 익숙한 방식으로 러닝커브를 줄여 빠르게 CI/CD 환경을 구축
2. **즉각적인 롤백**: Service selector만 변경하면 복구
3. **명확한 버전 관리**: Blue/Green 두 버전만 관리
4. **안전한 검증**: 새 버전을 충분히 테스트 후 전환
5. **단순한 구조**: 복잡한 트래픽 분배 로직 불필요


# 5. 파이프라인 구성

## Jenkins 동적 Agent 전략
기존의 정적 Jenkins Agent 동적 Agent 생성 방식을 채택했습니다.
- 빌드마다 새로운 격리된 환경
- 리소스 효율적 (사용 후 자동 삭제)
- 멀티 컨테이너로 역할 분리

## Kaniko - Docker Daemon 없는 빌드
DinD 방식의 문제점
- Docker-in-Docker 필요 → 보안 위험
- Docker Daemon 관리 부담

Kaniko의 장점
- Dockerfile을 직접 파싱하여 이미지 레이어 생성
- Kubernetes 환경에 최적화
- 보안 향상

## Stage 흐름도
```
Backend
┌─────────────┐
│  Checkout   │ GitHub에서 release 브랜치 클론
└──────┬──────┘
       ↓
┌─────────────┐
│ Gradle Build│ ./gradlew bootJar
└──────┬──────┘
       ↓
┌─────────────┐
│Kaniko Build │ Docker 이미지 빌드 & Push
└──────┬──────┘
       ↓
┌─────────────┐
│   Deploy    │ Blue-Green 배포
└──────┬──────┘
       ↓
┌─────────────┐
│   Notify    │ Discord 알림
└─────────────┘
```

```
Frontend
┌─────────────┐
│  Checkout   │ GitHub에서 release 브랜치 클론
└──────┬──────┘
       ↓
┌─────────────┐
│ npm Build   │ npm ci && npm run build
└──────┬──────┘
       ↓
┌─────────────┐
│Kaniko Build │ Nginx 기반 이미지 빌드
└──────┬──────┘
       ↓
┌─────────────┐
│   Deploy    │ Blue-Green 배포
└──────┬──────┘
       ↓
┌─────────────┐
│   Notify    │ Discord 알림
└─────────────┘
```


# 6. 트러블 슈팅

## 6-1) Jenkins 파이프라인 타입과 브랜치 전략 불일치

배포 브랜치 전략으로 `release/251030`, `release/251031`처럼 날짜별로 브랜치를 생성하고, Jenkins Pipeline에서 브랜치 패턴을 `*/release/*`로 설정했습니다. 

GitHub Webhook은 정상적으로 도착했지만 빌드가 트리거되지 않는 문제가 발생했고, 이를 해결하는데 매우 오랜 시간이 소요되었습니다.

**시도한 설정**
```groovy
pipeline {
  agent {
    kubernetes { ... }
  }
  stages {
    stage('GitHub Checkout') {
      steps {
        checkout([$class: 'GitSCM',
          branches: [[name: '*/release/*']], // Github Webhook에 대해서 빌드 트리거가 발생하지 않는다...!!!
          userRemoteConfigs: [[url: 'https://github.com/...']]
        ])
      }
    }
  }
}
```

Jenkins에는 두 가지 파이프라인 타입이 있습니다.

 **일반 Pipeline**은 단일 브랜치를 고정해서 사용하는 방식이고, **Multibranch Pipeline**은 브랜치별로 자동으로 Job을 생성하는 방식입니다. 

우리는 일반 Pipeline을 사용했지만 `release/날짜` 형태의 여러 브랜치를 사용하려 했기 때문에, Jenkins가 브랜치 이름을 폴더로 인식하여 GitHub에서 정확히 pull 해야 할 브랜치를 찾지 못한 것으로 판단됩니다.

결국 브랜치 전략을 단순화하여 배포 브랜치를 `release`로 고정하고, 브랜치 패턴을 `*/release`로 변경하는 방식으로 문제를 해결했습니다. 

날짜별 버전 관리는 Docker 이미지 태그(`BUILD_NUMBER`)로 대체했습니다.

```groovy
// 브랜치를 release로 고정
checkout([$class: 'GitSCM',
  branches: [[name: '*/release']],
  userRemoteConfigs: [[url: 'https://github.com/...']]
])
```

---




# 7. 기타
## 프로젝트 파일
```
k8s/
├── Jenkinsfile      # 파이프라인 정의
├── deployment.yml   # Blue/Green Deployment
├── service.yml      # Service (트래픽 라우팅)
└── configmap.yml    # 환경 변수
```

# 8. 결과
## 무중단 배포
![프론트엔드 무중단 배포](https://github.com/beyond-sw-camp/be17-fin-ESC-4Weekdays-FE/blob/dev/docs/CI_CD/%ED%94%84%EB%A1%A0%ED%8A%B8%20%EB%AC%B4%EC%A4%91%EB%8B%A8%20%EB%B0%B0%ED%8F%AC%202.gif)
![백엔드 무중단 배포](https://github.com/beyond-sw-camp/be17-fin-ESC-4Weekdays-FE/blob/dev/docs/CI_CD/%EB%B0%B1%20%EB%AC%B4%EC%A4%91%EB%8B%A8%20%EB%B0%B0%ED%8F%AC%202.gif)

## 배포 상태
![서버 대시보드](https://github.com/beyond-sw-camp/be17-fin-ESC-4Weekdays-FE/blob/dev/docs/CI_CD/%EB%B0%B0%ED%8F%AC%20%EC%83%81%ED%83%9C.png)

## Github Repository
- [**Backend Repository**](https://github.com/beyond-sw-camp/be17-fin-ESC-4Weekdays-BE)
- [**Frontend Repository**](https://github.com/beyond-sw-camp/be17-fin-ESC-4Weekdays-FE)