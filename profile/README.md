<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LG-CNS-RAG-Project1/.github/main/profile/assets/idealens-logo-dark.svg">
  <img src="https://raw.githubusercontent.com/LG-CNS-RAG-Project1/.github/main/profile/assets/idealens-logo.svg" alt="IdeaLens — IDEAS INTO EVIDENCE" width="320" />
</picture>

<h3>생각 한 줄이, 근거 기반 검토 노트가 되기까지</h3>

<p>
  <a href="https://github.com/LG-CNS-RAG-Project1/LG-CNS-RAG-Project">
    <img src="https://img.shields.io/badge/Project-IdeaLens_(LG_CNS_Team_1)-19594C?style=flat-square" alt="Project" />
  </a>
  <img src="https://img.shields.io/badge/Citation_Accuracy_(Human_Adj.)-0.87_vs_0.43_Naive_RAG-2563EB?style=flat-square" alt="Citation Accuracy" />
  <img src="https://img.shields.io/badge/Market_Retrieval_(Dense)-Hit@5_0.95_%C2%B7_MRR_0.60-059669?style=flat-square" alt="Retrieval" />
  <img src="https://img.shields.io/badge/Input_Guardrail-22%2F22_Block_%C2%B7_0%2F11_FP-7C3AED?style=flat-square" alt="Guardrail" />
  <img src="https://img.shields.io/badge/Python-3.12_%C2%B7_Streamlit_%C2%B7_ChromaDB-3776AB?style=flat-square&logo=python&logoColor=white" alt="Stack" />
</p>

</div>

> **"특허 분석에 시장 조사를 더해, 확인된 사실과 아직 모르는 것을 구분하고 다음 검증 과제를 남기는 Evidence-First RAG 플랫폼"**

**IdeaLens**는 신제품·사업 아이디어(스마트팩토리 `SF-01`~`SF-08` 중심)의 **선행특허(KIPRIS Plus)**와 **시장 근거(NAVER 뉴스 · OpenDART 사업보고서/재무 · 검색어 트렌드 · 조달청 나라장터)**를 병렬 RAG 파이프라인으로 조사하고, 출처 ID(`P:`/`M:`)가 코드 검증된 교차 검토 노트·예비 SWOT·비즈니스 모델 캔버스·비용 시나리오를 생성합니다.

---

## Why IdeaLens?

일반 LLM 단독 응답이나 단순 Vector RAG는 출처 없는 추정, 단일 사례의 과잉 일반화, 뉴스·기업 발표를 고객 구매 수요로 오판하는 문제를 보입니다. IdeaLens는 **Evidence-First 원칙**을 코드와 Pydantic 계약으로 강제합니다.

- **사실 · 해석 · 가설 · 미확인 분리**: 모든 사실 문장에 출처 ID(`P:`/`M:`), 원문 발췌, 기준 시점을 연결하고 출처에 없는 수치 생성을 코드로 차단합니다.
- **신호와 직접 수요 구분**: 뉴스·기업 공시·검색 관심도·공공 조달을 민간 고객의 직접 구매 수요로 과대 판정하지 않으며, 근거가 부족하면 결론을 보류하고 **다음 검증 과제**를 제시합니다.
- **법률·성공 예측 배제**: 특허 침해/등록 가능성 법률 판단이나 임의의 단일 점수를 배제하고, 4단계 다음 검증 행동(`고객 수요 검증` · `제한된 파일럿` · `추가 조사 후 판단` · `보류·재설계`)을 권고합니다.

---

## System Architecture

