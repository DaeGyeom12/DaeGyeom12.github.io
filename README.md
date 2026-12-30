# DaeGyeom12.github.io

유대겸 (DaeGyeom You) — 컴퓨터공학 포트폴리오 홈페이지

- **라이브 사이트**: https://daegyeom12.github.io/
- **디자인**: 화이트 바탕에 블루 포인트를 둔 라이트 미니멀 레이아웃 (Pretendard, 반응형)
- **기술 구성**: 정적 HTML/CSS/JS 한 파일(`index.html`), GitHub Pages로 배포
- **폰트**: Pretendard (jsDelivr CDN) — 로드 실패 시 시스템 폰트로 대체

## 대표 프로젝트 5건 (자료: [dongseo-university](https://github.com/DaeGyeom12/dongseo-university))

| 프로젝트 | 내용 | 일자 · 팀 |
| --- | --- | --- |
| [이래가꼬 프로젝트 (퐁당팀)](https://github.com/DaeGyeom12/dongseo-university/tree/main/%EC%9D%B4%EB%9E%98%EA%B0%80%EA%BC%AC%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%28%ED%90%81%EB%8B%B9%ED%8C%80%29) | MCT 드릴가공 머신 공구수명 예측 (LSTM Autoencoder · STFT) — 부산벤처기업협회 우수상 | 2025.06 · 팀 퐁당 |
| [졸업논문 — 개인 맞춤형 댓글 필터링 Chrome 확장](https://github.com/DaeGyeom12/dongseo-university/tree/main/03_%EC%A1%B8%EC%97%85%EB%85%BC%EB%AC%B8_%EA%B0%9C%EC%9D%B8%ED%99%94_%EB%8C%93%EA%B8%80_%ED%95%84%ED%84%B0%EB%A7%81) | Manifest V3 확장 + FastAPI/MySQL 8.0 — 쇼미더동서AI 특별상 | 2025.11 |
| [PBL 헬리케리어 — 부표 객체인식](https://github.com/DaeGyeom12/dongseo-university/tree/main/01_PBL_%ED%97%AC%EB%A6%AC%EC%BC%80%EB%A6%AC%EC%96%B4_%EB%B6%80%ED%91%9C_%EA%B0%9D%EC%B2%B4%EC%9D%B8%EC%8B%9D) | YOLOv5 · OpenCV 성능 비교 (인식률 96.2% 대 61.4%) | 2025.12 · 팀 헬리케리어(팀장) |
| [라오스 산림 보호 드론 AI](https://github.com/DaeGyeom12/dongseo-university/tree/main/04_%EB%9D%BC%EC%98%A4%EC%8A%A4_%EC%82%B0%EB%A6%BC%EB%B3%B4%ED%98%B8_%EB%93%9C%EB%A1%A0_AI) | 풍선 드론 + YOLOv8-Fire 산림·산불 조기 탐지 | 2025.06 · 팀 퐁당 |
| [AI를 사용한 스마트 연료 효율 시스템](https://github.com/DaeGyeom12/dongseo-university) | 한나라호·한바다호 운항 데이터와 기관엔진 모니터링 데이터 분석 — 최적 RPM 140~150 · 데이터 수집부터 연료 절감 알고리즘·실시간 제어·피드백까지의 시스템 구조 제안 | 2024.11 · 동서대 팀 프로젝트 |

수업 실습 자료는 포트폴리오에서 제외했습니다.

## 페이지 구성

- 소개(`#about`) — 인사말, 핵심 소개, 관심 분야, 핵심 지표(수상 2건 · 프로젝트 5건 · 2027.02 졸업)
- 프로젝트(`#projects`) — 필터 탭(`전체` / `수상작` / `PBL` / `드론 · 산림` / `해양 데이터`)과 프로젝트 카드 5건
- 수상 · 학력(`#awards`) — 수상 내역과 학력 타임라인
- 기술 스택(`#tech`) — 백엔드 · 서버 / AI · 컴퓨터 비전 / 확장 프로그램 · 도구

## 업데이트 방법

1. `index.html`을 수정합니다.
   - 프로젝트 카드: `#projectList` 안의 `<article class="project-card">` 블록 (필터는 `data-cat` 값: `award` / `pbl` / `drone` / `marine`)
   - 수상·학력: `#awards` 섹션의 `.timeline` 목록
   - 기술 스택: `#tech` 섹션의 `.stack-list`
2. 커밋 후 `main` 브랜치에 푸시하면 GitHub Pages가 자동으로 다시 배포합니다 (보통 1~2분 소요).
