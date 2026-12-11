# ResearchLens AI | v1.0.5

**Literature Discovery, Evidence Extraction and Research Knowledge Management for Chemical Engineering**

[▶ Dashboard 실행](https://kobk09-oss.github.io/ResearchLens_AI/) · [AI Skill 다운로드](downloads/research-lens-ai.zip) · [권한 및 보안](docs/disclosure.md)

## 1. 개발 목적

화학공학 연구에서 논문을 찾는 것만큼 중요한 것은 실제 공정 모델에 적용한 반응식, 운전조건, 물성 및 실험 결과의 출처를 장기간 추적하는 일입니다. ResearchLens AI는 연구 목적에 맞는 문헌을 탐색하고, 원문에서 근거를 추출한 뒤, 연구자가 선택한 정보만 Excel에 축적하도록 설계했습니다. 특정 시뮬레이터를 검색 필수 조건으로 사용하지 않으며, TEA/LCA는 명시적으로 요청한 경우에만 다룹니다.

## 2. 시스템 구성

| 단계 | 기능 | 산출물 |
|---|---|---|
| Phase 1 — Literature Discovery | 연구 목적 중심 검색, 근거 기반 순위, 기술 비교 | Search JSON |
| Phase 2 — Evidence Extraction | 실제 PDF/SI 분석, 목적 충족 여부 및 출처 확인 | Analysis JSON |
| Phase 3 — Research Evidence Library | 필요한 근거만 선택, 메모 추가, 기존 자료에 누적 | Excel XLSX |

```mermaid
flowchart TD
 A[HTML: Keywords + Objective] --> B[AI Skill: 문헌 검색]
 B --> C[Search JSON: Local 또는 Drive]
 C --> D[HTML: 결과 검토 및 논문 선택]
 D --> E[기관 로그인 후 PDF/SI 확보]
 E --> F[AI Skill: 원문 분석]
 F --> G[Analysis JSON]
 G --> H[HTML: 근거 선택 및 메모]
 H --> I[Excel 신규 생성 또는 누적]
```

HTML은 입력, 결과 조회, 선택 및 Excel 생성 인터페이스입니다. 별도 AI API 키 관리와 API 호출 비용을 피하고 기존 AI 채팅 및 Skill 환경을 활용하기 위해, 검색과 PDF 분석은 별도 AI 채팅에서 실행합니다. 요청을 복사하고 JSON을 불러오는 수동 단계가 있지만 별도의 AI API 연동은 필요하지 않습니다. Google Drive 연동에는 Drive API를 사용합니다.

## 3. 처음 시작하기

### 3.1 Dashboard 열기

상단 Dashboard 실행 링크를 클릭합니다. 별도 설치 없이 브라우저에서 실행합니다. Google Drive에 검색 결과를 저장하고 불러올 경우에는 상단 GitHub Pages 주소에서 실행하고 4절의 연결 절차를 진행합니다. Local JSON만 사용하면 Drive 인증은 필요하지 않습니다. AI 검색과 Excel 라이브러리(CDN) 로딩에는 인터넷 연결이 필요합니다.

### 3.2 AI Skill 설치

1. 상단 AI Skill 다운로드 링크에서 ZIP을 받습니다. 설치용 ZIP은 압축을 풀지 않습니다.
2. ChatGPT의 Skills 메뉴에서 Create → Upload from your computer를 선택하고 ZIP을 업로드합니다. 기존 ResearchLens 버전이 있으면 비활성화합니다. 계정별 기능 제공 여부와 메뉴 명칭은 다를 수 있습니다.
3. 새 채팅에서 ResearchLens AI Skill을 직접 선택합니다. 자동 호출은 별도로 시험할 수 있지만 첫 실행은 명시적으로 선택하는 것을 권장합니다.
4. Gemini에서는 Skill ZIP의 SKILL.md와 references를 읽을 수 있는 사용자 정의 지침/파일 환경을 구성합니다. Claude는 Skills 업로드를 지원하는 환경에서 동일 ZIP을 사용합니다. 플랫폼마다 설치 방식과 파일 도구 지원이 다르며 Claude는 미검증입니다.

## 4. Google Drive 연결 (선택 사항)

Local JSON만 사용한다면 이 절차를 건너뛰어도 됩니다. Drive를 사용하려면 **AI의 저장 권한과 Dashboard의 읽기 권한을 각각 연결**해야 합니다.

### 4.1 개인 저장 폴더 준비

1. 자신의 Google Drive에서 비공개 폴더 `ResearchLens AI`를 생성합니다.
2. 해당 폴더를 열고 주소창의 폴더 URL을 복사합니다. 공개 공유 설정은 필요하지 않습니다.
3. 사용할 AI의 Plugins/연결된 앱 설정에서 Google Drive를 연결하고 해당 계정에 로그인합니다. 실제 JSON 파일 생성 권한이 있는지 확인합니다. 읽기 전용 연결이라면 Local JSON을 사용합니다.

### 4.2 Dashboard 읽기 연결

1. Dashboard의 Storage Mode를 Google Drive로 변경합니다.
2. `00 / Google Drive workspace`의 Private Drive folder URL or ID에 자신의 폴더 URL을 입력합니다.
3. Connect Google Drive를 클릭하고 같은 계정으로 로그인한 후 읽기 권한을 승인합니다.
4. Refresh Search History로 파일 목록을 확인합니다. 검색 결과는 Load Latest Results 또는 Load Selected Result로 읽습니다.

배포본에는 개발자의 공개 OAuth Web Client ID가 설정되어 있어 사용자가 Client ID나 Secret을 입력할 필요는 없습니다. 다만 OAuth 앱이 테스트 상태이면 개발자가 등록한 테스트 사용자만 인증할 수 있습니다. 접근 차단 시 테스트 사용자 등록 및 승인된 웹 Origin을 확인하거나 Local JSON으로 전환하세요. 각 사용자는 자신의 Drive 권한으로 접속하며 개발자의 폴더를 공유받는 방식이 아닙니다.

## 5. Phase 1 — 논문 검색

`01 / Search configuration`에서 AI Provider, Keywords, Objective(선택), Search Mode, 제외 출판사, 논문 수를 설정합니다.

| 입력 | 실제 테스트 예시 |
|---|---|
| Research Keywords | LFP iron phosphate recovery |
| Research Objective | Find FePO4 recovery methods, reaction equations, reagent compositions, operating temperature, reaction time and recovery yield. |
| Search Mode | Unit Operation |
| Excluded Publishers | MDPI |
| Number of Papers | 5 |

검색 모드: Full Process(전체 공정), Unit Operation(단위공정), Process Integration(여러 단위공정 관련 문헌 탐색), Data Gap Search(부족한 데이터 탐색). Process Integration은 검색 모드이며 별도의 공정 통합 개발 단계가 아닙니다.

기본 검색은 최근 4년, JCR Q1 및 IF ≥ 5 선호이며 필수 제한은 아닙니다. Objective는 검색 우선순위와 평가 근거에 반영하며 점수 항목과 JSON 구조는 동일하게 유지합니다. 확인되지 않은 정보는 추정하지 않습니다.

1. Local JSON 또는 Google Drive를 선택합니다. Drive는 새 검색 JSON 한 개 저장 동의란을 체크합니다.
2. Generate Search Request → Copy Request → AI 열기. Skill을 선택한 채팅에 요청을 붙여넣습니다.
3. AI Skill이 실제 검색을 수행하고 선택한 Storage Mode에 따라 결과 JSON을 자동 생성합니다. **Google Drive:** 승인된 폴더에 신규 JSON 저장을 시도하고 성공한 파일 링크를 반환합니다. **Local JSON:** 다운로드 가능한 JSON을 자동 생성하며, 사용자가 다운로드하여 PC에 저장합니다. Drive 쓰기 권한 또는 파일 생성 도구가 없으면 실패를 명시하고 Local JSON으로 대체합니다.
4. `02 / Import search results`에서 Drive 파일을 선택하거나 Local Choose File로 다운로드한 JSON을 선택합니다. Choose File은 즉시 불러오며 Import JSON 버튼은 붙여넣기 전용입니다.
5. `03 / Search results`와 `04 / Technical comparison`에서 논문 제목, DOI, 상세 기술 요약, 선정 근거, 저널 선별 근거 및 비교 내용을 검토합니다. E0~E3은 실제 확인한 자료 범위이며 논문 품질 자체의 등급이 아닙니다.

파일명: `Keywords-Search-Mode-YYYYMMDD.json` (한국 날짜, 시간 제외). 알려진 이름 충돌에는 -02, -03을 추가합니다. AI가 규칙을 준수하지 않을 수 있으므로 실제 저장명을 확인합니다.

## 6. Phase 2 — 실제 PDF/SI 분석

1. 검색 결과에서 관심 논문을 체크하고 `05 / Selected papers`를 확인합니다.
2. DOI를 열고 필요하면 소속 기관 계정으로 로그인하여 허용된 PDF 및 SI를 직접 다운로드합니다. 기관 로그인 정보와 구독 권한을 보호하고 접근 제한을 우회하지 않기 위해 출판사 API 또는 자동 로그인·다운로드 기능을 구현하지 않았습니다. 사용자가 확보한 문서만 AI에 직접 첨부하며, 첨부 문서는 해당 AI 서비스의 데이터 처리 정책을 따릅니다.
3. Additional Analysis Request에 추가 질문을 작성할 수 있습니다. Phase 1의 Objective는 분석 요청에 전달됩니다.
4. Generate Analysis Request → Copy Analysis Request. AI 채팅에 붙여넣고 실제 PDF/SI를 첨부합니다.
5. AI가 연구 목적에 맞춰 반응식, 시약 조성, 조건, 수율, 과학적 발견 등을 추출하고 `evidence-1.0` Analysis JSON을 다운로드 파일로 제공합니다.
6. `06 / Phase 2 — Paper analysis`에서 Analysis JSON을 로컬 파일로 선택합니다. 목적 충족 여부와 개별 근거, 원문 위치를 검토합니다.

HTML에 PDF를 넣어 자동 분석하는 방식은 아닙니다. Reported(직접 보고), Derived(유도), Assumed(가정)를 구분하고, 확인하지 못한 페이지나 수치를 만들지 않습니다. 실제 PDF를 사용해 분석 정확도를 확인해야 합니다.

## 7. Phase 3 — 선택적 연구 근거 저장

1. Phase 2 결과에서 보관할 근거만 체크합니다. 필요한 경우 개인 연구 메모를 입력합니다.
2. `07 / Phase 3 — Research Evidence Library`에서 Save Selected Evidence to Excel을 클릭합니다.
3. 생성된 Keywords-Search-Mode-YYYYMMDD.xlsx를 원하는 위치에 보관합니다.
4. 다음 분석부터 Existing library에서 이전 ResearchLens Excel을 선택한 후 새 근거를 저장합니다. 누적된 새 파일이 다운로드되며 기존 원본은 수정하지 않습니다.

Excel은 Literature Library(서지정보)와 Research Evidence(선택한 근거, 값, 단위, 목적, DOI, 원문 위치, 메모) 두 시트로 구성됩니다. DOI 및 근거 중복 방지 로직을 포함합니다. PDF 자동 보관이나 Drive Excel 자동 덮어쓰기는 수행하지 않습니다. Excel 처리는 브라우저 내부에서 이루어지며 SheetJS CDN 로딩이 필요합니다.

## 8. 동료 평가자용 실습 및 검증 방법

평가자는 실제 논문을 이용해 아래 세 단계를 독립적으로 검증할 수 있습니다. Drive 인증이 제한되면 Local JSON으로 전체 핵심 기능을 시험할 수 있습니다.

### 8.1 Phase 1 — 검색 실습

| 입력 | 시험값 |
|---|---|
| Research Keywords | LFP battery hydrometallurgy method process |
| Research Objective | Identify hydrometallurgical recycling methods for spent LFP batteries, including reaction equations, reagents, operating temperature, reaction time, solid/liquid ratio and recovery yields. |
| Search Mode | Full Process |
| Excluded Publishers | MDPI |
| Number of Papers | 5 |
| Storage Mode | Local JSON (또는 승인된 Google Drive) |

3절에 따라 Skill을 설치하고 5절에 따라 검색 요청을 생성·실행한 뒤 JSON을 Dashboard에 불러옵니다. 기대 결과는 목적에 맞는 실제 DOI, 관련성 평가, 기술 비교 및 출처 확인 상태입니다. 논문 수와 순위는 검색 시점 및 접근 범위에 따라 달라질 수 있습니다.

### 8.2 Phase 2 — 실제 PDF 분석 실습 (검색 생략 가능)

[examples/](examples/) 폴더에 개발자가 공개 배포 가능한 LFP 습식 재활용 논문 PDF 약 2편을 추가할 예정입니다. PDF가 아직 없다면 직접 확보한 논문으로 시험할 수 있습니다. 검색 결과에서 선택한 논문을 분석하거나, 검색을 생략하고 Skill을 선택한 AI 채팅에 아래 요청과 실제 PDF 한 편을 첨부합니다.

```text
ResearchLens AI — Analyze Papers
Project: LFP battery hydrometallurgy method process
Research Objective: Identify recycling methods, reaction equations, reagents,
operating temperature, reaction time, solid/liquid ratio and recovery yields.
Additional Analysis Request: Distinguish reported reactions from derived reactions.
Include source PDF filename, page and section/table/figure for each evidence item.
Identify the attached paper by its actual title and DOI; disclose if DOI is unavailable.
Return a downloadable evidence-1.0 Analysis JSON.
```

Analysis JSON을 Dashboard의 Phase 2 파일 선택란에 불러옵니다. 실제 PDF와 추출된 반응식, 조건, 단위, 출처를 대조합니다. 없는 정보는 미보고 또는 미확인으로 표시되어야 합니다. 직접 분석 요청 경로는 평가용이며 실제 실행 검증은 아직 필요합니다.

### 8.3 Phase 3 — 선택 및 누적 저장 실습

근거 1~2개만 체크하고 개인 메모를 입력하여 Excel을 생성합니다. 두 번째 PDF를 분석한 후 기존 Excel을 Existing library에서 선택하고 새 근거를 추가합니다. 기존 행 보존, DOI 연결, 선택하지 않은 근거 제외, 중복 방지를 확인합니다.

| 평가 항목 | 기대 결과 | 평가자 기록 |
|---|---|---|
| 검색 및 JSON Import | 실제 문헌과 목적 중심 평가 표시 | Pass / Fail |
| PDF 분석 | 실제 원문에 근거한 정보 및 위치 표시 | Pass / Fail |
| 근거 선택 | 체크한 근거만 Excel 저장 | Pass / Fail |
| 누적 저장 | 기존 행 유지 및 새 근거 추가 | Pass / Fail |
| Drive (선택) | 승인된 신규 저장 및 읽기, 실패 시 명시 | Pass / Fail / N/A |

이전 버전에서 ChatGPT/Gemini의 Drive 저장 및 검색 JSON Import는 사용자 테스트를 통해 확인했습니다. v1.0.5의 목적 중심 검색, 실제 PDF 분석, Excel 누적 저장, 직접 분석 요청 및 Claude는 최종 실사용 검증이 필요합니다. [Skill 테스트 프롬프트](skills/research-lens-ai/examples/test_prompts.md)도 참고하세요.

## 9. 수업 핵심 개념

- **Dispersion:** 여러 출판사와 논문에 분산된 연구 근거를 통합합니다.
- **Democratization:** 별도 AI API 키나 코딩 없이 웹 Dashboard로 연구 정보를 검토합니다.
- **Automation:** 검색, 근거 추출, JSON 전달, 선택적 Excel 누적을 지원합니다. 최종 근거 선택과 외부 저장 승인은 연구자가 담당합니다.

## 10. Repository 구성

```text
index.html                 Dashboard
README.md                  사용 설명서
downloads/                 설치용 Skill ZIP
skills/research-lens-ai/   Skill 지침 및 JSON 규격
docs/                      보안 및 Drive 권한 문서
phases/                    개발 단계 설명
examples/                  평가용 입력 및 공개 배포 가능한 PDF
```

구독 논문 PDF, 개인 연구 Excel, OAuth Secret 및 토큰은 공개 Repository에 업로드하지 않습니다.

## 11. 작성자

- 학번: 2025020511
- 이름: 고보경

## v1.0.5 안정화 안내
기본 및 단일 검색 최대 5편. 기술 요약과 평가 근거는 한국어로 작성합니다. JCR Q1 및 JIF ≥ 5는 선호 조건이며 확인되지 않은 지표는 충족으로 간주하지 않습니다. 별도 지표 열은 제거했습니다. 비교표는 HTML이 생성합니다. 추가 검색은 동일 조건으로 기존 DOI를 제외하도록 AI에 요청하고, Import 전에 기존 검색 결과에 추가를 체크합니다. Export JSON으로 파일명을 보정합니다. 잘린 JSON은 복구하지 않습니다. 실제 AI 및 브라우저 통합 검증은 필요합니다.

## v1.0.5 Phase 2/3 안내
논문 체크는 선택 사항입니다. PDF/SI를 AI에 첨부하고 Copy Analysis Request로 복사한 요청을 실행하세요. Drive 모드에서는 분석 JSON 저장도 별도 승인 후 AI가 수행하며 실패 시 Local JSON으로 반환합니다. Dashboard는 읽기 전용입니다. Source는 논문 제목을 표시하고 실제 파일명은 JSON 및 Excel에 보존합니다. 신규 Excel은 원래 paper_id를 유지하며 기존 DOI 또는 ID 충돌 시 매핑을 표시합니다.


Phase 3 Excel 파일명은 연구 키워드-검색 모드-저장일(한국 시간).xlsx 형식입니다. Skill은 v1.0.4 그대로 사용합니다.
