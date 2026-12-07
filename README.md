# MULO (뮤로)

MULO는 사진과 음악으로 장소를 기억하는 지도 서비스입니다. 그날 찍은 사진과 듣던 곡을 지도 위 한 곳에 묶어 **자물쇠**로 남깁니다. 나중에 지도를 펼치거나 기억나는 단서를 입력하면 그 순간을 다시 찾을 수 있습니다.

![MULO 홈 화면. ‘내 자물쇠 보기’를 선택하면 기록을 남긴 장소가 지도에 보라색 마커로 표시됩니다.](docs/images/mulo-home-map.jpg)

## MULO에서 할 수 있는 일

- **장소에 자물쇠 남기기** — 지도에서 장소를 고르고 사진을 올립니다. 함께 저장할 곡을 직접 검색하거나, 사진에 어울리는 곡을 AI에게 추천받을 수 있습니다.
- **기억 다시 찾기** — 지도에서 내 자물쇠를 열어 사진과 음악을 다시 봅니다. 장소 이름이 떠오르지 않으면 기억 검색에 “밤에 산책하며 들었던 노래”처럼 단서를 입력할 수 있습니다.
- **한 달 돌아보기** — 월별 리포트에서 자주 기록한 장소와 아티스트, 대표 사진을 함께 봅니다.
- **음악 취향 나누기** — 오늘의 취향 투표에 참여하고 그룹 채팅방에서 다른 사람들과 이야기를 나눕니다.

![MULO 시연 화면. 사진에 음악을 담은 자물쇠, AI 추천 플레이리스트, 월별 리포트](docs/images/mulo-preview.png)

## 프로젝트 구성

이곳은 카카오테크 부트캠프 4기 16팀의 공통 문서 저장소입니다. 구현 코드는 아래 저장소에서 관리합니다.

| 저장소 | 담당하는 일 |
| --- | --- |
| [프론트엔드](https://github.com/100-hours-a-week/KTB4-16th-FE) | React와 TypeScript로 지도, 자물쇠 작성, 기억 검색, 리포트 화면을 구성합니다. |
| [백엔드 API](https://github.com/100-hours-a-week/KTB4-16th-BE) | Spring Boot와 MySQL로 사용자, 장소별 기록, 친구 관계와 리포트 데이터를 관리합니다. |
| [채팅 서버](https://github.com/100-hours-a-week/KTB4-16th-CHAT) | 채팅방과 메시지 이력을 관리하고, WebSocket으로 새 메시지를 전달합니다. |
| [AI 서버](https://github.com/100-hours-a-week/KTB4-16th-AI) | 사진 기반 음악 추천, 기억 검색, 월별 회고 생성을 처리합니다. |
| [배포 인프라](https://github.com/100-hours-a-week/16-mulo-kube) | Kubernetes 배포 설정과 Argo CD 구성을 관리합니다. |

## 로컬에서 시작하기

1. JDK 21과 MySQL 8.4를 준비한 뒤 백엔드 저장소의 안내에 따라 환경 변수를 설정하고 API 서버를 실행합니다. [백엔드 개발 환경 설정](https://github.com/100-hours-a-week/KTB4-16th-BE/blob/main/README_DEV_SETUP.md)
2. 프론트엔드 저장소에서 Node.js 24와 npm 11 이상으로 의존성을 설치하고 `npm run dev`를 실행합니다. 기본 접속 주소는 `http://localhost:3000`입니다. [프론트엔드 시작 가이드](https://github.com/100-hours-a-week/KTB4-16th-FE/blob/main/README.md)
3. 확인할 기능에 맞춰 연동 서버를 실행합니다. 프론트엔드의 기본 개발 설정은 일반 API 요청을 `8080`, 채팅 API와 WebSocket 요청을 `8081`로 전달합니다. 음악 추천과 기억 검색에는 AI 서버 연결도 필요합니다. [개발 서버 연결 설정](https://github.com/100-hours-a-week/KTB4-16th-FE/blob/main/vite.config.ts) · [AI 서버 실행 안내](https://github.com/100-hours-a-week/KTB4-16th-AI/blob/main/README.md)

## 팀 작업 기록

팀의 회의, 스프린트, 트러블슈팅 기록은 [이슈 목록](https://github.com/100-hours-a-week/KTB4-16th-wiki/issues)에서 찾을 수 있습니다. 새 기록을 남길 때는 [이슈 템플릿](.github/ISSUE_TEMPLATE)을, 문서를 수정할 때는 [기여 가이드](.github/CONTRIBUTING.md)를 참고하세요.
