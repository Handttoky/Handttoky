<p align="center"><img width="100%" src="https://capsule-render.vercel.app/api?type=rounded&amp;color=0:EDE7FF,100:D8EEFF&amp;height=154&amp;section=header&amp;text=Chanyoung&amp;fontSize=48&amp;fontColor=30275B&amp;fontAlignY=41&amp;desc=Backend%20Developer&amp;descAlignY=70&amp;descSize=16" alt="Chanyoung · Backend Developer"></p>

## 안녕하세요, 박찬영입니다

**배포한 서비스가 실제 환경에서 동작하는 것까지 확인합니다.**

- **SIMVEX** · GitHub Actions와 Docker Compose로 배포를 구성하고 서비스 동작을 확인했습니다. [배포 커밋](https://github.com/HexabrewD/Simvex-Backend/commit/eb69f747446b9e8b15e3e7eb1de9861c5ecde54f)
- **PublicShield** · Gemini 분류 모듈을 데스크톱 검토 흐름에 연결했습니다. [프로젝트 설명](#publicshield)
- **스마트 도어락** · 하드웨어 회로를 설계하고 배선했으며, 팀 서버 코드를 Raspberry Pi와 연동했습니다. [팀 장치 코드](https://github.com/jnucpe20/raspi-public)

## Tech Stack

### Backend · 학습

![Java](https://img.shields.io/badge/Java-A64229?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-306841?style=flat-square&logo=springboot&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-A03542?style=flat-square)

- Spring Boot에서 웹 요청을 처리하고, MyBatis로 DB를 조회·저장하는 흐름을 학습했습니다.

### Web & Database · 프로젝트

![Node.js](https://img.shields.io/badge/Node.js-3A6640?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-343C48?style=flat-square&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-345D7D?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-385C7A?style=flat-square&logo=postgresql&logoColor=white)

- **서울 지도 비교**는 Express와 MySQL을 사용하며, HTML·CSS·JavaScript 화면에 Google Maps API로 옛 지도를 겹쳐 표시합니다.
- **SIMVEX** 팀은 API에 Express·PostgreSQL, 3D 뷰어에 React·TypeScript·Three.js를 사용했습니다.

### Infrastructure & Collaboration · 프로젝트

![Git](https://img.shields.io/badge/Git-B54730?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-3C6094?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-28678D?style=flat-square&logo=docker&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle%20Cloud-852F38?style=flat-square)

- **SIMVEX**에서 Git으로 코드 변경을 관리했습니다. GitHub Actions에서 SSH로 Oracle Cloud 서버에 접속하고 Docker Compose로 컨테이너를 다시 빌드해 실행했습니다.

### Data & Experiments · 개인 과제

![Python](https://img.shields.io/badge/Python-315F88?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-44336C?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-9B5127?style=flat-square&logo=scikitlearn&logoColor=white)
![Optuna](https://img.shields.io/badge/Optuna-4C5896?style=flat-square)

- **신용카드 사기 탐지**에서 pandas·NumPy로 데이터를 처리하고, imbalanced-learn으로 샘플링한 실험과 scikit-learn·Optuna로 설정을 바꾼 실험을 비교했습니다.

### Device & Network · 프로젝트

![Arduino](https://img.shields.io/badge/Arduino-236C68?style=flat-square&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-8C315B?style=flat-square&logo=raspberrypi&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-5C4B8C?style=flat-square&logo=mqtt&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-336959?style=flat-square)

- **스마트 도어락**에서 서버와 Raspberry Pi는 MQTT로, Raspberry Pi와 Arduino는 시리얼로 통신합니다.
- **AI Novel Relay**는 PyQt6 화면을 Python TCP 서버에 연결하고, Gemini API로 이야기를 생성합니다.

## Main Projects

### SIMVEX · 3D 부품 학습 서비스

> 웹에서 3D 기계 부품을 살펴볼 수 있는 해커톤 팀 서비스

**담당** 팀 일정 조율, Oracle Cloud 서버 구성과 배포  
`GitHub Actions` `Docker Compose` `Oracle Cloud`

**직접 맡은 작업**

- Actions에서 SSH를 통해 서버 코드를 갱신하고 컨테이너를 다시 빌드·실행하는 배포 절차를 구성했습니다.
- Actions 실행, 서버 코드 반영, 배포 환경의 서비스 동작을 각각 확인했습니다.

[배포 설정 커밋](https://github.com/HexabrewD/Simvex-Backend/commit/eb69f747446b9e8b15e3e7eb1de9861c5ecde54f) · [팀 백엔드 저장소](https://github.com/HexabrewD/Simvex-Backend)

### PublicShield

> 공공 웹사이트에서 수집한 광고 의심 후보를 분류하고 검토하는 IronWall 팀 프로젝트

`Python` `Gemini API`

- Gemini 분류 모듈을 기존 수집 결과와 연결하고, 결과를 데스크톱 검토 흐름에 통합했습니다.
- 외부 분류 응답의 형식과 기존 처리 흐름에 연결되는지 확인하는 테스트를 추가했습니다.

### 스마트 도어락 · 원격 잠금 시제품

> 서버에서 보낸 명령으로 잠금을 제어하는 3인 팀 시제품

`Arduino` `Raspberry Pi` `MQTT`

**담당 작업**

- 도어락 하드웨어 회로를 설계하고 부품 배선과 전원 구성을 맡았습니다.
- 팀에서 전달받은 서버 코드를 Raspberry Pi와 연동했습니다.
- Raspberry Pi 실행 환경 설정과 Arduino 연결 작업에 참여했습니다.

[팀 장치 코드](https://github.com/jnucpe20/raspi-public) · [팀 서버 코드](https://github.com/jnucpe20/server-public)

## Personal Projects

- **서울 지도 비교** · 옛 서울 지도를 현재 지도에 겹쳐 비교하는 웹 서비스. 기준점과 이미지 비율을 이용한 위치 보정을 다뤘습니다. [공개 코드](https://github.com/Handttoky/seoul-map-compare)
- **AI Novel Relay** · Python TCP 소켓, PyQt6, Gemini API를 연결한 소설 이어쓰기 앱. [공개 코드](https://github.com/Handttoky/ai-novel-relay-socket)
- **신용카드 사기 거래 탐지** · 컴퓨터보안 개인 과제. Random Forest의 모델 설정과 판정 임계값에 따른 오탐·미탐 차이를 비교했습니다. [실험 코드와 결과](https://github.com/Handttoky/credit-card-fraud-detection)
- **GameMatch** · 취향·플랫폼·협동 여부에 맞춰 게임을 추천하고, 선택한 게임의 문서를 LangGraph와 Chroma로 검색해 답변에 출처를 표시하는 FastAPI 웹 서비스입니다. [코드와 실행 방법](https://github.com/Handttoky/gamematch-rag)
- **Best 90s Pop Songs** · 1990~1999년 팝 음악을 연도별로 찾아 듣고 곡 소개를 볼 수 있는 웹사이트입니다. [공개 코드](https://github.com/Handttoky/Best-90s-pop-songs)

## Algorithm

[![백준 풀이 기록](https://mazassumnida.wtf/api/mini/generate_badge?handle=dwfdon)](https://solved.ac/u/dwfdon)
