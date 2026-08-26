## 🎮 캐릭캐릭스터디 (Character Study)

#### 👨‍💻 SSAFY 13기 2학기 광주 4반 특화 프로젝트 - 게이미피케이션을 접목한 학습 동기부여 애플리케이션


---

## 📑 목차

* [프로젝트 개요](#-프로젝트-개요)
  * [팀원 소개](#1️⃣-팀원-소개)
  * [기획 배경](#2️⃣-기획-배경)
* [서비스 소개](#-서비스-소개)
  * [핵심 기능](#-핵심-기능)
* [기술적 차별화](#-기술적-차별화)
* [개발 환경](#-개발-환경)
* [프로젝트 구조](#-프로젝트-구조)
* [협업 환경](#-협업-환경)
* [프로젝트 일정](#-프로젝트-일정)
* [프로젝트 산출물](#-프로젝트-산출물)
  * [API 명세서](#1️⃣-api-명세서)
  * [화면 설계서](#2️⃣-화면-설계서)
  * [ERD](#3️⃣-erd)
  * [시스템 아키텍처](#4️⃣-시스템-아키텍처)

---

## 🎮 프로젝트 개요

### 1️⃣ 팀원 소개

추지웅| 김민혁 | 김소중 | 양대열 | 오승호 | 정유진 | 
|:-:|:-:|:-:|:-:|:-:|:-:|
| ![팀원 사진](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/picture_chu.png) | ![팀원 사진](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/picture_kimminhyeok.png) | ![팀원 사진](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/picture_kimsojung.png) | ![팀원 사진](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/picture_yang.png) | ![팀원 사진](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/picture_oh.png) | ![팀원 사진](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/picture_jeong.png) |
| PL, BE | FE, Design | FE | Infra | Frontend, Unity | BE, FE |

### 2️⃣ 기획 배경


***혼자 공부할 때 이런 경험이 있으신가요?***

>
* 책상 앞에 오래 앉아있긴 했는데... 머리 속에 남는 게 없다
* 유튜브만 보다가 시간이 흘러간다
* 카페에 나가서 공부하려고 해도 씻고 나가는 게 귀찮다
...

이러한 학습 동기 부여의 어려움을 해결하기 위해 기존 "열품타"와 같은 서비스들이 등장했지만,<br/>
여전히 **신뢰성 부족**과 **개인정보 노출** 등의 한계점이 존재합니다.

캐릭캐릭스터디는 이러한 한계점을 해결하고자 만들어졌습니다.<br/>
**AI 집중도 분석**과 **3D 캐릭터**를 통해 객관적이고 재미있는 학습 경험을 제공하며<br/>
**게이미피케이션 요소**로 지속적인 학습 동기를 부여합니다.

---

## 🎮 서비스 소개


###  핵심 기능

#### 1) AI 집중도 분석

**MediaPipe**를 사용한 실시간 얼굴/자세 분석으로 객관적인 집중 상태를 판단합니다.

* **머리 각도 분석**: 적절한 방향을 향하고 있는지 판단
* **시선 추적**: 눈이 적절한 곳을 향하고 있는지 분석
* **졸음 감지**: 눈 깜빡임과 얼굴 각도로 졸음 상태 감지
* 얼굴 각 포인트의 좌표를 기반으로 규칙 기반 상태 분류

***

#### 2) 3D 캐릭터 연동

| 공부하는 모습 | 졸고 있는 모습 |
|:-:|:-:|
| ![3D 캐릭터 화면 이미지 - 집중](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/character_1.gif) | ![3D 캐릭터 화면 이미지 - 졸음](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/character_2.gif) |

AI 분석 결과가 **Unity 3D 캐릭터**에 실시간 반영됩니다.<br/>
사용자가 집중하면 캐릭터도 집중하고, 졸면 캐릭터도 조는 모습을 보여줍니다.

* **실시간 상태 반영**: AI 분석 → 캐릭터 애니메이션 자동 변경
* **개인정보 보호**: 실제 얼굴 대신 캐릭터로 상태 공유
* **몰입감 향상**: 귀여운 캐릭터로 학습 재미 증대

***

#### 3) 게이미피케이션 시스템

사용자의 학습 동기 부여를 위해 다양한 게이미피케이션 시스템을 제공합니다.
학습 시간에 비례해 경험치와 코인을 획득하고, 다양한 보상을 얻을 수 있습니다.
또한 다양한 카테고리의 챌린지를 통해 학습 목표를 설정하고 달성할 수 있습니다.
| 캐릭터/테마 수집 | 뽑기 |
|:-:|:-:|
| ![캐릭터 화면](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/charaters.jpg) | ![뽑기](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/gatch.jpg) |

| 거래소 | 챌린지 |
|:-:|:-:|
| ![거래소](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/trade_sell.jpg) | ![챌린지](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/challenge_list_1.jpg) |

* **경험치/레벨**: 공부 시간에 비례한 성장 시스템
* **코인 시스템**: 학습 활동으로 획득한 코인으로 뽑기 참여
* **캐릭터 수집**: 다양한 캐릭터와 테마 수집의 재미
* **거래소**: 사용자 간 캐릭터/테마 거래 가능
* **랭킹 시스템**: 전체 사용자 대상 랭킹 경쟁

***


#### 4) 스터디 그룹 & 룸

함께 공부할 수 있는 그룹과 룸 시스템을 제공합니다.
스터디 그룹은 장기적인 목표를 가진 유저들의 커뮤니티입니다.

| 스터디 그룹 생성 | 스터디 그룹 리스트 |
|:-:|:-:|
| ![룸 화면 이미지](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/studygroup_create.jpg) | ![그룹 화면 이미지](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/studygroup_list.jpg) |

스터디 룸은 실제 학습 시 입장하며, AI를 통해 인식된 상태 정보가 캐릭터에 반영되는 공간입니다. 다른 캐릭터의 상태 변화를 실시간으로 감지할 수 있으며, 채팅 등의 소통도 가능합니다

![스터디 화면 이미지](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/studyroom_inside.png)

* **스터디 그룹**: 장기적인 학습 커뮤니티 형성
* **스터디 룸**: 실시간 함께 공부하는 공간
* **실시간 채팅**: WebSocket 기반 실시간 소통
* **집중도 공유**: 다른 사용자들의 학습 상태 실시간 확인

***

#### 5) 소셜 기능

| 친구 관리 | 1대1 채팅 |
|:-:|:-:|
| ![친구 관리](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/friends_list.jpg) | ![1대1 채팅 이미지](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/chat_1.jpg) |

친구와 함께하는 학습 경험을 제공합니다.

* **친구 시스템**: 친구 추가/삭제, 차단 기능
* **개인 채팅**: 1:1 실시간 채팅
* **알림 시스템**: 메시지, 친구 요청 등 실시간 알림

---


## 🎮 기술 스택

|FE| ![React Native](https://img.shields.io/badge/React_Native-%2361DAFB?style=for-the-badge&logo=react&logoColor=white) ![Expo](https://img.shields.io/badge/Expo-%23000020?style=for-the-badge&logo=expo&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-%23F7DF1E?style=for-the-badge&logo=javascript&logoColor=white) ![WebView](https://img.shields.io/badge/WebView-%234285F4?style=for-the-badge&logo=googlechrome&logoColor=white) |
|:-|:-|
|**BE**| ![OpenJDK17](https://img.shields.io/badge/OpenJDK_17-%23EE7208?style=for-the-badge&logo=openjdk) ![SpringBoot](https://img.shields.io/badge/Spring_Boot_3.5-%236DB33F?style=for-the-badge&logo=SpringBoot&logoColor=white) ![Spring Security](https://img.shields.io/badge/spring_security-%236DB33F?style=for-the-badge&logo=springsecurity&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL_8.0-%231A6997?style=for-the-badge&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23FF4438?style=for-the-badge&logo=redis&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket-%23333333?style=for-the-badge&logo=socket&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-%23FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)|
|**AI**| ![Python](https://img.shields.io/badge/Python-%233776AB?style=for-the-badge&logo=python&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-%23FF6F00?style=for-the-badge&logo=google&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-%235C3EE8?style=for-the-badge&logo=opencv&logoColor=white) |
|**3D**| ![Unity](https://img.shields.io/badge/Unity-%23000000?style=for-the-badge&logo=unity&logoColor=white) ![C#](https://img.shields.io/badge/C%23-%23239120?style=for-the-badge&logo=csharp&logoColor=white) |
|**Infra**| ![AWS EC2](https://img.shields.io/badge/aws-ec2-%23F68536?style=for-the-badge&logo=aws&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%232496ED?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![Nginx](https://img.shields.io/badge/nginx-%23009639?style=for-the-badge&logo=nginx&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-%23F46800?style=for-the-badge&logo=grafana&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-%23E6522C?style=for-the-badge&logo=prometheus&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-%2300B74A?style=for-the-badge&logo=grafana&logoColor=white)|
|**Other**| ![GitHub](https://img.shields.io/badge/github-%23181717?style=for-the-badge&logo=github&logoColor=white) ![GitLab](https://img.shields.io/badge/gitlab-%23FC6D26?style=for-the-badge&logo=gitlab&logoColor=white) ![Notion](https://img.shields.io/badge/notion-000000?style=for-the-badge&logo=notion&logoColor=white) ![Figma](https://img.shields.io/badge/figma-%23F24E1E?style=for-the-badge&logo=figma&logoColor=white) |

### AI 모션 분석

![AI 분석 화면 이미지](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/mediapipe.png)

**MediaPipe**를 활용한 경량화된 실시간 모션 분석:
* **실시간 처리**: 모바일 환경에서도 부드러운 실시간 분석
* **견고함**: 다양한 학습 환경에서 안정적인 동작
* **개인정보 보호**: 얼굴 좌표만 분석, 실제 영상 저장하지 않음
---

## 🎮 프로젝트 구조

#### 💼 전체 구조

```plaintext
프로젝트 루트/
├── 📁BE/                           # 백엔드 마이크로서비스
│   ├── 📁character-service/        # 게이미피케이션 서비스
│   ├── 📁study-service/           # 학습 관리 서비스  
│   └── 📁user-service/            # 사용자 관리 서비스
├── 📁FE/                          # React Native 프론트엔드
├── 📁AI/                          # AI 모션 분석 클라이언트
│   └── 📁motion-client/           # Python 모션 분석 예제
└── 📁TIL/                         # 팀원별 개발 일지
```

#### 💼 Backend (마이크로서비스)

```plaintext
각 서비스/
├── 📁src/main/java/com/ssafy/{service_name}/
│   ├── {ServiceName}Application.java
│   ├── 📁{domain}/                # 도메인별 패키지
│   │   ├── 📁controller/          # REST 컨트롤러
│   │   ├── 📁domain/              # JPA 엔티티
│   │   ├── 📁dto/                 # 데이터 전송 객체
│   │   ├── 📁repository/          # 데이터 접근 (JPA + QueryDSL)
│   │   └── 📁service/             # 비즈니스 로직
│   ├── 📁common/                  # 공통 설정 및 유틸리티
│   └── 📁security/                # 보안 관련 (user-service만)
└── 📁src/main/resources/
    ├── application.properties
    └── 📁db/migration/            # Flyway 마이그레이션
```

#### 💼 Frontend (React Native + 웹뷰)

```plaintext
📁FE/src/
├── 📁components/                  # 재사용 가능한 컴포넌트
│   ├── 📁atoms/                   # 최소 단위 컴포넌트
│   ├── 📁molecules/               # 중간 단위 컴포넌트
│   ├── 📁organisms/               # 복합 컴포넌트
│   └── 📁templates/               # 페이지 템플릿
├── 📁pages/                       # 화면 페이지
├── 📁services/                    # API 서비스
├── 📁stores/                      # 상태 관리
├── 📁hooks/                       # 커스텀 훅
└── 📁utils/                       # 유틸리티 함수
```

#### 💼 AI 모션 분석

```plaintext
📁AI/motion-client/
├── motion_http_client.py          # HTTP API 기반 모션 분석 클라이언트
├── batch_pose_client.py           # WebSocket 배치 전송 클라이언트
├── pose_client.py                 # 로컬 모션 분석 예제
└── 📁logs/                        # 분석 로그
```

---

## 🎮 협업 환경

#### 1) GitLab


* **조직 관리**: GitHub Organization으로 멀티 레포지토리 관리
* **브랜치 전략**: 기능별 브랜치 + Pull Request 리뷰
* **코드 리뷰**: 팀원 간 상호 리뷰를 통한 코드 품질 관리
* **커밋 컨벤션**: 일관된 커밋 메시지 규칙 적용

#### 2) Figma


* **디자인 시스템**: 통일된 UI/UX 컴포넌트 관리
* **프로토타이핑**: 인터랙션이 포함된 프로토타입 제작
* **협업**: 실시간 협업을 통한 빠른 피드백

#### 3) Notion


* **프로젝트 문서화**: API 명세서, 회의록, 개발 가이드
* **일정 관리**: 스프린트 계획 및 진행 상황 추적
* **지식 공유**: 팀원 간 학습 내용 및 트러블슈팅 공유

---

## 🎮 프로젝트 일정


| 주차 | 기간 | 주요 활동 |
|:-:|:-:|:-|
| 1주차 | 07/14-07/19 | 프로젝트 기획, 기술 스택 선정, 환경 구축 |
| 2주차 | 07/22-07/26 | 백엔드 API 개발, 프론트엔드 UI 컴포넌트 개발 |
| 3주차 | 07/29-08/02 | AI 모션 분석 구현, Unity 3D 캐릭터 제작 |
| 4주차 | 08/05-08/09 | 통합 테스트, 게이미피케이션 기능 구현 |
| 5주차 | 08/12-08/16 | 배포 환경 구축, 성능 최적화 |
| 6주차 | 08/19-08/23 | 최종 테스트, 발표 준비 |

---

## 🎮 프로젝트 산출물


### 1️⃣ API 명세서

[\[API 명세서\]](https://conscious-drop-a97.notion.site/API-234a5c7aa2bb808cb3dbe277fe85173e?pvs=74)

* **Swagger/OpenAPI**: 자동 생성된 API 문서
* **마이크로서비스별 분리**: 각 서비스별 독립적인 API 문서
* **실시간 테스트**: Swagger UI를 통한 API 실시간 테스트 가능

***

### 2️⃣ 화면 설계서

![Figma 화면 설계서 이미지](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/figma.png)

* **와이어프레임**: 전체 화면 구조 설계
* **프로토타입**: 인터랙션이 포함된 동작 설계
* **디자인 시스템**: 일관된 UI 컴포넌트 라이브러리

***

### 3️⃣ ERD

| user-service | study-service | character-service |
|:-:|:-:|:-|
| ![user](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/DB_user.png) | ![study](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/DB_study.png) | ![character](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/DB_character.png) |

마이크로서비스별로 분리된 데이터베이스 설계:
* **user-service**: 사용자, 친구, 개인 채팅, 알림
* **study-service**: 스터디 그룹/룸, 채팅, 모션 분석, 학습 기록
* **character-service**: 캐릭터, 테마, 거래소, 챌린지, 랭킹


***

### 4️⃣ 시스템 아키텍처

![소프트웨어 아키텍처 다이어그램](https://raw.githubusercontent.com/SSAFY-S13P11C201/.github/main/profile/images/Web%20App%20Reference%20Architecture.png)

  서비스별 독립적인 개발과 확장이 가능한 마이크로서비스 구조:
* **character-service**: 게이미피케이션 (캐릭터/테마, 거래소, 경험치/랭킹, 챌린지)
* **study-service**: 학습 관리 (스터디 그룹/룸, 채팅, 모션 분석, 학습 분석)  
* **user-service**: 사용자 관리 (인증, 친구, 개인 채팅, 알림)
* Frontend: Unity WebGL 기반 프론트엔드 (Nginx 서빙) ⚙️ 인프라 구성 Kubernetes 클러스터
* 플랫폼: **Kubernetes**

데이터베이스

* MySQL: 각 마이크로서비스별 전용 데이터베이스
* Redis: 캐싱 및 세션 관리

Infra: 
* RabbitMQ: 서비스 간 메시징 모니터링 스택
* Prometheus: 메트릭 수집
* Grafana: 시각화 대시보드
* Loki: 로그 집계
* Promtail: 로그 수집 에이전트 🔧 CI/CD 파이프라인 Jenkins 설정
* Jenkins 서버: GitLab 연동

파이프라인:
* character-service-pipeline
* study-service-pipeline
* user-service-pipeline
* Docker Hub 레지스트리
* Organization: yangdaeyeol
* 자동 빌드: GitLab 푸시 시 자동 빌드 및 배포

---

**🎮 캐릭캐릭스터디**는 단순한 학습 관리 도구가 아닌, AI 분석과 3D 캐릭터가 만들어내는 새로운 학습 경험을 제공합니다.<br/>
**"공부도 재미있게, 캐릭캐릭스터디와 함께!"**