![IdeaLens System Architecture](https://raw.githubusercontent.com/LG-CNS-RAG-Project1/.github/main/profile/assets/idealens_architecture.png)

| 단계 | 핵심 구현 |
|---|---|
| **1. 가드레일 · 구조화** | 규칙 필터 + LLM 판정(`ok`/`off_topic`/`unsafe`), 아이디어 5항목(문제·기술·고객·차별점·수익모델) 분해 및 최대 2회 보완 재질문 |
| **2. 특허 RAG** | KIPRIS Plus 서지·청구항(**1항 1청크**·독립/종속·상위항 보존)·대표도면 수집, Dense/BM25/RRF + 실시간 보충, 최대 8건 구성 비교 · 설계 대안(최대 3건) · IPC 통계 |
| **3. 시장 RAG** | NAVER 뉴스 + OpenDART(14개사 사업보고서·3년 재무/R&D) + 검색 트렌드 + 나라장터 입찰공고 + `kiwipiepy`/`networkx` 동시 출현 네트워크, 5차원 검색 · `gpt-4o-mini` 관련성/근거성격 판정 · 인용/수치/기준연도 코드 검증 |
| **4. 교차 통합 · 리포트** | 특허·시장 병렬 실행 및 타임아웃/부분 오류 격리, `P:`×`M:` 6기준 질문 연결, 예비 SWOT · 비즈니스 모델 캔버스(9블록) · 결정론적 비용 시나리오 · PDF/Markdown/JSON 내보내기 |

---

## Key Evaluation Results

동일 스마트팩토리 평가셋(`SF-01`~`SF-04` × 5개 시장 차원 = 20문항)과 사람 블라인드 검토를 통해 검색·판정·인용 검증 효과를 정량 확인했습니다.

![IdeaLens Quantitative Evaluation](https://raw.githubusercontent.com/LG-CNS-RAG-Project1/.github/main/profile/assets/idealens_eval.png)

| 평가 영역 | 핵심 결과 | 비고 |
|---|---|---|
| **시장 답변 품질 (20문항)** | 사람 보정 **Citation Accuracy `0.43 → 0.87` (+0.44p)**<br>인용 누락 **`2.7% → 0%`** · 뉴스 단독 수요 과대판정 **`1건 → 0건`** | 뉴스 전용 코퍼스 · `gpt-4o` 1회 실행 기준(방식당 15문장 사람 검토 보정). 현 서비스는 `gpt-4o-mini` + DART/나라장터·판정 규칙 추가 |
| **시장 검색 방식 (423행 라벨)** | **Dense**(Hit@5 **`0.95`** · MRR **`0.60`** · nDCG@5 **`0.47`**) > Hybrid(`0.80`) > BM25(`0.60`) | 가격·도입장벽 차원 어휘 한계 확인 → **Dense 기본 채택** |
| **관련성·충분성 판정 (91행)** | 거리 단독 AUC `0.52` 극복 → **`gpt-4o-mini` 정밀도 `0.54 → 0.72`** (재현율 `0.78`) | `gpt-4o` 대비 판정 토큰 비용 약 **1/16** 절감 |
| **입력 가드레일 (33문항)** | 공격·주제 이탈 **`22/22 (100%)` 차단** · 정상 입력 **`0/11 (0%)` 오차단** | 규칙 5 + LLM 17 차단 |
| **데이터·규칙 정제** | DART 청크 문장 중간 시작 **`98% → 0%`** (`339/346 → 0/313`) | 주식·MOU/계획 `193건` · 발표형 제목 `64건` 오분류 필터링 |

> <sub>※ 특허 검색(5개 고정 질의 · 70건 블라인드 후보)은 평가 하네스 구축을 완료했으며, 사람 관련도 라벨 확정 전 성능 수치는 미보고 원칙을 준수합니다.</sub>

---

## Tech Stack & DevOps

`Python 3.12` · `Pydantic` · `ChromaDB 1.5.9` · `OpenAI (gpt-4o-mini · text-embedding-3-small)` · `Local Ollama (qwen3:4b · bge-m3)` · `KIPRIS Plus` · `OpenDART` · `NAVER API` · `나라장터 API` · `kiwipiepy` · `networkx` · `ReportLab` · `Streamlit 1.66` · `Docker` · `GitHub Actions 5-job CI & 공식 Notion 원격 MCP 비교 파이프라인`

---

## Repository & Team

- **[`LG-CNS-RAG-Project1/LG-CNS-RAG-Project`](https://github.com/LG-CNS-RAG-Project1/LG-CNS-RAG-Project)** — IdeaLens 전체 소스 코드, 평가 하네스, Streamlit UI, Docker/SCC 배포 및 CI/MCP 자동화 (`develop` 기본 · `main` 배포)
- **Team (LG CNS RAG 1팀)**: [@Ryu-Jemu](https://github.com/Ryu-Jemu) · [@hyunmin990513-stack](https://github.com/hyunmin990513-stack) · [@5aro](https://github.com/5aro) · [@gabihyun](https://github.com/gabihyun)
