<div align="center">

# 이범용 · Beomyong Lee

**Physics B.S. · AI Agent &amp; Full-Stack Builder**

물리학에서 데이터를 다루던 습관을 코드로 옮겨, 실제로 배포되고 테스트되는 **AI 에이전트 · 데이터 분석 · 웹앱(PWA)** 을 만듭니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-beomyong--portfolio.pages.dev-1B64DA?style=for-the-badge&logo=cloudflare&logoColor=white)](https://beomyong-portfolio.pages.dev)
[![Email](https://img.shields.io/badge/Email-lby76027108%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lby76027108@gmail.com)

</div>

---

## 소개

| 분야 | 내용 |
| --- | --- |
| **AI 에이전트** | LangChain Deep Agents, 도구 호출, 승인 인터럽트(Human-in-the-Loop), 규칙 기반 폴백 |
| **데이터 · 과학 계산** | 공개 실측 데이터로 가설을 세우고 베이스라인과 정량 비교 — Python · NumPy · pandas · SciPy · scikit-learn |
| **풀스택 · PWA** | React · Vite · Next.js · Cloudflare Pages / Functions · Workers AI · Vercel |
| **검증** | Vitest · pytest · Playwright · Testing Library — 9개 프로젝트 자동화 테스트 합계 **1,000+** |

## 대표 프로젝트

| 프로젝트 | 한 줄 설명 | 라이브 | 검증 · 핵심 수치 | 코드 |
| --- | --- | --- | --- | --- |
| **SpeakFlow v9** | 말하기 우선 한국인 맞춤 영어 학습 PWA — OPIc · TOEIC Speaking · 프리토킹 | [speakflow-en.pages.dev](https://speakflow-en.pages.dev) | 단위 테스트 503 (21 files) · OPIc 14일 커리큘럼 · 최대 4× 마이크 증폭 | Private (요청 시 공유) |
| **Cite-Map** | AI 6곳 딴소리 지도 — AI 추천 격차와 인용 출처 역산 | [genrank-cite-map.pages.dev](https://genrank-cite-map.pages.dev) | 단위 테스트 132 (14 files) · 16 업종 × 6 AI · 561 업종 사전 렌더 | [genrank-cite-map](https://github.com/138707805/genrank-cite-map) |
| **Cell-Scientist** | 이차전지 무릎(knee) 조기 예측 · Active DOE AI 과학자 MVP | 비공개 MVP | MAPE 10.8% vs Ridge 29.0% · 공개 셀 158 · pytest 22 | Private (요청 시 공유) |
| **Deadline Keeper** | 공모전·제출 서류 관리 LangChain Deep Agents 비서 | [contest-doc-agent.pages.dev](https://contest-doc-agent.pages.dev) | pytest 22 + vitest 13 · 커스텀 도구 12종 · 시나리오 8건 | [contest-doc-agent](https://github.com/138707805/contest-doc-agent) |
| **SafeLease** | 자취·전월세 계약서 함정 판독기 — 안심계약 체크 | [safe-lease-check.pages.dev](https://safe-lease-check.pages.dev) | Vitest 44 · Workers AI + 규칙 엔진 폴백 · 샘플 3종 | [safe-lease-check](https://github.com/138707805/safe-lease-check) |
| **SubmitCheck** | 제출 전 규정·누락·감점 사전 점검기 (HITL) — 서밋체커 | [submitcheck-app.pages.dev](https://submitcheck-app.pages.dev) | Vitest 79 · PDF 실파싱 · Workers AI 실호출 | [submitcheck](https://github.com/138707805/submitcheck) |
| **Just Judo News** | 유도 대회 일정 &amp; IJF 규칙 변경 알리미 PWA | [just-judo-news.pages.dev](https://just-judo-news.pages.dev) | 테스트 81 · 대회 40 · 규칙 카드 22 · 매일 자동 수집·배포 | [judo-pulse](https://github.com/138707805/judo-pulse) |
| **한능검 학습 앱** | 한국사능력검정시험 심화 문제 풀이·오답 복습 PWA | [korean-history-exam-blond.vercel.app](https://korean-history-exam-blond.vercel.app) | 문항 100 · 학습 코스 34강 · 암기 카드 221장 | Private (요청 시 공유) |
| **비비의 찻잎 언덕 v5** | 주전자 요정 비비의 오리지널 2D 횡스크롤 액션 게임 | [vivi-tea-leaf-hill.pages.dev](https://vivi-tea-leaf-hill.pages.dev) | 테스트 116 (14 files) · 스테이지 8곳 · 단일 index.html | Private (요청 시 공유) |

## 문제 해결 하이라이트

- **안드로이드 크롬 음성 인식 8초 타임아웃 · 볼륨 저하 (SpeakFlow)** — 브라우저 음성 인식과 서버 인식을 분리해 측정하고, `MediaRecorder + Gemini STT + GainNode(자동 최대 4×) + DynamicsCompressorNode` 녹음 그래프로 전환했습니다. 실패 시 원본 마이크·키보드까지 3단 폴백. → [케이스 스터디](https://beomyong-portfolio.pages.dev/#case-speakflow)
- **비정형 공모전 요강·PDF 검증 (SubmitCheck / Deadline Keeper)** — `pdfjs-dist` 실파싱 규칙 엔진 → Workers AI 의미 판단 → 사람 승인([반영]·[보류]·[직접 수정]) → 재검증 diff. Deep Agents 그래프의 승인 인터럽트로 외부 제출을 사람 승인 뒤에만 실행합니다. → [케이스 스터디](https://beomyong-portfolio.pages.dev/#case-hitl)

## 공모전 · 진행 상태

> 수상 이력은 아직 없습니다. 제출을 마친 작품과 준비 중인 작품을 구분해 표기했습니다.

| 대회 | 작품 | 상태 |
| --- | --- | --- |
| GenRank 개발·영상 공모전 2027 (개발 트랙) | Cite-Map | 출품 · 심사 진행 중 (마감 2027-01-11) |
| 2026 LangChain Personal Agent Hackathon | Deadline Keeper | 최종 제출 완료 · 결과 발표 2026-12-24 |
| DACON 월간 해커톤: HUMAN IN THE LOOP | SubmitCheck | 1차 기획서 제출 완료 · 결과 대기 |
| AI Co-Scientist Challenge Korea 2027 · Track 2 | Cell-Scientist | 사전제안서·MVP 완성 · 제출 준비 중 (마감 2027-01-07) |
| 첫선 — 제1회 AI 창작·메이커 등단전 | SafeLease | 출품 준비 (마감 2027-01-31) |

## 기술 스택

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white)
![Workers AI](https://img.shields.io/badge/Workers_AI-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain_Deep_Agents-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 학력

- **명지대학교 자연과학대학 물리학과 · 이학사** (2019.03 — 2025.08)

## 연락

- **Portfolio** — <https://beomyong-portfolio.pages.dev>
- **Email** — <lby76027108@gmail.com>
- **GitHub** — <https://github.com/138707805>
