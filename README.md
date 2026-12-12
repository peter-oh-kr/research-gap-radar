# Research Gap Radar · Team 13

KAIST 인공지능 비즈니스 전략 기말 프로젝트. **내 연구의 기여 주장(Contribution claim)** 을 저장해 두고, 새 논문이 그 주장의 어느 부분을 건드리는지 매주 알려 주는 도구입니다. AI는 판정하지 않고 제안만 하며, 최종 Go / Modify / Drop은 사람이 결정합니다.

- **사용 화면 (배포 사이트)**: https://peter-oh-kr.github.io/research-gap-radar/
- **백엔드**: n8n 워크플로 `Team13 · Research Gap Radar (기말)` (`rgr-workflow.json`)
- **API**: `POST https://n8n-production-d26b.up.railway.app/webhook/rgr-api` (`action` 값으로 단계 선택)

## 사용 흐름
| 단계 | 화면 | n8n 처리 | AI 호출 |
|---|---|---|---|
| ① 기여 주장 | 아이디어를 일상어로 입력 → 연구질문·변수·주장 초안 → **사람이 고치고 확정** | OpenAI 1회 | 1회 |
| ② 기준선 · Gap Map | 가장 가까운 논문 20편, 5축 겹침, 빈 축(Gap 후보) | Crossref 검색 3회 → OpenAlex DOI 묶음 1회 → 키워드 점수 상위 8편만 AI 비교 | 1회 |
| ③ 주간 감시 · Delta Brief | 새 논문만 비교, Go/Modify/Drop **사람 결정 기록** | 매주 월 08:00 자동 + 수동. 새 논문 중 상위 12편 AI 비교, 새 논문 없으면 AI 미호출 | 0~1회 |
| ④ 투고 저널 | 적합도 40 · 교신저자 25 · 저널영향 20 · 흐름 15 (조정 가능) | OpenAlex 단건/묶음 조회 | 0회 |
| ⑤ 원고 점검 | 약한 주장 문장 하이라이트, 예상 심사 질문, DOI 실존 확인 | AI 1회 + 코드가 원문 대조(지어낸 인용 버림) + Crossref | 1회 |
| ⑥ 성과 · 검증 | KPI 5개, 과거 시점 검증(Recall), 비용 | Data Table 집계 | 0회 |

## 위협 점수 (코드가 계산)
5축(연구질문·변수·맥락·방법·기여)을 AI가 0/1/2로 매기면, 코드가 가중합으로 0~100 점수를 냅니다. 60 이상 High, 35 이상 Mid. 초록이 없는 논문은 축 점수 최대 1.

## 비용 절감 설정
- 모델 `gpt-6-luna` (입력 $0.10 / 출력 $0.50 per 1M tokens). 1회 실행 약 0.5~2원.
- 논문 DB는 무료 API만 사용: Crossref(키 없음), OpenAlex(키 없음, DOI 묶음 조회 위주). Semantic Scholar는 무키 호출 제한(429) 때문에 제외.
- 하루 AI 호출 한도 200회(⚙ 팀 설정 `daily_llm_limit`), 감시 때 새 논문이 없으면 AI 0회.

## 데이터 (n8n Data Tables)
- `rgr_projects`: 프로젝트 버전 이력(덮어쓰지 않고 새 버전 추가)
- `rgr_runs`: 실행 기록(시간·토큰·비용·DOI 확인 수·Recall)
- `rgr_feedback`: 사람 판단(Go/Modify/Drop, 관련/무관 라벨, 기존 방식 소요 시간)

## 설치 (다른 n8n에 올릴 때)
1. `rgr-workflow.json` 가져오기 → OpenAI credential 연결
2. ⚙ 팀 설정의 `mailto`, `api_url` 수정
3. `⓪ 표 준비 (처음 1회)` 실행해 Data Table 3개 생성 → 워크플로 게시(Active)
4. `index.html`의 `API` 주소를 내 웹훅으로 변경

## 한계
- 기간 안 모든 논문을 찾았다는 보장은 없습니다(Crossref·OpenAlex 등록 논문, 영어 검색어 기준).
- "새로움 확정"을 말하지 않습니다. 판단은 연구자와 지도교수가 합니다.
