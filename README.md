**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 파이썬과 회계데이터 분석 — AI 회계 컨설팅 연구실

![파이썬과 회계데이터 분석 — P&A 파트너스 본사 타워 모형을 둘러싼 연구실 식구들](assets/series_key.jpg)

> 재무제표를 읽고, 파이썬으로 기업의 값을 계산할 수 있을까?

대학 강의 「파이썬과 회계데이터 분석」(2026-2학기) 교안을 **비전공 독자용 연구실 해설 페이지**로 다시 만든 시리즈입니다. 박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행하고, 대결에서는 인턴 시아·모아가 심판을, 미공개 식구 X1·X2·X3가 방청석을 맡습니다. 모든 실험을 브라우저에서 직접 움직여 볼 수 있습니다.

- **바로 보기:** https://adminmrobo.github.io/python-accounting-analytics/
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **실습·과제 책:** [pandas 로 만드는 현금흐름표](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 손익계산서·재무상태표에서 간접법 현금흐름표를 pandas 로 만들고, 학번으로 만든 회사의 CSV 를 Colab 에 올려 현금흐름표·차트·재무비율을 만든 뒤 생성AI 로 분석보고서까지 (36장, 과제 안내 포함). 폴더 `pandas-cashflow-lab/`, 생성기 `pandas-cashflow-lab/generator.html`

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 첫 화면 — P&A 파트너스 본사 타워 (3D)

모든 쪽의 맨 첫 화면은 가상의 AI 회계 컨설팅회사 **P&A 파트너스(Python & Accounting Partners)** 본사 타워입니다. 주차 하나가 팀 하나, 팀 하나가 한 층이고, 층마다 고객사 「카페 코이」를 그 주차의 도구로 진단합니다.

- **목차(로비):** 건물 전체를 3D로 보여 줍니다. 층을 누르면 팀 안내 카드가 열리고, 오른쪽 층별 안내판으로 바로 올라갈 수 있어요.
- **주차 쪽:** 그 층이 건물 밖으로 꺼내져 층 평면이 됩니다. 방이 곧 그 쪽의 칸이에요(안내 데스크=3줄 요약, 방 ①②③=칸, 상황실=대시보드, 대결 홀, 정리 데스크, 자료실).

| 층 | 팀 | 쪽 |
|---|---|---|
| R | 옥상 정원 | — |
| 12F | 현금흐름표 자동화 실습실 | [pandas 로 만드는 현금흐름표](pandas-cashflow-lab/) (실습 강의안) |
| 11F | 관리회계팀 | [11 관리회계 — 숫자의 한계에서 의사결정까지](11_managerial_accounting.html) |
| 10F | 현금흐름·재무비율 진단실 | [10 현금흐름표와 재무분석](10_cashflow_ratios.html) |
| 9F | 회전율 분석팀 | [09 재무제표 Review — 회전율과 시점 차이](09_turnover_review.html) |
| 8F | 재무상태표 리뷰팀 | [08 재무상태표 다시 보기](08_balance_sheet_review.html) |
| 7F | 현금흐름 심화팀 | 7주차 · 준비 중 |
| 6M | 중간 점검 라운지 | [중간 요약정리 및 퀴즈](06m_midterm_review.html) |
| 5F | 데이터 분석실 | [05 파이썬 기초 — 네 가지 그릇](05_python_basics.html) |
| 4F | 자산·세무팀 | [04 자산과 세금](04_fixed_assets_tax.html) |
| 3F | 구매·비용 진단팀 | [03 매입과 비용](03_payables_prepaid.html) |
| 2F | 매출·재고 진단팀 | [02 매출과 재고](02_revenue_inventory.html) |
| 1F | 기초 진단팀 | [01 재무회계의 기초개념과 회계정보](01_accounting_basics.html) |
| L | 로비 · 고객 접견실 | [목차](index.html) |

3D는 three.js(jsdelivr CDN)로 그립니다. 불러오지 못하면 오른쪽 안내판만으로 그대로 이동할 수 있어요.

## 구성 (10쪽 + 목차 + 12층 실습)

| 쪽 | 칸 ① ② ③ | 대결 (결과) |
|---|---|---|
| 01 회계 기초 | 회계등식 · 발생주의 · 시산표와 재무제표 | 통장 잔고가 곧 번 돈일까? (초파리) |
| 02 매출·재고 | 매출채권 · 대손충당금 · 매출원가와 재고 | 매출이 큰 쪽이 이긴 걸까? (초파리) |
| 03 매입·비용 | 매입채무와 결제조건 · 선급비용 · 고정비·변동비 | 할인 없는 외상, 바로 갚을까? (주판봇) |
| 04 자산·세금 | 정액법 · 정률법 · 법인세와 순이익 | 오븐값을 한 번에 비용으로? (초파리) |
| 05 파이썬 기초 | list·dict · array·DataFrame · 묶어 세기와 그림 | 평균일까 중앙값일까? (초파리) |
| 06M 중간 점검 | 1부 요약 · 2부 문제세트 20문항 · 3부 업무 계산 5문제 | — |
| 08 재무상태표 리뷰 | 재고 평가 · 자본적 지출 · 정액·정률 비교 | 이익이 큰 재고 평가 방법? (조건부) |
| 09 회전율 | 매출채권 회전율 · 재고 회전율 · 시점 차이 | 재고 회전기간을 줄일까? (주판봇) |
| 10 현금흐름·재무비율 | 직접법 · 간접법 · 재무비율 여덟 가지 | 순이익이 큰 회사가 건강할까? (초파리) |
| 11 관리회계 | 숫자의 한계(결산 시점·DuPont) · 공헌이익과 손익분기점 · 영업레버리지와 자동화 투자 | 자동화하면 더 안전해질까? (조건부) |

대결 결과는 초파리 승 5 · 주판봇 승 2 · 조건부 2입니다.

## 각 주차 페이지의 구조 (비전공자판)

3D 본사 타워 → 표지 → 히어로 → 처음 오신 분께(3줄) → 연구실 식구 → 왜 이 주제인가 → 칸 ①②③ → 한눈에 보는 대시보드 → 대결 → 정리 → 아웃트로 → 지식 색인 → 온톨로지·서지 꾸러미 → 바닥글.

칸마다: 가져갈 한 가지 · 왜 이 방법을 쓰나 · 수식을 어려워하는 조수가 대신 묻는 상자(학교 수학 단원 → 식 조각 → 숫자로 해 보기) · 일상으로 치면 | 회계로는 · 칸 대화 · 실험 · 풀이와 이 칸의 한계 · 접어 둔 파이썬 코드 · 확인 퀴즈 2문항.

각 페이지는 한 파일이며 외부 파일 없이 열립니다(글꼴은 Google Fonts, 3D는 three.js CDN).

## 데이터와 정확성

- 카페 코이와 예제 회사의 숫자는 모두 **설명용 예시값**이며 실제 기업 자료가 아닙니다. 교육용이며 회계·세무·투자 자문이 아닙니다.
- 숫자는 모두 다시 계산했고, 원자료와 다른 곳은 각 페이지 바닥글의 **「원자료와 다르게 쓴 곳」**에 적었습니다.

| 주차 | 원자료 | 이 시리즈 |
|---|---|---|
| 3 | 광고비 선급 300만 원 중 「100만 원 비용화」와 「300만 원 / 6개월」이 함께 나옴 | 6개월 균등(월 50만 원)으로 통일 |
| 4 | 실습 자료(workshop-koi-4q.csv)의 법인세 176만 원(세전이익 800만 원 가정) | 같은 자료의 분개로 계산한 세전이익 380만 원 × 22% = 83.6만 원 |
| 8 | 선입선출법 기말재고 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 후입선출법 기말재고 8,000 · 매출원가 10,500 · 매출총이익 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 평균법 단가 88.75 (기말재고 7,988, 매출원가 9,763) | 87.5 (7,875 · 9,625) |
| 8 | 「7년차까지 보면 정액·정률 합계가 비슷」 | 정액법 3,000만 원, 정률법 20% 약 2,370.9만 원 |
| 9 | 선급비용 사례 $2,060,000 / 52 × 4 = $160,000 | 약 $158,462 (약 16만 달러) |
| 11 | 안전한계율 16.2%(반올림 전 손익분기 매출 기준) | 교안과 같이 16.2%로 적고 바닥글에 계산 기준을 밝힘 |
| 5·8·9·10·11 | 강의계획서의 주차 주제 | 실제 교안의 주제를 따름 |

## 아직 없는 것

- 7주차(현금흐름표 심화)는 교안이 준비되는 대로 추가합니다(건물의 회색 층).
- 12층 실습 강의안에서 본사 타워로 돌아오는 링크는 아직 없습니다.

## 파일

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 다시 빌드하기

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

글 · 안상선 (www.ahnboat.xyz) · (주)M-Robo 대표. 캐릭터 이름·설정·그림의 저작권은 안상선(개인)에게 있으며 허락 없이 쓸 수 없습니다.

---

<a id="en"></a>

# Python and Accounting Data Analytics — AI Accounting Consulting Lab

![Python and Accounting Data Analytics — lab members around the model of P&A Partners headquarters tower](assets/series_key.jpg)

> Can you read financial statements and calculate a company's value with Python?

This series is a **lab commentary page for non-majors**, rebuilt from the course materials of the university course "Python and Accounting Data Analytics" (2026, Semester 2). The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead; in showdowns, interns Sia and Moa act as judges, and secret members X1, X2, X3 sit in the audience. All experiments can be run directly in the browser.

- **Go to the page:** https://adminmrobo.github.io/python-accounting-analytics/index.en.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Practice and assignment book:** [Cash flow statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement from the income statement and balance sheet using pandas, upload the CSV of a company created from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series is available in the original Korean and six translated languages.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: On first visiting the Korean page, if your browser language is a supported one, you are moved to that language's version. Opening a translated address opens it as-is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Start here](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — P&A Partners headquarters tower (3D)

The first screen of every page is the headquarters tower of **P&A Partners (Python & Accounting Partners)**, a fictional AI accounting consulting firm. Each week is one team, each team is one floor, and on every floor the client **Cafe Koi** is diagnosed with that week's tool.

- **Index (lobby):** Shows the whole building in 3D. Click a floor to open the team card; the floor directory on the right takes you straight up to it.
- **Week page:** The floor is lifted out of the building and becomes a floor plan. The rooms are the page's sections (front desk = 3-line summary, rooms ①②③ = sections, situation room = dashboard, showdown hall, cleanup desk, archive).

| floor | team | page |
|---|---|---|
| R | Rooftop garden | — |
| 12F | Cash flow statement automation lab | [Building a cash flow statement with pandas](pandas-cashflow-lab/) (lab handout) |
| 11F | Managerial accounting team | [11 Managerial accounting — from the limits of numbers to decisions](11_managerial_accounting.en.html) |
| 10F | Cash flow & financial ratio diagnosis room | [10 Cash flow statement and financial analysis](10_cashflow_ratios.en.html) |
| 9F | Turnover analysis team | [09 Reviewing financial statements — turnover and timing differences](09_turnover_review.en.html) |
| 8F | Balance sheet review team | [08 Balance sheet, revisited](08_balance_sheet_review.en.html) |
| 7F | Advanced cash flow team | Week 7 · in preparation |
| 6M | Midterm check lounge | [Midterm summary and quiz](06m_midterm_review.en.html) |
| 5F | Data analysis lab | [05 Python basics — four containers](05_python_basics.en.html) |
| 4F | Assets & tax team | [04 Assets and taxes](04_fixed_assets_tax.en.html) |
| 3F | Purchasing & Cost Diagnostics Team | [03 Purchases and expenses](03_payables_prepaid.en.html) |
| 2F | Sales & inventory diagnosis team | [02 Sales and inventory](02_revenue_inventory.en.html) |
| 1F | Basics diagnosis team | [01 Financial accounting basics and accounting information](01_accounting_basics.en.html) |
| L | Lobby · client reception room | [Index](index.en.html) |

The 3D view is drawn with three.js (jsDelivr CDN). If it fails to load, you can still navigate using the directory panel on the right.

## Contents (10 pages + index + 12-floor lab)

| page | Rooms ① ② ③ | Showdown (results) |
|---|---|---|
| 01 Accounting basics | Accounting equation · accrual basis · trial balance and financial statements | Is the bank balance the money you've earned? (Fruit Fly) |
| 02 Sales and inventory | Accounts receivable · allowance for doubtful accounts · cost of sales and inventory | Does the bigger sales figure win? (Fruit Fly) |
| 03 Purchases and expenses | Accounts payable and payment terms · prepaid expenses · fixed and variable costs | Pay the no-discount credit purchase right away? (AbaBot) |
| 04 Assets and taxes | Straight-line · declining balance · corporate tax and net income | Expense the oven cost all at once? (Fruit Fly) |
| 05 Python basics | list and dict · array and DataFrame · counting by groups and charts | Is it the mean or the median? (Fruit Fly) |
| 06M Midterm check | Part 1 summary · Part 2 problem set of 20 questions · Part 3 five work calculations | — |
| 08 Balance sheet review | Inventory valuation · capital expenditure · straight-line vs. declining balance comparison | Which inventory valuation method gives higher profit? (conditional) |
| 09 Turnover | Receivables turnover · inventory turnover · timing differences | Should you shorten the inventory turnover period? (AbaBot) |
| 10 Cash flow and financial ratios | Direct method · indirect method · eight financial ratios | Is a company with high net income healthy? (Fruit Fly) |
| 11 Managerial accounting | Limits of numbers (closing timing · DuPont) · contribution margin and break-even · operating leverage and automation investment | Will automation make it safer? (conditional) |

The showdown results are Fruit Fly wins 5 · AbaBot wins 2 · conditional 2.

## Structure of each week's page (for non-specialists)

3D headquarters tower → cover → hero → for first-time visitors (3 lines) → lab members → why this topic → rooms ①②③ → dashboard at a glance → showdown → summary → outro → knowledge index → ontology & bibliography package → footer.

In each room: one takeaway · why this method · a box where the assistant, who struggles with formulas, asks for help (school math unit → formula pieces → try it with numbers) · in everyday terms | in accounting terms · room conversation · experiment · worked solution and this room's limits · collapsed Python code · two check questions.

Each page is a single file and opens without external files (fonts from Google Fonts, 3D from the three.js CDN).

## Data and accuracy

- All figures for Cafe Koi and the sample company are **illustrative example values** and not real company data. This is for education only and is not accounting, tax, or investment advice.
- All numbers were recalculated; where they differ from the source, this is noted in the footer of each page under **"Where I wrote differently from the source"**.

| Week | Source | This series |
|---|---|---|
| 3 | Of the 3,000,000 won prepaid advertising, both "1,000,000 won expensed" and "3,000,000 won / 6 months" appear | Unified to 6-month even allocation (500,000 won per month) |
| 4 | Corporate tax of 1,760,000 won in the lab material (assuming pre-tax income of 8,000,000 won) | Pre-tax income of 3,800,000 won calculated from journal entries in the same material × 22% = 836,000 won |
| 8 | FIFO ending inventory 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO ending inventory 8,000 · cost of sales 10,500 · gross profit 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Average-cost unit price 88.75 (ending inventory 7,988, cost of sales 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Looking over seven years, straight-line and declining balance totals are similar" | Straight-line method 30,000,000 KRW; declining balance at 20% about 23,709,000 KRW |
| 9 | Prepaid expense example $2,060,000 / 52 × 4 = $160,000 | About $158,462 (about 160 thousand dollars) |
| 11 | Margin of safety 16.2% (based on break-even sales before rounding) | Recorded as 16.2% as in the handout, with the calculation basis stated in the footer |
| 5·8·9·10·11 | Weekly topics in the course plan | Follows the topics of the actual handouts |

## Not yet available

- Week 7 (advanced cash flow statement) will be added once its handout is ready (the gray floor in the building).
- The link back to the headquarters tower from the 12-floor lab handout does not exist yet.

## Files

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. The copyright to the character names, settings, and illustrations belongs to Ahn Sangsun (individual) and may not be used without permission.

---

<a id="zh"></a>

# Python and Accounting Data Analysis — AI Accounting Consulting Lab

![Python and Accounting Data Analysis — lab members around the P&A Partners headquarters tower model](assets/series_key.jpg)

> Can you read financial statements and compute a company's value with Python?

This series is a **research-lab guide for non-majors** rebuilt from the course material of the university class "Python and Accounting Data Analysis" (2026 Spring). The professor, assistant (Haru), fruit-fly researcher, and Abacus Bot lead the show; in the showdowns the interns Sia and Moa act as judges, and unreleased members X1, X2, X3 take the gallery seats. Every experiment can be run directly in your browser.

- **Open directly:** https://adminmrobo.github.io/python-accounting-analytics/index.zh.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Practice and assignment book:** [Cash Flow Statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement with pandas from the income statement and balance sheet, upload the CSV of a company built from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on first visiting the Korean page, if your browser language is a supported language, it moves to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即查看](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 首页 — P&A Partners 总部大楼（3D）

每个页面的首屏都是虚构的 AI 会计咨询公司 **P&A Partners（Python & Accounting Partners）** 的总部大楼。每个周次对应一个团队，每个团队对应一层，每层都用客户「Cafe Koi」作为该周的工具进行诊断。

- **目录（大厅）：** 以 3D 显示整栋大楼。点击某层会打开团队介绍卡片，也可以通过右侧的楼层指示牌直接上楼。
- **周次页面：** 该层会从楼中取出，变成楼层平面图。房间即该页面的分区（咨询台=三行摘要，房间①②③=分区，指挥室=仪表盘，对决厅，整理台，资料室）。

| 层 | 团队 | 页 |
|---|---|---|
| R | 屋顶花园 | — |
| 12F | 现金流量表自动化实训室 | [用pandas制作现金流量表](pandas-cashflow-lab/)（实习讲义） |
| 11F | 管理会计团队 | [11 管理会计 — 从数字的局限到决策](11_managerial_accounting.zh.html) |
| 10F | 现金流与财务比率诊断室 | [10 现金流量表与财务分析](10_cashflow_ratios.zh.html) |
| 9F | 周转率分析组 | [09 财务报表Review — 周转率与时点差异](09_turnover_review.zh.html) |
| 8F | 资产负债表复盘团队 | [08 资产负债表重温](08_balance_sheet_review.zh.html) |
| 7F | 现金流进阶团队 | 第 7 周 · 筹备中 |
| 6M | 期中复习休息室 | [期中总结与测验](06m_midterm_review.zh.html) |
| 5F | 数据分析室 | [05 Python基础 — 四种容器](05_python_basics.zh.html) |
| 4F | 资产·税务团队 | [04 资产与税务](04_fixed_assets_tax.zh.html) |
| 3F | 采购·费用诊断组 | [03 采购与费用](03_payables_prepaid.zh.html) |
| 2F | 销售·库存诊断团队 | [02 销售与存货](02_revenue_inventory.zh.html) |
| 1F | 基础诊断团队 | [01 财务会计基础概念与会计信息](01_accounting_basics.zh.html) |
| L | 大厅 · 客户接待室 | [目录](index.zh.html) |

3D 由 three.js（jsDelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能正常导航。

## 结构（10 页 + 目录 + 12 层实训）

| 页 | 房间 ① ② ③ | 对决（结果） |
|---|---|---|
| 01 会计基础 | 会计等式 · 权责发生制 · 试算表与财务报表 | 银行存款余额就是赚到的钱吗？（果蝇研究员） |
| 02 销售·库存 | 应收账款 · 坏账准备 · 销售成本与库存 | 销售额大的一方就赢了吗？（果蝇研究员） |
| 03 进货·费用 | 应付账款与付款条件 · 预付费用 · 固定成本与变动成本 | 无折扣的赊购，要马上付吗？（算盘宝） |
| 04 资产·税务 | 直线法 · 余额递减法 · 企业所得税与净利润 | 烤箱费一次性计入费用？（果蝇研究员） |
| 05 Python 基础 | list·dict · array·DataFrame · 分组计数与作图 | 该用平均数还是中位数？（果蝇研究员） |
| 06M 期中复习 | 第一部分摘要 · 第二部分 20 题练习 · 第三部分 5 道业务计算题 | — |
| 08 资产负债表复盘 | 存货计价 · 资本性支出 · 直线法与余额递减法比较 | 哪种存货计价方法利润最大？（有条件） |
| 09 周转率 | 应收账款周转率 · 存货周转率 · 时点差异 | 要缩短存货周转天数吗？（算盘宝） |
| 10 现金流·财务比率 | 直接法 · 间接法 · 八种财务比率 | 净利润高的公司就健康吗？（果蝇研究员） |
| 11 管理会计 | 数字的局限（结算时点·杜邦分析）· 贡献边际与盈亏平衡 · 经营杠杆与自动化投资 | 自动化就一定更安全吗？（有条件） |

对决结果为：果蝇研究员胜 5 · 算盘宝胜 2 · 有条件 2。

## 各周页面的结构（面向非专业读者）

3D 总部大楼 → 封面 → 首屏 → 致初次来访者（三行）→ 研究室成员 → 为何选这个主题 → 房间①②③ → 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个房间包含：带走的一点 · 为何用这个方法 · 为不擅长公式的助手代问的框（学校数学单元 → 式子拆解 → 用数字试算）· 用日常来比喻 | 会计上的含义 · 房间对话 · 实验 · 解答与本房间的局限 · 折叠的 Python 代码 · 两道随堂测验。

每个页面都是单一文件，无需外部文件即可打开（字体来自 Google Fonts，3D 来自 three.js CDN）。

## 数据与准确性

- Cafe Koi 与示例公司的数字均为**仅供说明的示例值**，并非真实企业数据。本内容仅供教育用途，不构成会计、税务或投资建议。
- 所有数字均已重新计算。与原始数据不同之处，已记录在各页页脚的「与原始数据不同之处」中。

| 周次 | 原始数据 | 本系列 |
|---|---|---|
| 3 | 广告费预付 300 万韩元中，同时出现「100 万韩元计入费用」和「300 万韩元 / 6 个月」两种写法 | 统一为 6 个月平均摊销（每月 50 万韩元） |
| 4 | 实训资料（workshop-koi-4q.csv）中的企业所得税 176 万韩元（假设税前利润 800 万韩元） | 按同一资料分录计算的税前利润 380 万韩元 × 22% = 83.6 万韩元 |
| 8 | 先进先出法期末存货 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 后进先出法期末存货 8,000 · 销售成本 10,500 · 毛利 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 加权平均法单价 88.75（期末存货 7,988，销售成本 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「看到第 7 年，直线法与余额递减法合计大致相同」 | 直线法 3,000 万韩元，余额递减法（20%）约 2,370.9 万韩元 |
| 9 | 预付费用示例 $2,060,000 / 52 × 4 = $160,000 | 约 $158,462（约 16 万美元） |
| 11 | 安全边际率 16.2%（以未取整的盈亏平衡销售额为基础） | 与教案一致写作 16.2%，并在页脚说明计算依据 |
| 5·8·9·10·11 | 课程大纲中的周次主题 | 以实际教案的主题为准 |

## 尚未完成的部分

- 第 7 周（现金流量表进阶）待教案准备好后补充（大楼中的灰色层）。
- 12 层实训讲义中尚无返回总部大楼的链接。

## 文件

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

撰文 · 安相善（www.ahnboat.xyz）· M-Robo 公司 CEO。角色名称、设定与插图的版权归安相善（个人）所有，未经许可不得使用。

---

<a id="ja"></a>

# Pythonと会計データ分析 — AI会計コンサルティング研究室

![Pythonと会計データ分析 — P&Aパートナーズ本社タワーの模型を囲む研究室の仲間たち](assets/series_key.jpg)

> 財務諸表を読み、Pythonで企業の価値を計算できるだろうか？

大学講義「Pythonと会計データ分析」（2026年度後期）の教材を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、非公開の仲間X1・X2・X3が傍聴席を担当します。すべての実験をブラウザで直接動かして確かめられます。

- **すぐ見る:** https://adminmrobo.github.io/python-accounting-analytics/index.ja.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **実習・課題の本:** [pandasで作るキャッシュフロー計算書](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 損益計算書・貸借対照表から間接法のキャッシュフロー計算書をpandasで作り、学籍番号で作った会社のCSVをColabに上げてキャッシュフロー計算書・グラフ・財務比率を作り、生成AIで分析レポートまで（36話、課題案内を含む）。フォルダ`pandas-cashflow-lab/`、生成機`pandas-cashflow-lab/generator.html`

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開く。
- 言語版のファイルは`名前.言語コード.html`の形式。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — P&A パートナーズ本社タワー（3D）

どのページの最初の画面も、架空の AI 会計コンサルティング会社 **P&A パートナーズ（Python & Accounting Partners）** の本社タワーです。週ごとに一つのチーム、チームごとに一つの階があり、各階では顧客企業「カフェ・コイ」をその週のツールで診断します。

- **目次（ロビー）：** 建物全体を3Dで見せます。階を押すとチームの案内カードが開き、右の階別案内板からそのまま上がれます。
- **週のページ：** その階が建物の外に取り出され、階の平面図になります。部屋がそのページのスペースです（案内デスク＝3行要約、部屋①②③＝スペース、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。

| 階 | チーム | ページ |
|---|---|---|
| R | 屋上庭園 | — |
| 12F | キャッシュフロー表自動化実習室 | [pandas で作るキャッシュフロー表](pandas-cashflow-lab/)（実習講義案） |
| 11F | 管理会計チーム | [11 管理会計 — 数字の限界から意思決定まで](11_managerial_accounting.ja.html) |
| 10F | キャッシュフロー・財務比率診断室 | [10 キャッシュフロー表と財務分析](10_cashflow_ratios.ja.html) |
| 9F | 回転率分析チーム | [09 財務諸表レビュー — 回転率と時点の違い](09_turnover_review.ja.html) |
| 8F | 貸借対照表レビューチーム | [08 貸借対照表を見直す](08_balance_sheet_review.ja.html) |
| 7F | キャッシュフロー応用チーム | 7週目 · 準備中 |
| 6M | 中間点検ラウンジ | [中間まとめと小テスト](06m_midterm_review.ja.html) |
| 5F | データ分析室 | [05 Python の基礎 — 四つの器](05_python_basics.ja.html) |
| 4F | 資産・税務チーム | [04 資産と税金](04_fixed_assets_tax.ja.html) |
| 3F | 仕入・費用診断チーム | [03 仕入と費用](03_payables_prepaid.ja.html) |
| 2F | 売上・在庫診断チーム | [02 売上と在庫](02_revenue_inventory.ja.html) |
| 1F | 基礎診断チーム | [01 財務会計の基礎概念と会計情報](01_accounting_basics.ja.html) |
| L | ロビー · 顧客応接室 | [目次](index.ja.html) |

3D は three.js（jsdelivr CDN）で描画します。読み込めなくても右の案内板だけで移動できます。

## 構成（10ページ＋目次＋12階の実習）

| ページ | スペース ① ② ③ | 対決（結果） |
|---|---|---|
| 01 会計の基礎 | 会計等式・発生主義・試算表と財務諸表 | 預金残高がそのまま儲けだろうか？（ショウジョウバエ） |
| 02 売上・在庫 | 売掛金・貸倒引当金・売上原価と在庫 | 売上が大きい方が勝ちだろうか？（ショウジョウバエ） |
| 03 仕入・費用 | 買掛金と支払条件・前払費用・固定費と変動費 | 割引のない掛け買い、すぐ払うべき？（アバボット） |
| 04 資産・税金 | 定額法・定率法・法人税と純利益 | オーブン代を一度に費用へ？（ショウジョウバエ） |
| 05 Python の基礎 | list・dict・array・DataFrame・数えて描く | 平均か中央値か？（ショウジョウバエ） |
| 06M 中間点検 | 第1部まとめ・第2部 小テスト20問・第3部 業務計算5問 | — |
| 08 貸借対照表レビュー | 在庫の評価・資本的支出・定額と定率の比較 | 利益が大きくなる在庫評価法は？（条件付き） |
| 09 回転率 | 売掛金回転率・在庫回転率・時点の違い | 在庫回転期間を短くすべき？（アバボット） |
| 10 キャッシュフロー・財務比率 | 直接法・間接法・財務比率8つ | 純利益が大きい会社は健全だろうか？（ショウジョウバエ） |
| 11 管理会計 | 数字の限界（決算時点・DuPont）・貢献利益と損益分岐点・営業レバレッジと自動化投資 | 自動化すればより安全になるか？（条件付き） |

対決の結果はショウジョウバエの勝ち 5・アバボットの勝ち 2・条件付き 2 です。

## 各週ページの構造（非専門家向け）

3D本社タワー → 表紙 → ヒーロー → はじめての方へ（3行） → 研究室の仲間 → なぜこのテーマか → スペース ①②③ → ひと目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

スペースごとに：持ち帰る一つのこと・なぜこの方法か・数式が苦手な助手が代わりに聞く箱（学校の数学の単元 → 式のパーツ → 数字で試す）・身近にたとえると | 会計では · スペースの対話 · 実験 · 解き方とこのスペースの限界 · 折りたたんだ Python コード · 確認クイズ2問。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントは Google Fonts、3D は three.js CDN）。

## データと正確さ

- カフェ・コイと例の会社の数字はすべて **説明用の例示値** で、実際の企業データではありません。教育用であり、会計・税務・投資の助言ではありません。
- 数字はすべて計算し直し、元資料と違う箇所は各ページのフッターの **「元資料と違えて書いた箇所」** に記しました。

| 週 | 元資料 | このシリーズ |
|---|---|---|
| 3 | 広告費の前払い300万ウォンのうち「100万ウォンを費用化」と「300万ウォン / 6か月」が併記されている | 6か月均等（月50万ウォン）に統一 |
| 4 | 実習資料（workshop-koi-4q.csv）の法人税176万ウォン（税引前利益800万ウォンと仮定） | 同資料の仕訳から計算した税引前利益380万ウォン × 22% = 83.6万ウォン |
| 8 | 先入先出法の期末在庫 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 後入先出法の期末在庫 8,000・売上原価 10,500・売上総利益 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 平均法の単価 88.75（期末在庫 7,988、売上原価 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「7年目まで見れば定額法と定率法の合計は似る」 | 定額法 3,000万ウォン、定率法 20% 約 2,370.9万ウォン |
| 9 | 前払費用の例 $2,060,000 / 52 × 4 = $160,000 | 約 $158,462（約16万ドル） |
| 11 | 安全余裕率 16.2%（四捨五入前の損益分岐売上高基準） | 教案どおり 16.2% と書き、フッターに計算基準を明記 |
| 5·8·9·10·11 | 講義計画書の週のテーマ | 実際の教案のテーマに従う |

## まだないもの

- 7週目（キャッシュフロー表応用）は、教案が用意でき次第追加します（建物のグレーの階）。
- 12階の実習講義案から本社タワーへ戻るリンクはまだありません。

## ファイル

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## もう一度ビルドする

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

執筆 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表。キャラクター名・設定・絵の著作権は安相善（個人）にあり、許可なく使用できません。

---

<a id="uz"></a>

# Python va buxgalteriya ma'lumotlarini tahlil qilish — AI buxgalteriya maslahat laboratoriyasi

![Python va buxgalteriya ma'lumotlarini tahlil qilish — P&A Partners bosh ofisi modelini o'rab turgan laboratoriya xodimlari](assets/series_key.jpg)

> Moliyaviy hisobotni o'qib, Python bilan kompaniya qiymatini hisoblash mumkinmi?

Universitet kursi "Python va buxgalteriya ma'lumotlarini tahlil qilish" (2026-yil, 2-semestr) darsligini **bakalavr bo'lmagan o'quvchilar uchun laboratoriya sharhi** ko'rinishida qayta yaratilgan seriyasi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · Hisob-kitob robot boshqaradi; bellashuvda stajyor Sia va Moa hakam, ko'rinmas a'zolar X1·X2·X3 tomoshabin. Barcha tajribalarni brauzerda o'zingiz boshqarib ko'rishingiz mumkin.

- **Bevosita ochish:** https://adminmrobo.github.io/python-accounting-analytics/index.uz.html
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **Amaliy va topshiriq kitobi:** [Pandas bilan pul oqimi hisoboti](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — foyda va zarar hisoboti hamda balans varaqasidan bevosita usul bo'yicha pul oqimi hisobotini pandas bilan tuzish, talaba raqami bilan yaratilgan kompaniya CSVsini Colab ga yuklab pul oqimi hisoboti, grafiklar va moliyaviy koeffitsiyentlarni olish, so'ng sun'iy intellekt bilan tahliliy hisobotgacha (36 bob, topshiriq ko'rsatmasi bilan). Papka `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Til

Bu seriya koreys tilidagi asl nusxasi va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita ochish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita ko‘rish](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Birinchi ekran — P&A Partners bosh minorasi (3D)

Har bir sahifaning birinchi ekrani xayoliy AI buxgalteriya maslahat kompaniyasi **P&A Partners (Python & Accounting Partners)** bosh minorasidir. Har bir hafta bir jamoa, har bir jamoa bir qavat, va har bir qavatda mijoz «Cafe Koi» shu haftaning vositasi bilan tashxis qilinadi.

- **Mundarija (lobbi):** butun bino 3D ko‘rinishda. Qavatni bossangiz jamoa kartasi ochiladi, o‘ngdagi qavat ko‘rsatkichi orqali to‘g‘ridan-to‘g‘ri yuqoriga chiqish mumkin.
- **Hafta sahifasi:** o‘sha qavat binodan tashqariga olinib qavat rejasiga aylanadi. Xonalar sahifaning bo‘limlari bo‘ladi (ma’lumot xonasi=3 qatorli xulosa, ①②③ xonalar=bo‘limlar, boshqaruv xonasi=dashbord, bellashuv zali, yig‘ishtirish stoli, arxiv).

| qavat | jamoa | sahifa |
|---|---|---|
| R | Tom bog‘i | — |
| 12F | Pul oqimi hisobotini avtomatlashtirish laboratoriyasi | [pandas bilan pul oqimi hisoboti](pandas-cashflow-lab/) (amaliy ma’ruza rejasi) |
| 11F | Boshqaruv hisobi jamoasi | [11 Boshqaruv hisobi — raqamlar chegarasidan qarorgacha](11_managerial_accounting.uz.html) |
| 10F | Pul oqimi va moliyaviy koeffitsiyentlar tashxis xonasi | [10 Pul oqimi hisoboti va moliyaviy tahlil](10_cashflow_ratios.uz.html) |
| 9F | Aylanma tahlil jamoasi | [09 Moliyaviy hisobotlar sharhi — aylanma va vaqt farqi](09_turnover_review.uz.html) |
| 8F | Balans hisobotini ko'rib chiqish guruhi | [08 Moliyaviy holat hisobotini qayta ko‘rish](08_balance_sheet_review.uz.html) |
| 7F | Pul oqimi chuqur jamoasi | 7-hafta · tayyorlanmoqda |
| 6M | O'rta nazorat lounge | [Oraliq xulosa va test](06m_midterm_review.uz.html) |
| 5F | Ma'lumot tahlili xonasi | [05 Python asoslari — to‘rt idish](05_python_basics.uz.html) |
| 4F | Aktivlar va soliq jamoasi | [04 Aktivlar va soliq](04_fixed_assets_tax.uz.html) |
| 3F | Xarid va xarajat tashxisi jamoasi | [03 Xaridlar va xarajatlar](03_payables_prepaid.uz.html) |
| 2F | Savdo va zaxira tashxisi jamoasi | [02 Savdo va zaxira](02_revenue_inventory.uz.html) |
| 1F | Asosiy tashxis jamoasi | [01 Moliyaviy hisobotning asosiy tushunchalari va buxgalteriya ma’lumoti](01_accounting_basics.uz.html) |
| L | Lobbi · mijoz qabulxonasi | [Mundarija](index.uz.html) |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa, o‘ngdagi ko‘rsatkich orqali bemalol o‘tish mumkin.

## Tuzilishi (10 sahifa + mundarija + 12-qavat amaliyoti)

| sahifa | bo‘lim ① ② ③ | Bellashuv (natija) |
|---|---|---|
| 01 Buxgalteriya asoslari | Hisob tenglamasi · hisoblash printsipi · sinov balansi va moliyaviy hisobotlar | Bank qoldig‘i daromadmi? (pashsha) |
| 02 Savdo · zaxira | Debitorlik qarzi · shubhali qarz zaxirasi · sotilgan tovar tannarxi va zaxira | Savdo katta bo‘lgan g‘olibmi? (pashsha) |
| 03 Xarid · xarajat | Kreditorlik qarzi va to‘lov shartlari · oldindan to‘langan xarajat · doimiy va o‘zgaruvchan xarajat | Chegirmasiz nasiya — darhol to‘laymi? (AbaBot) |
| 04 Aktivlar · soliq | Chiziqli usul · kamayuvchi qoldiq usuli · foyda solig‘i va sof foyda | Pech narxini bir martada xarajatga yozish? (pashsha) |
| 05 Python asoslari | list·dict · array·DataFrame · sanash va grafik | O‘rtacha yoki mediana? (pashsha) |
| 06M Oraliq tekshiruv | 1-qism xulosa · 2-qism 20 savollik test · 3-qism 5 ta amaliy hisob | — |
| 08 Moliyaviy holat hisoboti sharhi | Zaxirani baholash · kapital xarajat · chiziqli va kamayuvchi qoldiq taqqoslash | Foyda ko‘p ko‘rinadigan zaxira baholash usuli? (shartli) |
| 09 Aylanma | Debitorlik qarzi aylanmasi · zaxira aylanmasi · vaqt farqi | Zaxira aylanish muddatini qisqartiramizmi? (AbaBot) |
| 10 Pul oqimi · moliyaviy koeffitsiyentlar | To‘g‘ri usul · bilvosita usul · moliyaviy koeffitsiyentlar sakkizta | Sof foydasi katta kompaniya sog‘lommi? (pashsha) |
| 11 Boshqaruv hisobi | Raqamlar chegarasi (hisobot sanasi · DuPont) · hissa foydasi va zararsizlik nuqtasi · operatsion leverage va avtomatlashtirish investitsiyasi | Avtomatlashtirish xavfsizroqmi? (shartli) |

Bellashuv natijasi: pashsha g‘olib 5 · AbaBot g‘olib 2 · shartli 2.

## Har bir hafta sahifasining tuzilishi (noqisoblar uchun)

3D bosh minora → muqova → kirish → «Birinchi kelganlarga» (3 qator) → laboratoriya a’zolari → nega bu mavzu → bo‘lim ①②③ → bir qarashda dashbord → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

Har bir bo‘limda: bitta olib ketadigan narsa · nega bu usul · formulalardan qo‘rqadigan yordamchi o‘rniga so‘raydigan quti (maktab matematikasi mavzusi → formula bo‘lagi → raqamlar bilan sinab ko‘rish) · kundalik hayotda | buxgalteriyada · bo‘lim suhbati · tajriba · yechim va bu bo‘limning chegarasi · yig‘ilgan Python kodi · tekshiruv testi 2 savol.

Har bir sahifa bitta fayl va tashqi fayllarsiz ochiladi (shriftlar Google Fonts, 3D three.js CDN).

## Ma’lumotlar va aniqlik

- Cafe Koi va namunaviy kompaniya raqamlari barchasi **tushuntirish uchun misol qiymatlar** bo‘lib, haqiqiy korxona ma’lumotlari emas. Bu o‘quv material bo‘lib, buxgalteriya, soliq yoki investitsiya bo‘yicha maslahat emas.
- Barcha raqamlar qayta hisoblangan; asl manbadan farq qilgan joylar har bir sahifa pastidagi **«asl manbadan farqli qilib yozilgan joylar»** bo‘limida yozilgan.

| Hafta | Asl manba | Bu seriya |
|---|---|---|
| 3 | Reklama uchun oldindan to‘langan 3 000 000 so‘mdan «1 000 000 so‘mi xarajatga» va «3 000 000 / 6 oy» birga keladi | 6 oy teng bo‘linadi (oyiga 500 000 so‘m) |
| 4 | Amaliy material (workshop-koi-4q.csv)dagi foyda solig‘i 1 760 000 so‘m (soliqdan oldingi foyda 8 000 000 deb faraz qilingan) | Shu materialdagi yozuvlar bo‘yicha hisoblangan soliqdan oldingi foyda 3 800 000 × 22% = 836 000 so‘m |
| 8 | FIFO oxirgi zaxira 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO oxirgi zaxira 8 000 · sotilgan tovar tannarxi 10 500 · yalpi foyda 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | O‘rtacha usul birlik narxi 88.75 (oxirgi zaxira 7 988, sotilgan tovar tannarxi 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «7-yilgacha qarasak chiziqli va kamayuvchi qoldiq yig‘indisi bir xil» | Toʻgʻri chiziqli usul 30 million von, kamayuvchi qoldiq usuli 20% taxminan 23,709,000 von |
| 9 | Oldindan to‘langan xarajat misoli $2,060,000 / 52 × 4 = $160,000 | Taxminan $158,462 (taxminan 160 ming dollar) |
| 11 | Xavfsizlik chegarasi 16.2% (yaxlitlashdan oldingi zararsizlik savdosi bo‘yicha) | Darslikdagi kabi 16.2% yoziladi va pastki qismda hisoblash asosi ko‘rsatiladi |
| 5·8·9·10·11 | Ma’ruza rejasidagi hafta mavzusi | Haqiqiy darslik mavzusiga amal qilinadi |

## Hali yo‘q

- 7-hafta (pul oqimi hisoboti chuqur) darslik tayyor bo‘lganda qo‘shiladi (binoning kulrang qavati).
- 12-qavat amaliy ma’ruza rejasidan bosh minoraga qaytish havolasi hali yo‘q.

## Fayllar

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari. Qahramonlar nomi, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Анализ бухгалтерских данных на Python — исследовательская лаборатория бухгалтерского консалтинга на ИИ

![Анализ бухгалтерских данных на Python — сотрудники лаборатории у макета штаб-квартиры P&A Partners](assets/series_key.jpg)

> Можно ли читать финансовую отчётность и вычислять показатели компании на Python?

Это серия, переработанная из учебного пособия университетского курса «Анализ бухгалтерских данных на Python» (2026, осенний семестр) в **пояснительные страницы лаборатории для читателей без специальной подготовки**. Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; в поединках судят стажёры Сия и Моа, а наблюдают закрытые персонажи X1, X2 и X3. Все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/python-accounting-analytics/index.ru.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Практикум и задания:** [Отчёт о движении денежных средств в pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — косвенный метод по отчёту о прибылях и убытках и балансу в pandas; CSV компании с вашим номером студента загружается в Colab, создаются отчёт о движении денежных средств, графики и коэффициенты, затем аналитический отчёт с помощью генеративного ИИ (36 глав, включено задание). Папка `pandas-cashflow-lab/`, генератор `pandas-cashflow-lab/generator.html`

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Адрес переводной версии открывается напрямую.
- Чтобы открыть сразу на нужном языке, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть сразу](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Первый экран — 3D-башня головного офиса P&A Partners

Первый экран каждой страницы — головной офис вымышленной консалтинговой компании по ИИ-учёту **P&A Partners (Python & Accounting Partners)**. Каждая неделя — это одна команда, каждая команда — один этаж, а на каждом этаже клиентская компания «Кафе Коё» разбирается инструментами этой недели.

- **Оглавление (лобби):** здесь показано всё здание в 3D. Нажмите на этаж, чтобы открыть карточку команды; справа есть указатель этажей для быстрого перехода.
- **Страница недели:** этаж «вынимается» из здания и становится планом этажа. Комнаты — это разделы страницы (стойка с кратким резюме, комнаты ①②③ = разделы, пункт управления = дашборд, зал поединков, стол итогов, архив).

| этаж | команда | страница |
|---|---|---|
| R | Крыша-сад | — |
| 12F | Практикум по автоматизации отчёта о движении денежных средств | [Отчёт о движении денежных средств на pandas](pandas-cashflow-lab/) (конспект занятия) |
| 11F | Отдел управленческого учёта | [11 Управленческий учёт — от границ цифр до решений](11_managerial_accounting.ru.html) |
| 10F | Лаборатория денежных потоков и финансовых коэффициентов | [10 Отчёт о движении денежных средств и финансовый анализ](10_cashflow_ratios.ru.html) |
| 9F | Команда анализа оборачиваемости | [09 Обзор отчётности — оборачиваемость и разрыв во времени](09_turnover_review.ru.html) |
| 8F | Команда обзора баланса | [08 Баланс заново](08_balance_sheet_review.ru.html) |
| 7F | Команда углублённых денежных потоков | Неделя 7 · в разработке |
| 6M | Лаунж промежуточной проверки | [Промежуточное резюме и тест](06m_midterm_review.ru.html) |
| 5F | Аналитическая лаборатория | [05 Основы Python — четыре контейнера](05_python_basics.ru.html) |
| 4F | Команда активов и налогов | [04 Активы и налоги](04_fixed_assets_tax.ru.html) |
| 3F | Команда закупок и расходов | [03 Закупки и расходы](03_payables_prepaid.ru.html) |
| 2F | Отдел диагностики выручки и запасов | [02 Продажи и запасы](02_revenue_inventory.ru.html) |
| 1F | Команда базового анализа | [01 Основы финансового учёта и учётная информация](01_accounting_basics.ru.html) |
| L | Лобби · приёмная для клиентов | [Оглавление](index.ru.html) |

3D строится на three.js (CDN jsDelivr). Если библиотека не загрузилась, можно переходить по указателю справа.

## Состав (10 страниц + оглавление + практикум на 12 этаже)

| страница | Комнаты ① ② ③ | Поединок (результаты) |
|---|---|---|
| 01 Основы учёта | Балансовое уравнение · начисление · оборотная ведомость и отчётность | Баланс на счёте — это и есть заработанные деньги? (дрозофила) |
| 02 Продажи и запасы | Дебиторка · резерв по сомнительным долгам · себестоимость и запасы | Побеждает тот, у кого выручка больше? (дрозофила) |
| 03 Закупки и расходы | Кредиторка и условия оплаты · предоплаченные расходы · постоянные и переменные затраты | Беспроцентная отсрочка — сразу платить? (АбаБот) |
| 04 Активы и налоги | Линейный метод · метод уменьшаемого остатка · налог на прибыль и чистая прибыль | Печь целиком в расходы сразу? (дрозофила) |
| 05 Основы Python | list·dict · array·DataFrame · подсчёт по группам и графики | Среднее или медиана? (дрозофила) |
| 06M Промежуточная проверка | Часть 1 — резюме · часть 2 — набор из 20 задач · часть 3 — 5 расчётных задач по работе | — |
| 08 Обзор баланса | Оценка запасов · капитальные затраты · сравнение линейного и ускоренного методов | Какой метод оценки запасов завышает прибыль? (условно) |
| 09 Оборачиваемость | Оборачиваемость дебиторки · оборачиваемость запасов · разрыв во времени | Сократить срок оборота запасов? (АбаБот) |
| 10 Денежные потоки и финансовые коэффициенты | Прямой и косвенный методы · восемь финансовых коэффициентов | Компания с большой чистой прибылью здорова? (дрозофила) |
| 11 Управленческий учёт | Границы цифр (момент закрытия · DuPont) · маржинальный доход и точка безубыточности · операционный рычаг и инвестиции в автоматизацию | Автоматизация сделает всё безопаснее? (условно) |

Итог поединков: дрозофила побеждает 5 раз · АбаБот — 2 · условно — 2.

## Структура страницы каждой недели (для непрофессионалов)

3D-башня головного офиса → обложка → герой → для тех, кто впервые (3 строки) → команда лаборатории → почему эта тема → комнаты ①②③ → дашборд → поединок → итоги → финал → указатель знаний → пакет онтологии и библиографии → подвал.

В каждой комнате: одна вещь, которую стоит унести с собой · почему выбран этот метод · блок для ассистента, который боится формул (школьная тема → части формулы → попробуем на цифрах) · В быту | В учёте · диалог комнаты · эксперимент · разбор и границы этой комнаты · свёрнутый код Python · 2 контрольных вопроса.

Каждая страница — один файл, открывается без внешних файлов (шрифты — Google Fonts, 3D — CDN three.js).

## Данные и точность

- Все цифры «Кафе Коё» и примеров компаний — **примерные значения для иллюстрации**, а не реальные данные компаний. Материалы образовательные и не являются консультацией по учёту, налогам или инвестициям.
- Все цифры пересчитаны заново; места, где они отличаются от исходных данных, перечислены в разделе **«Где цифры отличаются от исходных»** внизу каждой страницы.

| Неделя | Исходные данные | Этот курс |
|---|---|---|
| 3 | Из предоплаты за рекламу в 3 млн вон одновременно встречаются варианты «списать 1 млн вон на расходы» и «3 млн вон на 6 месяцев» | Единообразно: равномерно за 6 месяцев (по 500 000 вон в месяц) |
| 4 | Налог на прибыль 1 760 000 вон в учебном файле (workshop-koi-4q.csv, предполагаемая прибыль до налогов 8 000 000 вон) | Прибыль до налогов 3 800 000 вон по проводкам того же файла × 22% = 836 000 вон |
| 8 | Конечный запас по FIFO: 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Конечный запас по LIFO: 8 000 · себестоимость 10 500 · валовая прибыль 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Средневзвешенная цена 88,75 (конечный запас 7 988, себестоимость 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «До 7-го года линейный и ускоренный методы в сумме дают примерно одинаковый результат» | Линейный метод: 30 000 000 ₽, метод уменьшаемого остатка 20%: около 23 709 000 ₽ |
| 9 | Пример предоплаченных расходов: $2 060 000 / 52 × 4 = $160 000 | Около $158 462 (примерно 160 тысяч долларов) |
| 11 | Запас безопасности 16,2 % (по точке безубыточности до округления) | Как в конспекте — 16,2 %, с пояснением расчётной базы внизу |
| 5·8·9·10·11 | Темы недель из программы курса | Берутся темы из фактических конспектов |

## Что ещё не готово

- Неделя 7 (углублённый отчёт о денежных потоках) будет добавлена, когда будет готов конспект (серый этаж в здании).
- Ссылки из практикума на 12 этаже обратно в головной офис пока нет.

## Файлы

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Текст · Ан Санпсон (www.ahnboat.xyz) · генеральный директор M-Robo. Авторские права на имена персонажей, сеттинг и иллюстрации принадлежат Ан Санпсону (как физическому лицу); использование без разрешения не допускается.

---

<a id="vi"></a>

# Phân tích dữ liệu kế toán bằng Python — Phòng nghiên cứu tư vấn kế toán AI

![Phân tích dữ liệu kế toán bằng Python — Các thành viên phòng nghiên cứu quanh mô hình tòa nhà trụ sở P&A Partners](assets/series_key.jpg)

> Đọc báo cáo tài chính và tính các chỉ số doanh nghiệp bằng Python có được không?

Đây là loạt bài viết tạo lại giáo trình "Phân tích dữ liệu kế toán bằng Python" (học kỳ 2 năm 2026) thành **trang giải thích của phòng nghiên cứu dành cho người không chuyên**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu ruồi giấm · AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài, còn các thành viên bí mật X1·X2·X3 ngồi khán đài. Mọi thí nghiệm đều có thể thao tác trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/python-accounting-analytics/index.vi.html
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **Sách thực hành và bài tập:** [Báo cáo lưu chuyển tiền tệ bằng pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — lập báo cáo lưu chuyển tiền tệ theo phương pháp gián tiếp từ báo cáo kết quả kinh doanh và bảng cân đối kế toán bằng pandas, tải CSV công ty theo mã số sinh viên lên Colab để tạo báo cáo lưu chuyển tiền tệ, biểu đồ và chỉ số tài chính, rồi hoàn thiện báo cáo phân tích bằng AI tạo sinh (36 chương, có hướng dẫn bài tập). Thư mục `pandas-cashflow-lab/`, máy tạo `pandas-cashflow-lab/generator.html`

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — Tòa nhà trụ sở P&A Partners (3D)

Màn hình đầu tiên của mọi trang là tòa nhà trụ sở của công ty tư vấn kế toán AI giả định **P&A Partners (Python & Accounting Partners)**. Mỗi tuần là một đội, mỗi đội là một tầng, và mỗi tầng chẩn đoán khách hàng "Café Koi" bằng công cụ của tuần đó.

- **Mục lục (sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn vào một tầng để mở thẻ giới thiệu nhóm; bảng chỉ dẫn từng tầng bên phải giúp bạn lên tầng đó ngay.
- **Trang tuần:** Tầng đó được tách ra khỏi tòa nhà và trở thành mặt bằng tầng. Mỗi phòng là một mục của trang đó (bàn tiếp tân = tóm tắt 3 dòng, phòng ①②③ = các mục, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, phòng tài liệu).

| tầng | nhóm | trang |
|---|---|---|
| R | Vườn trên mái | — |
| 12F | Phòng thực hành lập báo cáo lưu chuyển tiền tệ tự động | [Báo cáo lưu chuyển tiền tệ bằng pandas](pandas-cashflow-lab/) (giáo án thực hành) |
| 11F | Phòng kế toán quản trị | [11 Kế toán quản trị — Từ giới hạn của con số đến quyết định](11_managerial_accounting.vi.html) |
| 10F | Phòng chẩn đoán lưu chuyển tiền tệ và tỷ số tài chính | [10 Báo cáo lưu chuyển tiền tệ và phân tích tài chính](10_cashflow_ratios.vi.html) |
| 9F | Tổ phân tích vòng quay | [09 Ôn lại báo cáo tài chính — Vòng quay và chênh lệch thời điểm](09_turnover_review.vi.html) |
| 8F | Nhóm xem lại bảng cân đối kế toán | [08 Xem lại bảng cân đối kế toán](08_balance_sheet_review.vi.html) |
| 7F | Nhóm dòng tiền nâng cao | Tuần 7 · Đang chuẩn bị |
| 6M | Phòng ôn giữa kỳ | [Tóm tắt ôn tập giữa kỳ và câu đố](06m_midterm_review.vi.html) |
| 5F | Phòng phân tích dữ liệu | [05 Cơ bản Python — Bốn cái thùng](05_python_basics.vi.html) |
| 4F | Nhóm tài sản·thuế | [04 Tài sản và thuế](04_fixed_assets_tax.vi.html) |
| 3F | Đội chẩn đoán mua·chi phí | [03 Mua hàng và chi phí](03_payables_prepaid.vi.html) |
| 2F | Đội Doanh thu · Hàng tồn | [02 Doanh thu và tồn kho](02_revenue_inventory.vi.html) |
| 1F | Đội chẩn đoán cơ bản | [01 Khái niệm cơ bản của kế toán tài chính và thông tin kế toán](01_accounting_basics.vi.html) |
| L | Sảnh · phòng tiếp khách | [Mục lục](index.vi.html) |

Hình 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải.

## Cấu trúc (10 trang + mục lục + thực hành 12 tầng)

| trang | Mục ① ② ③ | Đối đầu (kết quả) |
|---|---|---|
| 01 Cơ bản kế toán | Phương trình kế toán · cơ sở dồn tích · bảng cân đối thử và báo cáo tài chính | Số dư tài khoản có phải là lợi nhuận? (Ruồi giấm) |
| 02 Doanh thu · tồn kho | Phải thu khách hàng · dự phòng nợ xấu · giá vốn hàng bán và tồn kho | Doanh thu lớn là thắng? (Ruồi giấm) |
| 03 Mua hàng · chi phí | Phải trả người bán và điều kiện thanh toán · chi phí trả trước · chi phí cố định và biến đổi | Mua chịu không chiết khấu, trả ngay? (AbaBot) |
| 04 Tài sản · thuế | Khấu hao đường thẳng · số dư giảm dần · thuế thu nhập doanh nghiệp và lợi nhuận ròng | Tính luôn tiền lò nướng thành chi phí một lần? (Ruồi giấm) |
| 05 Cơ bản Python | list·dict · array·DataFrame · đếm nhóm và vẽ đồ thị | Trung bình hay trung vị? (Ruồi giấm) |
| 06M Kiểm tra giữa kỳ | Phần 1 tóm tắt · Phần 2 bộ đề 20 câu · Phần 3 5 bài tính nghiệp vụ | — |
| 08 Xem lại bảng cân đối kế toán | Đánh giá hàng tồn kho · chi phí vốn hóa · so sánh khấu hao đường thẳng và số dư giảm dần | Phương pháp đánh giá tồn kho làm lợi nhuận lớn hơn? (có điều kiện) |
| 09 Vòng quay | Vòng quay phải thu · vòng quay hàng tồn kho · chênh lệch thời điểm | Rút ngắn số ngày quay vòng tồn kho? (AbaBot) |
| 10 Dòng tiền · tỷ số tài chính | Phương pháp trực tiếp · gián tiếp · tám tỷ số tài chính | Công ty lãi ròng lớn thì khỏe mạnh? (Ruồi giấm) |
| 11 Kế toán quản trị | Giới hạn của con số (thời điểm chốt sổ · DuPont) · lợi nhuận đóng góp và điểm hòa vốn · đòn bẩy kinh doanh và đầu tư tự động hóa | Tự động hóa có an toàn hơn không? (có điều kiện) |

Kết quả đối đầu: Ruồi giấm thắng 5 · AbaBot thắng 2 · có điều kiện 2.

## Cấu trúc mỗi trang tuần (dành cho người không chuyên)

Tòa nhà trụ sở 3D → bìa → phần mở đầu → cho người mới (3 dòng) → thành viên phòng nghiên cứu → vì sao chọn chủ đề này → mục ①②③ → bảng điều khiển toàn cảnh → đối đầu → tổng kết → lời kết → chỉ mục tri thức → gói bản thể học · thư mục → chân trang.

Mỗi mục: Một điều cần mang theo · Vì sao dùng phương pháp này · hộp để trợ lý ngại công thức hỏi thay bạn (đơn vị toán học ở trường → mảnh công thức → thử bằng con số) · Trong đời thường | Trong kế toán · hội thoại của mục · thí nghiệm · lời giải và giới hạn của mục · mã Python gấp lại · 2 câu hỏi kiểm tra.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (phông chữ từ Google Fonts, 3D từ CDN three.js).

## Dữ liệu và độ chính xác

- Các con số của Cà phê Koi và công ty ví dụ đều là **giá trị ví dụ minh họa**, không phải dữ liệu doanh nghiệp thật. Đây là tài liệu giáo dục, không phải tư vấn kế toán, thuế hay đầu tư.
- Mọi con số đều đã được tính lại; những chỗ khác với dữ liệu gốc được ghi trong **"Chỗ đã viết khác với dữ liệu gốc"** ở chân trang mỗi trang.

| Tuần | Dữ liệu gốc | Chuỗi này |
|---|---|---|
| 3 | Trong 3 triệu won chi phí quảng cáo trả trước có "ghi nhận 1 triệu won vào chi phí" và "3 triệu won / 6 tháng" cùng xuất hiện | Thống nhất chia đều 6 tháng (500 nghìn won/tháng) |
| 4 | Thuế thu nhập doanh nghiệp 1.76 triệu won của dữ liệu thực hành (workshop-koi-4q.csv) (giả định lợi nhuận trước thuế 8 triệu won) | Lợi nhuận trước thuế 3.8 triệu won tính từ bút toán của cùng dữ liệu × 22% = 0.836 triệu won |
| 8 | Hàng tồn kho cuối kỳ theo FIFO 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Hàng tồn kho cuối kỳ theo LIFO 8,000 · giá vốn hàng bán 10,500 · lợi nhuận gộp 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Đơn giá bình quân 88.75 (hàng tồn kho cuối kỳ 7,988, giá vốn hàng bán 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Nhìn đến năm thứ 7 thì tổng khấu hao đường thẳng và số dư giảm dần gần bằng nhau" | Phương pháp đường thẳng 30.000.000 won, phương pháp số dư giảm dần 20% khoảng 23.709.000 won |
| 9 | Ví dụ chi phí trả trước $2,060,000 / 52 × 4 = $160,000 | Khoảng $158,462 (khoảng 160 nghìn đô la) |
| 11 | Biên an toàn 16,2% (theo doanh thu hòa vốn trước làm tròn) | Ghi 16,2% như giáo án và nêu rõ cơ sở tính ở chân trang |
| 5·8·9·10·11 | Chủ đề tuần trong đề cương giảng dạy | Theo chủ đề của giáo án thực tế |

## Chưa có

- Tuần 7 (dòng tiền nâng cao) sẽ được thêm khi giáo án sẵn sàng (tầng màu xám của tòa nhà).
- Chưa có liên kết quay lại tòa nhà trụ sở từ giáo án thực hành 12 tầng.

## Tệp

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo. Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun (cá nhân) và không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Python and Accounting Data Analytics — AI Accounting Consulting Lab

![Python and Accounting Data Analytics — lab members around the model of P&A Partners headquarters tower](assets/series_key.jpg)

> Can you read financial statements and calculate a company's value with Python?

This series is a **lab commentary page for non-majors**, rebuilt from the course materials of the university course "Python and Accounting Data Analytics" (2026, Semester 2). The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead; in showdowns, interns Sia and Moa act as judges, and secret members X1, X2, X3 sit in the audience. All experiments can be run directly in the browser.

- **Go to the page:** https://adminmrobo.github.io/python-accounting-analytics/index.en.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Practice and assignment book:** [Cash flow statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement from the income statement and balance sheet using pandas, upload the CSV of a company created from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series is available in the original Korean and six translated languages.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: On first visiting the Korean page, if your browser language is a supported one, you are moved to that language's version. Opening a translated address opens it as-is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Start here](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — P&A Partners headquarters tower (3D)

The first screen of every page is the headquarters tower of **P&A Partners (Python & Accounting Partners)**, a fictional AI accounting consulting firm. Each week is one team, each team is one floor, and on every floor the client **Cafe Koi** is diagnosed with that week's tool.

- **Index (lobby):** Shows the whole building in 3D. Click a floor to open the team card; the floor directory on the right takes you straight up to it.
- **Week page:** The floor is lifted out of the building and becomes a floor plan. The rooms are the page's sections (front desk = 3-line summary, rooms ①②③ = sections, situation room = dashboard, showdown hall, cleanup desk, archive).

| floor | team | page |
|---|---|---|
| R | Rooftop garden | — |
| 12F | Cash flow statement automation lab | [Building a cash flow statement with pandas](pandas-cashflow-lab/) (lab handout) |
| 11F | Managerial accounting team | [11 Managerial accounting — from the limits of numbers to decisions](11_managerial_accounting.en.html) |
| 10F | Cash flow & financial ratio diagnosis room | [10 Cash flow statement and financial analysis](10_cashflow_ratios.en.html) |
| 9F | Turnover analysis team | [09 Reviewing financial statements — turnover and timing differences](09_turnover_review.en.html) |
| 8F | Balance sheet review team | [08 Balance sheet, revisited](08_balance_sheet_review.en.html) |
| 7F | Advanced cash flow team | Week 7 · in preparation |
| 6M | Midterm check lounge | [Midterm summary and quiz](06m_midterm_review.en.html) |
| 5F | Data analysis lab | [05 Python basics — four containers](05_python_basics.en.html) |
| 4F | Assets & tax team | [04 Assets and taxes](04_fixed_assets_tax.en.html) |
| 3F | Purchasing & Cost Diagnostics Team | [03 Purchases and expenses](03_payables_prepaid.en.html) |
| 2F | Sales & inventory diagnosis team | [02 Sales and inventory](02_revenue_inventory.en.html) |
| 1F | Basics diagnosis team | [01 Financial accounting basics and accounting information](01_accounting_basics.en.html) |
| L | Lobby · client reception room | [Index](index.en.html) |

The 3D view is drawn with three.js (jsDelivr CDN). If it fails to load, you can still navigate using the directory panel on the right.

## Contents (10 pages + index + 12-floor lab)

| page | Rooms ① ② ③ | Showdown (results) |
|---|---|---|
| 01 Accounting basics | Accounting equation · accrual basis · trial balance and financial statements | Is the bank balance the money you've earned? (Fruit Fly) |
| 02 Sales and inventory | Accounts receivable · allowance for doubtful accounts · cost of sales and inventory | Does the bigger sales figure win? (Fruit Fly) |
| 03 Purchases and expenses | Accounts payable and payment terms · prepaid expenses · fixed and variable costs | Pay the no-discount credit purchase right away? (AbaBot) |
| 04 Assets and taxes | Straight-line · declining balance · corporate tax and net income | Expense the oven cost all at once? (Fruit Fly) |
| 05 Python basics | list and dict · array and DataFrame · counting by groups and charts | Is it the mean or the median? (Fruit Fly) |
| 06M Midterm check | Part 1 summary · Part 2 problem set of 20 questions · Part 3 five work calculations | — |
| 08 Balance sheet review | Inventory valuation · capital expenditure · straight-line vs. declining balance comparison | Which inventory valuation method gives higher profit? (conditional) |
| 09 Turnover | Receivables turnover · inventory turnover · timing differences | Should you shorten the inventory turnover period? (AbaBot) |
| 10 Cash flow and financial ratios | Direct method · indirect method · eight financial ratios | Is a company with high net income healthy? (Fruit Fly) |
| 11 Managerial accounting | Limits of numbers (closing timing · DuPont) · contribution margin and break-even · operating leverage and automation investment | Will automation make it safer? (conditional) |

The showdown results are Fruit Fly wins 5 · AbaBot wins 2 · conditional 2.

## Structure of each week's page (for non-specialists)

3D headquarters tower → cover → hero → for first-time visitors (3 lines) → lab members → why this topic → rooms ①②③ → dashboard at a glance → showdown → summary → outro → knowledge index → ontology & bibliography package → footer.

In each room: one takeaway · why this method · a box where the assistant, who struggles with formulas, asks for help (school math unit → formula pieces → try it with numbers) · in everyday terms | in accounting terms · room conversation · experiment · worked solution and this room's limits · collapsed Python code · two check questions.

Each page is a single file and opens without external files (fonts from Google Fonts, 3D from the three.js CDN).

## Data and accuracy

- All figures for Cafe Koi and the sample company are **illustrative example values** and not real company data. This is for education only and is not accounting, tax, or investment advice.
- All numbers were recalculated; where they differ from the source, this is noted in the footer of each page under **"Where I wrote differently from the source"**.

| Week | Source | This series |
|---|---|---|
| 3 | Of the 3,000,000 won prepaid advertising, both "1,000,000 won expensed" and "3,000,000 won / 6 months" appear | Unified to 6-month even allocation (500,000 won per month) |
| 4 | Corporate tax of 1,760,000 won in the lab material (assuming pre-tax income of 8,000,000 won) | Pre-tax income of 3,800,000 won calculated from journal entries in the same material × 22% = 836,000 won |
| 8 | FIFO ending inventory 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO ending inventory 8,000 · cost of sales 10,500 · gross profit 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Average-cost unit price 88.75 (ending inventory 7,988, cost of sales 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Looking over seven years, straight-line and declining balance totals are similar" | Straight-line method 30,000,000 KRW; declining balance at 20% about 23,709,000 KRW |
| 9 | Prepaid expense example $2,060,000 / 52 × 4 = $160,000 | About $158,462 (about 160 thousand dollars) |
| 11 | Margin of safety 16.2% (based on break-even sales before rounding) | Recorded as 16.2% as in the handout, with the calculation basis stated in the footer |
| 5·8·9·10·11 | Weekly topics in the course plan | Follows the topics of the actual handouts |

## Not yet available

- Week 7 (advanced cash flow statement) will be added once its handout is ready (the gray floor in the building).
- The link back to the headquarters tower from the 12-floor lab handout does not exist yet.

## Files

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. The copyright to the character names, settings, and illustrations belongs to Ahn Sangsun (individual) and may not be used without permission.

---

<a id="en"></a>

# Python and Accounting Data Analytics — AI Accounting Consulting Lab

![Python and Accounting Data Analytics — lab members around the model of P&A Partners headquarters tower](assets/series_key.jpg)

> Can you read financial statements and calculate a company's value with Python?

This series is a **lab commentary page for non-majors**, rebuilt from the course materials of the university course "Python and Accounting Data Analytics" (2026, Semester 2). The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead; in showdowns, interns Sia and Moa act as judges, and secret members X1, X2, X3 sit in the audience. All experiments can be run directly in the browser.

- **Go to the page:** https://adminmrobo.github.io/python-accounting-analytics/index.en.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Practice and assignment book:** [Cash flow statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement from the income statement and balance sheet using pandas, upload the CSV of a company created from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series is available in the original Korean and six translated languages.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: On first visiting the Korean page, if your browser language is a supported one, you are moved to that language's version. Opening a translated address opens it as-is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Start here](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — P&A Partners headquarters tower (3D)

The first screen of every page is the headquarters tower of **P&A Partners (Python & Accounting Partners)**, a fictional AI accounting consulting firm. Each week is one team, each team is one floor, and on every floor the client **Cafe Koi** is diagnosed with that week's tool.

- **Index (lobby):** Shows the whole building in 3D. Click a floor to open the team card; the floor directory on the right takes you straight up to it.
- **Week page:** The floor is lifted out of the building and becomes a floor plan. The rooms are the page's sections (front desk = 3-line summary, rooms ①②③ = sections, situation room = dashboard, showdown hall, cleanup desk, archive).

| floor | team | page |
|---|---|---|
| R | Rooftop garden | — |
| 12F | Cash flow statement automation lab | [Building a cash flow statement with pandas](pandas-cashflow-lab/) (lab handout) |
| 11F | Managerial accounting team | [11 Managerial accounting — from the limits of numbers to decisions](11_managerial_accounting.en.html) |
| 10F | Cash flow & financial ratio diagnosis room | [10 Cash flow statement and financial analysis](10_cashflow_ratios.en.html) |
| 9F | Turnover analysis team | [09 Reviewing financial statements — turnover and timing differences](09_turnover_review.en.html) |
| 8F | Balance sheet review team | [08 Balance sheet, revisited](08_balance_sheet_review.en.html) |
| 7F | Advanced cash flow team | Week 7 · in preparation |
| 6M | Midterm check lounge | [Midterm summary and quiz](06m_midterm_review.en.html) |
| 5F | Data analysis lab | [05 Python basics — four containers](05_python_basics.en.html) |
| 4F | Assets & tax team | [04 Assets and taxes](04_fixed_assets_tax.en.html) |
| 3F | Purchasing & Cost Diagnostics Team | [03 Purchases and expenses](03_payables_prepaid.en.html) |
| 2F | Sales & inventory diagnosis team | [02 Sales and inventory](02_revenue_inventory.en.html) |
| 1F | Basics diagnosis team | [01 Financial accounting basics and accounting information](01_accounting_basics.en.html) |
| L | Lobby · client reception room | [Index](index.en.html) |

The 3D view is drawn with three.js (jsDelivr CDN). If it fails to load, you can still navigate using the directory panel on the right.

## Contents (10 pages + index + 12-floor lab)

| page | Rooms ① ② ③ | Showdown (results) |
|---|---|---|
| 01 Accounting basics | Accounting equation · accrual basis · trial balance and financial statements | Is the bank balance the money you've earned? (Fruit Fly) |
| 02 Sales and inventory | Accounts receivable · allowance for doubtful accounts · cost of sales and inventory | Does the bigger sales figure win? (Fruit Fly) |
| 03 Purchases and expenses | Accounts payable and payment terms · prepaid expenses · fixed and variable costs | Pay the no-discount credit purchase right away? (AbaBot) |
| 04 Assets and taxes | Straight-line · declining balance · corporate tax and net income | Expense the oven cost all at once? (Fruit Fly) |
| 05 Python basics | list and dict · array and DataFrame · counting by groups and charts | Is it the mean or the median? (Fruit Fly) |
| 06M Midterm check | Part 1 summary · Part 2 problem set of 20 questions · Part 3 five work calculations | — |
| 08 Balance sheet review | Inventory valuation · capital expenditure · straight-line vs. declining balance comparison | Which inventory valuation method gives higher profit? (conditional) |
| 09 Turnover | Receivables turnover · inventory turnover · timing differences | Should you shorten the inventory turnover period? (AbaBot) |
| 10 Cash flow and financial ratios | Direct method · indirect method · eight financial ratios | Is a company with high net income healthy? (Fruit Fly) |
| 11 Managerial accounting | Limits of numbers (closing timing · DuPont) · contribution margin and break-even · operating leverage and automation investment | Will automation make it safer? (conditional) |

The showdown results are Fruit Fly wins 5 · AbaBot wins 2 · conditional 2.

## Structure of each week's page (for non-specialists)

3D headquarters tower → cover → hero → for first-time visitors (3 lines) → lab members → why this topic → rooms ①②③ → dashboard at a glance → showdown → summary → outro → knowledge index → ontology & bibliography package → footer.

In each room: one takeaway · why this method · a box where the assistant, who struggles with formulas, asks for help (school math unit → formula pieces → try it with numbers) · in everyday terms | in accounting terms · room conversation · experiment · worked solution and this room's limits · collapsed Python code · two check questions.

Each page is a single file and opens without external files (fonts from Google Fonts, 3D from the three.js CDN).

## Data and accuracy

- All figures for Cafe Koi and the sample company are **illustrative example values** and not real company data. This is for education only and is not accounting, tax, or investment advice.
- All numbers were recalculated; where they differ from the source, this is noted in the footer of each page under **"Where I wrote differently from the source"**.

| Week | Source | This series |
|---|---|---|
| 3 | Of the 3,000,000 won prepaid advertising, both "1,000,000 won expensed" and "3,000,000 won / 6 months" appear | Unified to 6-month even allocation (500,000 won per month) |
| 4 | Corporate tax of 1,760,000 won in the lab material (assuming pre-tax income of 8,000,000 won) | Pre-tax income of 3,800,000 won calculated from journal entries in the same material × 22% = 836,000 won |
| 8 | FIFO ending inventory 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO ending inventory 8,000 · cost of sales 10,500 · gross profit 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Average-cost unit price 88.75 (ending inventory 7,988, cost of sales 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Looking over seven years, straight-line and declining balance totals are similar" | Straight-line method 30,000,000 KRW; declining balance at 20% about 23,709,000 KRW |
| 9 | Prepaid expense example $2,060,000 / 52 × 4 = $160,000 | About $158,462 (about 160 thousand dollars) |
| 11 | Margin of safety 16.2% (based on break-even sales before rounding) | Recorded as 16.2% as in the handout, with the calculation basis stated in the footer |
| 5·8·9·10·11 | Weekly topics in the course plan | Follows the topics of the actual handouts |

## Not yet available

- Week 7 (advanced cash flow statement) will be added once its handout is ready (the gray floor in the building).
- The link back to the headquarters tower from the 12-floor lab handout does not exist yet.

## Files

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. The copyright to the character names, settings, and illustrations belongs to Ahn Sangsun (individual) and may not be used without permission.

---

<a id="zh"></a>

# Python and Accounting Data Analysis — AI Accounting Consulting Lab

![Python and Accounting Data Analysis — lab members around the P&A Partners headquarters tower model](assets/series_key.jpg)

> Can you read financial statements and compute a company's value with Python?

This series is a **research-lab guide for non-majors** rebuilt from the course material of the university class "Python and Accounting Data Analysis" (2026 Spring). The professor, assistant (Haru), fruit-fly researcher, and Abacus Bot lead the show; in the showdowns the interns Sia and Moa act as judges, and unreleased members X1, X2, X3 take the gallery seats. Every experiment can be run directly in your browser.

- **Open directly:** https://adminmrobo.github.io/python-accounting-analytics/index.zh.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Practice and assignment book:** [Cash Flow Statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement with pandas from the income statement and balance sheet, upload the CSV of a company built from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on first visiting the Korean page, if your browser language is a supported language, it moves to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即查看](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 首页 — P&A Partners 总部大楼（3D）

每个页面的首屏都是虚构的 AI 会计咨询公司 **P&A Partners（Python & Accounting Partners）** 的总部大楼。每个周次对应一个团队，每个团队对应一层，每层都用客户「Cafe Koi」作为该周的工具进行诊断。

- **目录（大厅）：** 以 3D 显示整栋大楼。点击某层会打开团队介绍卡片，也可以通过右侧的楼层指示牌直接上楼。
- **周次页面：** 该层会从楼中取出，变成楼层平面图。房间即该页面的分区（咨询台=三行摘要，房间①②③=分区，指挥室=仪表盘，对决厅，整理台，资料室）。

| 层 | 团队 | 页 |
|---|---|---|
| R | 屋顶花园 | — |
| 12F | 现金流量表自动化实训室 | [用pandas制作现金流量表](pandas-cashflow-lab/)（实习讲义） |
| 11F | 管理会计团队 | [11 管理会计 — 从数字的局限到决策](11_managerial_accounting.zh.html) |
| 10F | 现金流与财务比率诊断室 | [10 现金流量表与财务分析](10_cashflow_ratios.zh.html) |
| 9F | 周转率分析组 | [09 财务报表Review — 周转率与时点差异](09_turnover_review.zh.html) |
| 8F | 资产负债表复盘团队 | [08 资产负债表重温](08_balance_sheet_review.zh.html) |
| 7F | 现金流进阶团队 | 第 7 周 · 筹备中 |
| 6M | 期中复习休息室 | [期中总结与测验](06m_midterm_review.zh.html) |
| 5F | 数据分析室 | [05 Python基础 — 四种容器](05_python_basics.zh.html) |
| 4F | 资产·税务团队 | [04 资产与税务](04_fixed_assets_tax.zh.html) |
| 3F | 采购·费用诊断组 | [03 采购与费用](03_payables_prepaid.zh.html) |
| 2F | 销售·库存诊断团队 | [02 销售与存货](02_revenue_inventory.zh.html) |
| 1F | 基础诊断团队 | [01 财务会计基础概念与会计信息](01_accounting_basics.zh.html) |
| L | 大厅 · 客户接待室 | [目录](index.zh.html) |

3D 由 three.js（jsDelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能正常导航。

## 结构（10 页 + 目录 + 12 层实训）

| 页 | 房间 ① ② ③ | 对决（结果） |
|---|---|---|
| 01 会计基础 | 会计等式 · 权责发生制 · 试算表与财务报表 | 银行存款余额就是赚到的钱吗？（果蝇研究员） |
| 02 销售·库存 | 应收账款 · 坏账准备 · 销售成本与库存 | 销售额大的一方就赢了吗？（果蝇研究员） |
| 03 进货·费用 | 应付账款与付款条件 · 预付费用 · 固定成本与变动成本 | 无折扣的赊购，要马上付吗？（算盘宝） |
| 04 资产·税务 | 直线法 · 余额递减法 · 企业所得税与净利润 | 烤箱费一次性计入费用？（果蝇研究员） |
| 05 Python 基础 | list·dict · array·DataFrame · 分组计数与作图 | 该用平均数还是中位数？（果蝇研究员） |
| 06M 期中复习 | 第一部分摘要 · 第二部分 20 题练习 · 第三部分 5 道业务计算题 | — |
| 08 资产负债表复盘 | 存货计价 · 资本性支出 · 直线法与余额递减法比较 | 哪种存货计价方法利润最大？（有条件） |
| 09 周转率 | 应收账款周转率 · 存货周转率 · 时点差异 | 要缩短存货周转天数吗？（算盘宝） |
| 10 现金流·财务比率 | 直接法 · 间接法 · 八种财务比率 | 净利润高的公司就健康吗？（果蝇研究员） |
| 11 管理会计 | 数字的局限（结算时点·杜邦分析）· 贡献边际与盈亏平衡 · 经营杠杆与自动化投资 | 自动化就一定更安全吗？（有条件） |

对决结果为：果蝇研究员胜 5 · 算盘宝胜 2 · 有条件 2。

## 各周页面的结构（面向非专业读者）

3D 总部大楼 → 封面 → 首屏 → 致初次来访者（三行）→ 研究室成员 → 为何选这个主题 → 房间①②③ → 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个房间包含：带走的一点 · 为何用这个方法 · 为不擅长公式的助手代问的框（学校数学单元 → 式子拆解 → 用数字试算）· 用日常来比喻 | 会计上的含义 · 房间对话 · 实验 · 解答与本房间的局限 · 折叠的 Python 代码 · 两道随堂测验。

每个页面都是单一文件，无需外部文件即可打开（字体来自 Google Fonts，3D 来自 three.js CDN）。

## 数据与准确性

- Cafe Koi 与示例公司的数字均为**仅供说明的示例值**，并非真实企业数据。本内容仅供教育用途，不构成会计、税务或投资建议。
- 所有数字均已重新计算。与原始数据不同之处，已记录在各页页脚的「与原始数据不同之处」中。

| 周次 | 原始数据 | 本系列 |
|---|---|---|
| 3 | 广告费预付 300 万韩元中，同时出现「100 万韩元计入费用」和「300 万韩元 / 6 个月」两种写法 | 统一为 6 个月平均摊销（每月 50 万韩元） |
| 4 | 实训资料（workshop-koi-4q.csv）中的企业所得税 176 万韩元（假设税前利润 800 万韩元） | 按同一资料分录计算的税前利润 380 万韩元 × 22% = 83.6 万韩元 |
| 8 | 先进先出法期末存货 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 后进先出法期末存货 8,000 · 销售成本 10,500 · 毛利 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 加权平均法单价 88.75（期末存货 7,988，销售成本 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「看到第 7 年，直线法与余额递减法合计大致相同」 | 直线法 3,000 万韩元，余额递减法（20%）约 2,370.9 万韩元 |
| 9 | 预付费用示例 $2,060,000 / 52 × 4 = $160,000 | 约 $158,462（约 16 万美元） |
| 11 | 安全边际率 16.2%（以未取整的盈亏平衡销售额为基础） | 与教案一致写作 16.2%，并在页脚说明计算依据 |
| 5·8·9·10·11 | 课程大纲中的周次主题 | 以实际教案的主题为准 |

## 尚未完成的部分

- 第 7 周（现金流量表进阶）待教案准备好后补充（大楼中的灰色层）。
- 12 层实训讲义中尚无返回总部大楼的链接。

## 文件

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

撰文 · 安相善（www.ahnboat.xyz）· M-Robo 公司 CEO。角色名称、设定与插图的版权归安相善（个人）所有，未经许可不得使用。

---

<a id="ja"></a>

# Pythonと会計データ分析 — AI会計コンサルティング研究室

![Pythonと会計データ分析 — P&Aパートナーズ本社タワーの模型を囲む研究室の仲間たち](assets/series_key.jpg)

> 財務諸表を読み、Pythonで企業の価値を計算できるだろうか？

大学講義「Pythonと会計データ分析」（2026年度後期）の教材を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、非公開の仲間X1・X2・X3が傍聴席を担当します。すべての実験をブラウザで直接動かして確かめられます。

- **すぐ見る:** https://adminmrobo.github.io/python-accounting-analytics/index.ja.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **実習・課題の本:** [pandasで作るキャッシュフロー計算書](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 損益計算書・貸借対照表から間接法のキャッシュフロー計算書をpandasで作り、学籍番号で作った会社のCSVをColabに上げてキャッシュフロー計算書・グラフ・財務比率を作り、生成AIで分析レポートまで（36話、課題案内を含む）。フォルダ`pandas-cashflow-lab/`、生成機`pandas-cashflow-lab/generator.html`

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開く。
- 言語版のファイルは`名前.言語コード.html`の形式。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — P&A パートナーズ本社タワー（3D）

どのページの最初の画面も、架空の AI 会計コンサルティング会社 **P&A パートナーズ（Python & Accounting Partners）** の本社タワーです。週ごとに一つのチーム、チームごとに一つの階があり、各階では顧客企業「カフェ・コイ」をその週のツールで診断します。

- **目次（ロビー）：** 建物全体を3Dで見せます。階を押すとチームの案内カードが開き、右の階別案内板からそのまま上がれます。
- **週のページ：** その階が建物の外に取り出され、階の平面図になります。部屋がそのページのスペースです（案内デスク＝3行要約、部屋①②③＝スペース、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。

| 階 | チーム | ページ |
|---|---|---|
| R | 屋上庭園 | — |
| 12F | キャッシュフロー表自動化実習室 | [pandas で作るキャッシュフロー表](pandas-cashflow-lab/)（実習講義案） |
| 11F | 管理会計チーム | [11 管理会計 — 数字の限界から意思決定まで](11_managerial_accounting.ja.html) |
| 10F | キャッシュフロー・財務比率診断室 | [10 キャッシュフロー表と財務分析](10_cashflow_ratios.ja.html) |
| 9F | 回転率分析チーム | [09 財務諸表レビュー — 回転率と時点の違い](09_turnover_review.ja.html) |
| 8F | 貸借対照表レビューチーム | [08 貸借対照表を見直す](08_balance_sheet_review.ja.html) |
| 7F | キャッシュフロー応用チーム | 7週目 · 準備中 |
| 6M | 中間点検ラウンジ | [中間まとめと小テスト](06m_midterm_review.ja.html) |
| 5F | データ分析室 | [05 Python の基礎 — 四つの器](05_python_basics.ja.html) |
| 4F | 資産・税務チーム | [04 資産と税金](04_fixed_assets_tax.ja.html) |
| 3F | 仕入・費用診断チーム | [03 仕入と費用](03_payables_prepaid.ja.html) |
| 2F | 売上・在庫診断チーム | [02 売上と在庫](02_revenue_inventory.ja.html) |
| 1F | 基礎診断チーム | [01 財務会計の基礎概念と会計情報](01_accounting_basics.ja.html) |
| L | ロビー · 顧客応接室 | [目次](index.ja.html) |

3D は three.js（jsdelivr CDN）で描画します。読み込めなくても右の案内板だけで移動できます。

## 構成（10ページ＋目次＋12階の実習）

| ページ | スペース ① ② ③ | 対決（結果） |
|---|---|---|
| 01 会計の基礎 | 会計等式・発生主義・試算表と財務諸表 | 預金残高がそのまま儲けだろうか？（ショウジョウバエ） |
| 02 売上・在庫 | 売掛金・貸倒引当金・売上原価と在庫 | 売上が大きい方が勝ちだろうか？（ショウジョウバエ） |
| 03 仕入・費用 | 買掛金と支払条件・前払費用・固定費と変動費 | 割引のない掛け買い、すぐ払うべき？（アバボット） |
| 04 資産・税金 | 定額法・定率法・法人税と純利益 | オーブン代を一度に費用へ？（ショウジョウバエ） |
| 05 Python の基礎 | list・dict・array・DataFrame・数えて描く | 平均か中央値か？（ショウジョウバエ） |
| 06M 中間点検 | 第1部まとめ・第2部 小テスト20問・第3部 業務計算5問 | — |
| 08 貸借対照表レビュー | 在庫の評価・資本的支出・定額と定率の比較 | 利益が大きくなる在庫評価法は？（条件付き） |
| 09 回転率 | 売掛金回転率・在庫回転率・時点の違い | 在庫回転期間を短くすべき？（アバボット） |
| 10 キャッシュフロー・財務比率 | 直接法・間接法・財務比率8つ | 純利益が大きい会社は健全だろうか？（ショウジョウバエ） |
| 11 管理会計 | 数字の限界（決算時点・DuPont）・貢献利益と損益分岐点・営業レバレッジと自動化投資 | 自動化すればより安全になるか？（条件付き） |

対決の結果はショウジョウバエの勝ち 5・アバボットの勝ち 2・条件付き 2 です。

## 各週ページの構造（非専門家向け）

3D本社タワー → 表紙 → ヒーロー → はじめての方へ（3行） → 研究室の仲間 → なぜこのテーマか → スペース ①②③ → ひと目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

スペースごとに：持ち帰る一つのこと・なぜこの方法か・数式が苦手な助手が代わりに聞く箱（学校の数学の単元 → 式のパーツ → 数字で試す）・身近にたとえると | 会計では · スペースの対話 · 実験 · 解き方とこのスペースの限界 · 折りたたんだ Python コード · 確認クイズ2問。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントは Google Fonts、3D は three.js CDN）。

## データと正確さ

- カフェ・コイと例の会社の数字はすべて **説明用の例示値** で、実際の企業データではありません。教育用であり、会計・税務・投資の助言ではありません。
- 数字はすべて計算し直し、元資料と違う箇所は各ページのフッターの **「元資料と違えて書いた箇所」** に記しました。

| 週 | 元資料 | このシリーズ |
|---|---|---|
| 3 | 広告費の前払い300万ウォンのうち「100万ウォンを費用化」と「300万ウォン / 6か月」が併記されている | 6か月均等（月50万ウォン）に統一 |
| 4 | 実習資料（workshop-koi-4q.csv）の法人税176万ウォン（税引前利益800万ウォンと仮定） | 同資料の仕訳から計算した税引前利益380万ウォン × 22% = 83.6万ウォン |
| 8 | 先入先出法の期末在庫 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 後入先出法の期末在庫 8,000・売上原価 10,500・売上総利益 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 平均法の単価 88.75（期末在庫 7,988、売上原価 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「7年目まで見れば定額法と定率法の合計は似る」 | 定額法 3,000万ウォン、定率法 20% 約 2,370.9万ウォン |
| 9 | 前払費用の例 $2,060,000 / 52 × 4 = $160,000 | 約 $158,462（約16万ドル） |
| 11 | 安全余裕率 16.2%（四捨五入前の損益分岐売上高基準） | 教案どおり 16.2% と書き、フッターに計算基準を明記 |
| 5·8·9·10·11 | 講義計画書の週のテーマ | 実際の教案のテーマに従う |

## まだないもの

- 7週目（キャッシュフロー表応用）は、教案が用意でき次第追加します（建物のグレーの階）。
- 12階の実習講義案から本社タワーへ戻るリンクはまだありません。

## ファイル

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## もう一度ビルドする

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

執筆 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表。キャラクター名・設定・絵の著作権は安相善（個人）にあり、許可なく使用できません。

---

<a id="uz"></a>

# Python va buxgalteriya ma'lumotlarini tahlil qilish — AI buxgalteriya maslahat laboratoriyasi

![Python va buxgalteriya ma'lumotlarini tahlil qilish — P&A Partners bosh ofisi modelini o'rab turgan laboratoriya xodimlari](assets/series_key.jpg)

> Moliyaviy hisobotni o'qib, Python bilan kompaniya qiymatini hisoblash mumkinmi?

Universitet kursi "Python va buxgalteriya ma'lumotlarini tahlil qilish" (2026-yil, 2-semestr) darsligini **bakalavr bo'lmagan o'quvchilar uchun laboratoriya sharhi** ko'rinishida qayta yaratilgan seriyasi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · Hisob-kitob robot boshqaradi; bellashuvda stajyor Sia va Moa hakam, ko'rinmas a'zolar X1·X2·X3 tomoshabin. Barcha tajribalarni brauzerda o'zingiz boshqarib ko'rishingiz mumkin.

- **Bevosita ochish:** https://adminmrobo.github.io/python-accounting-analytics/index.uz.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Amaliy va topshiriq kitobi:** [Pandas bilan pul oqimi hisoboti](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — foyda va zarar hisoboti hamda balans varaqasidan bevosita usul bo'yicha pul oqimi hisobotini pandas bilan tuzish, talaba raqami bilan yaratilgan kompaniya CSVsini Colab ga yuklab pul oqimi hisoboti, grafiklar va moliyaviy koeffitsiyentlarni olish, so'ng sun'iy intellekt bilan tahliliy hisobotgacha (36 bob, topshiriq ko'rsatmasi bilan). Papka `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Til

Bu seriya koreys tilidagi asl nusxasi va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita ochish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita ko‘rish](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Birinchi ekran — P&A Partners bosh minorasi (3D)

Har bir sahifaning birinchi ekrani xayoliy AI buxgalteriya maslahat kompaniyasi **P&A Partners (Python & Accounting Partners)** bosh minorasidir. Har bir hafta bir jamoa, har bir jamoa bir qavat, va har bir qavatda mijoz «Cafe Koi» shu haftaning vositasi bilan tashxis qilinadi.

- **Mundarija (lobbi):** butun bino 3D ko‘rinishda. Qavatni bossangiz jamoa kartasi ochiladi, o‘ngdagi qavat ko‘rsatkichi orqali to‘g‘ridan-to‘g‘ri yuqoriga chiqish mumkin.
- **Hafta sahifasi:** o‘sha qavat binodan tashqariga olinib qavat rejasiga aylanadi. Xonalar sahifaning bo‘limlari bo‘ladi (ma’lumot xonasi=3 qatorli xulosa, ①②③ xonalar=bo‘limlar, boshqaruv xonasi=dashbord, bellashuv zali, yig‘ishtirish stoli, arxiv).

| qavat | jamoa | sahifa |
|---|---|---|
| R | Tom bog‘i | — |
| 12F | Pul oqimi hisobotini avtomatlashtirish laboratoriyasi | [pandas bilan pul oqimi hisoboti](pandas-cashflow-lab/) (amaliy ma’ruza rejasi) |
| 11F | Boshqaruv hisobi jamoasi | [11 Boshqaruv hisobi — raqamlar chegarasidan qarorgacha](11_managerial_accounting.uz.html) |
| 10F | Pul oqimi va moliyaviy koeffitsiyentlar tashxis xonasi | [10 Pul oqimi hisoboti va moliyaviy tahlil](10_cashflow_ratios.uz.html) |
| 9F | Aylanma tahlil jamoasi | [09 Moliyaviy hisobotlar sharhi — aylanma va vaqt farqi](09_turnover_review.uz.html) |
| 8F | Balans hisobotini ko'rib chiqish guruhi | [08 Moliyaviy holat hisobotini qayta ko‘rish](08_balance_sheet_review.uz.html) |
| 7F | Pul oqimi chuqur jamoasi | 7-hafta · tayyorlanmoqda |
| 6M | O'rta nazorat lounge | [Oraliq xulosa va test](06m_midterm_review.uz.html) |
| 5F | Ma'lumot tahlili xonasi | [05 Python asoslari — to‘rt idish](05_python_basics.uz.html) |
| 4F | Aktivlar va soliq jamoasi | [04 Aktivlar va soliq](04_fixed_assets_tax.uz.html) |
| 3F | Xarid va xarajat tashxisi jamoasi | [03 Xaridlar va xarajatlar](03_payables_prepaid.uz.html) |
| 2F | Savdo va zaxira tashxisi jamoasi | [02 Savdo va zaxira](02_revenue_inventory.uz.html) |
| 1F | Asosiy tashxis jamoasi | [01 Moliyaviy hisobotning asosiy tushunchalari va buxgalteriya ma’lumoti](01_accounting_basics.uz.html) |
| L | Lobbi · mijoz qabulxonasi | [Mundarija](index.uz.html) |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa, o‘ngdagi ko‘rsatkich orqali bemalol o‘tish mumkin.

## Tuzilishi (10 sahifa + mundarija + 12-qavat amaliyoti)

| sahifa | bo‘lim ① ② ③ | Bellashuv (natija) |
|---|---|---|
| 01 Buxgalteriya asoslari | Hisob tenglamasi · hisoblash printsipi · sinov balansi va moliyaviy hisobotlar | Bank qoldig‘i daromadmi? (pashsha) |
| 02 Savdo · zaxira | Debitorlik qarzi · shubhali qarz zaxirasi · sotilgan tovar tannarxi va zaxira | Savdo katta bo‘lgan g‘olibmi? (pashsha) |
| 03 Xarid · xarajat | Kreditorlik qarzi va to‘lov shartlari · oldindan to‘langan xarajat · doimiy va o‘zgaruvchan xarajat | Chegirmasiz nasiya — darhol to‘laymi? (AbaBot) |
| 04 Aktivlar · soliq | Chiziqli usul · kamayuvchi qoldiq usuli · foyda solig‘i va sof foyda | Pech narxini bir martada xarajatga yozish? (pashsha) |
| 05 Python asoslari | list·dict · array·DataFrame · sanash va grafik | O‘rtacha yoki mediana? (pashsha) |
| 06M Oraliq tekshiruv | 1-qism xulosa · 2-qism 20 savollik test · 3-qism 5 ta amaliy hisob | — |
| 08 Moliyaviy holat hisoboti sharhi | Zaxirani baholash · kapital xarajat · chiziqli va kamayuvchi qoldiq taqqoslash | Foyda ko‘p ko‘rinadigan zaxira baholash usuli? (shartli) |
| 09 Aylanma | Debitorlik qarzi aylanmasi · zaxira aylanmasi · vaqt farqi | Zaxira aylanish muddatini qisqartiramizmi? (AbaBot) |
| 10 Pul oqimi · moliyaviy koeffitsiyentlar | To‘g‘ri usul · bilvosita usul · moliyaviy koeffitsiyentlar sakkizta | Sof foydasi katta kompaniya sog‘lommi? (pashsha) |
| 11 Boshqaruv hisobi | Raqamlar chegarasi (hisobot sanasi · DuPont) · hissa foydasi va zararsizlik nuqtasi · operatsion leverage va avtomatlashtirish investitsiyasi | Avtomatlashtirish xavfsizroqmi? (shartli) |

Bellashuv natijasi: pashsha g‘olib 5 · AbaBot g‘olib 2 · shartli 2.

## Har bir hafta sahifasining tuzilishi (noqisoblar uchun)

3D bosh minora → muqova → kirish → «Birinchi kelganlarga» (3 qator) → laboratoriya a’zolari → nega bu mavzu → bo‘lim ①②③ → bir qarashda dashbord → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

Har bir bo‘limda: bitta olib ketadigan narsa · nega bu usul · formulalardan qo‘rqadigan yordamchi o‘rniga so‘raydigan quti (maktab matematikasi mavzusi → formula bo‘lagi → raqamlar bilan sinab ko‘rish) · kundalik hayotda | buxgalteriyada · bo‘lim suhbati · tajriba · yechim va bu bo‘limning chegarasi · yig‘ilgan Python kodi · tekshiruv testi 2 savol.

Har bir sahifa bitta fayl va tashqi fayllarsiz ochiladi (shriftlar Google Fonts, 3D three.js CDN).

## Ma’lumotlar va aniqlik

- Cafe Koi va namunaviy kompaniya raqamlari barchasi **tushuntirish uchun misol qiymatlar** bo‘lib, haqiqiy korxona ma’lumotlari emas. Bu o‘quv material bo‘lib, buxgalteriya, soliq yoki investitsiya bo‘yicha maslahat emas.
- Barcha raqamlar qayta hisoblangan; asl manbadan farq qilgan joylar har bir sahifa pastidagi **«asl manbadan farqli qilib yozilgan joylar»** bo‘limida yozilgan.

| Hafta | Asl manba | Bu seriya |
|---|---|---|
| 3 | Reklama uchun oldindan to‘langan 3 000 000 so‘mdan «1 000 000 so‘mi xarajatga» va «3 000 000 / 6 oy» birga keladi | 6 oy teng bo‘linadi (oyiga 500 000 so‘m) |
| 4 | Amaliy material (workshop-koi-4q.csv)dagi foyda solig‘i 1 760 000 so‘m (soliqdan oldingi foyda 8 000 000 deb faraz qilingan) | Shu materialdagi yozuvlar bo‘yicha hisoblangan soliqdan oldingi foyda 3 800 000 × 22% = 836 000 so‘m |
| 8 | FIFO oxirgi zaxira 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO oxirgi zaxira 8 000 · sotilgan tovar tannarxi 10 500 · yalpi foyda 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | O‘rtacha usul birlik narxi 88.75 (oxirgi zaxira 7 988, sotilgan tovar tannarxi 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «7-yilgacha qarasak chiziqli va kamayuvchi qoldiq yig‘indisi bir xil» | Toʻgʻri chiziqli usul 30 million von, kamayuvchi qoldiq usuli 20% taxminan 23,709,000 von |
| 9 | Oldindan to‘langan xarajat misoli $2,060,000 / 52 × 4 = $160,000 | Taxminan $158,462 (taxminan 160 ming dollar) |
| 11 | Xavfsizlik chegarasi 16.2% (yaxlitlashdan oldingi zararsizlik savdosi bo‘yicha) | Darslikdagi kabi 16.2% yoziladi va pastki qismda hisoblash asosi ko‘rsatiladi |
| 5·8·9·10·11 | Ma’ruza rejasidagi hafta mavzusi | Haqiqiy darslik mavzusiga amal qilinadi |

## Hali yo‘q

- 7-hafta (pul oqimi hisoboti chuqur) darslik tayyor bo‘lganda qo‘shiladi (binoning kulrang qavati).
- 12-qavat amaliy ma’ruza rejasidan bosh minoraga qaytish havolasi hali yo‘q.

## Fayllar

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari. Qahramonlar nomi, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Анализ бухгалтерских данных на Python — исследовательская лаборатория бухгалтерского консалтинга на ИИ

![Анализ бухгалтерских данных на Python — сотрудники лаборатории у макета штаб-квартиры P&A Partners](assets/series_key.jpg)

> Можно ли читать финансовую отчётность и вычислять показатели компании на Python?

Это серия, переработанная из учебного пособия университетского курса «Анализ бухгалтерских данных на Python» (2026, осенний семестр) в **пояснительные страницы лаборатории для читателей без специальной подготовки**. Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; в поединках судят стажёры Сия и Моа, а наблюдают закрытые персонажи X1, X2 и X3. Все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/python-accounting-analytics/index.ru.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Практикум и задания:** [Отчёт о движении денежных средств в pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — косвенный метод по отчёту о прибылях и убытках и балансу в pandas; CSV компании с вашим номером студента загружается в Colab, создаются отчёт о движении денежных средств, графики и коэффициенты, затем аналитический отчёт с помощью генеративного ИИ (36 глав, включено задание). Папка `pandas-cashflow-lab/`, генератор `pandas-cashflow-lab/generator.html`

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Адрес переводной версии открывается напрямую.
- Чтобы открыть сразу на нужном языке, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть сразу](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Первый экран — 3D-башня головного офиса P&A Partners

Первый экран каждой страницы — головной офис вымышленной консалтинговой компании по ИИ-учёту **P&A Partners (Python & Accounting Partners)**. Каждая неделя — это одна команда, каждая команда — один этаж, а на каждом этаже клиентская компания «Кафе Коё» разбирается инструментами этой недели.

- **Оглавление (лобби):** здесь показано всё здание в 3D. Нажмите на этаж, чтобы открыть карточку команды; справа есть указатель этажей для быстрого перехода.
- **Страница недели:** этаж «вынимается» из здания и становится планом этажа. Комнаты — это разделы страницы (стойка с кратким резюме, комнаты ①②③ = разделы, пункт управления = дашборд, зал поединков, стол итогов, архив).

| этаж | команда | страница |
|---|---|---|
| R | Крыша-сад | — |
| 12F | Практикум по автоматизации отчёта о движении денежных средств | [Отчёт о движении денежных средств на pandas](pandas-cashflow-lab/) (конспект занятия) |
| 11F | Отдел управленческого учёта | [11 Управленческий учёт — от границ цифр до решений](11_managerial_accounting.ru.html) |
| 10F | Лаборатория денежных потоков и финансовых коэффициентов | [10 Отчёт о движении денежных средств и финансовый анализ](10_cashflow_ratios.ru.html) |
| 9F | Команда анализа оборачиваемости | [09 Обзор отчётности — оборачиваемость и разрыв во времени](09_turnover_review.ru.html) |
| 8F | Команда обзора баланса | [08 Баланс заново](08_balance_sheet_review.ru.html) |
| 7F | Команда углублённых денежных потоков | Неделя 7 · в разработке |
| 6M | Лаунж промежуточной проверки | [Промежуточное резюме и тест](06m_midterm_review.ru.html) |
| 5F | Аналитическая лаборатория | [05 Основы Python — четыре контейнера](05_python_basics.ru.html) |
| 4F | Команда активов и налогов | [04 Активы и налоги](04_fixed_assets_tax.ru.html) |
| 3F | Команда закупок и расходов | [03 Закупки и расходы](03_payables_prepaid.ru.html) |
| 2F | Отдел диагностики выручки и запасов | [02 Продажи и запасы](02_revenue_inventory.ru.html) |
| 1F | Команда базового анализа | [01 Основы финансового учёта и учётная информация](01_accounting_basics.ru.html) |
| L | Лобби · приёмная для клиентов | [Оглавление](index.ru.html) |

3D строится на three.js (CDN jsDelivr). Если библиотека не загрузилась, можно переходить по указателю справа.

## Состав (10 страниц + оглавление + практикум на 12 этаже)

| страница | Комнаты ① ② ③ | Поединок (результаты) |
|---|---|---|
| 01 Основы учёта | Балансовое уравнение · начисление · оборотная ведомость и отчётность | Баланс на счёте — это и есть заработанные деньги? (дрозофила) |
| 02 Продажи и запасы | Дебиторка · резерв по сомнительным долгам · себестоимость и запасы | Побеждает тот, у кого выручка больше? (дрозофила) |
| 03 Закупки и расходы | Кредиторка и условия оплаты · предоплаченные расходы · постоянные и переменные затраты | Беспроцентная отсрочка — сразу платить? (АбаБот) |
| 04 Активы и налоги | Линейный метод · метод уменьшаемого остатка · налог на прибыль и чистая прибыль | Печь целиком в расходы сразу? (дрозофила) |
| 05 Основы Python | list·dict · array·DataFrame · подсчёт по группам и графики | Среднее или медиана? (дрозофила) |
| 06M Промежуточная проверка | Часть 1 — резюме · часть 2 — набор из 20 задач · часть 3 — 5 расчётных задач по работе | — |
| 08 Обзор баланса | Оценка запасов · капитальные затраты · сравнение линейного и ускоренного методов | Какой метод оценки запасов завышает прибыль? (условно) |
| 09 Оборачиваемость | Оборачиваемость дебиторки · оборачиваемость запасов · разрыв во времени | Сократить срок оборота запасов? (АбаБот) |
| 10 Денежные потоки и финансовые коэффициенты | Прямой и косвенный методы · восемь финансовых коэффициентов | Компания с большой чистой прибылью здорова? (дрозофила) |
| 11 Управленческий учёт | Границы цифр (момент закрытия · DuPont) · маржинальный доход и точка безубыточности · операционный рычаг и инвестиции в автоматизацию | Автоматизация сделает всё безопаснее? (условно) |

Итог поединков: дрозофила побеждает 5 раз · АбаБот — 2 · условно — 2.

## Структура страницы каждой недели (для непрофессионалов)

3D-башня головного офиса → обложка → герой → для тех, кто впервые (3 строки) → команда лаборатории → почему эта тема → комнаты ①②③ → дашборд → поединок → итоги → финал → указатель знаний → пакет онтологии и библиографии → подвал.

В каждой комнате: одна вещь, которую стоит унести с собой · почему выбран этот метод · блок для ассистента, который боится формул (школьная тема → части формулы → попробуем на цифрах) · В быту | В учёте · диалог комнаты · эксперимент · разбор и границы этой комнаты · свёрнутый код Python · 2 контрольных вопроса.

Каждая страница — один файл, открывается без внешних файлов (шрифты — Google Fonts, 3D — CDN three.js).

## Данные и точность

- Все цифры «Кафе Коё» и примеров компаний — **примерные значения для иллюстрации**, а не реальные данные компаний. Материалы образовательные и не являются консультацией по учёту, налогам или инвестициям.
- Все цифры пересчитаны заново; места, где они отличаются от исходных данных, перечислены в разделе **«Где цифры отличаются от исходных»** внизу каждой страницы.

| Неделя | Исходные данные | Этот курс |
|---|---|---|
| 3 | Из предоплаты за рекламу в 3 млн вон одновременно встречаются варианты «списать 1 млн вон на расходы» и «3 млн вон на 6 месяцев» | Единообразно: равномерно за 6 месяцев (по 500 000 вон в месяц) |
| 4 | Налог на прибыль 1 760 000 вон в учебном файле (workshop-koi-4q.csv, предполагаемая прибыль до налогов 8 000 000 вон) | Прибыль до налогов 3 800 000 вон по проводкам того же файла × 22% = 836 000 вон |
| 8 | Конечный запас по FIFO: 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Конечный запас по LIFO: 8 000 · себестоимость 10 500 · валовая прибыль 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Средневзвешенная цена 88,75 (конечный запас 7 988, себестоимость 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «До 7-го года линейный и ускоренный методы в сумме дают примерно одинаковый результат» | Линейный метод: 30 000 000 ₽, метод уменьшаемого остатка 20%: около 23 709 000 ₽ |
| 9 | Пример предоплаченных расходов: $2 060 000 / 52 × 4 = $160 000 | Около $158 462 (примерно 160 тысяч долларов) |
| 11 | Запас безопасности 16,2 % (по точке безубыточности до округления) | Как в конспекте — 16,2 %, с пояснением расчётной базы внизу |
| 5·8·9·10·11 | Темы недель из программы курса | Берутся темы из фактических конспектов |

## Что ещё не готово

- Неделя 7 (углублённый отчёт о денежных потоках) будет добавлена, когда будет готов конспект (серый этаж в здании).
- Ссылки из практикума на 12 этаже обратно в головной офис пока нет.

## Файлы

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Текст · Ан Санпсон (www.ahnboat.xyz) · генеральный директор M-Robo. Авторские права на имена персонажей, сеттинг и иллюстрации принадлежат Ан Санпсону (как физическому лицу); использование без разрешения не допускается.

---

<a id="vi"></a>

# Phân tích dữ liệu kế toán bằng Python — Phòng nghiên cứu tư vấn kế toán AI

![Phân tích dữ liệu kế toán bằng Python — Các thành viên phòng nghiên cứu quanh mô hình tòa nhà trụ sở P&A Partners](assets/series_key.jpg)

> Đọc báo cáo tài chính và tính các chỉ số doanh nghiệp bằng Python có được không?

Đây là loạt bài viết tạo lại giáo trình "Phân tích dữ liệu kế toán bằng Python" (học kỳ 2 năm 2026) thành **trang giải thích của phòng nghiên cứu dành cho người không chuyên**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu ruồi giấm · AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài, còn các thành viên bí mật X1·X2·X3 ngồi khán đài. Mọi thí nghiệm đều có thể thao tác trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/python-accounting-analytics/index.vi.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Sách thực hành và bài tập:** [Báo cáo lưu chuyển tiền tệ bằng pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — lập báo cáo lưu chuyển tiền tệ theo phương pháp gián tiếp từ báo cáo kết quả kinh doanh và bảng cân đối kế toán bằng pandas, tải CSV công ty theo mã số sinh viên lên Colab để tạo báo cáo lưu chuyển tiền tệ, biểu đồ và chỉ số tài chính, rồi hoàn thiện báo cáo phân tích bằng AI tạo sinh (36 chương, có hướng dẫn bài tập). Thư mục `pandas-cashflow-lab/`, máy tạo `pandas-cashflow-lab/generator.html`

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — Tòa nhà trụ sở P&A Partners (3D)

Màn hình đầu tiên của mọi trang là tòa nhà trụ sở của công ty tư vấn kế toán AI giả định **P&A Partners (Python & Accounting Partners)**. Mỗi tuần là một đội, mỗi đội là một tầng, và mỗi tầng chẩn đoán khách hàng "Café Koi" bằng công cụ của tuần đó.

- **Mục lục (sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn vào một tầng để mở thẻ giới thiệu nhóm; bảng chỉ dẫn từng tầng bên phải giúp bạn lên tầng đó ngay.
- **Trang tuần:** Tầng đó được tách ra khỏi tòa nhà và trở thành mặt bằng tầng. Mỗi phòng là một mục của trang đó (bàn tiếp tân = tóm tắt 3 dòng, phòng ①②③ = các mục, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, phòng tài liệu).

| tầng | nhóm | trang |
|---|---|---|
| R | Vườn trên mái | — |
| 12F | Phòng thực hành lập báo cáo lưu chuyển tiền tệ tự động | [Báo cáo lưu chuyển tiền tệ bằng pandas](pandas-cashflow-lab/) (giáo án thực hành) |
| 11F | Phòng kế toán quản trị | [11 Kế toán quản trị — Từ giới hạn của con số đến quyết định](11_managerial_accounting.vi.html) |
| 10F | Phòng chẩn đoán lưu chuyển tiền tệ và tỷ số tài chính | [10 Báo cáo lưu chuyển tiền tệ và phân tích tài chính](10_cashflow_ratios.vi.html) |
| 9F | Tổ phân tích vòng quay | [09 Ôn lại báo cáo tài chính — Vòng quay và chênh lệch thời điểm](09_turnover_review.vi.html) |
| 8F | Nhóm xem lại bảng cân đối kế toán | [08 Xem lại bảng cân đối kế toán](08_balance_sheet_review.vi.html) |
| 7F | Nhóm dòng tiền nâng cao | Tuần 7 · Đang chuẩn bị |
| 6M | Phòng ôn giữa kỳ | [Tóm tắt ôn tập giữa kỳ và câu đố](06m_midterm_review.vi.html) |
| 5F | Phòng phân tích dữ liệu | [05 Cơ bản Python — Bốn cái thùng](05_python_basics.vi.html) |
| 4F | Nhóm tài sản·thuế | [04 Tài sản và thuế](04_fixed_assets_tax.vi.html) |
| 3F | Đội chẩn đoán mua·chi phí | [03 Mua hàng và chi phí](03_payables_prepaid.vi.html) |
| 2F | Đội Doanh thu · Hàng tồn | [02 Doanh thu và tồn kho](02_revenue_inventory.vi.html) |
| 1F | Đội chẩn đoán cơ bản | [01 Khái niệm cơ bản của kế toán tài chính và thông tin kế toán](01_accounting_basics.vi.html) |
| L | Sảnh · phòng tiếp khách | [Mục lục](index.vi.html) |

Hình 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải.

## Cấu trúc (10 trang + mục lục + thực hành 12 tầng)

| trang | Mục ① ② ③ | Đối đầu (kết quả) |
|---|---|---|
| 01 Cơ bản kế toán | Phương trình kế toán · cơ sở dồn tích · bảng cân đối thử và báo cáo tài chính | Số dư tài khoản có phải là lợi nhuận? (Ruồi giấm) |
| 02 Doanh thu · tồn kho | Phải thu khách hàng · dự phòng nợ xấu · giá vốn hàng bán và tồn kho | Doanh thu lớn là thắng? (Ruồi giấm) |
| 03 Mua hàng · chi phí | Phải trả người bán và điều kiện thanh toán · chi phí trả trước · chi phí cố định và biến đổi | Mua chịu không chiết khấu, trả ngay? (AbaBot) |
| 04 Tài sản · thuế | Khấu hao đường thẳng · số dư giảm dần · thuế thu nhập doanh nghiệp và lợi nhuận ròng | Tính luôn tiền lò nướng thành chi phí một lần? (Ruồi giấm) |
| 05 Cơ bản Python | list·dict · array·DataFrame · đếm nhóm và vẽ đồ thị | Trung bình hay trung vị? (Ruồi giấm) |
| 06M Kiểm tra giữa kỳ | Phần 1 tóm tắt · Phần 2 bộ đề 20 câu · Phần 3 5 bài tính nghiệp vụ | — |
| 08 Xem lại bảng cân đối kế toán | Đánh giá hàng tồn kho · chi phí vốn hóa · so sánh khấu hao đường thẳng và số dư giảm dần | Phương pháp đánh giá tồn kho làm lợi nhuận lớn hơn? (có điều kiện) |
| 09 Vòng quay | Vòng quay phải thu · vòng quay hàng tồn kho · chênh lệch thời điểm | Rút ngắn số ngày quay vòng tồn kho? (AbaBot) |
| 10 Dòng tiền · tỷ số tài chính | Phương pháp trực tiếp · gián tiếp · tám tỷ số tài chính | Công ty lãi ròng lớn thì khỏe mạnh? (Ruồi giấm) |
| 11 Kế toán quản trị | Giới hạn của con số (thời điểm chốt sổ · DuPont) · lợi nhuận đóng góp và điểm hòa vốn · đòn bẩy kinh doanh và đầu tư tự động hóa | Tự động hóa có an toàn hơn không? (có điều kiện) |

Kết quả đối đầu: Ruồi giấm thắng 5 · AbaBot thắng 2 · có điều kiện 2.

## Cấu trúc mỗi trang tuần (dành cho người không chuyên)

Tòa nhà trụ sở 3D → bìa → phần mở đầu → cho người mới (3 dòng) → thành viên phòng nghiên cứu → vì sao chọn chủ đề này → mục ①②③ → bảng điều khiển toàn cảnh → đối đầu → tổng kết → lời kết → chỉ mục tri thức → gói bản thể học · thư mục → chân trang.

Mỗi mục: Một điều cần mang theo · Vì sao dùng phương pháp này · hộp để trợ lý ngại công thức hỏi thay bạn (đơn vị toán học ở trường → mảnh công thức → thử bằng con số) · Trong đời thường | Trong kế toán · hội thoại của mục · thí nghiệm · lời giải và giới hạn của mục · mã Python gấp lại · 2 câu hỏi kiểm tra.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (phông chữ từ Google Fonts, 3D từ CDN three.js).

## Dữ liệu và độ chính xác

- Các con số của Cà phê Koi và công ty ví dụ đều là **giá trị ví dụ minh họa**, không phải dữ liệu doanh nghiệp thật. Đây là tài liệu giáo dục, không phải tư vấn kế toán, thuế hay đầu tư.
- Mọi con số đều đã được tính lại; những chỗ khác với dữ liệu gốc được ghi trong **"Chỗ đã viết khác với dữ liệu gốc"** ở chân trang mỗi trang.

| Tuần | Dữ liệu gốc | Chuỗi này |
|---|---|---|
| 3 | Trong 3 triệu won chi phí quảng cáo trả trước có "ghi nhận 1 triệu won vào chi phí" và "3 triệu won / 6 tháng" cùng xuất hiện | Thống nhất chia đều 6 tháng (500 nghìn won/tháng) |
| 4 | Thuế thu nhập doanh nghiệp 1.76 triệu won của dữ liệu thực hành (workshop-koi-4q.csv) (giả định lợi nhuận trước thuế 8 triệu won) | Lợi nhuận trước thuế 3.8 triệu won tính từ bút toán của cùng dữ liệu × 22% = 0.836 triệu won |
| 8 | Hàng tồn kho cuối kỳ theo FIFO 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Hàng tồn kho cuối kỳ theo LIFO 8,000 · giá vốn hàng bán 10,500 · lợi nhuận gộp 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Đơn giá bình quân 88.75 (hàng tồn kho cuối kỳ 7,988, giá vốn hàng bán 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Nhìn đến năm thứ 7 thì tổng khấu hao đường thẳng và số dư giảm dần gần bằng nhau" | Phương pháp đường thẳng 30.000.000 won, phương pháp số dư giảm dần 20% khoảng 23.709.000 won |
| 9 | Ví dụ chi phí trả trước $2,060,000 / 52 × 4 = $160,000 | Khoảng $158,462 (khoảng 160 nghìn đô la) |
| 11 | Biên an toàn 16,2% (theo doanh thu hòa vốn trước làm tròn) | Ghi 16,2% như giáo án và nêu rõ cơ sở tính ở chân trang |
| 5·8·9·10·11 | Chủ đề tuần trong đề cương giảng dạy | Theo chủ đề của giáo án thực tế |

## Chưa có

- Tuần 7 (dòng tiền nâng cao) sẽ được thêm khi giáo án sẵn sàng (tầng màu xám của tòa nhà).
- Chưa có liên kết quay lại tòa nhà trụ sở từ giáo án thực hành 12 tầng.

## Tệp

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo. Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun (cá nhân) và không được sử dụng khi chưa có sự cho phép.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Python and Accounting Data Analysis — AI Accounting Consulting Lab

![Python and Accounting Data Analysis — lab members around the P&A Partners headquarters tower model](assets/series_key.jpg)

> Can you read financial statements and compute a company's value with Python?

This series is a **research-lab guide for non-majors** rebuilt from the course material of the university class "Python and Accounting Data Analysis" (2026 Spring). The professor, assistant (Haru), fruit-fly researcher, and Abacus Bot lead the show; in the showdowns the interns Sia and Moa act as judges, and unreleased members X1, X2, X3 take the gallery seats. Every experiment can be run directly in your browser.

- **Open directly:** https://adminmrobo.github.io/python-accounting-analytics/index.zh.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Practice and assignment book:** [Cash Flow Statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement with pandas from the income statement and balance sheet, upload the CSV of a company built from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on first visiting the Korean page, if your browser language is a supported language, it moves to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即查看](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 首页 — P&A Partners 总部大楼（3D）

每个页面的首屏都是虚构的 AI 会计咨询公司 **P&A Partners（Python & Accounting Partners）** 的总部大楼。每个周次对应一个团队，每个团队对应一层，每层都用客户「Cafe Koi」作为该周的工具进行诊断。

- **目录（大厅）：** 以 3D 显示整栋大楼。点击某层会打开团队介绍卡片，也可以通过右侧的楼层指示牌直接上楼。
- **周次页面：** 该层会从楼中取出，变成楼层平面图。房间即该页面的分区（咨询台=三行摘要，房间①②③=分区，指挥室=仪表盘，对决厅，整理台，资料室）。

| 层 | 团队 | 页 |
|---|---|---|
| R | 屋顶花园 | — |
| 12F | 现金流量表自动化实训室 | [用pandas制作现金流量表](pandas-cashflow-lab/)（实习讲义） |
| 11F | 管理会计团队 | [11 管理会计 — 从数字的局限到决策](11_managerial_accounting.zh.html) |
| 10F | 现金流与财务比率诊断室 | [10 现金流量表与财务分析](10_cashflow_ratios.zh.html) |
| 9F | 周转率分析组 | [09 财务报表Review — 周转率与时点差异](09_turnover_review.zh.html) |
| 8F | 资产负债表复盘团队 | [08 资产负债表重温](08_balance_sheet_review.zh.html) |
| 7F | 现金流进阶团队 | 第 7 周 · 筹备中 |
| 6M | 期中复习休息室 | [期中总结与测验](06m_midterm_review.zh.html) |
| 5F | 数据分析室 | [05 Python基础 — 四种容器](05_python_basics.zh.html) |
| 4F | 资产·税务团队 | [04 资产与税务](04_fixed_assets_tax.zh.html) |
| 3F | 采购·费用诊断组 | [03 采购与费用](03_payables_prepaid.zh.html) |
| 2F | 销售·库存诊断团队 | [02 销售与存货](02_revenue_inventory.zh.html) |
| 1F | 基础诊断团队 | [01 财务会计基础概念与会计信息](01_accounting_basics.zh.html) |
| L | 大厅 · 客户接待室 | [目录](index.zh.html) |

3D 由 three.js（jsDelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能正常导航。

## 结构（10 页 + 目录 + 12 层实训）

| 页 | 房间 ① ② ③ | 对决（结果） |
|---|---|---|
| 01 会计基础 | 会计等式 · 权责发生制 · 试算表与财务报表 | 银行存款余额就是赚到的钱吗？（果蝇研究员） |
| 02 销售·库存 | 应收账款 · 坏账准备 · 销售成本与库存 | 销售额大的一方就赢了吗？（果蝇研究员） |
| 03 进货·费用 | 应付账款与付款条件 · 预付费用 · 固定成本与变动成本 | 无折扣的赊购，要马上付吗？（算盘宝） |
| 04 资产·税务 | 直线法 · 余额递减法 · 企业所得税与净利润 | 烤箱费一次性计入费用？（果蝇研究员） |
| 05 Python 基础 | list·dict · array·DataFrame · 分组计数与作图 | 该用平均数还是中位数？（果蝇研究员） |
| 06M 期中复习 | 第一部分摘要 · 第二部分 20 题练习 · 第三部分 5 道业务计算题 | — |
| 08 资产负债表复盘 | 存货计价 · 资本性支出 · 直线法与余额递减法比较 | 哪种存货计价方法利润最大？（有条件） |
| 09 周转率 | 应收账款周转率 · 存货周转率 · 时点差异 | 要缩短存货周转天数吗？（算盘宝） |
| 10 现金流·财务比率 | 直接法 · 间接法 · 八种财务比率 | 净利润高的公司就健康吗？（果蝇研究员） |
| 11 管理会计 | 数字的局限（结算时点·杜邦分析）· 贡献边际与盈亏平衡 · 经营杠杆与自动化投资 | 自动化就一定更安全吗？（有条件） |

对决结果为：果蝇研究员胜 5 · 算盘宝胜 2 · 有条件 2。

## 各周页面的结构（面向非专业读者）

3D 总部大楼 → 封面 → 首屏 → 致初次来访者（三行）→ 研究室成员 → 为何选这个主题 → 房间①②③ → 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个房间包含：带走的一点 · 为何用这个方法 · 为不擅长公式的助手代问的框（学校数学单元 → 式子拆解 → 用数字试算）· 用日常来比喻 | 会计上的含义 · 房间对话 · 实验 · 解答与本房间的局限 · 折叠的 Python 代码 · 两道随堂测验。

每个页面都是单一文件，无需外部文件即可打开（字体来自 Google Fonts，3D 来自 three.js CDN）。

## 数据与准确性

- Cafe Koi 与示例公司的数字均为**仅供说明的示例值**，并非真实企业数据。本内容仅供教育用途，不构成会计、税务或投资建议。
- 所有数字均已重新计算。与原始数据不同之处，已记录在各页页脚的「与原始数据不同之处」中。

| 周次 | 原始数据 | 本系列 |
|---|---|---|
| 3 | 广告费预付 300 万韩元中，同时出现「100 万韩元计入费用」和「300 万韩元 / 6 个月」两种写法 | 统一为 6 个月平均摊销（每月 50 万韩元） |
| 4 | 实训资料（workshop-koi-4q.csv）中的企业所得税 176 万韩元（假设税前利润 800 万韩元） | 按同一资料分录计算的税前利润 380 万韩元 × 22% = 83.6 万韩元 |
| 8 | 先进先出法期末存货 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 后进先出法期末存货 8,000 · 销售成本 10,500 · 毛利 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 加权平均法单价 88.75（期末存货 7,988，销售成本 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「看到第 7 年，直线法与余额递减法合计大致相同」 | 直线法 3,000 万韩元，余额递减法（20%）约 2,370.9 万韩元 |
| 9 | 预付费用示例 $2,060,000 / 52 × 4 = $160,000 | 约 $158,462（约 16 万美元） |
| 11 | 安全边际率 16.2%（以未取整的盈亏平衡销售额为基础） | 与教案一致写作 16.2%，并在页脚说明计算依据 |
| 5·8·9·10·11 | 课程大纲中的周次主题 | 以实际教案的主题为准 |

## 尚未完成的部分

- 第 7 周（现金流量表进阶）待教案准备好后补充（大楼中的灰色层）。
- 12 层实训讲义中尚无返回总部大楼的链接。

## 文件

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

撰文 · 安相善（www.ahnboat.xyz）· M-Robo 公司 CEO。角色名称、设定与插图的版权归安相善（个人）所有，未经许可不得使用。

---

<a id="en"></a>

# Python and Accounting Data Analytics — AI Accounting Consulting Lab

![Python and Accounting Data Analytics — lab members around the model of P&A Partners headquarters tower](assets/series_key.jpg)

> Can you read financial statements and calculate a company's value with Python?

This series is a **lab commentary page for non-majors**, rebuilt from the course materials of the university course "Python and Accounting Data Analytics" (2026, Semester 2). The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead; in showdowns, interns Sia and Moa act as judges, and secret members X1, X2, X3 sit in the audience. All experiments can be run directly in the browser.

- **Go to the page:** https://adminmrobo.github.io/python-accounting-analytics/index.en.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Practice and assignment book:** [Cash flow statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement from the income statement and balance sheet using pandas, upload the CSV of a company created from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series is available in the original Korean and six translated languages.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: On first visiting the Korean page, if your browser language is a supported one, you are moved to that language's version. Opening a translated address opens it as-is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Start here](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — P&A Partners headquarters tower (3D)

The first screen of every page is the headquarters tower of **P&A Partners (Python & Accounting Partners)**, a fictional AI accounting consulting firm. Each week is one team, each team is one floor, and on every floor the client **Cafe Koi** is diagnosed with that week's tool.

- **Index (lobby):** Shows the whole building in 3D. Click a floor to open the team card; the floor directory on the right takes you straight up to it.
- **Week page:** The floor is lifted out of the building and becomes a floor plan. The rooms are the page's sections (front desk = 3-line summary, rooms ①②③ = sections, situation room = dashboard, showdown hall, cleanup desk, archive).

| floor | team | page |
|---|---|---|
| R | Rooftop garden | — |
| 12F | Cash flow statement automation lab | [Building a cash flow statement with pandas](pandas-cashflow-lab/) (lab handout) |
| 11F | Managerial accounting team | [11 Managerial accounting — from the limits of numbers to decisions](11_managerial_accounting.en.html) |
| 10F | Cash flow & financial ratio diagnosis room | [10 Cash flow statement and financial analysis](10_cashflow_ratios.en.html) |
| 9F | Turnover analysis team | [09 Reviewing financial statements — turnover and timing differences](09_turnover_review.en.html) |
| 8F | Balance sheet review team | [08 Balance sheet, revisited](08_balance_sheet_review.en.html) |
| 7F | Advanced cash flow team | Week 7 · in preparation |
| 6M | Midterm check lounge | [Midterm summary and quiz](06m_midterm_review.en.html) |
| 5F | Data analysis lab | [05 Python basics — four containers](05_python_basics.en.html) |
| 4F | Assets & tax team | [04 Assets and taxes](04_fixed_assets_tax.en.html) |
| 3F | Purchasing & Cost Diagnostics Team | [03 Purchases and expenses](03_payables_prepaid.en.html) |
| 2F | Sales & inventory diagnosis team | [02 Sales and inventory](02_revenue_inventory.en.html) |
| 1F | Basics diagnosis team | [01 Financial accounting basics and accounting information](01_accounting_basics.en.html) |
| L | Lobby · client reception room | [Index](index.en.html) |

The 3D view is drawn with three.js (jsDelivr CDN). If it fails to load, you can still navigate using the directory panel on the right.

## Contents (10 pages + index + 12-floor lab)

| page | Rooms ① ② ③ | Showdown (results) |
|---|---|---|
| 01 Accounting basics | Accounting equation · accrual basis · trial balance and financial statements | Is the bank balance the money you've earned? (Fruit Fly) |
| 02 Sales and inventory | Accounts receivable · allowance for doubtful accounts · cost of sales and inventory | Does the bigger sales figure win? (Fruit Fly) |
| 03 Purchases and expenses | Accounts payable and payment terms · prepaid expenses · fixed and variable costs | Pay the no-discount credit purchase right away? (AbaBot) |
| 04 Assets and taxes | Straight-line · declining balance · corporate tax and net income | Expense the oven cost all at once? (Fruit Fly) |
| 05 Python basics | list and dict · array and DataFrame · counting by groups and charts | Is it the mean or the median? (Fruit Fly) |
| 06M Midterm check | Part 1 summary · Part 2 problem set of 20 questions · Part 3 five work calculations | — |
| 08 Balance sheet review | Inventory valuation · capital expenditure · straight-line vs. declining balance comparison | Which inventory valuation method gives higher profit? (conditional) |
| 09 Turnover | Receivables turnover · inventory turnover · timing differences | Should you shorten the inventory turnover period? (AbaBot) |
| 10 Cash flow and financial ratios | Direct method · indirect method · eight financial ratios | Is a company with high net income healthy? (Fruit Fly) |
| 11 Managerial accounting | Limits of numbers (closing timing · DuPont) · contribution margin and break-even · operating leverage and automation investment | Will automation make it safer? (conditional) |

The showdown results are Fruit Fly wins 5 · AbaBot wins 2 · conditional 2.

## Structure of each week's page (for non-specialists)

3D headquarters tower → cover → hero → for first-time visitors (3 lines) → lab members → why this topic → rooms ①②③ → dashboard at a glance → showdown → summary → outro → knowledge index → ontology & bibliography package → footer.

In each room: one takeaway · why this method · a box where the assistant, who struggles with formulas, asks for help (school math unit → formula pieces → try it with numbers) · in everyday terms | in accounting terms · room conversation · experiment · worked solution and this room's limits · collapsed Python code · two check questions.

Each page is a single file and opens without external files (fonts from Google Fonts, 3D from the three.js CDN).

## Data and accuracy

- All figures for Cafe Koi and the sample company are **illustrative example values** and not real company data. This is for education only and is not accounting, tax, or investment advice.
- All numbers were recalculated; where they differ from the source, this is noted in the footer of each page under **"Where I wrote differently from the source"**.

| Week | Source | This series |
|---|---|---|
| 3 | Of the 3,000,000 won prepaid advertising, both "1,000,000 won expensed" and "3,000,000 won / 6 months" appear | Unified to 6-month even allocation (500,000 won per month) |
| 4 | Corporate tax of 1,760,000 won in the lab material (assuming pre-tax income of 8,000,000 won) | Pre-tax income of 3,800,000 won calculated from journal entries in the same material × 22% = 836,000 won |
| 8 | FIFO ending inventory 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO ending inventory 8,000 · cost of sales 10,500 · gross profit 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Average-cost unit price 88.75 (ending inventory 7,988, cost of sales 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Looking over seven years, straight-line and declining balance totals are similar" | Straight-line method 30,000,000 KRW; declining balance at 20% about 23,709,000 KRW |
| 9 | Prepaid expense example $2,060,000 / 52 × 4 = $160,000 | About $158,462 (about 160 thousand dollars) |
| 11 | Margin of safety 16.2% (based on break-even sales before rounding) | Recorded as 16.2% as in the handout, with the calculation basis stated in the footer |
| 5·8·9·10·11 | Weekly topics in the course plan | Follows the topics of the actual handouts |

## Not yet available

- Week 7 (advanced cash flow statement) will be added once its handout is ready (the gray floor in the building).
- The link back to the headquarters tower from the 12-floor lab handout does not exist yet.

## Files

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. The copyright to the character names, settings, and illustrations belongs to Ahn Sangsun (individual) and may not be used without permission.

---

<a id="zh"></a>

# Python and Accounting Data Analysis — AI Accounting Consulting Lab

![Python and Accounting Data Analysis — lab members around the P&A Partners headquarters tower model](assets/series_key.jpg)

> Can you read financial statements and compute a company's value with Python?

This series is a **research-lab guide for non-majors** rebuilt from the course material of the university class "Python and Accounting Data Analysis" (2026 Spring). The professor, assistant (Haru), fruit-fly researcher, and Abacus Bot lead the show; in the showdowns the interns Sia and Moa act as judges, and unreleased members X1, X2, X3 take the gallery seats. Every experiment can be run directly in your browser.

- **Open directly:** https://adminmrobo.github.io/python-accounting-analytics/index.zh.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Practice and assignment book:** [Cash Flow Statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement with pandas from the income statement and balance sheet, upload the CSV of a company built from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on first visiting the Korean page, if your browser language is a supported language, it moves to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即查看](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 首页 — P&A Partners 总部大楼（3D）

每个页面的首屏都是虚构的 AI 会计咨询公司 **P&A Partners（Python & Accounting Partners）** 的总部大楼。每个周次对应一个团队，每个团队对应一层，每层都用客户「Cafe Koi」作为该周的工具进行诊断。

- **目录（大厅）：** 以 3D 显示整栋大楼。点击某层会打开团队介绍卡片，也可以通过右侧的楼层指示牌直接上楼。
- **周次页面：** 该层会从楼中取出，变成楼层平面图。房间即该页面的分区（咨询台=三行摘要，房间①②③=分区，指挥室=仪表盘，对决厅，整理台，资料室）。

| 层 | 团队 | 页 |
|---|---|---|
| R | 屋顶花园 | — |
| 12F | 现金流量表自动化实训室 | [用pandas制作现金流量表](pandas-cashflow-lab/)（实习讲义） |
| 11F | 管理会计团队 | [11 管理会计 — 从数字的局限到决策](11_managerial_accounting.zh.html) |
| 10F | 现金流与财务比率诊断室 | [10 现金流量表与财务分析](10_cashflow_ratios.zh.html) |
| 9F | 周转率分析组 | [09 财务报表Review — 周转率与时点差异](09_turnover_review.zh.html) |
| 8F | 资产负债表复盘团队 | [08 资产负债表重温](08_balance_sheet_review.zh.html) |
| 7F | 现金流进阶团队 | 第 7 周 · 筹备中 |
| 6M | 期中复习休息室 | [期中总结与测验](06m_midterm_review.zh.html) |
| 5F | 数据分析室 | [05 Python基础 — 四种容器](05_python_basics.zh.html) |
| 4F | 资产·税务团队 | [04 资产与税务](04_fixed_assets_tax.zh.html) |
| 3F | 采购·费用诊断组 | [03 采购与费用](03_payables_prepaid.zh.html) |
| 2F | 销售·库存诊断团队 | [02 销售与存货](02_revenue_inventory.zh.html) |
| 1F | 基础诊断团队 | [01 财务会计基础概念与会计信息](01_accounting_basics.zh.html) |
| L | 大厅 · 客户接待室 | [目录](index.zh.html) |

3D 由 three.js（jsDelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能正常导航。

## 结构（10 页 + 目录 + 12 层实训）

| 页 | 房间 ① ② ③ | 对决（结果） |
|---|---|---|
| 01 会计基础 | 会计等式 · 权责发生制 · 试算表与财务报表 | 银行存款余额就是赚到的钱吗？（果蝇研究员） |
| 02 销售·库存 | 应收账款 · 坏账准备 · 销售成本与库存 | 销售额大的一方就赢了吗？（果蝇研究员） |
| 03 进货·费用 | 应付账款与付款条件 · 预付费用 · 固定成本与变动成本 | 无折扣的赊购，要马上付吗？（算盘宝） |
| 04 资产·税务 | 直线法 · 余额递减法 · 企业所得税与净利润 | 烤箱费一次性计入费用？（果蝇研究员） |
| 05 Python 基础 | list·dict · array·DataFrame · 分组计数与作图 | 该用平均数还是中位数？（果蝇研究员） |
| 06M 期中复习 | 第一部分摘要 · 第二部分 20 题练习 · 第三部分 5 道业务计算题 | — |
| 08 资产负债表复盘 | 存货计价 · 资本性支出 · 直线法与余额递减法比较 | 哪种存货计价方法利润最大？（有条件） |
| 09 周转率 | 应收账款周转率 · 存货周转率 · 时点差异 | 要缩短存货周转天数吗？（算盘宝） |
| 10 现金流·财务比率 | 直接法 · 间接法 · 八种财务比率 | 净利润高的公司就健康吗？（果蝇研究员） |
| 11 管理会计 | 数字的局限（结算时点·杜邦分析）· 贡献边际与盈亏平衡 · 经营杠杆与自动化投资 | 自动化就一定更安全吗？（有条件） |

对决结果为：果蝇研究员胜 5 · 算盘宝胜 2 · 有条件 2。

## 各周页面的结构（面向非专业读者）

3D 总部大楼 → 封面 → 首屏 → 致初次来访者（三行）→ 研究室成员 → 为何选这个主题 → 房间①②③ → 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个房间包含：带走的一点 · 为何用这个方法 · 为不擅长公式的助手代问的框（学校数学单元 → 式子拆解 → 用数字试算）· 用日常来比喻 | 会计上的含义 · 房间对话 · 实验 · 解答与本房间的局限 · 折叠的 Python 代码 · 两道随堂测验。

每个页面都是单一文件，无需外部文件即可打开（字体来自 Google Fonts，3D 来自 three.js CDN）。

## 数据与准确性

- Cafe Koi 与示例公司的数字均为**仅供说明的示例值**，并非真实企业数据。本内容仅供教育用途，不构成会计、税务或投资建议。
- 所有数字均已重新计算。与原始数据不同之处，已记录在各页页脚的「与原始数据不同之处」中。

| 周次 | 原始数据 | 本系列 |
|---|---|---|
| 3 | 广告费预付 300 万韩元中，同时出现「100 万韩元计入费用」和「300 万韩元 / 6 个月」两种写法 | 统一为 6 个月平均摊销（每月 50 万韩元） |
| 4 | 实训资料（workshop-koi-4q.csv）中的企业所得税 176 万韩元（假设税前利润 800 万韩元） | 按同一资料分录计算的税前利润 380 万韩元 × 22% = 83.6 万韩元 |
| 8 | 先进先出法期末存货 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 后进先出法期末存货 8,000 · 销售成本 10,500 · 毛利 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 加权平均法单价 88.75（期末存货 7,988，销售成本 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「看到第 7 年，直线法与余额递减法合计大致相同」 | 直线法 3,000 万韩元，余额递减法（20%）约 2,370.9 万韩元 |
| 9 | 预付费用示例 $2,060,000 / 52 × 4 = $160,000 | 约 $158,462（约 16 万美元） |
| 11 | 安全边际率 16.2%（以未取整的盈亏平衡销售额为基础） | 与教案一致写作 16.2%，并在页脚说明计算依据 |
| 5·8·9·10·11 | 课程大纲中的周次主题 | 以实际教案的主题为准 |

## 尚未完成的部分

- 第 7 周（现金流量表进阶）待教案准备好后补充（大楼中的灰色层）。
- 12 层实训讲义中尚无返回总部大楼的链接。

## 文件

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

撰文 · 安相善（www.ahnboat.xyz）· M-Robo 公司 CEO。角色名称、设定与插图的版权归安相善（个人）所有，未经许可不得使用。

---

<a id="ja"></a>

# Pythonと会計データ分析 — AI会計コンサルティング研究室

![Pythonと会計データ分析 — P&Aパートナーズ本社タワーの模型を囲む研究室の仲間たち](assets/series_key.jpg)

> 財務諸表を読み、Pythonで企業の価値を計算できるだろうか？

大学講義「Pythonと会計データ分析」（2026年度後期）の教材を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、非公開の仲間X1・X2・X3が傍聴席を担当します。すべての実験をブラウザで直接動かして確かめられます。

- **すぐ見る:** https://adminmrobo.github.io/python-accounting-analytics/index.ja.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **実習・課題の本:** [pandasで作るキャッシュフロー計算書](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 損益計算書・貸借対照表から間接法のキャッシュフロー計算書をpandasで作り、学籍番号で作った会社のCSVをColabに上げてキャッシュフロー計算書・グラフ・財務比率を作り、生成AIで分析レポートまで（36話、課題案内を含む）。フォルダ`pandas-cashflow-lab/`、生成機`pandas-cashflow-lab/generator.html`

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開く。
- 言語版のファイルは`名前.言語コード.html`の形式。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — P&A パートナーズ本社タワー（3D）

どのページの最初の画面も、架空の AI 会計コンサルティング会社 **P&A パートナーズ（Python & Accounting Partners）** の本社タワーです。週ごとに一つのチーム、チームごとに一つの階があり、各階では顧客企業「カフェ・コイ」をその週のツールで診断します。

- **目次（ロビー）：** 建物全体を3Dで見せます。階を押すとチームの案内カードが開き、右の階別案内板からそのまま上がれます。
- **週のページ：** その階が建物の外に取り出され、階の平面図になります。部屋がそのページのスペースです（案内デスク＝3行要約、部屋①②③＝スペース、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。

| 階 | チーム | ページ |
|---|---|---|
| R | 屋上庭園 | — |
| 12F | キャッシュフロー表自動化実習室 | [pandas で作るキャッシュフロー表](pandas-cashflow-lab/)（実習講義案） |
| 11F | 管理会計チーム | [11 管理会計 — 数字の限界から意思決定まで](11_managerial_accounting.ja.html) |
| 10F | キャッシュフロー・財務比率診断室 | [10 キャッシュフロー表と財務分析](10_cashflow_ratios.ja.html) |
| 9F | 回転率分析チーム | [09 財務諸表レビュー — 回転率と時点の違い](09_turnover_review.ja.html) |
| 8F | 貸借対照表レビューチーム | [08 貸借対照表を見直す](08_balance_sheet_review.ja.html) |
| 7F | キャッシュフロー応用チーム | 7週目 · 準備中 |
| 6M | 中間点検ラウンジ | [中間まとめと小テスト](06m_midterm_review.ja.html) |
| 5F | データ分析室 | [05 Python の基礎 — 四つの器](05_python_basics.ja.html) |
| 4F | 資産・税務チーム | [04 資産と税金](04_fixed_assets_tax.ja.html) |
| 3F | 仕入・費用診断チーム | [03 仕入と費用](03_payables_prepaid.ja.html) |
| 2F | 売上・在庫診断チーム | [02 売上と在庫](02_revenue_inventory.ja.html) |
| 1F | 基礎診断チーム | [01 財務会計の基礎概念と会計情報](01_accounting_basics.ja.html) |
| L | ロビー · 顧客応接室 | [目次](index.ja.html) |

3D は three.js（jsdelivr CDN）で描画します。読み込めなくても右の案内板だけで移動できます。

## 構成（10ページ＋目次＋12階の実習）

| ページ | スペース ① ② ③ | 対決（結果） |
|---|---|---|
| 01 会計の基礎 | 会計等式・発生主義・試算表と財務諸表 | 預金残高がそのまま儲けだろうか？（ショウジョウバエ） |
| 02 売上・在庫 | 売掛金・貸倒引当金・売上原価と在庫 | 売上が大きい方が勝ちだろうか？（ショウジョウバエ） |
| 03 仕入・費用 | 買掛金と支払条件・前払費用・固定費と変動費 | 割引のない掛け買い、すぐ払うべき？（アバボット） |
| 04 資産・税金 | 定額法・定率法・法人税と純利益 | オーブン代を一度に費用へ？（ショウジョウバエ） |
| 05 Python の基礎 | list・dict・array・DataFrame・数えて描く | 平均か中央値か？（ショウジョウバエ） |
| 06M 中間点検 | 第1部まとめ・第2部 小テスト20問・第3部 業務計算5問 | — |
| 08 貸借対照表レビュー | 在庫の評価・資本的支出・定額と定率の比較 | 利益が大きくなる在庫評価法は？（条件付き） |
| 09 回転率 | 売掛金回転率・在庫回転率・時点の違い | 在庫回転期間を短くすべき？（アバボット） |
| 10 キャッシュフロー・財務比率 | 直接法・間接法・財務比率8つ | 純利益が大きい会社は健全だろうか？（ショウジョウバエ） |
| 11 管理会計 | 数字の限界（決算時点・DuPont）・貢献利益と損益分岐点・営業レバレッジと自動化投資 | 自動化すればより安全になるか？（条件付き） |

対決の結果はショウジョウバエの勝ち 5・アバボットの勝ち 2・条件付き 2 です。

## 各週ページの構造（非専門家向け）

3D本社タワー → 表紙 → ヒーロー → はじめての方へ（3行） → 研究室の仲間 → なぜこのテーマか → スペース ①②③ → ひと目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

スペースごとに：持ち帰る一つのこと・なぜこの方法か・数式が苦手な助手が代わりに聞く箱（学校の数学の単元 → 式のパーツ → 数字で試す）・身近にたとえると | 会計では · スペースの対話 · 実験 · 解き方とこのスペースの限界 · 折りたたんだ Python コード · 確認クイズ2問。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントは Google Fonts、3D は three.js CDN）。

## データと正確さ

- カフェ・コイと例の会社の数字はすべて **説明用の例示値** で、実際の企業データではありません。教育用であり、会計・税務・投資の助言ではありません。
- 数字はすべて計算し直し、元資料と違う箇所は各ページのフッターの **「元資料と違えて書いた箇所」** に記しました。

| 週 | 元資料 | このシリーズ |
|---|---|---|
| 3 | 広告費の前払い300万ウォンのうち「100万ウォンを費用化」と「300万ウォン / 6か月」が併記されている | 6か月均等（月50万ウォン）に統一 |
| 4 | 実習資料（workshop-koi-4q.csv）の法人税176万ウォン（税引前利益800万ウォンと仮定） | 同資料の仕訳から計算した税引前利益380万ウォン × 22% = 83.6万ウォン |
| 8 | 先入先出法の期末在庫 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 後入先出法の期末在庫 8,000・売上原価 10,500・売上総利益 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 平均法の単価 88.75（期末在庫 7,988、売上原価 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「7年目まで見れば定額法と定率法の合計は似る」 | 定額法 3,000万ウォン、定率法 20% 約 2,370.9万ウォン |
| 9 | 前払費用の例 $2,060,000 / 52 × 4 = $160,000 | 約 $158,462（約16万ドル） |
| 11 | 安全余裕率 16.2%（四捨五入前の損益分岐売上高基準） | 教案どおり 16.2% と書き、フッターに計算基準を明記 |
| 5·8·9·10·11 | 講義計画書の週のテーマ | 実際の教案のテーマに従う |

## まだないもの

- 7週目（キャッシュフロー表応用）は、教案が用意でき次第追加します（建物のグレーの階）。
- 12階の実習講義案から本社タワーへ戻るリンクはまだありません。

## ファイル

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## もう一度ビルドする

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

執筆 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表。キャラクター名・設定・絵の著作権は安相善（個人）にあり、許可なく使用できません。

---

<a id="uz"></a>

# Python va buxgalteriya ma'lumotlarini tahlil qilish — AI buxgalteriya maslahat laboratoriyasi

![Python va buxgalteriya ma'lumotlarini tahlil qilish — P&A Partners bosh ofisi modelini o'rab turgan laboratoriya xodimlari](assets/series_key.jpg)

> Moliyaviy hisobotni o'qib, Python bilan kompaniya qiymatini hisoblash mumkinmi?

Universitet kursi "Python va buxgalteriya ma'lumotlarini tahlil qilish" (2026-yil, 2-semestr) darsligini **bakalavr bo'lmagan o'quvchilar uchun laboratoriya sharhi** ko'rinishida qayta yaratilgan seriyasi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · Hisob-kitob robot boshqaradi; bellashuvda stajyor Sia va Moa hakam, ko'rinmas a'zolar X1·X2·X3 tomoshabin. Barcha tajribalarni brauzerda o'zingiz boshqarib ko'rishingiz mumkin.

- **Bevosita ochish:** https://adminmrobo.github.io/python-accounting-analytics/index.uz.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Amaliy va topshiriq kitobi:** [Pandas bilan pul oqimi hisoboti](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — foyda va zarar hisoboti hamda balans varaqasidan bevosita usul bo'yicha pul oqimi hisobotini pandas bilan tuzish, talaba raqami bilan yaratilgan kompaniya CSVsini Colab ga yuklab pul oqimi hisoboti, grafiklar va moliyaviy koeffitsiyentlarni olish, so'ng sun'iy intellekt bilan tahliliy hisobotgacha (36 bob, topshiriq ko'rsatmasi bilan). Papka `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Til

Bu seriya koreys tilidagi asl nusxasi va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita ochish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita ko‘rish](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Birinchi ekran — P&A Partners bosh minorasi (3D)

Har bir sahifaning birinchi ekrani xayoliy AI buxgalteriya maslahat kompaniyasi **P&A Partners (Python & Accounting Partners)** bosh minorasidir. Har bir hafta bir jamoa, har bir jamoa bir qavat, va har bir qavatda mijoz «Cafe Koi» shu haftaning vositasi bilan tashxis qilinadi.

- **Mundarija (lobbi):** butun bino 3D ko‘rinishda. Qavatni bossangiz jamoa kartasi ochiladi, o‘ngdagi qavat ko‘rsatkichi orqali to‘g‘ridan-to‘g‘ri yuqoriga chiqish mumkin.
- **Hafta sahifasi:** o‘sha qavat binodan tashqariga olinib qavat rejasiga aylanadi. Xonalar sahifaning bo‘limlari bo‘ladi (ma’lumot xonasi=3 qatorli xulosa, ①②③ xonalar=bo‘limlar, boshqaruv xonasi=dashbord, bellashuv zali, yig‘ishtirish stoli, arxiv).

| qavat | jamoa | sahifa |
|---|---|---|
| R | Tom bog‘i | — |
| 12F | Pul oqimi hisobotini avtomatlashtirish laboratoriyasi | [pandas bilan pul oqimi hisoboti](pandas-cashflow-lab/) (amaliy ma’ruza rejasi) |
| 11F | Boshqaruv hisobi jamoasi | [11 Boshqaruv hisobi — raqamlar chegarasidan qarorgacha](11_managerial_accounting.uz.html) |
| 10F | Pul oqimi va moliyaviy koeffitsiyentlar tashxis xonasi | [10 Pul oqimi hisoboti va moliyaviy tahlil](10_cashflow_ratios.uz.html) |
| 9F | Aylanma tahlil jamoasi | [09 Moliyaviy hisobotlar sharhi — aylanma va vaqt farqi](09_turnover_review.uz.html) |
| 8F | Balans hisobotini ko'rib chiqish guruhi | [08 Moliyaviy holat hisobotini qayta ko‘rish](08_balance_sheet_review.uz.html) |
| 7F | Pul oqimi chuqur jamoasi | 7-hafta · tayyorlanmoqda |
| 6M | O'rta nazorat lounge | [Oraliq xulosa va test](06m_midterm_review.uz.html) |
| 5F | Ma'lumot tahlili xonasi | [05 Python asoslari — to‘rt idish](05_python_basics.uz.html) |
| 4F | Aktivlar va soliq jamoasi | [04 Aktivlar va soliq](04_fixed_assets_tax.uz.html) |
| 3F | Xarid va xarajat tashxisi jamoasi | [03 Xaridlar va xarajatlar](03_payables_prepaid.uz.html) |
| 2F | Savdo va zaxira tashxisi jamoasi | [02 Savdo va zaxira](02_revenue_inventory.uz.html) |
| 1F | Asosiy tashxis jamoasi | [01 Moliyaviy hisobotning asosiy tushunchalari va buxgalteriya ma’lumoti](01_accounting_basics.uz.html) |
| L | Lobbi · mijoz qabulxonasi | [Mundarija](index.uz.html) |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa, o‘ngdagi ko‘rsatkich orqali bemalol o‘tish mumkin.

## Tuzilishi (10 sahifa + mundarija + 12-qavat amaliyoti)

| sahifa | bo‘lim ① ② ③ | Bellashuv (natija) |
|---|---|---|
| 01 Buxgalteriya asoslari | Hisob tenglamasi · hisoblash printsipi · sinov balansi va moliyaviy hisobotlar | Bank qoldig‘i daromadmi? (pashsha) |
| 02 Savdo · zaxira | Debitorlik qarzi · shubhali qarz zaxirasi · sotilgan tovar tannarxi va zaxira | Savdo katta bo‘lgan g‘olibmi? (pashsha) |
| 03 Xarid · xarajat | Kreditorlik qarzi va to‘lov shartlari · oldindan to‘langan xarajat · doimiy va o‘zgaruvchan xarajat | Chegirmasiz nasiya — darhol to‘laymi? (AbaBot) |
| 04 Aktivlar · soliq | Chiziqli usul · kamayuvchi qoldiq usuli · foyda solig‘i va sof foyda | Pech narxini bir martada xarajatga yozish? (pashsha) |
| 05 Python asoslari | list·dict · array·DataFrame · sanash va grafik | O‘rtacha yoki mediana? (pashsha) |
| 06M Oraliq tekshiruv | 1-qism xulosa · 2-qism 20 savollik test · 3-qism 5 ta amaliy hisob | — |
| 08 Moliyaviy holat hisoboti sharhi | Zaxirani baholash · kapital xarajat · chiziqli va kamayuvchi qoldiq taqqoslash | Foyda ko‘p ko‘rinadigan zaxira baholash usuli? (shartli) |
| 09 Aylanma | Debitorlik qarzi aylanmasi · zaxira aylanmasi · vaqt farqi | Zaxira aylanish muddatini qisqartiramizmi? (AbaBot) |
| 10 Pul oqimi · moliyaviy koeffitsiyentlar | To‘g‘ri usul · bilvosita usul · moliyaviy koeffitsiyentlar sakkizta | Sof foydasi katta kompaniya sog‘lommi? (pashsha) |
| 11 Boshqaruv hisobi | Raqamlar chegarasi (hisobot sanasi · DuPont) · hissa foydasi va zararsizlik nuqtasi · operatsion leverage va avtomatlashtirish investitsiyasi | Avtomatlashtirish xavfsizroqmi? (shartli) |

Bellashuv natijasi: pashsha g‘olib 5 · AbaBot g‘olib 2 · shartli 2.

## Har bir hafta sahifasining tuzilishi (noqisoblar uchun)

3D bosh minora → muqova → kirish → «Birinchi kelganlarga» (3 qator) → laboratoriya a’zolari → nega bu mavzu → bo‘lim ①②③ → bir qarashda dashbord → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

Har bir bo‘limda: bitta olib ketadigan narsa · nega bu usul · formulalardan qo‘rqadigan yordamchi o‘rniga so‘raydigan quti (maktab matematikasi mavzusi → formula bo‘lagi → raqamlar bilan sinab ko‘rish) · kundalik hayotda | buxgalteriyada · bo‘lim suhbati · tajriba · yechim va bu bo‘limning chegarasi · yig‘ilgan Python kodi · tekshiruv testi 2 savol.

Har bir sahifa bitta fayl va tashqi fayllarsiz ochiladi (shriftlar Google Fonts, 3D three.js CDN).

## Ma’lumotlar va aniqlik

- Cafe Koi va namunaviy kompaniya raqamlari barchasi **tushuntirish uchun misol qiymatlar** bo‘lib, haqiqiy korxona ma’lumotlari emas. Bu o‘quv material bo‘lib, buxgalteriya, soliq yoki investitsiya bo‘yicha maslahat emas.
- Barcha raqamlar qayta hisoblangan; asl manbadan farq qilgan joylar har bir sahifa pastidagi **«asl manbadan farqli qilib yozilgan joylar»** bo‘limida yozilgan.

| Hafta | Asl manba | Bu seriya |
|---|---|---|
| 3 | Reklama uchun oldindan to‘langan 3 000 000 so‘mdan «1 000 000 so‘mi xarajatga» va «3 000 000 / 6 oy» birga keladi | 6 oy teng bo‘linadi (oyiga 500 000 so‘m) |
| 4 | Amaliy material (workshop-koi-4q.csv)dagi foyda solig‘i 1 760 000 so‘m (soliqdan oldingi foyda 8 000 000 deb faraz qilingan) | Shu materialdagi yozuvlar bo‘yicha hisoblangan soliqdan oldingi foyda 3 800 000 × 22% = 836 000 so‘m |
| 8 | FIFO oxirgi zaxira 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO oxirgi zaxira 8 000 · sotilgan tovar tannarxi 10 500 · yalpi foyda 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | O‘rtacha usul birlik narxi 88.75 (oxirgi zaxira 7 988, sotilgan tovar tannarxi 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «7-yilgacha qarasak chiziqli va kamayuvchi qoldiq yig‘indisi bir xil» | Toʻgʻri chiziqli usul 30 million von, kamayuvchi qoldiq usuli 20% taxminan 23,709,000 von |
| 9 | Oldindan to‘langan xarajat misoli $2,060,000 / 52 × 4 = $160,000 | Taxminan $158,462 (taxminan 160 ming dollar) |
| 11 | Xavfsizlik chegarasi 16.2% (yaxlitlashdan oldingi zararsizlik savdosi bo‘yicha) | Darslikdagi kabi 16.2% yoziladi va pastki qismda hisoblash asosi ko‘rsatiladi |
| 5·8·9·10·11 | Ma’ruza rejasidagi hafta mavzusi | Haqiqiy darslik mavzusiga amal qilinadi |

## Hali yo‘q

- 7-hafta (pul oqimi hisoboti chuqur) darslik tayyor bo‘lganda qo‘shiladi (binoning kulrang qavati).
- 12-qavat amaliy ma’ruza rejasidan bosh minoraga qaytish havolasi hali yo‘q.

## Fayllar

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari. Qahramonlar nomi, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Анализ бухгалтерских данных на Python — исследовательская лаборатория бухгалтерского консалтинга на ИИ

![Анализ бухгалтерских данных на Python — сотрудники лаборатории у макета штаб-квартиры P&A Partners](assets/series_key.jpg)

> Можно ли читать финансовую отчётность и вычислять показатели компании на Python?

Это серия, переработанная из учебного пособия университетского курса «Анализ бухгалтерских данных на Python» (2026, осенний семестр) в **пояснительные страницы лаборатории для читателей без специальной подготовки**. Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; в поединках судят стажёры Сия и Моа, а наблюдают закрытые персонажи X1, X2 и X3. Все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/python-accounting-analytics/index.ru.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Практикум и задания:** [Отчёт о движении денежных средств в pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — косвенный метод по отчёту о прибылях и убытках и балансу в pandas; CSV компании с вашим номером студента загружается в Colab, создаются отчёт о движении денежных средств, графики и коэффициенты, затем аналитический отчёт с помощью генеративного ИИ (36 глав, включено задание). Папка `pandas-cashflow-lab/`, генератор `pandas-cashflow-lab/generator.html`

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Адрес переводной версии открывается напрямую.
- Чтобы открыть сразу на нужном языке, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть сразу](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Первый экран — 3D-башня головного офиса P&A Partners

Первый экран каждой страницы — головной офис вымышленной консалтинговой компании по ИИ-учёту **P&A Partners (Python & Accounting Partners)**. Каждая неделя — это одна команда, каждая команда — один этаж, а на каждом этаже клиентская компания «Кафе Коё» разбирается инструментами этой недели.

- **Оглавление (лобби):** здесь показано всё здание в 3D. Нажмите на этаж, чтобы открыть карточку команды; справа есть указатель этажей для быстрого перехода.
- **Страница недели:** этаж «вынимается» из здания и становится планом этажа. Комнаты — это разделы страницы (стойка с кратким резюме, комнаты ①②③ = разделы, пункт управления = дашборд, зал поединков, стол итогов, архив).

| этаж | команда | страница |
|---|---|---|
| R | Крыша-сад | — |
| 12F | Практикум по автоматизации отчёта о движении денежных средств | [Отчёт о движении денежных средств на pandas](pandas-cashflow-lab/) (конспект занятия) |
| 11F | Отдел управленческого учёта | [11 Управленческий учёт — от границ цифр до решений](11_managerial_accounting.ru.html) |
| 10F | Лаборатория денежных потоков и финансовых коэффициентов | [10 Отчёт о движении денежных средств и финансовый анализ](10_cashflow_ratios.ru.html) |
| 9F | Команда анализа оборачиваемости | [09 Обзор отчётности — оборачиваемость и разрыв во времени](09_turnover_review.ru.html) |
| 8F | Команда обзора баланса | [08 Баланс заново](08_balance_sheet_review.ru.html) |
| 7F | Команда углублённых денежных потоков | Неделя 7 · в разработке |
| 6M | Лаунж промежуточной проверки | [Промежуточное резюме и тест](06m_midterm_review.ru.html) |
| 5F | Аналитическая лаборатория | [05 Основы Python — четыре контейнера](05_python_basics.ru.html) |
| 4F | Команда активов и налогов | [04 Активы и налоги](04_fixed_assets_tax.ru.html) |
| 3F | Команда закупок и расходов | [03 Закупки и расходы](03_payables_prepaid.ru.html) |
| 2F | Отдел диагностики выручки и запасов | [02 Продажи и запасы](02_revenue_inventory.ru.html) |
| 1F | Команда базового анализа | [01 Основы финансового учёта и учётная информация](01_accounting_basics.ru.html) |
| L | Лобби · приёмная для клиентов | [Оглавление](index.ru.html) |

3D строится на three.js (CDN jsDelivr). Если библиотека не загрузилась, можно переходить по указателю справа.

## Состав (10 страниц + оглавление + практикум на 12 этаже)

| страница | Комнаты ① ② ③ | Поединок (результаты) |
|---|---|---|
| 01 Основы учёта | Балансовое уравнение · начисление · оборотная ведомость и отчётность | Баланс на счёте — это и есть заработанные деньги? (дрозофила) |
| 02 Продажи и запасы | Дебиторка · резерв по сомнительным долгам · себестоимость и запасы | Побеждает тот, у кого выручка больше? (дрозофила) |
| 03 Закупки и расходы | Кредиторка и условия оплаты · предоплаченные расходы · постоянные и переменные затраты | Беспроцентная отсрочка — сразу платить? (АбаБот) |
| 04 Активы и налоги | Линейный метод · метод уменьшаемого остатка · налог на прибыль и чистая прибыль | Печь целиком в расходы сразу? (дрозофила) |
| 05 Основы Python | list·dict · array·DataFrame · подсчёт по группам и графики | Среднее или медиана? (дрозофила) |
| 06M Промежуточная проверка | Часть 1 — резюме · часть 2 — набор из 20 задач · часть 3 — 5 расчётных задач по работе | — |
| 08 Обзор баланса | Оценка запасов · капитальные затраты · сравнение линейного и ускоренного методов | Какой метод оценки запасов завышает прибыль? (условно) |
| 09 Оборачиваемость | Оборачиваемость дебиторки · оборачиваемость запасов · разрыв во времени | Сократить срок оборота запасов? (АбаБот) |
| 10 Денежные потоки и финансовые коэффициенты | Прямой и косвенный методы · восемь финансовых коэффициентов | Компания с большой чистой прибылью здорова? (дрозофила) |
| 11 Управленческий учёт | Границы цифр (момент закрытия · DuPont) · маржинальный доход и точка безубыточности · операционный рычаг и инвестиции в автоматизацию | Автоматизация сделает всё безопаснее? (условно) |

Итог поединков: дрозофила побеждает 5 раз · АбаБот — 2 · условно — 2.

## Структура страницы каждой недели (для непрофессионалов)

3D-башня головного офиса → обложка → герой → для тех, кто впервые (3 строки) → команда лаборатории → почему эта тема → комнаты ①②③ → дашборд → поединок → итоги → финал → указатель знаний → пакет онтологии и библиографии → подвал.

В каждой комнате: одна вещь, которую стоит унести с собой · почему выбран этот метод · блок для ассистента, который боится формул (школьная тема → части формулы → попробуем на цифрах) · В быту | В учёте · диалог комнаты · эксперимент · разбор и границы этой комнаты · свёрнутый код Python · 2 контрольных вопроса.

Каждая страница — один файл, открывается без внешних файлов (шрифты — Google Fonts, 3D — CDN three.js).

## Данные и точность

- Все цифры «Кафе Коё» и примеров компаний — **примерные значения для иллюстрации**, а не реальные данные компаний. Материалы образовательные и не являются консультацией по учёту, налогам или инвестициям.
- Все цифры пересчитаны заново; места, где они отличаются от исходных данных, перечислены в разделе **«Где цифры отличаются от исходных»** внизу каждой страницы.

| Неделя | Исходные данные | Этот курс |
|---|---|---|
| 3 | Из предоплаты за рекламу в 3 млн вон одновременно встречаются варианты «списать 1 млн вон на расходы» и «3 млн вон на 6 месяцев» | Единообразно: равномерно за 6 месяцев (по 500 000 вон в месяц) |
| 4 | Налог на прибыль 1 760 000 вон в учебном файле (workshop-koi-4q.csv, предполагаемая прибыль до налогов 8 000 000 вон) | Прибыль до налогов 3 800 000 вон по проводкам того же файла × 22% = 836 000 вон |
| 8 | Конечный запас по FIFO: 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Конечный запас по LIFO: 8 000 · себестоимость 10 500 · валовая прибыль 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Средневзвешенная цена 88,75 (конечный запас 7 988, себестоимость 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «До 7-го года линейный и ускоренный методы в сумме дают примерно одинаковый результат» | Линейный метод: 30 000 000 ₽, метод уменьшаемого остатка 20%: около 23 709 000 ₽ |
| 9 | Пример предоплаченных расходов: $2 060 000 / 52 × 4 = $160 000 | Около $158 462 (примерно 160 тысяч долларов) |
| 11 | Запас безопасности 16,2 % (по точке безубыточности до округления) | Как в конспекте — 16,2 %, с пояснением расчётной базы внизу |
| 5·8·9·10·11 | Темы недель из программы курса | Берутся темы из фактических конспектов |

## Что ещё не готово

- Неделя 7 (углублённый отчёт о денежных потоках) будет добавлена, когда будет готов конспект (серый этаж в здании).
- Ссылки из практикума на 12 этаже обратно в головной офис пока нет.

## Файлы

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Текст · Ан Санпсон (www.ahnboat.xyz) · генеральный директор M-Robo. Авторские права на имена персонажей, сеттинг и иллюстрации принадлежат Ан Санпсону (как физическому лицу); использование без разрешения не допускается.

---

<a id="vi"></a>

# Phân tích dữ liệu kế toán bằng Python — Phòng nghiên cứu tư vấn kế toán AI

![Phân tích dữ liệu kế toán bằng Python — Các thành viên phòng nghiên cứu quanh mô hình tòa nhà trụ sở P&A Partners](assets/series_key.jpg)

> Đọc báo cáo tài chính và tính các chỉ số doanh nghiệp bằng Python có được không?

Đây là loạt bài viết tạo lại giáo trình "Phân tích dữ liệu kế toán bằng Python" (học kỳ 2 năm 2026) thành **trang giải thích của phòng nghiên cứu dành cho người không chuyên**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu ruồi giấm · AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài, còn các thành viên bí mật X1·X2·X3 ngồi khán đài. Mọi thí nghiệm đều có thể thao tác trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/python-accounting-analytics/index.vi.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Sách thực hành và bài tập:** [Báo cáo lưu chuyển tiền tệ bằng pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — lập báo cáo lưu chuyển tiền tệ theo phương pháp gián tiếp từ báo cáo kết quả kinh doanh và bảng cân đối kế toán bằng pandas, tải CSV công ty theo mã số sinh viên lên Colab để tạo báo cáo lưu chuyển tiền tệ, biểu đồ và chỉ số tài chính, rồi hoàn thiện báo cáo phân tích bằng AI tạo sinh (36 chương, có hướng dẫn bài tập). Thư mục `pandas-cashflow-lab/`, máy tạo `pandas-cashflow-lab/generator.html`

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — Tòa nhà trụ sở P&A Partners (3D)

Màn hình đầu tiên của mọi trang là tòa nhà trụ sở của công ty tư vấn kế toán AI giả định **P&A Partners (Python & Accounting Partners)**. Mỗi tuần là một đội, mỗi đội là một tầng, và mỗi tầng chẩn đoán khách hàng "Café Koi" bằng công cụ của tuần đó.

- **Mục lục (sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn vào một tầng để mở thẻ giới thiệu nhóm; bảng chỉ dẫn từng tầng bên phải giúp bạn lên tầng đó ngay.
- **Trang tuần:** Tầng đó được tách ra khỏi tòa nhà và trở thành mặt bằng tầng. Mỗi phòng là một mục của trang đó (bàn tiếp tân = tóm tắt 3 dòng, phòng ①②③ = các mục, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, phòng tài liệu).

| tầng | nhóm | trang |
|---|---|---|
| R | Vườn trên mái | — |
| 12F | Phòng thực hành lập báo cáo lưu chuyển tiền tệ tự động | [Báo cáo lưu chuyển tiền tệ bằng pandas](pandas-cashflow-lab/) (giáo án thực hành) |
| 11F | Phòng kế toán quản trị | [11 Kế toán quản trị — Từ giới hạn của con số đến quyết định](11_managerial_accounting.vi.html) |
| 10F | Phòng chẩn đoán lưu chuyển tiền tệ và tỷ số tài chính | [10 Báo cáo lưu chuyển tiền tệ và phân tích tài chính](10_cashflow_ratios.vi.html) |
| 9F | Tổ phân tích vòng quay | [09 Ôn lại báo cáo tài chính — Vòng quay và chênh lệch thời điểm](09_turnover_review.vi.html) |
| 8F | Nhóm xem lại bảng cân đối kế toán | [08 Xem lại bảng cân đối kế toán](08_balance_sheet_review.vi.html) |
| 7F | Nhóm dòng tiền nâng cao | Tuần 7 · Đang chuẩn bị |
| 6M | Phòng ôn giữa kỳ | [Tóm tắt ôn tập giữa kỳ và câu đố](06m_midterm_review.vi.html) |
| 5F | Phòng phân tích dữ liệu | [05 Cơ bản Python — Bốn cái thùng](05_python_basics.vi.html) |
| 4F | Nhóm tài sản·thuế | [04 Tài sản và thuế](04_fixed_assets_tax.vi.html) |
| 3F | Đội chẩn đoán mua·chi phí | [03 Mua hàng và chi phí](03_payables_prepaid.vi.html) |
| 2F | Đội Doanh thu · Hàng tồn | [02 Doanh thu và tồn kho](02_revenue_inventory.vi.html) |
| 1F | Đội chẩn đoán cơ bản | [01 Khái niệm cơ bản của kế toán tài chính và thông tin kế toán](01_accounting_basics.vi.html) |
| L | Sảnh · phòng tiếp khách | [Mục lục](index.vi.html) |

Hình 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải.

## Cấu trúc (10 trang + mục lục + thực hành 12 tầng)

| trang | Mục ① ② ③ | Đối đầu (kết quả) |
|---|---|---|
| 01 Cơ bản kế toán | Phương trình kế toán · cơ sở dồn tích · bảng cân đối thử và báo cáo tài chính | Số dư tài khoản có phải là lợi nhuận? (Ruồi giấm) |
| 02 Doanh thu · tồn kho | Phải thu khách hàng · dự phòng nợ xấu · giá vốn hàng bán và tồn kho | Doanh thu lớn là thắng? (Ruồi giấm) |
| 03 Mua hàng · chi phí | Phải trả người bán và điều kiện thanh toán · chi phí trả trước · chi phí cố định và biến đổi | Mua chịu không chiết khấu, trả ngay? (AbaBot) |
| 04 Tài sản · thuế | Khấu hao đường thẳng · số dư giảm dần · thuế thu nhập doanh nghiệp và lợi nhuận ròng | Tính luôn tiền lò nướng thành chi phí một lần? (Ruồi giấm) |
| 05 Cơ bản Python | list·dict · array·DataFrame · đếm nhóm và vẽ đồ thị | Trung bình hay trung vị? (Ruồi giấm) |
| 06M Kiểm tra giữa kỳ | Phần 1 tóm tắt · Phần 2 bộ đề 20 câu · Phần 3 5 bài tính nghiệp vụ | — |
| 08 Xem lại bảng cân đối kế toán | Đánh giá hàng tồn kho · chi phí vốn hóa · so sánh khấu hao đường thẳng và số dư giảm dần | Phương pháp đánh giá tồn kho làm lợi nhuận lớn hơn? (có điều kiện) |
| 09 Vòng quay | Vòng quay phải thu · vòng quay hàng tồn kho · chênh lệch thời điểm | Rút ngắn số ngày quay vòng tồn kho? (AbaBot) |
| 10 Dòng tiền · tỷ số tài chính | Phương pháp trực tiếp · gián tiếp · tám tỷ số tài chính | Công ty lãi ròng lớn thì khỏe mạnh? (Ruồi giấm) |
| 11 Kế toán quản trị | Giới hạn của con số (thời điểm chốt sổ · DuPont) · lợi nhuận đóng góp và điểm hòa vốn · đòn bẩy kinh doanh và đầu tư tự động hóa | Tự động hóa có an toàn hơn không? (có điều kiện) |

Kết quả đối đầu: Ruồi giấm thắng 5 · AbaBot thắng 2 · có điều kiện 2.

## Cấu trúc mỗi trang tuần (dành cho người không chuyên)

Tòa nhà trụ sở 3D → bìa → phần mở đầu → cho người mới (3 dòng) → thành viên phòng nghiên cứu → vì sao chọn chủ đề này → mục ①②③ → bảng điều khiển toàn cảnh → đối đầu → tổng kết → lời kết → chỉ mục tri thức → gói bản thể học · thư mục → chân trang.

Mỗi mục: Một điều cần mang theo · Vì sao dùng phương pháp này · hộp để trợ lý ngại công thức hỏi thay bạn (đơn vị toán học ở trường → mảnh công thức → thử bằng con số) · Trong đời thường | Trong kế toán · hội thoại của mục · thí nghiệm · lời giải và giới hạn của mục · mã Python gấp lại · 2 câu hỏi kiểm tra.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (phông chữ từ Google Fonts, 3D từ CDN three.js).

## Dữ liệu và độ chính xác

- Các con số của Cà phê Koi và công ty ví dụ đều là **giá trị ví dụ minh họa**, không phải dữ liệu doanh nghiệp thật. Đây là tài liệu giáo dục, không phải tư vấn kế toán, thuế hay đầu tư.
- Mọi con số đều đã được tính lại; những chỗ khác với dữ liệu gốc được ghi trong **"Chỗ đã viết khác với dữ liệu gốc"** ở chân trang mỗi trang.

| Tuần | Dữ liệu gốc | Chuỗi này |
|---|---|---|
| 3 | Trong 3 triệu won chi phí quảng cáo trả trước có "ghi nhận 1 triệu won vào chi phí" và "3 triệu won / 6 tháng" cùng xuất hiện | Thống nhất chia đều 6 tháng (500 nghìn won/tháng) |
| 4 | Thuế thu nhập doanh nghiệp 1.76 triệu won của dữ liệu thực hành (workshop-koi-4q.csv) (giả định lợi nhuận trước thuế 8 triệu won) | Lợi nhuận trước thuế 3.8 triệu won tính từ bút toán của cùng dữ liệu × 22% = 0.836 triệu won |
| 8 | Hàng tồn kho cuối kỳ theo FIFO 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Hàng tồn kho cuối kỳ theo LIFO 8,000 · giá vốn hàng bán 10,500 · lợi nhuận gộp 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Đơn giá bình quân 88.75 (hàng tồn kho cuối kỳ 7,988, giá vốn hàng bán 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Nhìn đến năm thứ 7 thì tổng khấu hao đường thẳng và số dư giảm dần gần bằng nhau" | Phương pháp đường thẳng 30.000.000 won, phương pháp số dư giảm dần 20% khoảng 23.709.000 won |
| 9 | Ví dụ chi phí trả trước $2,060,000 / 52 × 4 = $160,000 | Khoảng $158,462 (khoảng 160 nghìn đô la) |
| 11 | Biên an toàn 16,2% (theo doanh thu hòa vốn trước làm tròn) | Ghi 16,2% như giáo án và nêu rõ cơ sở tính ở chân trang |
| 5·8·9·10·11 | Chủ đề tuần trong đề cương giảng dạy | Theo chủ đề của giáo án thực tế |

## Chưa có

- Tuần 7 (dòng tiền nâng cao) sẽ được thêm khi giáo án sẵn sàng (tầng màu xám của tòa nhà).
- Chưa có liên kết quay lại tòa nhà trụ sở từ giáo án thực hành 12 tầng.

## Tệp

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo. Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun (cá nhân) và không được sử dụng khi chưa có sự cho phép.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Pythonと会計データ分析 — AI会計コンサルティング研究室

![Pythonと会計データ分析 — P&Aパートナーズ本社タワーの模型を囲む研究室の仲間たち](assets/series_key.jpg)

> 財務諸表を読み、Pythonで企業の価値を計算できるだろうか？

大学講義「Pythonと会計データ分析」（2026年度後期）の教材を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、非公開の仲間X1・X2・X3が傍聴席を担当します。すべての実験をブラウザで直接動かして確かめられます。

- **すぐ見る:** https://adminmrobo.github.io/python-accounting-analytics/index.ja.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **実習・課題の本:** [pandasで作るキャッシュフロー計算書](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 損益計算書・貸借対照表から間接法のキャッシュフロー計算書をpandasで作り、学籍番号で作った会社のCSVをColabに上げてキャッシュフロー計算書・グラフ・財務比率を作り、生成AIで分析レポートまで（36話、課題案内を含む）。フォルダ`pandas-cashflow-lab/`、生成機`pandas-cashflow-lab/generator.html`

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開く。
- 言語版のファイルは`名前.言語コード.html`の形式。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — P&A パートナーズ本社タワー（3D）

どのページの最初の画面も、架空の AI 会計コンサルティング会社 **P&A パートナーズ（Python & Accounting Partners）** の本社タワーです。週ごとに一つのチーム、チームごとに一つの階があり、各階では顧客企業「カフェ・コイ」をその週のツールで診断します。

- **目次（ロビー）：** 建物全体を3Dで見せます。階を押すとチームの案内カードが開き、右の階別案内板からそのまま上がれます。
- **週のページ：** その階が建物の外に取り出され、階の平面図になります。部屋がそのページのスペースです（案内デスク＝3行要約、部屋①②③＝スペース、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。

| 階 | チーム | ページ |
|---|---|---|
| R | 屋上庭園 | — |
| 12F | キャッシュフロー表自動化実習室 | [pandas で作るキャッシュフロー表](pandas-cashflow-lab/)（実習講義案） |
| 11F | 管理会計チーム | [11 管理会計 — 数字の限界から意思決定まで](11_managerial_accounting.ja.html) |
| 10F | キャッシュフロー・財務比率診断室 | [10 キャッシュフロー表と財務分析](10_cashflow_ratios.ja.html) |
| 9F | 回転率分析チーム | [09 財務諸表レビュー — 回転率と時点の違い](09_turnover_review.ja.html) |
| 8F | 貸借対照表レビューチーム | [08 貸借対照表を見直す](08_balance_sheet_review.ja.html) |
| 7F | キャッシュフロー応用チーム | 7週目 · 準備中 |
| 6M | 中間点検ラウンジ | [中間まとめと小テスト](06m_midterm_review.ja.html) |
| 5F | データ分析室 | [05 Python の基礎 — 四つの器](05_python_basics.ja.html) |
| 4F | 資産・税務チーム | [04 資産と税金](04_fixed_assets_tax.ja.html) |
| 3F | 仕入・費用診断チーム | [03 仕入と費用](03_payables_prepaid.ja.html) |
| 2F | 売上・在庫診断チーム | [02 売上と在庫](02_revenue_inventory.ja.html) |
| 1F | 基礎診断チーム | [01 財務会計の基礎概念と会計情報](01_accounting_basics.ja.html) |
| L | ロビー · 顧客応接室 | [目次](index.ja.html) |

3D は three.js（jsdelivr CDN）で描画します。読み込めなくても右の案内板だけで移動できます。

## 構成（10ページ＋目次＋12階の実習）

| ページ | スペース ① ② ③ | 対決（結果） |
|---|---|---|
| 01 会計の基礎 | 会計等式・発生主義・試算表と財務諸表 | 預金残高がそのまま儲けだろうか？（ショウジョウバエ） |
| 02 売上・在庫 | 売掛金・貸倒引当金・売上原価と在庫 | 売上が大きい方が勝ちだろうか？（ショウジョウバエ） |
| 03 仕入・費用 | 買掛金と支払条件・前払費用・固定費と変動費 | 割引のない掛け買い、すぐ払うべき？（アバボット） |
| 04 資産・税金 | 定額法・定率法・法人税と純利益 | オーブン代を一度に費用へ？（ショウジョウバエ） |
| 05 Python の基礎 | list・dict・array・DataFrame・数えて描く | 平均か中央値か？（ショウジョウバエ） |
| 06M 中間点検 | 第1部まとめ・第2部 小テスト20問・第3部 業務計算5問 | — |
| 08 貸借対照表レビュー | 在庫の評価・資本的支出・定額と定率の比較 | 利益が大きくなる在庫評価法は？（条件付き） |
| 09 回転率 | 売掛金回転率・在庫回転率・時点の違い | 在庫回転期間を短くすべき？（アバボット） |
| 10 キャッシュフロー・財務比率 | 直接法・間接法・財務比率8つ | 純利益が大きい会社は健全だろうか？（ショウジョウバエ） |
| 11 管理会計 | 数字の限界（決算時点・DuPont）・貢献利益と損益分岐点・営業レバレッジと自動化投資 | 自動化すればより安全になるか？（条件付き） |

対決の結果はショウジョウバエの勝ち 5・アバボットの勝ち 2・条件付き 2 です。

## 各週ページの構造（非専門家向け）

3D本社タワー → 表紙 → ヒーロー → はじめての方へ（3行） → 研究室の仲間 → なぜこのテーマか → スペース ①②③ → ひと目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

スペースごとに：持ち帰る一つのこと・なぜこの方法か・数式が苦手な助手が代わりに聞く箱（学校の数学の単元 → 式のパーツ → 数字で試す）・身近にたとえると | 会計では · スペースの対話 · 実験 · 解き方とこのスペースの限界 · 折りたたんだ Python コード · 確認クイズ2問。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントは Google Fonts、3D は three.js CDN）。

## データと正確さ

- カフェ・コイと例の会社の数字はすべて **説明用の例示値** で、実際の企業データではありません。教育用であり、会計・税務・投資の助言ではありません。
- 数字はすべて計算し直し、元資料と違う箇所は各ページのフッターの **「元資料と違えて書いた箇所」** に記しました。

| 週 | 元資料 | このシリーズ |
|---|---|---|
| 3 | 広告費の前払い300万ウォンのうち「100万ウォンを費用化」と「300万ウォン / 6か月」が併記されている | 6か月均等（月50万ウォン）に統一 |
| 4 | 実習資料（workshop-koi-4q.csv）の法人税176万ウォン（税引前利益800万ウォンと仮定） | 同資料の仕訳から計算した税引前利益380万ウォン × 22% = 83.6万ウォン |
| 8 | 先入先出法の期末在庫 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 後入先出法の期末在庫 8,000・売上原価 10,500・売上総利益 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 平均法の単価 88.75（期末在庫 7,988、売上原価 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「7年目まで見れば定額法と定率法の合計は似る」 | 定額法 3,000万ウォン、定率法 20% 約 2,370.9万ウォン |
| 9 | 前払費用の例 $2,060,000 / 52 × 4 = $160,000 | 約 $158,462（約16万ドル） |
| 11 | 安全余裕率 16.2%（四捨五入前の損益分岐売上高基準） | 教案どおり 16.2% と書き、フッターに計算基準を明記 |
| 5·8·9·10·11 | 講義計画書の週のテーマ | 実際の教案のテーマに従う |

## まだないもの

- 7週目（キャッシュフロー表応用）は、教案が用意でき次第追加します（建物のグレーの階）。
- 12階の実習講義案から本社タワーへ戻るリンクはまだありません。

## ファイル

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## もう一度ビルドする

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

執筆 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表。キャラクター名・設定・絵の著作権は安相善（個人）にあり、許可なく使用できません。

---

<a id="en"></a>

# Python and Accounting Data Analytics — AI Accounting Consulting Lab

![Python and Accounting Data Analytics — lab members around the model of P&A Partners headquarters tower](assets/series_key.jpg)

> Can you read financial statements and calculate a company's value with Python?

This series is a **lab commentary page for non-majors**, rebuilt from the course materials of the university course "Python and Accounting Data Analytics" (2026, Semester 2). The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead; in showdowns, interns Sia and Moa act as judges, and secret members X1, X2, X3 sit in the audience. All experiments can be run directly in the browser.

- **Go to the page:** https://adminmrobo.github.io/python-accounting-analytics/index.en.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Practice and assignment book:** [Cash flow statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement from the income statement and balance sheet using pandas, upload the CSV of a company created from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series is available in the original Korean and six translated languages.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: On first visiting the Korean page, if your browser language is a supported one, you are moved to that language's version. Opening a translated address opens it as-is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Start here](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — P&A Partners headquarters tower (3D)

The first screen of every page is the headquarters tower of **P&A Partners (Python & Accounting Partners)**, a fictional AI accounting consulting firm. Each week is one team, each team is one floor, and on every floor the client **Cafe Koi** is diagnosed with that week's tool.

- **Index (lobby):** Shows the whole building in 3D. Click a floor to open the team card; the floor directory on the right takes you straight up to it.
- **Week page:** The floor is lifted out of the building and becomes a floor plan. The rooms are the page's sections (front desk = 3-line summary, rooms ①②③ = sections, situation room = dashboard, showdown hall, cleanup desk, archive).

| floor | team | page |
|---|---|---|
| R | Rooftop garden | — |
| 12F | Cash flow statement automation lab | [Building a cash flow statement with pandas](pandas-cashflow-lab/) (lab handout) |
| 11F | Managerial accounting team | [11 Managerial accounting — from the limits of numbers to decisions](11_managerial_accounting.en.html) |
| 10F | Cash flow & financial ratio diagnosis room | [10 Cash flow statement and financial analysis](10_cashflow_ratios.en.html) |
| 9F | Turnover analysis team | [09 Reviewing financial statements — turnover and timing differences](09_turnover_review.en.html) |
| 8F | Balance sheet review team | [08 Balance sheet, revisited](08_balance_sheet_review.en.html) |
| 7F | Advanced cash flow team | Week 7 · in preparation |
| 6M | Midterm check lounge | [Midterm summary and quiz](06m_midterm_review.en.html) |
| 5F | Data analysis lab | [05 Python basics — four containers](05_python_basics.en.html) |
| 4F | Assets & tax team | [04 Assets and taxes](04_fixed_assets_tax.en.html) |
| 3F | Purchasing & Cost Diagnostics Team | [03 Purchases and expenses](03_payables_prepaid.en.html) |
| 2F | Sales & inventory diagnosis team | [02 Sales and inventory](02_revenue_inventory.en.html) |
| 1F | Basics diagnosis team | [01 Financial accounting basics and accounting information](01_accounting_basics.en.html) |
| L | Lobby · client reception room | [Index](index.en.html) |

The 3D view is drawn with three.js (jsDelivr CDN). If it fails to load, you can still navigate using the directory panel on the right.

## Contents (10 pages + index + 12-floor lab)

| page | Rooms ① ② ③ | Showdown (results) |
|---|---|---|
| 01 Accounting basics | Accounting equation · accrual basis · trial balance and financial statements | Is the bank balance the money you've earned? (Fruit Fly) |
| 02 Sales and inventory | Accounts receivable · allowance for doubtful accounts · cost of sales and inventory | Does the bigger sales figure win? (Fruit Fly) |
| 03 Purchases and expenses | Accounts payable and payment terms · prepaid expenses · fixed and variable costs | Pay the no-discount credit purchase right away? (AbaBot) |
| 04 Assets and taxes | Straight-line · declining balance · corporate tax and net income | Expense the oven cost all at once? (Fruit Fly) |
| 05 Python basics | list and dict · array and DataFrame · counting by groups and charts | Is it the mean or the median? (Fruit Fly) |
| 06M Midterm check | Part 1 summary · Part 2 problem set of 20 questions · Part 3 five work calculations | — |
| 08 Balance sheet review | Inventory valuation · capital expenditure · straight-line vs. declining balance comparison | Which inventory valuation method gives higher profit? (conditional) |
| 09 Turnover | Receivables turnover · inventory turnover · timing differences | Should you shorten the inventory turnover period? (AbaBot) |
| 10 Cash flow and financial ratios | Direct method · indirect method · eight financial ratios | Is a company with high net income healthy? (Fruit Fly) |
| 11 Managerial accounting | Limits of numbers (closing timing · DuPont) · contribution margin and break-even · operating leverage and automation investment | Will automation make it safer? (conditional) |

The showdown results are Fruit Fly wins 5 · AbaBot wins 2 · conditional 2.

## Structure of each week's page (for non-specialists)

3D headquarters tower → cover → hero → for first-time visitors (3 lines) → lab members → why this topic → rooms ①②③ → dashboard at a glance → showdown → summary → outro → knowledge index → ontology & bibliography package → footer.

In each room: one takeaway · why this method · a box where the assistant, who struggles with formulas, asks for help (school math unit → formula pieces → try it with numbers) · in everyday terms | in accounting terms · room conversation · experiment · worked solution and this room's limits · collapsed Python code · two check questions.

Each page is a single file and opens without external files (fonts from Google Fonts, 3D from the three.js CDN).

## Data and accuracy

- All figures for Cafe Koi and the sample company are **illustrative example values** and not real company data. This is for education only and is not accounting, tax, or investment advice.
- All numbers were recalculated; where they differ from the source, this is noted in the footer of each page under **"Where I wrote differently from the source"**.

| Week | Source | This series |
|---|---|---|
| 3 | Of the 3,000,000 won prepaid advertising, both "1,000,000 won expensed" and "3,000,000 won / 6 months" appear | Unified to 6-month even allocation (500,000 won per month) |
| 4 | Corporate tax of 1,760,000 won in the lab material (assuming pre-tax income of 8,000,000 won) | Pre-tax income of 3,800,000 won calculated from journal entries in the same material × 22% = 836,000 won |
| 8 | FIFO ending inventory 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO ending inventory 8,000 · cost of sales 10,500 · gross profit 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Average-cost unit price 88.75 (ending inventory 7,988, cost of sales 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Looking over seven years, straight-line and declining balance totals are similar" | Straight-line method 30,000,000 KRW; declining balance at 20% about 23,709,000 KRW |
| 9 | Prepaid expense example $2,060,000 / 52 × 4 = $160,000 | About $158,462 (about 160 thousand dollars) |
| 11 | Margin of safety 16.2% (based on break-even sales before rounding) | Recorded as 16.2% as in the handout, with the calculation basis stated in the footer |
| 5·8·9·10·11 | Weekly topics in the course plan | Follows the topics of the actual handouts |

## Not yet available

- Week 7 (advanced cash flow statement) will be added once its handout is ready (the gray floor in the building).
- The link back to the headquarters tower from the 12-floor lab handout does not exist yet.

## Files

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. The copyright to the character names, settings, and illustrations belongs to Ahn Sangsun (individual) and may not be used without permission.

---

<a id="zh"></a>

# Python and Accounting Data Analysis — AI Accounting Consulting Lab

![Python and Accounting Data Analysis — lab members around the P&A Partners headquarters tower model](assets/series_key.jpg)

> Can you read financial statements and compute a company's value with Python?

This series is a **research-lab guide for non-majors** rebuilt from the course material of the university class "Python and Accounting Data Analysis" (2026 Spring). The professor, assistant (Haru), fruit-fly researcher, and Abacus Bot lead the show; in the showdowns the interns Sia and Moa act as judges, and unreleased members X1, X2, X3 take the gallery seats. Every experiment can be run directly in your browser.

- **Open directly:** https://adminmrobo.github.io/python-accounting-analytics/index.zh.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Practice and assignment book:** [Cash Flow Statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement with pandas from the income statement and balance sheet, upload the CSV of a company built from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on first visiting the Korean page, if your browser language is a supported language, it moves to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即查看](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 首页 — P&A Partners 总部大楼（3D）

每个页面的首屏都是虚构的 AI 会计咨询公司 **P&A Partners（Python & Accounting Partners）** 的总部大楼。每个周次对应一个团队，每个团队对应一层，每层都用客户「Cafe Koi」作为该周的工具进行诊断。

- **目录（大厅）：** 以 3D 显示整栋大楼。点击某层会打开团队介绍卡片，也可以通过右侧的楼层指示牌直接上楼。
- **周次页面：** 该层会从楼中取出，变成楼层平面图。房间即该页面的分区（咨询台=三行摘要，房间①②③=分区，指挥室=仪表盘，对决厅，整理台，资料室）。

| 层 | 团队 | 页 |
|---|---|---|
| R | 屋顶花园 | — |
| 12F | 现金流量表自动化实训室 | [用pandas制作现金流量表](pandas-cashflow-lab/)（实习讲义） |
| 11F | 管理会计团队 | [11 管理会计 — 从数字的局限到决策](11_managerial_accounting.zh.html) |
| 10F | 现金流与财务比率诊断室 | [10 现金流量表与财务分析](10_cashflow_ratios.zh.html) |
| 9F | 周转率分析组 | [09 财务报表Review — 周转率与时点差异](09_turnover_review.zh.html) |
| 8F | 资产负债表复盘团队 | [08 资产负债表重温](08_balance_sheet_review.zh.html) |
| 7F | 现金流进阶团队 | 第 7 周 · 筹备中 |
| 6M | 期中复习休息室 | [期中总结与测验](06m_midterm_review.zh.html) |
| 5F | 数据分析室 | [05 Python基础 — 四种容器](05_python_basics.zh.html) |
| 4F | 资产·税务团队 | [04 资产与税务](04_fixed_assets_tax.zh.html) |
| 3F | 采购·费用诊断组 | [03 采购与费用](03_payables_prepaid.zh.html) |
| 2F | 销售·库存诊断团队 | [02 销售与存货](02_revenue_inventory.zh.html) |
| 1F | 基础诊断团队 | [01 财务会计基础概念与会计信息](01_accounting_basics.zh.html) |
| L | 大厅 · 客户接待室 | [目录](index.zh.html) |

3D 由 three.js（jsDelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能正常导航。

## 结构（10 页 + 目录 + 12 层实训）

| 页 | 房间 ① ② ③ | 对决（结果） |
|---|---|---|
| 01 会计基础 | 会计等式 · 权责发生制 · 试算表与财务报表 | 银行存款余额就是赚到的钱吗？（果蝇研究员） |
| 02 销售·库存 | 应收账款 · 坏账准备 · 销售成本与库存 | 销售额大的一方就赢了吗？（果蝇研究员） |
| 03 进货·费用 | 应付账款与付款条件 · 预付费用 · 固定成本与变动成本 | 无折扣的赊购，要马上付吗？（算盘宝） |
| 04 资产·税务 | 直线法 · 余额递减法 · 企业所得税与净利润 | 烤箱费一次性计入费用？（果蝇研究员） |
| 05 Python 基础 | list·dict · array·DataFrame · 分组计数与作图 | 该用平均数还是中位数？（果蝇研究员） |
| 06M 期中复习 | 第一部分摘要 · 第二部分 20 题练习 · 第三部分 5 道业务计算题 | — |
| 08 资产负债表复盘 | 存货计价 · 资本性支出 · 直线法与余额递减法比较 | 哪种存货计价方法利润最大？（有条件） |
| 09 周转率 | 应收账款周转率 · 存货周转率 · 时点差异 | 要缩短存货周转天数吗？（算盘宝） |
| 10 现金流·财务比率 | 直接法 · 间接法 · 八种财务比率 | 净利润高的公司就健康吗？（果蝇研究员） |
| 11 管理会计 | 数字的局限（结算时点·杜邦分析）· 贡献边际与盈亏平衡 · 经营杠杆与自动化投资 | 自动化就一定更安全吗？（有条件） |

对决结果为：果蝇研究员胜 5 · 算盘宝胜 2 · 有条件 2。

## 各周页面的结构（面向非专业读者）

3D 总部大楼 → 封面 → 首屏 → 致初次来访者（三行）→ 研究室成员 → 为何选这个主题 → 房间①②③ → 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个房间包含：带走的一点 · 为何用这个方法 · 为不擅长公式的助手代问的框（学校数学单元 → 式子拆解 → 用数字试算）· 用日常来比喻 | 会计上的含义 · 房间对话 · 实验 · 解答与本房间的局限 · 折叠的 Python 代码 · 两道随堂测验。

每个页面都是单一文件，无需外部文件即可打开（字体来自 Google Fonts，3D 来自 three.js CDN）。

## 数据与准确性

- Cafe Koi 与示例公司的数字均为**仅供说明的示例值**，并非真实企业数据。本内容仅供教育用途，不构成会计、税务或投资建议。
- 所有数字均已重新计算。与原始数据不同之处，已记录在各页页脚的「与原始数据不同之处」中。

| 周次 | 原始数据 | 本系列 |
|---|---|---|
| 3 | 广告费预付 300 万韩元中，同时出现「100 万韩元计入费用」和「300 万韩元 / 6 个月」两种写法 | 统一为 6 个月平均摊销（每月 50 万韩元） |
| 4 | 实训资料（workshop-koi-4q.csv）中的企业所得税 176 万韩元（假设税前利润 800 万韩元） | 按同一资料分录计算的税前利润 380 万韩元 × 22% = 83.6 万韩元 |
| 8 | 先进先出法期末存货 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 后进先出法期末存货 8,000 · 销售成本 10,500 · 毛利 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 加权平均法单价 88.75（期末存货 7,988，销售成本 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「看到第 7 年，直线法与余额递减法合计大致相同」 | 直线法 3,000 万韩元，余额递减法（20%）约 2,370.9 万韩元 |
| 9 | 预付费用示例 $2,060,000 / 52 × 4 = $160,000 | 约 $158,462（约 16 万美元） |
| 11 | 安全边际率 16.2%（以未取整的盈亏平衡销售额为基础） | 与教案一致写作 16.2%，并在页脚说明计算依据 |
| 5·8·9·10·11 | 课程大纲中的周次主题 | 以实际教案的主题为准 |

## 尚未完成的部分

- 第 7 周（现金流量表进阶）待教案准备好后补充（大楼中的灰色层）。
- 12 层实训讲义中尚无返回总部大楼的链接。

## 文件

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

撰文 · 安相善（www.ahnboat.xyz）· M-Robo 公司 CEO。角色名称、设定与插图的版权归安相善（个人）所有，未经许可不得使用。

---

<a id="ja"></a>

# Pythonと会計データ分析 — AI会計コンサルティング研究室

![Pythonと会計データ分析 — P&Aパートナーズ本社タワーの模型を囲む研究室の仲間たち](assets/series_key.jpg)

> 財務諸表を読み、Pythonで企業の価値を計算できるだろうか？

大学講義「Pythonと会計データ分析」（2026年度後期）の教材を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、非公開の仲間X1・X2・X3が傍聴席を担当します。すべての実験をブラウザで直接動かして確かめられます。

- **すぐ見る:** https://adminmrobo.github.io/python-accounting-analytics/index.ja.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **実習・課題の本:** [pandasで作るキャッシュフロー計算書](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 損益計算書・貸借対照表から間接法のキャッシュフロー計算書をpandasで作り、学籍番号で作った会社のCSVをColabに上げてキャッシュフロー計算書・グラフ・財務比率を作り、生成AIで分析レポートまで（36話、課題案内を含む）。フォルダ`pandas-cashflow-lab/`、生成機`pandas-cashflow-lab/generator.html`

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開く。
- 言語版のファイルは`名前.言語コード.html`の形式。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — P&A パートナーズ本社タワー（3D）

どのページの最初の画面も、架空の AI 会計コンサルティング会社 **P&A パートナーズ（Python & Accounting Partners）** の本社タワーです。週ごとに一つのチーム、チームごとに一つの階があり、各階では顧客企業「カフェ・コイ」をその週のツールで診断します。

- **目次（ロビー）：** 建物全体を3Dで見せます。階を押すとチームの案内カードが開き、右の階別案内板からそのまま上がれます。
- **週のページ：** その階が建物の外に取り出され、階の平面図になります。部屋がそのページのスペースです（案内デスク＝3行要約、部屋①②③＝スペース、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。

| 階 | チーム | ページ |
|---|---|---|
| R | 屋上庭園 | — |
| 12F | キャッシュフロー表自動化実習室 | [pandas で作るキャッシュフロー表](pandas-cashflow-lab/)（実習講義案） |
| 11F | 管理会計チーム | [11 管理会計 — 数字の限界から意思決定まで](11_managerial_accounting.ja.html) |
| 10F | キャッシュフロー・財務比率診断室 | [10 キャッシュフロー表と財務分析](10_cashflow_ratios.ja.html) |
| 9F | 回転率分析チーム | [09 財務諸表レビュー — 回転率と時点の違い](09_turnover_review.ja.html) |
| 8F | 貸借対照表レビューチーム | [08 貸借対照表を見直す](08_balance_sheet_review.ja.html) |
| 7F | キャッシュフロー応用チーム | 7週目 · 準備中 |
| 6M | 中間点検ラウンジ | [中間まとめと小テスト](06m_midterm_review.ja.html) |
| 5F | データ分析室 | [05 Python の基礎 — 四つの器](05_python_basics.ja.html) |
| 4F | 資産・税務チーム | [04 資産と税金](04_fixed_assets_tax.ja.html) |
| 3F | 仕入・費用診断チーム | [03 仕入と費用](03_payables_prepaid.ja.html) |
| 2F | 売上・在庫診断チーム | [02 売上と在庫](02_revenue_inventory.ja.html) |
| 1F | 基礎診断チーム | [01 財務会計の基礎概念と会計情報](01_accounting_basics.ja.html) |
| L | ロビー · 顧客応接室 | [目次](index.ja.html) |

3D は three.js（jsdelivr CDN）で描画します。読み込めなくても右の案内板だけで移動できます。

## 構成（10ページ＋目次＋12階の実習）

| ページ | スペース ① ② ③ | 対決（結果） |
|---|---|---|
| 01 会計の基礎 | 会計等式・発生主義・試算表と財務諸表 | 預金残高がそのまま儲けだろうか？（ショウジョウバエ） |
| 02 売上・在庫 | 売掛金・貸倒引当金・売上原価と在庫 | 売上が大きい方が勝ちだろうか？（ショウジョウバエ） |
| 03 仕入・費用 | 買掛金と支払条件・前払費用・固定費と変動費 | 割引のない掛け買い、すぐ払うべき？（アバボット） |
| 04 資産・税金 | 定額法・定率法・法人税と純利益 | オーブン代を一度に費用へ？（ショウジョウバエ） |
| 05 Python の基礎 | list・dict・array・DataFrame・数えて描く | 平均か中央値か？（ショウジョウバエ） |
| 06M 中間点検 | 第1部まとめ・第2部 小テスト20問・第3部 業務計算5問 | — |
| 08 貸借対照表レビュー | 在庫の評価・資本的支出・定額と定率の比較 | 利益が大きくなる在庫評価法は？（条件付き） |
| 09 回転率 | 売掛金回転率・在庫回転率・時点の違い | 在庫回転期間を短くすべき？（アバボット） |
| 10 キャッシュフロー・財務比率 | 直接法・間接法・財務比率8つ | 純利益が大きい会社は健全だろうか？（ショウジョウバエ） |
| 11 管理会計 | 数字の限界（決算時点・DuPont）・貢献利益と損益分岐点・営業レバレッジと自動化投資 | 自動化すればより安全になるか？（条件付き） |

対決の結果はショウジョウバエの勝ち 5・アバボットの勝ち 2・条件付き 2 です。

## 各週ページの構造（非専門家向け）

3D本社タワー → 表紙 → ヒーロー → はじめての方へ（3行） → 研究室の仲間 → なぜこのテーマか → スペース ①②③ → ひと目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

スペースごとに：持ち帰る一つのこと・なぜこの方法か・数式が苦手な助手が代わりに聞く箱（学校の数学の単元 → 式のパーツ → 数字で試す）・身近にたとえると | 会計では · スペースの対話 · 実験 · 解き方とこのスペースの限界 · 折りたたんだ Python コード · 確認クイズ2問。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントは Google Fonts、3D は three.js CDN）。

## データと正確さ

- カフェ・コイと例の会社の数字はすべて **説明用の例示値** で、実際の企業データではありません。教育用であり、会計・税務・投資の助言ではありません。
- 数字はすべて計算し直し、元資料と違う箇所は各ページのフッターの **「元資料と違えて書いた箇所」** に記しました。

| 週 | 元資料 | このシリーズ |
|---|---|---|
| 3 | 広告費の前払い300万ウォンのうち「100万ウォンを費用化」と「300万ウォン / 6か月」が併記されている | 6か月均等（月50万ウォン）に統一 |
| 4 | 実習資料（workshop-koi-4q.csv）の法人税176万ウォン（税引前利益800万ウォンと仮定） | 同資料の仕訳から計算した税引前利益380万ウォン × 22% = 83.6万ウォン |
| 8 | 先入先出法の期末在庫 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 後入先出法の期末在庫 8,000・売上原価 10,500・売上総利益 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 平均法の単価 88.75（期末在庫 7,988、売上原価 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「7年目まで見れば定額法と定率法の合計は似る」 | 定額法 3,000万ウォン、定率法 20% 約 2,370.9万ウォン |
| 9 | 前払費用の例 $2,060,000 / 52 × 4 = $160,000 | 約 $158,462（約16万ドル） |
| 11 | 安全余裕率 16.2%（四捨五入前の損益分岐売上高基準） | 教案どおり 16.2% と書き、フッターに計算基準を明記 |
| 5·8·9·10·11 | 講義計画書の週のテーマ | 実際の教案のテーマに従う |

## まだないもの

- 7週目（キャッシュフロー表応用）は、教案が用意でき次第追加します（建物のグレーの階）。
- 12階の実習講義案から本社タワーへ戻るリンクはまだありません。

## ファイル

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## もう一度ビルドする

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

執筆 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表。キャラクター名・設定・絵の著作権は安相善（個人）にあり、許可なく使用できません。

---

<a id="uz"></a>

# Python va buxgalteriya ma'lumotlarini tahlil qilish — AI buxgalteriya maslahat laboratoriyasi

![Python va buxgalteriya ma'lumotlarini tahlil qilish — P&A Partners bosh ofisi modelini o'rab turgan laboratoriya xodimlari](assets/series_key.jpg)

> Moliyaviy hisobotni o'qib, Python bilan kompaniya qiymatini hisoblash mumkinmi?

Universitet kursi "Python va buxgalteriya ma'lumotlarini tahlil qilish" (2026-yil, 2-semestr) darsligini **bakalavr bo'lmagan o'quvchilar uchun laboratoriya sharhi** ko'rinishida qayta yaratilgan seriyasi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · Hisob-kitob robot boshqaradi; bellashuvda stajyor Sia va Moa hakam, ko'rinmas a'zolar X1·X2·X3 tomoshabin. Barcha tajribalarni brauzerda o'zingiz boshqarib ko'rishingiz mumkin.

- **Bevosita ochish:** https://adminmrobo.github.io/python-accounting-analytics/index.uz.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **Amaliy va topshiriq kitobi:** [Pandas bilan pul oqimi hisoboti](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — foyda va zarar hisoboti hamda balans varaqasidan bevosita usul bo'yicha pul oqimi hisobotini pandas bilan tuzish, talaba raqami bilan yaratilgan kompaniya CSVsini Colab ga yuklab pul oqimi hisoboti, grafiklar va moliyaviy koeffitsiyentlarni olish, so'ng sun'iy intellekt bilan tahliliy hisobotgacha (36 bob, topshiriq ko'rsatmasi bilan). Papka `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Til

Bu seriya koreys tilidagi asl nusxasi va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita ochish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita ko‘rish](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Birinchi ekran — P&A Partners bosh minorasi (3D)

Har bir sahifaning birinchi ekrani xayoliy AI buxgalteriya maslahat kompaniyasi **P&A Partners (Python & Accounting Partners)** bosh minorasidir. Har bir hafta bir jamoa, har bir jamoa bir qavat, va har bir qavatda mijoz «Cafe Koi» shu haftaning vositasi bilan tashxis qilinadi.

- **Mundarija (lobbi):** butun bino 3D ko‘rinishda. Qavatni bossangiz jamoa kartasi ochiladi, o‘ngdagi qavat ko‘rsatkichi orqali to‘g‘ridan-to‘g‘ri yuqoriga chiqish mumkin.
- **Hafta sahifasi:** o‘sha qavat binodan tashqariga olinib qavat rejasiga aylanadi. Xonalar sahifaning bo‘limlari bo‘ladi (ma’lumot xonasi=3 qatorli xulosa, ①②③ xonalar=bo‘limlar, boshqaruv xonasi=dashbord, bellashuv zali, yig‘ishtirish stoli, arxiv).

| qavat | jamoa | sahifa |
|---|---|---|
| R | Tom bog‘i | — |
| 12F | Pul oqimi hisobotini avtomatlashtirish laboratoriyasi | [pandas bilan pul oqimi hisoboti](pandas-cashflow-lab/) (amaliy ma’ruza rejasi) |
| 11F | Boshqaruv hisobi jamoasi | [11 Boshqaruv hisobi — raqamlar chegarasidan qarorgacha](11_managerial_accounting.uz.html) |
| 10F | Pul oqimi va moliyaviy koeffitsiyentlar tashxis xonasi | [10 Pul oqimi hisoboti va moliyaviy tahlil](10_cashflow_ratios.uz.html) |
| 9F | Aylanma tahlil jamoasi | [09 Moliyaviy hisobotlar sharhi — aylanma va vaqt farqi](09_turnover_review.uz.html) |
| 8F | Balans hisobotini ko'rib chiqish guruhi | [08 Moliyaviy holat hisobotini qayta ko‘rish](08_balance_sheet_review.uz.html) |
| 7F | Pul oqimi chuqur jamoasi | 7-hafta · tayyorlanmoqda |
| 6M | O'rta nazorat lounge | [Oraliq xulosa va test](06m_midterm_review.uz.html) |
| 5F | Ma'lumot tahlili xonasi | [05 Python asoslari — to‘rt idish](05_python_basics.uz.html) |
| 4F | Aktivlar va soliq jamoasi | [04 Aktivlar va soliq](04_fixed_assets_tax.uz.html) |
| 3F | Xarid va xarajat tashxisi jamoasi | [03 Xaridlar va xarajatlar](03_payables_prepaid.uz.html) |
| 2F | Savdo va zaxira tashxisi jamoasi | [02 Savdo va zaxira](02_revenue_inventory.uz.html) |
| 1F | Asosiy tashxis jamoasi | [01 Moliyaviy hisobotning asosiy tushunchalari va buxgalteriya ma’lumoti](01_accounting_basics.uz.html) |
| L | Lobbi · mijoz qabulxonasi | [Mundarija](index.uz.html) |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa, o‘ngdagi ko‘rsatkich orqali bemalol o‘tish mumkin.

## Tuzilishi (10 sahifa + mundarija + 12-qavat amaliyoti)

| sahifa | bo‘lim ① ② ③ | Bellashuv (natija) |
|---|---|---|
| 01 Buxgalteriya asoslari | Hisob tenglamasi · hisoblash printsipi · sinov balansi va moliyaviy hisobotlar | Bank qoldig‘i daromadmi? (pashsha) |
| 02 Savdo · zaxira | Debitorlik qarzi · shubhali qarz zaxirasi · sotilgan tovar tannarxi va zaxira | Savdo katta bo‘lgan g‘olibmi? (pashsha) |
| 03 Xarid · xarajat | Kreditorlik qarzi va to‘lov shartlari · oldindan to‘langan xarajat · doimiy va o‘zgaruvchan xarajat | Chegirmasiz nasiya — darhol to‘laymi? (AbaBot) |
| 04 Aktivlar · soliq | Chiziqli usul · kamayuvchi qoldiq usuli · foyda solig‘i va sof foyda | Pech narxini bir martada xarajatga yozish? (pashsha) |
| 05 Python asoslari | list·dict · array·DataFrame · sanash va grafik | O‘rtacha yoki mediana? (pashsha) |
| 06M Oraliq tekshiruv | 1-qism xulosa · 2-qism 20 savollik test · 3-qism 5 ta amaliy hisob | — |
| 08 Moliyaviy holat hisoboti sharhi | Zaxirani baholash · kapital xarajat · chiziqli va kamayuvchi qoldiq taqqoslash | Foyda ko‘p ko‘rinadigan zaxira baholash usuli? (shartli) |
| 09 Aylanma | Debitorlik qarzi aylanmasi · zaxira aylanmasi · vaqt farqi | Zaxira aylanish muddatini qisqartiramizmi? (AbaBot) |
| 10 Pul oqimi · moliyaviy koeffitsiyentlar | To‘g‘ri usul · bilvosita usul · moliyaviy koeffitsiyentlar sakkizta | Sof foydasi katta kompaniya sog‘lommi? (pashsha) |
| 11 Boshqaruv hisobi | Raqamlar chegarasi (hisobot sanasi · DuPont) · hissa foydasi va zararsizlik nuqtasi · operatsion leverage va avtomatlashtirish investitsiyasi | Avtomatlashtirish xavfsizroqmi? (shartli) |

Bellashuv natijasi: pashsha g‘olib 5 · AbaBot g‘olib 2 · shartli 2.

## Har bir hafta sahifasining tuzilishi (noqisoblar uchun)

3D bosh minora → muqova → kirish → «Birinchi kelganlarga» (3 qator) → laboratoriya a’zolari → nega bu mavzu → bo‘lim ①②③ → bir qarashda dashbord → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

Har bir bo‘limda: bitta olib ketadigan narsa · nega bu usul · formulalardan qo‘rqadigan yordamchi o‘rniga so‘raydigan quti (maktab matematikasi mavzusi → formula bo‘lagi → raqamlar bilan sinab ko‘rish) · kundalik hayotda | buxgalteriyada · bo‘lim suhbati · tajriba · yechim va bu bo‘limning chegarasi · yig‘ilgan Python kodi · tekshiruv testi 2 savol.

Har bir sahifa bitta fayl va tashqi fayllarsiz ochiladi (shriftlar Google Fonts, 3D three.js CDN).

## Ma’lumotlar va aniqlik

- Cafe Koi va namunaviy kompaniya raqamlari barchasi **tushuntirish uchun misol qiymatlar** bo‘lib, haqiqiy korxona ma’lumotlari emas. Bu o‘quv material bo‘lib, buxgalteriya, soliq yoki investitsiya bo‘yicha maslahat emas.
- Barcha raqamlar qayta hisoblangan; asl manbadan farq qilgan joylar har bir sahifa pastidagi **«asl manbadan farqli qilib yozilgan joylar»** bo‘limida yozilgan.

| Hafta | Asl manba | Bu seriya |
|---|---|---|
| 3 | Reklama uchun oldindan to‘langan 3 000 000 so‘mdan «1 000 000 so‘mi xarajatga» va «3 000 000 / 6 oy» birga keladi | 6 oy teng bo‘linadi (oyiga 500 000 so‘m) |
| 4 | Amaliy material (workshop-koi-4q.csv)dagi foyda solig‘i 1 760 000 so‘m (soliqdan oldingi foyda 8 000 000 deb faraz qilingan) | Shu materialdagi yozuvlar bo‘yicha hisoblangan soliqdan oldingi foyda 3 800 000 × 22% = 836 000 so‘m |
| 8 | FIFO oxirgi zaxira 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO oxirgi zaxira 8 000 · sotilgan tovar tannarxi 10 500 · yalpi foyda 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | O‘rtacha usul birlik narxi 88.75 (oxirgi zaxira 7 988, sotilgan tovar tannarxi 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «7-yilgacha qarasak chiziqli va kamayuvchi qoldiq yig‘indisi bir xil» | Toʻgʻri chiziqli usul 30 million von, kamayuvchi qoldiq usuli 20% taxminan 23,709,000 von |
| 9 | Oldindan to‘langan xarajat misoli $2,060,000 / 52 × 4 = $160,000 | Taxminan $158,462 (taxminan 160 ming dollar) |
| 11 | Xavfsizlik chegarasi 16.2% (yaxlitlashdan oldingi zararsizlik savdosi bo‘yicha) | Darslikdagi kabi 16.2% yoziladi va pastki qismda hisoblash asosi ko‘rsatiladi |
| 5·8·9·10·11 | Ma’ruza rejasidagi hafta mavzusi | Haqiqiy darslik mavzusiga amal qilinadi |

## Hali yo‘q

- 7-hafta (pul oqimi hisoboti chuqur) darslik tayyor bo‘lganda qo‘shiladi (binoning kulrang qavati).
- 12-qavat amaliy ma’ruza rejasidan bosh minoraga qaytish havolasi hali yo‘q.

## Fayllar

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari. Qahramonlar nomi, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Анализ бухгалтерских данных на Python — исследовательская лаборатория бухгалтерского консалтинга на ИИ

![Анализ бухгалтерских данных на Python — сотрудники лаборатории у макета штаб-квартиры P&A Partners](assets/series_key.jpg)

> Можно ли читать финансовую отчётность и вычислять показатели компании на Python?

Это серия, переработанная из учебного пособия университетского курса «Анализ бухгалтерских данных на Python» (2026, осенний семестр) в **пояснительные страницы лаборатории для читателей без специальной подготовки**. Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; в поединках судят стажёры Сия и Моа, а наблюдают закрытые персонажи X1, X2 и X3. Все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/python-accounting-analytics/index.ru.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Практикум и задания:** [Отчёт о движении денежных средств в pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — косвенный метод по отчёту о прибылях и убытках и балансу в pandas; CSV компании с вашим номером студента загружается в Colab, создаются отчёт о движении денежных средств, графики и коэффициенты, затем аналитический отчёт с помощью генеративного ИИ (36 глав, включено задание). Папка `pandas-cashflow-lab/`, генератор `pandas-cashflow-lab/generator.html`

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Адрес переводной версии открывается напрямую.
- Чтобы открыть сразу на нужном языке, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть сразу](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Первый экран — 3D-башня головного офиса P&A Partners

Первый экран каждой страницы — головной офис вымышленной консалтинговой компании по ИИ-учёту **P&A Partners (Python & Accounting Partners)**. Каждая неделя — это одна команда, каждая команда — один этаж, а на каждом этаже клиентская компания «Кафе Коё» разбирается инструментами этой недели.

- **Оглавление (лобби):** здесь показано всё здание в 3D. Нажмите на этаж, чтобы открыть карточку команды; справа есть указатель этажей для быстрого перехода.
- **Страница недели:** этаж «вынимается» из здания и становится планом этажа. Комнаты — это разделы страницы (стойка с кратким резюме, комнаты ①②③ = разделы, пункт управления = дашборд, зал поединков, стол итогов, архив).

| этаж | команда | страница |
|---|---|---|
| R | Крыша-сад | — |
| 12F | Практикум по автоматизации отчёта о движении денежных средств | [Отчёт о движении денежных средств на pandas](pandas-cashflow-lab/) (конспект занятия) |
| 11F | Отдел управленческого учёта | [11 Управленческий учёт — от границ цифр до решений](11_managerial_accounting.ru.html) |
| 10F | Лаборатория денежных потоков и финансовых коэффициентов | [10 Отчёт о движении денежных средств и финансовый анализ](10_cashflow_ratios.ru.html) |
| 9F | Команда анализа оборачиваемости | [09 Обзор отчётности — оборачиваемость и разрыв во времени](09_turnover_review.ru.html) |
| 8F | Команда обзора баланса | [08 Баланс заново](08_balance_sheet_review.ru.html) |
| 7F | Команда углублённых денежных потоков | Неделя 7 · в разработке |
| 6M | Лаунж промежуточной проверки | [Промежуточное резюме и тест](06m_midterm_review.ru.html) |
| 5F | Аналитическая лаборатория | [05 Основы Python — четыре контейнера](05_python_basics.ru.html) |
| 4F | Команда активов и налогов | [04 Активы и налоги](04_fixed_assets_tax.ru.html) |
| 3F | Команда закупок и расходов | [03 Закупки и расходы](03_payables_prepaid.ru.html) |
| 2F | Отдел диагностики выручки и запасов | [02 Продажи и запасы](02_revenue_inventory.ru.html) |
| 1F | Команда базового анализа | [01 Основы финансового учёта и учётная информация](01_accounting_basics.ru.html) |
| L | Лобби · приёмная для клиентов | [Оглавление](index.ru.html) |

3D строится на three.js (CDN jsDelivr). Если библиотека не загрузилась, можно переходить по указателю справа.

## Состав (10 страниц + оглавление + практикум на 12 этаже)

| страница | Комнаты ① ② ③ | Поединок (результаты) |
|---|---|---|
| 01 Основы учёта | Балансовое уравнение · начисление · оборотная ведомость и отчётность | Баланс на счёте — это и есть заработанные деньги? (дрозофила) |
| 02 Продажи и запасы | Дебиторка · резерв по сомнительным долгам · себестоимость и запасы | Побеждает тот, у кого выручка больше? (дрозофила) |
| 03 Закупки и расходы | Кредиторка и условия оплаты · предоплаченные расходы · постоянные и переменные затраты | Беспроцентная отсрочка — сразу платить? (АбаБот) |
| 04 Активы и налоги | Линейный метод · метод уменьшаемого остатка · налог на прибыль и чистая прибыль | Печь целиком в расходы сразу? (дрозофила) |
| 05 Основы Python | list·dict · array·DataFrame · подсчёт по группам и графики | Среднее или медиана? (дрозофила) |
| 06M Промежуточная проверка | Часть 1 — резюме · часть 2 — набор из 20 задач · часть 3 — 5 расчётных задач по работе | — |
| 08 Обзор баланса | Оценка запасов · капитальные затраты · сравнение линейного и ускоренного методов | Какой метод оценки запасов завышает прибыль? (условно) |
| 09 Оборачиваемость | Оборачиваемость дебиторки · оборачиваемость запасов · разрыв во времени | Сократить срок оборота запасов? (АбаБот) |
| 10 Денежные потоки и финансовые коэффициенты | Прямой и косвенный методы · восемь финансовых коэффициентов | Компания с большой чистой прибылью здорова? (дрозофила) |
| 11 Управленческий учёт | Границы цифр (момент закрытия · DuPont) · маржинальный доход и точка безубыточности · операционный рычаг и инвестиции в автоматизацию | Автоматизация сделает всё безопаснее? (условно) |

Итог поединков: дрозофила побеждает 5 раз · АбаБот — 2 · условно — 2.

## Структура страницы каждой недели (для непрофессионалов)

3D-башня головного офиса → обложка → герой → для тех, кто впервые (3 строки) → команда лаборатории → почему эта тема → комнаты ①②③ → дашборд → поединок → итоги → финал → указатель знаний → пакет онтологии и библиографии → подвал.

В каждой комнате: одна вещь, которую стоит унести с собой · почему выбран этот метод · блок для ассистента, который боится формул (школьная тема → части формулы → попробуем на цифрах) · В быту | В учёте · диалог комнаты · эксперимент · разбор и границы этой комнаты · свёрнутый код Python · 2 контрольных вопроса.

Каждая страница — один файл, открывается без внешних файлов (шрифты — Google Fonts, 3D — CDN three.js).

## Данные и точность

- Все цифры «Кафе Коё» и примеров компаний — **примерные значения для иллюстрации**, а не реальные данные компаний. Материалы образовательные и не являются консультацией по учёту, налогам или инвестициям.
- Все цифры пересчитаны заново; места, где они отличаются от исходных данных, перечислены в разделе **«Где цифры отличаются от исходных»** внизу каждой страницы.

| Неделя | Исходные данные | Этот курс |
|---|---|---|
| 3 | Из предоплаты за рекламу в 3 млн вон одновременно встречаются варианты «списать 1 млн вон на расходы» и «3 млн вон на 6 месяцев» | Единообразно: равномерно за 6 месяцев (по 500 000 вон в месяц) |
| 4 | Налог на прибыль 1 760 000 вон в учебном файле (workshop-koi-4q.csv, предполагаемая прибыль до налогов 8 000 000 вон) | Прибыль до налогов 3 800 000 вон по проводкам того же файла × 22% = 836 000 вон |
| 8 | Конечный запас по FIFO: 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Конечный запас по LIFO: 8 000 · себестоимость 10 500 · валовая прибыль 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Средневзвешенная цена 88,75 (конечный запас 7 988, себестоимость 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «До 7-го года линейный и ускоренный методы в сумме дают примерно одинаковый результат» | Линейный метод: 30 000 000 ₽, метод уменьшаемого остатка 20%: около 23 709 000 ₽ |
| 9 | Пример предоплаченных расходов: $2 060 000 / 52 × 4 = $160 000 | Около $158 462 (примерно 160 тысяч долларов) |
| 11 | Запас безопасности 16,2 % (по точке безубыточности до округления) | Как в конспекте — 16,2 %, с пояснением расчётной базы внизу |
| 5·8·9·10·11 | Темы недель из программы курса | Берутся темы из фактических конспектов |

## Что ещё не готово

- Неделя 7 (углублённый отчёт о денежных потоках) будет добавлена, когда будет готов конспект (серый этаж в здании).
- Ссылки из практикума на 12 этаже обратно в головной офис пока нет.

## Файлы

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Текст · Ан Санпсон (www.ahnboat.xyz) · генеральный директор M-Robo. Авторские права на имена персонажей, сеттинг и иллюстрации принадлежат Ан Санпсону (как физическому лицу); использование без разрешения не допускается.

---

<a id="vi"></a>

# Phân tích dữ liệu kế toán bằng Python — Phòng nghiên cứu tư vấn kế toán AI

![Phân tích dữ liệu kế toán bằng Python — Các thành viên phòng nghiên cứu quanh mô hình tòa nhà trụ sở P&A Partners](assets/series_key.jpg)

> Đọc báo cáo tài chính và tính các chỉ số doanh nghiệp bằng Python có được không?

Đây là loạt bài viết tạo lại giáo trình "Phân tích dữ liệu kế toán bằng Python" (học kỳ 2 năm 2026) thành **trang giải thích của phòng nghiên cứu dành cho người không chuyên**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu ruồi giấm · AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài, còn các thành viên bí mật X1·X2·X3 ngồi khán đài. Mọi thí nghiệm đều có thể thao tác trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/python-accounting-analytics/index.vi.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **Sách thực hành và bài tập:** [Báo cáo lưu chuyển tiền tệ bằng pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — lập báo cáo lưu chuyển tiền tệ theo phương pháp gián tiếp từ báo cáo kết quả kinh doanh và bảng cân đối kế toán bằng pandas, tải CSV công ty theo mã số sinh viên lên Colab để tạo báo cáo lưu chuyển tiền tệ, biểu đồ và chỉ số tài chính, rồi hoàn thiện báo cáo phân tích bằng AI tạo sinh (36 chương, có hướng dẫn bài tập). Thư mục `pandas-cashflow-lab/`, máy tạo `pandas-cashflow-lab/generator.html`

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — Tòa nhà trụ sở P&A Partners (3D)

Màn hình đầu tiên của mọi trang là tòa nhà trụ sở của công ty tư vấn kế toán AI giả định **P&A Partners (Python & Accounting Partners)**. Mỗi tuần là một đội, mỗi đội là một tầng, và mỗi tầng chẩn đoán khách hàng "Café Koi" bằng công cụ của tuần đó.

- **Mục lục (sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn vào một tầng để mở thẻ giới thiệu nhóm; bảng chỉ dẫn từng tầng bên phải giúp bạn lên tầng đó ngay.
- **Trang tuần:** Tầng đó được tách ra khỏi tòa nhà và trở thành mặt bằng tầng. Mỗi phòng là một mục của trang đó (bàn tiếp tân = tóm tắt 3 dòng, phòng ①②③ = các mục, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, phòng tài liệu).

| tầng | nhóm | trang |
|---|---|---|
| R | Vườn trên mái | — |
| 12F | Phòng thực hành lập báo cáo lưu chuyển tiền tệ tự động | [Báo cáo lưu chuyển tiền tệ bằng pandas](pandas-cashflow-lab/) (giáo án thực hành) |
| 11F | Phòng kế toán quản trị | [11 Kế toán quản trị — Từ giới hạn của con số đến quyết định](11_managerial_accounting.vi.html) |
| 10F | Phòng chẩn đoán lưu chuyển tiền tệ và tỷ số tài chính | [10 Báo cáo lưu chuyển tiền tệ và phân tích tài chính](10_cashflow_ratios.vi.html) |
| 9F | Tổ phân tích vòng quay | [09 Ôn lại báo cáo tài chính — Vòng quay và chênh lệch thời điểm](09_turnover_review.vi.html) |
| 8F | Nhóm xem lại bảng cân đối kế toán | [08 Xem lại bảng cân đối kế toán](08_balance_sheet_review.vi.html) |
| 7F | Nhóm dòng tiền nâng cao | Tuần 7 · Đang chuẩn bị |
| 6M | Phòng ôn giữa kỳ | [Tóm tắt ôn tập giữa kỳ và câu đố](06m_midterm_review.vi.html) |
| 5F | Phòng phân tích dữ liệu | [05 Cơ bản Python — Bốn cái thùng](05_python_basics.vi.html) |
| 4F | Nhóm tài sản·thuế | [04 Tài sản và thuế](04_fixed_assets_tax.vi.html) |
| 3F | Đội chẩn đoán mua·chi phí | [03 Mua hàng và chi phí](03_payables_prepaid.vi.html) |
| 2F | Đội Doanh thu · Hàng tồn | [02 Doanh thu và tồn kho](02_revenue_inventory.vi.html) |
| 1F | Đội chẩn đoán cơ bản | [01 Khái niệm cơ bản của kế toán tài chính và thông tin kế toán](01_accounting_basics.vi.html) |
| L | Sảnh · phòng tiếp khách | [Mục lục](index.vi.html) |

Hình 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải.

## Cấu trúc (10 trang + mục lục + thực hành 12 tầng)

| trang | Mục ① ② ③ | Đối đầu (kết quả) |
|---|---|---|
| 01 Cơ bản kế toán | Phương trình kế toán · cơ sở dồn tích · bảng cân đối thử và báo cáo tài chính | Số dư tài khoản có phải là lợi nhuận? (Ruồi giấm) |
| 02 Doanh thu · tồn kho | Phải thu khách hàng · dự phòng nợ xấu · giá vốn hàng bán và tồn kho | Doanh thu lớn là thắng? (Ruồi giấm) |
| 03 Mua hàng · chi phí | Phải trả người bán và điều kiện thanh toán · chi phí trả trước · chi phí cố định và biến đổi | Mua chịu không chiết khấu, trả ngay? (AbaBot) |
| 04 Tài sản · thuế | Khấu hao đường thẳng · số dư giảm dần · thuế thu nhập doanh nghiệp và lợi nhuận ròng | Tính luôn tiền lò nướng thành chi phí một lần? (Ruồi giấm) |
| 05 Cơ bản Python | list·dict · array·DataFrame · đếm nhóm và vẽ đồ thị | Trung bình hay trung vị? (Ruồi giấm) |
| 06M Kiểm tra giữa kỳ | Phần 1 tóm tắt · Phần 2 bộ đề 20 câu · Phần 3 5 bài tính nghiệp vụ | — |
| 08 Xem lại bảng cân đối kế toán | Đánh giá hàng tồn kho · chi phí vốn hóa · so sánh khấu hao đường thẳng và số dư giảm dần | Phương pháp đánh giá tồn kho làm lợi nhuận lớn hơn? (có điều kiện) |
| 09 Vòng quay | Vòng quay phải thu · vòng quay hàng tồn kho · chênh lệch thời điểm | Rút ngắn số ngày quay vòng tồn kho? (AbaBot) |
| 10 Dòng tiền · tỷ số tài chính | Phương pháp trực tiếp · gián tiếp · tám tỷ số tài chính | Công ty lãi ròng lớn thì khỏe mạnh? (Ruồi giấm) |
| 11 Kế toán quản trị | Giới hạn của con số (thời điểm chốt sổ · DuPont) · lợi nhuận đóng góp và điểm hòa vốn · đòn bẩy kinh doanh và đầu tư tự động hóa | Tự động hóa có an toàn hơn không? (có điều kiện) |

Kết quả đối đầu: Ruồi giấm thắng 5 · AbaBot thắng 2 · có điều kiện 2.

## Cấu trúc mỗi trang tuần (dành cho người không chuyên)

Tòa nhà trụ sở 3D → bìa → phần mở đầu → cho người mới (3 dòng) → thành viên phòng nghiên cứu → vì sao chọn chủ đề này → mục ①②③ → bảng điều khiển toàn cảnh → đối đầu → tổng kết → lời kết → chỉ mục tri thức → gói bản thể học · thư mục → chân trang.

Mỗi mục: Một điều cần mang theo · Vì sao dùng phương pháp này · hộp để trợ lý ngại công thức hỏi thay bạn (đơn vị toán học ở trường → mảnh công thức → thử bằng con số) · Trong đời thường | Trong kế toán · hội thoại của mục · thí nghiệm · lời giải và giới hạn của mục · mã Python gấp lại · 2 câu hỏi kiểm tra.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (phông chữ từ Google Fonts, 3D từ CDN three.js).

## Dữ liệu và độ chính xác

- Các con số của Cà phê Koi và công ty ví dụ đều là **giá trị ví dụ minh họa**, không phải dữ liệu doanh nghiệp thật. Đây là tài liệu giáo dục, không phải tư vấn kế toán, thuế hay đầu tư.
- Mọi con số đều đã được tính lại; những chỗ khác với dữ liệu gốc được ghi trong **"Chỗ đã viết khác với dữ liệu gốc"** ở chân trang mỗi trang.

| Tuần | Dữ liệu gốc | Chuỗi này |
|---|---|---|
| 3 | Trong 3 triệu won chi phí quảng cáo trả trước có "ghi nhận 1 triệu won vào chi phí" và "3 triệu won / 6 tháng" cùng xuất hiện | Thống nhất chia đều 6 tháng (500 nghìn won/tháng) |
| 4 | Thuế thu nhập doanh nghiệp 1.76 triệu won của dữ liệu thực hành (workshop-koi-4q.csv) (giả định lợi nhuận trước thuế 8 triệu won) | Lợi nhuận trước thuế 3.8 triệu won tính từ bút toán của cùng dữ liệu × 22% = 0.836 triệu won |
| 8 | Hàng tồn kho cuối kỳ theo FIFO 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Hàng tồn kho cuối kỳ theo LIFO 8,000 · giá vốn hàng bán 10,500 · lợi nhuận gộp 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Đơn giá bình quân 88.75 (hàng tồn kho cuối kỳ 7,988, giá vốn hàng bán 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Nhìn đến năm thứ 7 thì tổng khấu hao đường thẳng và số dư giảm dần gần bằng nhau" | Phương pháp đường thẳng 30.000.000 won, phương pháp số dư giảm dần 20% khoảng 23.709.000 won |
| 9 | Ví dụ chi phí trả trước $2,060,000 / 52 × 4 = $160,000 | Khoảng $158,462 (khoảng 160 nghìn đô la) |
| 11 | Biên an toàn 16,2% (theo doanh thu hòa vốn trước làm tròn) | Ghi 16,2% như giáo án và nêu rõ cơ sở tính ở chân trang |
| 5·8·9·10·11 | Chủ đề tuần trong đề cương giảng dạy | Theo chủ đề của giáo án thực tế |

## Chưa có

- Tuần 7 (dòng tiền nâng cao) sẽ được thêm khi giáo án sẵn sàng (tầng màu xám của tòa nhà).
- Chưa có liên kết quay lại tòa nhà trụ sở từ giáo án thực hành 12 tầng.

## Tệp

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo. Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun (cá nhân) và không được sử dụng khi chưa có sự cho phép.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Python va buxgalteriya ma'lumotlarini tahlil qilish — AI buxgalteriya maslahat laboratoriyasi

![Python va buxgalteriya ma'lumotlarini tahlil qilish — P&A Partners bosh ofisi modelini o'rab turgan laboratoriya xodimlari](assets/series_key.jpg)

> Moliyaviy hisobotni o'qib, Python bilan kompaniya qiymatini hisoblash mumkinmi?

Universitet kursi "Python va buxgalteriya ma'lumotlarini tahlil qilish" (2026-yil, 2-semestr) darsligini **bakalavr bo'lmagan o'quvchilar uchun laboratoriya sharhi** ko'rinishida qayta yaratilgan seriyasi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · Hisob-kitob robot boshqaradi; bellashuvda stajyor Sia va Moa hakam, ko'rinmas a'zolar X1·X2·X3 tomoshabin. Barcha tajribalarni brauzerda o'zingiz boshqarib ko'rishingiz mumkin.

- **Bevosita ochish:** https://adminmrobo.github.io/python-accounting-analytics/index.uz.html
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **Amaliy va topshiriq kitobi:** [Pandas bilan pul oqimi hisoboti](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — foyda va zarar hisoboti hamda balans varaqasidan bevosita usul bo'yicha pul oqimi hisobotini pandas bilan tuzish, talaba raqami bilan yaratilgan kompaniya CSVsini Colab ga yuklab pul oqimi hisoboti, grafiklar va moliyaviy koeffitsiyentlarni olish, so'ng sun'iy intellekt bilan tahliliy hisobotgacha (36 bob, topshiriq ko'rsatmasi bilan). Papka `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Til

Bu seriya koreys tilidagi asl nusxasi va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita ochish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita ko‘rish](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Birinchi ekran — P&A Partners bosh minorasi (3D)

Har bir sahifaning birinchi ekrani xayoliy AI buxgalteriya maslahat kompaniyasi **P&A Partners (Python & Accounting Partners)** bosh minorasidir. Har bir hafta bir jamoa, har bir jamoa bir qavat, va har bir qavatda mijoz «Cafe Koi» shu haftaning vositasi bilan tashxis qilinadi.

- **Mundarija (lobbi):** butun bino 3D ko‘rinishda. Qavatni bossangiz jamoa kartasi ochiladi, o‘ngdagi qavat ko‘rsatkichi orqali to‘g‘ridan-to‘g‘ri yuqoriga chiqish mumkin.
- **Hafta sahifasi:** o‘sha qavat binodan tashqariga olinib qavat rejasiga aylanadi. Xonalar sahifaning bo‘limlari bo‘ladi (ma’lumot xonasi=3 qatorli xulosa, ①②③ xonalar=bo‘limlar, boshqaruv xonasi=dashbord, bellashuv zali, yig‘ishtirish stoli, arxiv).

| qavat | jamoa | sahifa |
|---|---|---|
| R | Tom bog‘i | — |
| 12F | Pul oqimi hisobotini avtomatlashtirish laboratoriyasi | [pandas bilan pul oqimi hisoboti](pandas-cashflow-lab/) (amaliy ma’ruza rejasi) |
| 11F | Boshqaruv hisobi jamoasi | [11 Boshqaruv hisobi — raqamlar chegarasidan qarorgacha](11_managerial_accounting.uz.html) |
| 10F | Pul oqimi va moliyaviy koeffitsiyentlar tashxis xonasi | [10 Pul oqimi hisoboti va moliyaviy tahlil](10_cashflow_ratios.uz.html) |
| 9F | Aylanma tahlil jamoasi | [09 Moliyaviy hisobotlar sharhi — aylanma va vaqt farqi](09_turnover_review.uz.html) |
| 8F | Balans hisobotini ko'rib chiqish guruhi | [08 Moliyaviy holat hisobotini qayta ko‘rish](08_balance_sheet_review.uz.html) |
| 7F | Pul oqimi chuqur jamoasi | 7-hafta · tayyorlanmoqda |
| 6M | O'rta nazorat lounge | [Oraliq xulosa va test](06m_midterm_review.uz.html) |
| 5F | Ma'lumot tahlili xonasi | [05 Python asoslari — to‘rt idish](05_python_basics.uz.html) |
| 4F | Aktivlar va soliq jamoasi | [04 Aktivlar va soliq](04_fixed_assets_tax.uz.html) |
| 3F | Xarid va xarajat tashxisi jamoasi | [03 Xaridlar va xarajatlar](03_payables_prepaid.uz.html) |
| 2F | Savdo va zaxira tashxisi jamoasi | [02 Savdo va zaxira](02_revenue_inventory.uz.html) |
| 1F | Asosiy tashxis jamoasi | [01 Moliyaviy hisobotning asosiy tushunchalari va buxgalteriya ma’lumoti](01_accounting_basics.uz.html) |
| L | Lobbi · mijoz qabulxonasi | [Mundarija](index.uz.html) |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa, o‘ngdagi ko‘rsatkich orqali bemalol o‘tish mumkin.

## Tuzilishi (10 sahifa + mundarija + 12-qavat amaliyoti)

| sahifa | bo‘lim ① ② ③ | Bellashuv (natija) |
|---|---|---|
| 01 Buxgalteriya asoslari | Hisob tenglamasi · hisoblash printsipi · sinov balansi va moliyaviy hisobotlar | Bank qoldig‘i daromadmi? (pashsha) |
| 02 Savdo · zaxira | Debitorlik qarzi · shubhali qarz zaxirasi · sotilgan tovar tannarxi va zaxira | Savdo katta bo‘lgan g‘olibmi? (pashsha) |
| 03 Xarid · xarajat | Kreditorlik qarzi va to‘lov shartlari · oldindan to‘langan xarajat · doimiy va o‘zgaruvchan xarajat | Chegirmasiz nasiya — darhol to‘laymi? (AbaBot) |
| 04 Aktivlar · soliq | Chiziqli usul · kamayuvchi qoldiq usuli · foyda solig‘i va sof foyda | Pech narxini bir martada xarajatga yozish? (pashsha) |
| 05 Python asoslari | list·dict · array·DataFrame · sanash va grafik | O‘rtacha yoki mediana? (pashsha) |
| 06M Oraliq tekshiruv | 1-qism xulosa · 2-qism 20 savollik test · 3-qism 5 ta amaliy hisob | — |
| 08 Moliyaviy holat hisoboti sharhi | Zaxirani baholash · kapital xarajat · chiziqli va kamayuvchi qoldiq taqqoslash | Foyda ko‘p ko‘rinadigan zaxira baholash usuli? (shartli) |
| 09 Aylanma | Debitorlik qarzi aylanmasi · zaxira aylanmasi · vaqt farqi | Zaxira aylanish muddatini qisqartiramizmi? (AbaBot) |
| 10 Pul oqimi · moliyaviy koeffitsiyentlar | To‘g‘ri usul · bilvosita usul · moliyaviy koeffitsiyentlar sakkizta | Sof foydasi katta kompaniya sog‘lommi? (pashsha) |
| 11 Boshqaruv hisobi | Raqamlar chegarasi (hisobot sanasi · DuPont) · hissa foydasi va zararsizlik nuqtasi · operatsion leverage va avtomatlashtirish investitsiyasi | Avtomatlashtirish xavfsizroqmi? (shartli) |

Bellashuv natijasi: pashsha g‘olib 5 · AbaBot g‘olib 2 · shartli 2.

## Har bir hafta sahifasining tuzilishi (noqisoblar uchun)

3D bosh minora → muqova → kirish → «Birinchi kelganlarga» (3 qator) → laboratoriya a’zolari → nega bu mavzu → bo‘lim ①②③ → bir qarashda dashbord → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

Har bir bo‘limda: bitta olib ketadigan narsa · nega bu usul · formulalardan qo‘rqadigan yordamchi o‘rniga so‘raydigan quti (maktab matematikasi mavzusi → formula bo‘lagi → raqamlar bilan sinab ko‘rish) · kundalik hayotda | buxgalteriyada · bo‘lim suhbati · tajriba · yechim va bu bo‘limning chegarasi · yig‘ilgan Python kodi · tekshiruv testi 2 savol.

Har bir sahifa bitta fayl va tashqi fayllarsiz ochiladi (shriftlar Google Fonts, 3D three.js CDN).

## Ma’lumotlar va aniqlik

- Cafe Koi va namunaviy kompaniya raqamlari barchasi **tushuntirish uchun misol qiymatlar** bo‘lib, haqiqiy korxona ma’lumotlari emas. Bu o‘quv material bo‘lib, buxgalteriya, soliq yoki investitsiya bo‘yicha maslahat emas.
- Barcha raqamlar qayta hisoblangan; asl manbadan farq qilgan joylar har bir sahifa pastidagi **«asl manbadan farqli qilib yozilgan joylar»** bo‘limida yozilgan.

| Hafta | Asl manba | Bu seriya |
|---|---|---|
| 3 | Reklama uchun oldindan to‘langan 3 000 000 so‘mdan «1 000 000 so‘mi xarajatga» va «3 000 000 / 6 oy» birga keladi | 6 oy teng bo‘linadi (oyiga 500 000 so‘m) |
| 4 | Amaliy material (workshop-koi-4q.csv)dagi foyda solig‘i 1 760 000 so‘m (soliqdan oldingi foyda 8 000 000 deb faraz qilingan) | Shu materialdagi yozuvlar bo‘yicha hisoblangan soliqdan oldingi foyda 3 800 000 × 22% = 836 000 so‘m |
| 8 | FIFO oxirgi zaxira 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO oxirgi zaxira 8 000 · sotilgan tovar tannarxi 10 500 · yalpi foyda 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | O‘rtacha usul birlik narxi 88.75 (oxirgi zaxira 7 988, sotilgan tovar tannarxi 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «7-yilgacha qarasak chiziqli va kamayuvchi qoldiq yig‘indisi bir xil» | Toʻgʻri chiziqli usul 30 million von, kamayuvchi qoldiq usuli 20% taxminan 23,709,000 von |
| 9 | Oldindan to‘langan xarajat misoli $2,060,000 / 52 × 4 = $160,000 | Taxminan $158,462 (taxminan 160 ming dollar) |
| 11 | Xavfsizlik chegarasi 16.2% (yaxlitlashdan oldingi zararsizlik savdosi bo‘yicha) | Darslikdagi kabi 16.2% yoziladi va pastki qismda hisoblash asosi ko‘rsatiladi |
| 5·8·9·10·11 | Ma’ruza rejasidagi hafta mavzusi | Haqiqiy darslik mavzusiga amal qilinadi |

## Hali yo‘q

- 7-hafta (pul oqimi hisoboti chuqur) darslik tayyor bo‘lganda qo‘shiladi (binoning kulrang qavati).
- 12-qavat amaliy ma’ruza rejasidan bosh minoraga qaytish havolasi hali yo‘q.

## Fayllar

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari. Qahramonlar nomi, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib bo‘lmaydi.

---

<a id="en"></a>

# Python and Accounting Data Analytics — AI Accounting Consulting Lab

![Python and Accounting Data Analytics — lab members around the model of P&A Partners headquarters tower](assets/series_key.jpg)

> Can you read financial statements and calculate a company's value with Python?

This series is a **lab commentary page for non-majors**, rebuilt from the course materials of the university course "Python and Accounting Data Analytics" (2026, Semester 2). The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead; in showdowns, interns Sia and Moa act as judges, and secret members X1, X2, X3 sit in the audience. All experiments can be run directly in the browser.

- **Go to the page:** https://adminmrobo.github.io/python-accounting-analytics/index.en.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Practice and assignment book:** [Cash flow statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement from the income statement and balance sheet using pandas, upload the CSV of a company created from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series is available in the original Korean and six translated languages.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: On first visiting the Korean page, if your browser language is a supported one, you are moved to that language's version. Opening a translated address opens it as-is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Start here](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — P&A Partners headquarters tower (3D)

The first screen of every page is the headquarters tower of **P&A Partners (Python & Accounting Partners)**, a fictional AI accounting consulting firm. Each week is one team, each team is one floor, and on every floor the client **Cafe Koi** is diagnosed with that week's tool.

- **Index (lobby):** Shows the whole building in 3D. Click a floor to open the team card; the floor directory on the right takes you straight up to it.
- **Week page:** The floor is lifted out of the building and becomes a floor plan. The rooms are the page's sections (front desk = 3-line summary, rooms ①②③ = sections, situation room = dashboard, showdown hall, cleanup desk, archive).

| floor | team | page |
|---|---|---|
| R | Rooftop garden | — |
| 12F | Cash flow statement automation lab | [Building a cash flow statement with pandas](pandas-cashflow-lab/) (lab handout) |
| 11F | Managerial accounting team | [11 Managerial accounting — from the limits of numbers to decisions](11_managerial_accounting.en.html) |
| 10F | Cash flow & financial ratio diagnosis room | [10 Cash flow statement and financial analysis](10_cashflow_ratios.en.html) |
| 9F | Turnover analysis team | [09 Reviewing financial statements — turnover and timing differences](09_turnover_review.en.html) |
| 8F | Balance sheet review team | [08 Balance sheet, revisited](08_balance_sheet_review.en.html) |
| 7F | Advanced cash flow team | Week 7 · in preparation |
| 6M | Midterm check lounge | [Midterm summary and quiz](06m_midterm_review.en.html) |
| 5F | Data analysis lab | [05 Python basics — four containers](05_python_basics.en.html) |
| 4F | Assets & tax team | [04 Assets and taxes](04_fixed_assets_tax.en.html) |
| 3F | Purchasing & Cost Diagnostics Team | [03 Purchases and expenses](03_payables_prepaid.en.html) |
| 2F | Sales & inventory diagnosis team | [02 Sales and inventory](02_revenue_inventory.en.html) |
| 1F | Basics diagnosis team | [01 Financial accounting basics and accounting information](01_accounting_basics.en.html) |
| L | Lobby · client reception room | [Index](index.en.html) |

The 3D view is drawn with three.js (jsDelivr CDN). If it fails to load, you can still navigate using the directory panel on the right.

## Contents (10 pages + index + 12-floor lab)

| page | Rooms ① ② ③ | Showdown (results) |
|---|---|---|
| 01 Accounting basics | Accounting equation · accrual basis · trial balance and financial statements | Is the bank balance the money you've earned? (Fruit Fly) |
| 02 Sales and inventory | Accounts receivable · allowance for doubtful accounts · cost of sales and inventory | Does the bigger sales figure win? (Fruit Fly) |
| 03 Purchases and expenses | Accounts payable and payment terms · prepaid expenses · fixed and variable costs | Pay the no-discount credit purchase right away? (AbaBot) |
| 04 Assets and taxes | Straight-line · declining balance · corporate tax and net income | Expense the oven cost all at once? (Fruit Fly) |
| 05 Python basics | list and dict · array and DataFrame · counting by groups and charts | Is it the mean or the median? (Fruit Fly) |
| 06M Midterm check | Part 1 summary · Part 2 problem set of 20 questions · Part 3 five work calculations | — |
| 08 Balance sheet review | Inventory valuation · capital expenditure · straight-line vs. declining balance comparison | Which inventory valuation method gives higher profit? (conditional) |
| 09 Turnover | Receivables turnover · inventory turnover · timing differences | Should you shorten the inventory turnover period? (AbaBot) |
| 10 Cash flow and financial ratios | Direct method · indirect method · eight financial ratios | Is a company with high net income healthy? (Fruit Fly) |
| 11 Managerial accounting | Limits of numbers (closing timing · DuPont) · contribution margin and break-even · operating leverage and automation investment | Will automation make it safer? (conditional) |

The showdown results are Fruit Fly wins 5 · AbaBot wins 2 · conditional 2.

## Structure of each week's page (for non-specialists)

3D headquarters tower → cover → hero → for first-time visitors (3 lines) → lab members → why this topic → rooms ①②③ → dashboard at a glance → showdown → summary → outro → knowledge index → ontology & bibliography package → footer.

In each room: one takeaway · why this method · a box where the assistant, who struggles with formulas, asks for help (school math unit → formula pieces → try it with numbers) · in everyday terms | in accounting terms · room conversation · experiment · worked solution and this room's limits · collapsed Python code · two check questions.

Each page is a single file and opens without external files (fonts from Google Fonts, 3D from the three.js CDN).

## Data and accuracy

- All figures for Cafe Koi and the sample company are **illustrative example values** and not real company data. This is for education only and is not accounting, tax, or investment advice.
- All numbers were recalculated; where they differ from the source, this is noted in the footer of each page under **"Where I wrote differently from the source"**.

| Week | Source | This series |
|---|---|---|
| 3 | Of the 3,000,000 won prepaid advertising, both "1,000,000 won expensed" and "3,000,000 won / 6 months" appear | Unified to 6-month even allocation (500,000 won per month) |
| 4 | Corporate tax of 1,760,000 won in the lab material (assuming pre-tax income of 8,000,000 won) | Pre-tax income of 3,800,000 won calculated from journal entries in the same material × 22% = 836,000 won |
| 8 | FIFO ending inventory 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO ending inventory 8,000 · cost of sales 10,500 · gross profit 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Average-cost unit price 88.75 (ending inventory 7,988, cost of sales 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Looking over seven years, straight-line and declining balance totals are similar" | Straight-line method 30,000,000 KRW; declining balance at 20% about 23,709,000 KRW |
| 9 | Prepaid expense example $2,060,000 / 52 × 4 = $160,000 | About $158,462 (about 160 thousand dollars) |
| 11 | Margin of safety 16.2% (based on break-even sales before rounding) | Recorded as 16.2% as in the handout, with the calculation basis stated in the footer |
| 5·8·9·10·11 | Weekly topics in the course plan | Follows the topics of the actual handouts |

## Not yet available

- Week 7 (advanced cash flow statement) will be added once its handout is ready (the gray floor in the building).
- The link back to the headquarters tower from the 12-floor lab handout does not exist yet.

## Files

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. The copyright to the character names, settings, and illustrations belongs to Ahn Sangsun (individual) and may not be used without permission.

---

<a id="zh"></a>

# Python and Accounting Data Analysis — AI Accounting Consulting Lab

![Python and Accounting Data Analysis — lab members around the P&A Partners headquarters tower model](assets/series_key.jpg)

> Can you read financial statements and compute a company's value with Python?

This series is a **research-lab guide for non-majors** rebuilt from the course material of the university class "Python and Accounting Data Analysis" (2026 Spring). The professor, assistant (Haru), fruit-fly researcher, and Abacus Bot lead the show; in the showdowns the interns Sia and Moa act as judges, and unreleased members X1, X2, X3 take the gallery seats. Every experiment can be run directly in your browser.

- **Open directly:** https://adminmrobo.github.io/python-accounting-analytics/index.zh.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Practice and assignment book:** [Cash Flow Statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement with pandas from the income statement and balance sheet, upload the CSV of a company built from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on first visiting the Korean page, if your browser language is a supported language, it moves to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即查看](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 首页 — P&A Partners 总部大楼（3D）

每个页面的首屏都是虚构的 AI 会计咨询公司 **P&A Partners（Python & Accounting Partners）** 的总部大楼。每个周次对应一个团队，每个团队对应一层，每层都用客户「Cafe Koi」作为该周的工具进行诊断。

- **目录（大厅）：** 以 3D 显示整栋大楼。点击某层会打开团队介绍卡片，也可以通过右侧的楼层指示牌直接上楼。
- **周次页面：** 该层会从楼中取出，变成楼层平面图。房间即该页面的分区（咨询台=三行摘要，房间①②③=分区，指挥室=仪表盘，对决厅，整理台，资料室）。

| 层 | 团队 | 页 |
|---|---|---|
| R | 屋顶花园 | — |
| 12F | 现金流量表自动化实训室 | [用pandas制作现金流量表](pandas-cashflow-lab/)（实习讲义） |
| 11F | 管理会计团队 | [11 管理会计 — 从数字的局限到决策](11_managerial_accounting.zh.html) |
| 10F | 现金流与财务比率诊断室 | [10 现金流量表与财务分析](10_cashflow_ratios.zh.html) |
| 9F | 周转率分析组 | [09 财务报表Review — 周转率与时点差异](09_turnover_review.zh.html) |
| 8F | 资产负债表复盘团队 | [08 资产负债表重温](08_balance_sheet_review.zh.html) |
| 7F | 现金流进阶团队 | 第 7 周 · 筹备中 |
| 6M | 期中复习休息室 | [期中总结与测验](06m_midterm_review.zh.html) |
| 5F | 数据分析室 | [05 Python基础 — 四种容器](05_python_basics.zh.html) |
| 4F | 资产·税务团队 | [04 资产与税务](04_fixed_assets_tax.zh.html) |
| 3F | 采购·费用诊断组 | [03 采购与费用](03_payables_prepaid.zh.html) |
| 2F | 销售·库存诊断团队 | [02 销售与存货](02_revenue_inventory.zh.html) |
| 1F | 基础诊断团队 | [01 财务会计基础概念与会计信息](01_accounting_basics.zh.html) |
| L | 大厅 · 客户接待室 | [目录](index.zh.html) |

3D 由 three.js（jsDelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能正常导航。

## 结构（10 页 + 目录 + 12 层实训）

| 页 | 房间 ① ② ③ | 对决（结果） |
|---|---|---|
| 01 会计基础 | 会计等式 · 权责发生制 · 试算表与财务报表 | 银行存款余额就是赚到的钱吗？（果蝇研究员） |
| 02 销售·库存 | 应收账款 · 坏账准备 · 销售成本与库存 | 销售额大的一方就赢了吗？（果蝇研究员） |
| 03 进货·费用 | 应付账款与付款条件 · 预付费用 · 固定成本与变动成本 | 无折扣的赊购，要马上付吗？（算盘宝） |
| 04 资产·税务 | 直线法 · 余额递减法 · 企业所得税与净利润 | 烤箱费一次性计入费用？（果蝇研究员） |
| 05 Python 基础 | list·dict · array·DataFrame · 分组计数与作图 | 该用平均数还是中位数？（果蝇研究员） |
| 06M 期中复习 | 第一部分摘要 · 第二部分 20 题练习 · 第三部分 5 道业务计算题 | — |
| 08 资产负债表复盘 | 存货计价 · 资本性支出 · 直线法与余额递减法比较 | 哪种存货计价方法利润最大？（有条件） |
| 09 周转率 | 应收账款周转率 · 存货周转率 · 时点差异 | 要缩短存货周转天数吗？（算盘宝） |
| 10 现金流·财务比率 | 直接法 · 间接法 · 八种财务比率 | 净利润高的公司就健康吗？（果蝇研究员） |
| 11 管理会计 | 数字的局限（结算时点·杜邦分析）· 贡献边际与盈亏平衡 · 经营杠杆与自动化投资 | 自动化就一定更安全吗？（有条件） |

对决结果为：果蝇研究员胜 5 · 算盘宝胜 2 · 有条件 2。

## 各周页面的结构（面向非专业读者）

3D 总部大楼 → 封面 → 首屏 → 致初次来访者（三行）→ 研究室成员 → 为何选这个主题 → 房间①②③ → 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个房间包含：带走的一点 · 为何用这个方法 · 为不擅长公式的助手代问的框（学校数学单元 → 式子拆解 → 用数字试算）· 用日常来比喻 | 会计上的含义 · 房间对话 · 实验 · 解答与本房间的局限 · 折叠的 Python 代码 · 两道随堂测验。

每个页面都是单一文件，无需外部文件即可打开（字体来自 Google Fonts，3D 来自 three.js CDN）。

## 数据与准确性

- Cafe Koi 与示例公司的数字均为**仅供说明的示例值**，并非真实企业数据。本内容仅供教育用途，不构成会计、税务或投资建议。
- 所有数字均已重新计算。与原始数据不同之处，已记录在各页页脚的「与原始数据不同之处」中。

| 周次 | 原始数据 | 本系列 |
|---|---|---|
| 3 | 广告费预付 300 万韩元中，同时出现「100 万韩元计入费用」和「300 万韩元 / 6 个月」两种写法 | 统一为 6 个月平均摊销（每月 50 万韩元） |
| 4 | 实训资料（workshop-koi-4q.csv）中的企业所得税 176 万韩元（假设税前利润 800 万韩元） | 按同一资料分录计算的税前利润 380 万韩元 × 22% = 83.6 万韩元 |
| 8 | 先进先出法期末存货 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 后进先出法期末存货 8,000 · 销售成本 10,500 · 毛利 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 加权平均法单价 88.75（期末存货 7,988，销售成本 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「看到第 7 年，直线法与余额递减法合计大致相同」 | 直线法 3,000 万韩元，余额递减法（20%）约 2,370.9 万韩元 |
| 9 | 预付费用示例 $2,060,000 / 52 × 4 = $160,000 | 约 $158,462（约 16 万美元） |
| 11 | 安全边际率 16.2%（以未取整的盈亏平衡销售额为基础） | 与教案一致写作 16.2%，并在页脚说明计算依据 |
| 5·8·9·10·11 | 课程大纲中的周次主题 | 以实际教案的主题为准 |

## 尚未完成的部分

- 第 7 周（现金流量表进阶）待教案准备好后补充（大楼中的灰色层）。
- 12 层实训讲义中尚无返回总部大楼的链接。

## 文件

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

撰文 · 安相善（www.ahnboat.xyz）· M-Robo 公司 CEO。角色名称、设定与插图的版权归安相善（个人）所有，未经许可不得使用。

---

<a id="ja"></a>

# Pythonと会計データ分析 — AI会計コンサルティング研究室

![Pythonと会計データ分析 — P&Aパートナーズ本社タワーの模型を囲む研究室の仲間たち](assets/series_key.jpg)

> 財務諸表を読み、Pythonで企業の価値を計算できるだろうか？

大学講義「Pythonと会計データ分析」（2026年度後期）の教材を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、非公開の仲間X1・X2・X3が傍聴席を担当します。すべての実験をブラウザで直接動かして確かめられます。

- **すぐ見る:** https://adminmrobo.github.io/python-accounting-analytics/index.ja.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **実習・課題の本:** [pandasで作るキャッシュフロー計算書](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 損益計算書・貸借対照表から間接法のキャッシュフロー計算書をpandasで作り、学籍番号で作った会社のCSVをColabに上げてキャッシュフロー計算書・グラフ・財務比率を作り、生成AIで分析レポートまで（36話、課題案内を含む）。フォルダ`pandas-cashflow-lab/`、生成機`pandas-cashflow-lab/generator.html`

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開く。
- 言語版のファイルは`名前.言語コード.html`の形式。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — P&A パートナーズ本社タワー（3D）

どのページの最初の画面も、架空の AI 会計コンサルティング会社 **P&A パートナーズ（Python & Accounting Partners）** の本社タワーです。週ごとに一つのチーム、チームごとに一つの階があり、各階では顧客企業「カフェ・コイ」をその週のツールで診断します。

- **目次（ロビー）：** 建物全体を3Dで見せます。階を押すとチームの案内カードが開き、右の階別案内板からそのまま上がれます。
- **週のページ：** その階が建物の外に取り出され、階の平面図になります。部屋がそのページのスペースです（案内デスク＝3行要約、部屋①②③＝スペース、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。

| 階 | チーム | ページ |
|---|---|---|
| R | 屋上庭園 | — |
| 12F | キャッシュフロー表自動化実習室 | [pandas で作るキャッシュフロー表](pandas-cashflow-lab/)（実習講義案） |
| 11F | 管理会計チーム | [11 管理会計 — 数字の限界から意思決定まで](11_managerial_accounting.ja.html) |
| 10F | キャッシュフロー・財務比率診断室 | [10 キャッシュフロー表と財務分析](10_cashflow_ratios.ja.html) |
| 9F | 回転率分析チーム | [09 財務諸表レビュー — 回転率と時点の違い](09_turnover_review.ja.html) |
| 8F | 貸借対照表レビューチーム | [08 貸借対照表を見直す](08_balance_sheet_review.ja.html) |
| 7F | キャッシュフロー応用チーム | 7週目 · 準備中 |
| 6M | 中間点検ラウンジ | [中間まとめと小テスト](06m_midterm_review.ja.html) |
| 5F | データ分析室 | [05 Python の基礎 — 四つの器](05_python_basics.ja.html) |
| 4F | 資産・税務チーム | [04 資産と税金](04_fixed_assets_tax.ja.html) |
| 3F | 仕入・費用診断チーム | [03 仕入と費用](03_payables_prepaid.ja.html) |
| 2F | 売上・在庫診断チーム | [02 売上と在庫](02_revenue_inventory.ja.html) |
| 1F | 基礎診断チーム | [01 財務会計の基礎概念と会計情報](01_accounting_basics.ja.html) |
| L | ロビー · 顧客応接室 | [目次](index.ja.html) |

3D は three.js（jsdelivr CDN）で描画します。読み込めなくても右の案内板だけで移動できます。

## 構成（10ページ＋目次＋12階の実習）

| ページ | スペース ① ② ③ | 対決（結果） |
|---|---|---|
| 01 会計の基礎 | 会計等式・発生主義・試算表と財務諸表 | 預金残高がそのまま儲けだろうか？（ショウジョウバエ） |
| 02 売上・在庫 | 売掛金・貸倒引当金・売上原価と在庫 | 売上が大きい方が勝ちだろうか？（ショウジョウバエ） |
| 03 仕入・費用 | 買掛金と支払条件・前払費用・固定費と変動費 | 割引のない掛け買い、すぐ払うべき？（アバボット） |
| 04 資産・税金 | 定額法・定率法・法人税と純利益 | オーブン代を一度に費用へ？（ショウジョウバエ） |
| 05 Python の基礎 | list・dict・array・DataFrame・数えて描く | 平均か中央値か？（ショウジョウバエ） |
| 06M 中間点検 | 第1部まとめ・第2部 小テスト20問・第3部 業務計算5問 | — |
| 08 貸借対照表レビュー | 在庫の評価・資本的支出・定額と定率の比較 | 利益が大きくなる在庫評価法は？（条件付き） |
| 09 回転率 | 売掛金回転率・在庫回転率・時点の違い | 在庫回転期間を短くすべき？（アバボット） |
| 10 キャッシュフロー・財務比率 | 直接法・間接法・財務比率8つ | 純利益が大きい会社は健全だろうか？（ショウジョウバエ） |
| 11 管理会計 | 数字の限界（決算時点・DuPont）・貢献利益と損益分岐点・営業レバレッジと自動化投資 | 自動化すればより安全になるか？（条件付き） |

対決の結果はショウジョウバエの勝ち 5・アバボットの勝ち 2・条件付き 2 です。

## 各週ページの構造（非専門家向け）

3D本社タワー → 表紙 → ヒーロー → はじめての方へ（3行） → 研究室の仲間 → なぜこのテーマか → スペース ①②③ → ひと目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

スペースごとに：持ち帰る一つのこと・なぜこの方法か・数式が苦手な助手が代わりに聞く箱（学校の数学の単元 → 式のパーツ → 数字で試す）・身近にたとえると | 会計では · スペースの対話 · 実験 · 解き方とこのスペースの限界 · 折りたたんだ Python コード · 確認クイズ2問。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントは Google Fonts、3D は three.js CDN）。

## データと正確さ

- カフェ・コイと例の会社の数字はすべて **説明用の例示値** で、実際の企業データではありません。教育用であり、会計・税務・投資の助言ではありません。
- 数字はすべて計算し直し、元資料と違う箇所は各ページのフッターの **「元資料と違えて書いた箇所」** に記しました。

| 週 | 元資料 | このシリーズ |
|---|---|---|
| 3 | 広告費の前払い300万ウォンのうち「100万ウォンを費用化」と「300万ウォン / 6か月」が併記されている | 6か月均等（月50万ウォン）に統一 |
| 4 | 実習資料（workshop-koi-4q.csv）の法人税176万ウォン（税引前利益800万ウォンと仮定） | 同資料の仕訳から計算した税引前利益380万ウォン × 22% = 83.6万ウォン |
| 8 | 先入先出法の期末在庫 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 後入先出法の期末在庫 8,000・売上原価 10,500・売上総利益 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 平均法の単価 88.75（期末在庫 7,988、売上原価 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「7年目まで見れば定額法と定率法の合計は似る」 | 定額法 3,000万ウォン、定率法 20% 約 2,370.9万ウォン |
| 9 | 前払費用の例 $2,060,000 / 52 × 4 = $160,000 | 約 $158,462（約16万ドル） |
| 11 | 安全余裕率 16.2%（四捨五入前の損益分岐売上高基準） | 教案どおり 16.2% と書き、フッターに計算基準を明記 |
| 5·8·9·10·11 | 講義計画書の週のテーマ | 実際の教案のテーマに従う |

## まだないもの

- 7週目（キャッシュフロー表応用）は、教案が用意でき次第追加します（建物のグレーの階）。
- 12階の実習講義案から本社タワーへ戻るリンクはまだありません。

## ファイル

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## もう一度ビルドする

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

執筆 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表。キャラクター名・設定・絵の著作権は安相善（個人）にあり、許可なく使用できません。

---

<a id="uz"></a>

# Python va buxgalteriya ma'lumotlarini tahlil qilish — AI buxgalteriya maslahat laboratoriyasi

![Python va buxgalteriya ma'lumotlarini tahlil qilish — P&A Partners bosh ofisi modelini o'rab turgan laboratoriya xodimlari](assets/series_key.jpg)

> Moliyaviy hisobotni o'qib, Python bilan kompaniya qiymatini hisoblash mumkinmi?

Universitet kursi "Python va buxgalteriya ma'lumotlarini tahlil qilish" (2026-yil, 2-semestr) darsligini **bakalavr bo'lmagan o'quvchilar uchun laboratoriya sharhi** ko'rinishida qayta yaratilgan seriyasi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · Hisob-kitob robot boshqaradi; bellashuvda stajyor Sia va Moa hakam, ko'rinmas a'zolar X1·X2·X3 tomoshabin. Barcha tajribalarni brauzerda o'zingiz boshqarib ko'rishingiz mumkin.

- **Bevosita ochish:** https://adminmrobo.github.io/python-accounting-analytics/index.uz.html
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **Amaliy va topshiriq kitobi:** [Pandas bilan pul oqimi hisoboti](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — foyda va zarar hisoboti hamda balans varaqasidan bevosita usul bo'yicha pul oqimi hisobotini pandas bilan tuzish, talaba raqami bilan yaratilgan kompaniya CSVsini Colab ga yuklab pul oqimi hisoboti, grafiklar va moliyaviy koeffitsiyentlarni olish, so'ng sun'iy intellekt bilan tahliliy hisobotgacha (36 bob, topshiriq ko'rsatmasi bilan). Papka `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Til

Bu seriya koreys tilidagi asl nusxasi va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita ochish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita ko‘rish](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Birinchi ekran — P&A Partners bosh minorasi (3D)

Har bir sahifaning birinchi ekrani xayoliy AI buxgalteriya maslahat kompaniyasi **P&A Partners (Python & Accounting Partners)** bosh minorasidir. Har bir hafta bir jamoa, har bir jamoa bir qavat, va har bir qavatda mijoz «Cafe Koi» shu haftaning vositasi bilan tashxis qilinadi.

- **Mundarija (lobbi):** butun bino 3D ko‘rinishda. Qavatni bossangiz jamoa kartasi ochiladi, o‘ngdagi qavat ko‘rsatkichi orqali to‘g‘ridan-to‘g‘ri yuqoriga chiqish mumkin.
- **Hafta sahifasi:** o‘sha qavat binodan tashqariga olinib qavat rejasiga aylanadi. Xonalar sahifaning bo‘limlari bo‘ladi (ma’lumot xonasi=3 qatorli xulosa, ①②③ xonalar=bo‘limlar, boshqaruv xonasi=dashbord, bellashuv zali, yig‘ishtirish stoli, arxiv).

| qavat | jamoa | sahifa |
|---|---|---|
| R | Tom bog‘i | — |
| 12F | Pul oqimi hisobotini avtomatlashtirish laboratoriyasi | [pandas bilan pul oqimi hisoboti](pandas-cashflow-lab/) (amaliy ma’ruza rejasi) |
| 11F | Boshqaruv hisobi jamoasi | [11 Boshqaruv hisobi — raqamlar chegarasidan qarorgacha](11_managerial_accounting.uz.html) |
| 10F | Pul oqimi va moliyaviy koeffitsiyentlar tashxis xonasi | [10 Pul oqimi hisoboti va moliyaviy tahlil](10_cashflow_ratios.uz.html) |
| 9F | Aylanma tahlil jamoasi | [09 Moliyaviy hisobotlar sharhi — aylanma va vaqt farqi](09_turnover_review.uz.html) |
| 8F | Balans hisobotini ko'rib chiqish guruhi | [08 Moliyaviy holat hisobotini qayta ko‘rish](08_balance_sheet_review.uz.html) |
| 7F | Pul oqimi chuqur jamoasi | 7-hafta · tayyorlanmoqda |
| 6M | O'rta nazorat lounge | [Oraliq xulosa va test](06m_midterm_review.uz.html) |
| 5F | Ma'lumot tahlili xonasi | [05 Python asoslari — to‘rt idish](05_python_basics.uz.html) |
| 4F | Aktivlar va soliq jamoasi | [04 Aktivlar va soliq](04_fixed_assets_tax.uz.html) |
| 3F | Xarid va xarajat tashxisi jamoasi | [03 Xaridlar va xarajatlar](03_payables_prepaid.uz.html) |
| 2F | Savdo va zaxira tashxisi jamoasi | [02 Savdo va zaxira](02_revenue_inventory.uz.html) |
| 1F | Asosiy tashxis jamoasi | [01 Moliyaviy hisobotning asosiy tushunchalari va buxgalteriya ma’lumoti](01_accounting_basics.uz.html) |
| L | Lobbi · mijoz qabulxonasi | [Mundarija](index.uz.html) |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa, o‘ngdagi ko‘rsatkich orqali bemalol o‘tish mumkin.

## Tuzilishi (10 sahifa + mundarija + 12-qavat amaliyoti)

| sahifa | bo‘lim ① ② ③ | Bellashuv (natija) |
|---|---|---|
| 01 Buxgalteriya asoslari | Hisob tenglamasi · hisoblash printsipi · sinov balansi va moliyaviy hisobotlar | Bank qoldig‘i daromadmi? (pashsha) |
| 02 Savdo · zaxira | Debitorlik qarzi · shubhali qarz zaxirasi · sotilgan tovar tannarxi va zaxira | Savdo katta bo‘lgan g‘olibmi? (pashsha) |
| 03 Xarid · xarajat | Kreditorlik qarzi va to‘lov shartlari · oldindan to‘langan xarajat · doimiy va o‘zgaruvchan xarajat | Chegirmasiz nasiya — darhol to‘laymi? (AbaBot) |
| 04 Aktivlar · soliq | Chiziqli usul · kamayuvchi qoldiq usuli · foyda solig‘i va sof foyda | Pech narxini bir martada xarajatga yozish? (pashsha) |
| 05 Python asoslari | list·dict · array·DataFrame · sanash va grafik | O‘rtacha yoki mediana? (pashsha) |
| 06M Oraliq tekshiruv | 1-qism xulosa · 2-qism 20 savollik test · 3-qism 5 ta amaliy hisob | — |
| 08 Moliyaviy holat hisoboti sharhi | Zaxirani baholash · kapital xarajat · chiziqli va kamayuvchi qoldiq taqqoslash | Foyda ko‘p ko‘rinadigan zaxira baholash usuli? (shartli) |
| 09 Aylanma | Debitorlik qarzi aylanmasi · zaxira aylanmasi · vaqt farqi | Zaxira aylanish muddatini qisqartiramizmi? (AbaBot) |
| 10 Pul oqimi · moliyaviy koeffitsiyentlar | To‘g‘ri usul · bilvosita usul · moliyaviy koeffitsiyentlar sakkizta | Sof foydasi katta kompaniya sog‘lommi? (pashsha) |
| 11 Boshqaruv hisobi | Raqamlar chegarasi (hisobot sanasi · DuPont) · hissa foydasi va zararsizlik nuqtasi · operatsion leverage va avtomatlashtirish investitsiyasi | Avtomatlashtirish xavfsizroqmi? (shartli) |

Bellashuv natijasi: pashsha g‘olib 5 · AbaBot g‘olib 2 · shartli 2.

## Har bir hafta sahifasining tuzilishi (noqisoblar uchun)

3D bosh minora → muqova → kirish → «Birinchi kelganlarga» (3 qator) → laboratoriya a’zolari → nega bu mavzu → bo‘lim ①②③ → bir qarashda dashbord → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

Har bir bo‘limda: bitta olib ketadigan narsa · nega bu usul · formulalardan qo‘rqadigan yordamchi o‘rniga so‘raydigan quti (maktab matematikasi mavzusi → formula bo‘lagi → raqamlar bilan sinab ko‘rish) · kundalik hayotda | buxgalteriyada · bo‘lim suhbati · tajriba · yechim va bu bo‘limning chegarasi · yig‘ilgan Python kodi · tekshiruv testi 2 savol.

Har bir sahifa bitta fayl va tashqi fayllarsiz ochiladi (shriftlar Google Fonts, 3D three.js CDN).

## Ma’lumotlar va aniqlik

- Cafe Koi va namunaviy kompaniya raqamlari barchasi **tushuntirish uchun misol qiymatlar** bo‘lib, haqiqiy korxona ma’lumotlari emas. Bu o‘quv material bo‘lib, buxgalteriya, soliq yoki investitsiya bo‘yicha maslahat emas.
- Barcha raqamlar qayta hisoblangan; asl manbadan farq qilgan joylar har bir sahifa pastidagi **«asl manbadan farqli qilib yozilgan joylar»** bo‘limida yozilgan.

| Hafta | Asl manba | Bu seriya |
|---|---|---|
| 3 | Reklama uchun oldindan to‘langan 3 000 000 so‘mdan «1 000 000 so‘mi xarajatga» va «3 000 000 / 6 oy» birga keladi | 6 oy teng bo‘linadi (oyiga 500 000 so‘m) |
| 4 | Amaliy material (workshop-koi-4q.csv)dagi foyda solig‘i 1 760 000 so‘m (soliqdan oldingi foyda 8 000 000 deb faraz qilingan) | Shu materialdagi yozuvlar bo‘yicha hisoblangan soliqdan oldingi foyda 3 800 000 × 22% = 836 000 so‘m |
| 8 | FIFO oxirgi zaxira 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO oxirgi zaxira 8 000 · sotilgan tovar tannarxi 10 500 · yalpi foyda 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | O‘rtacha usul birlik narxi 88.75 (oxirgi zaxira 7 988, sotilgan tovar tannarxi 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «7-yilgacha qarasak chiziqli va kamayuvchi qoldiq yig‘indisi bir xil» | Toʻgʻri chiziqli usul 30 million von, kamayuvchi qoldiq usuli 20% taxminan 23,709,000 von |
| 9 | Oldindan to‘langan xarajat misoli $2,060,000 / 52 × 4 = $160,000 | Taxminan $158,462 (taxminan 160 ming dollar) |
| 11 | Xavfsizlik chegarasi 16.2% (yaxlitlashdan oldingi zararsizlik savdosi bo‘yicha) | Darslikdagi kabi 16.2% yoziladi va pastki qismda hisoblash asosi ko‘rsatiladi |
| 5·8·9·10·11 | Ma’ruza rejasidagi hafta mavzusi | Haqiqiy darslik mavzusiga amal qilinadi |

## Hali yo‘q

- 7-hafta (pul oqimi hisoboti chuqur) darslik tayyor bo‘lganda qo‘shiladi (binoning kulrang qavati).
- 12-qavat amaliy ma’ruza rejasidan bosh minoraga qaytish havolasi hali yo‘q.

## Fayllar

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari. Qahramonlar nomi, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Анализ бухгалтерских данных на Python — исследовательская лаборатория бухгалтерского консалтинга на ИИ

![Анализ бухгалтерских данных на Python — сотрудники лаборатории у макета штаб-квартиры P&A Partners](assets/series_key.jpg)

> Можно ли читать финансовую отчётность и вычислять показатели компании на Python?

Это серия, переработанная из учебного пособия университетского курса «Анализ бухгалтерских данных на Python» (2026, осенний семестр) в **пояснительные страницы лаборатории для читателей без специальной подготовки**. Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; в поединках судят стажёры Сия и Моа, а наблюдают закрытые персонажи X1, X2 и X3. Все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/python-accounting-analytics/index.ru.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Практикум и задания:** [Отчёт о движении денежных средств в pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — косвенный метод по отчёту о прибылях и убытках и балансу в pandas; CSV компании с вашим номером студента загружается в Colab, создаются отчёт о движении денежных средств, графики и коэффициенты, затем аналитический отчёт с помощью генеративного ИИ (36 глав, включено задание). Папка `pandas-cashflow-lab/`, генератор `pandas-cashflow-lab/generator.html`

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Адрес переводной версии открывается напрямую.
- Чтобы открыть сразу на нужном языке, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть сразу](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Первый экран — 3D-башня головного офиса P&A Partners

Первый экран каждой страницы — головной офис вымышленной консалтинговой компании по ИИ-учёту **P&A Partners (Python & Accounting Partners)**. Каждая неделя — это одна команда, каждая команда — один этаж, а на каждом этаже клиентская компания «Кафе Коё» разбирается инструментами этой недели.

- **Оглавление (лобби):** здесь показано всё здание в 3D. Нажмите на этаж, чтобы открыть карточку команды; справа есть указатель этажей для быстрого перехода.
- **Страница недели:** этаж «вынимается» из здания и становится планом этажа. Комнаты — это разделы страницы (стойка с кратким резюме, комнаты ①②③ = разделы, пункт управления = дашборд, зал поединков, стол итогов, архив).

| этаж | команда | страница |
|---|---|---|
| R | Крыша-сад | — |
| 12F | Практикум по автоматизации отчёта о движении денежных средств | [Отчёт о движении денежных средств на pandas](pandas-cashflow-lab/) (конспект занятия) |
| 11F | Отдел управленческого учёта | [11 Управленческий учёт — от границ цифр до решений](11_managerial_accounting.ru.html) |
| 10F | Лаборатория денежных потоков и финансовых коэффициентов | [10 Отчёт о движении денежных средств и финансовый анализ](10_cashflow_ratios.ru.html) |
| 9F | Команда анализа оборачиваемости | [09 Обзор отчётности — оборачиваемость и разрыв во времени](09_turnover_review.ru.html) |
| 8F | Команда обзора баланса | [08 Баланс заново](08_balance_sheet_review.ru.html) |
| 7F | Команда углублённых денежных потоков | Неделя 7 · в разработке |
| 6M | Лаунж промежуточной проверки | [Промежуточное резюме и тест](06m_midterm_review.ru.html) |
| 5F | Аналитическая лаборатория | [05 Основы Python — четыре контейнера](05_python_basics.ru.html) |
| 4F | Команда активов и налогов | [04 Активы и налоги](04_fixed_assets_tax.ru.html) |
| 3F | Команда закупок и расходов | [03 Закупки и расходы](03_payables_prepaid.ru.html) |
| 2F | Отдел диагностики выручки и запасов | [02 Продажи и запасы](02_revenue_inventory.ru.html) |
| 1F | Команда базового анализа | [01 Основы финансового учёта и учётная информация](01_accounting_basics.ru.html) |
| L | Лобби · приёмная для клиентов | [Оглавление](index.ru.html) |

3D строится на three.js (CDN jsDelivr). Если библиотека не загрузилась, можно переходить по указателю справа.

## Состав (10 страниц + оглавление + практикум на 12 этаже)

| страница | Комнаты ① ② ③ | Поединок (результаты) |
|---|---|---|
| 01 Основы учёта | Балансовое уравнение · начисление · оборотная ведомость и отчётность | Баланс на счёте — это и есть заработанные деньги? (дрозофила) |
| 02 Продажи и запасы | Дебиторка · резерв по сомнительным долгам · себестоимость и запасы | Побеждает тот, у кого выручка больше? (дрозофила) |
| 03 Закупки и расходы | Кредиторка и условия оплаты · предоплаченные расходы · постоянные и переменные затраты | Беспроцентная отсрочка — сразу платить? (АбаБот) |
| 04 Активы и налоги | Линейный метод · метод уменьшаемого остатка · налог на прибыль и чистая прибыль | Печь целиком в расходы сразу? (дрозофила) |
| 05 Основы Python | list·dict · array·DataFrame · подсчёт по группам и графики | Среднее или медиана? (дрозофила) |
| 06M Промежуточная проверка | Часть 1 — резюме · часть 2 — набор из 20 задач · часть 3 — 5 расчётных задач по работе | — |
| 08 Обзор баланса | Оценка запасов · капитальные затраты · сравнение линейного и ускоренного методов | Какой метод оценки запасов завышает прибыль? (условно) |
| 09 Оборачиваемость | Оборачиваемость дебиторки · оборачиваемость запасов · разрыв во времени | Сократить срок оборота запасов? (АбаБот) |
| 10 Денежные потоки и финансовые коэффициенты | Прямой и косвенный методы · восемь финансовых коэффициентов | Компания с большой чистой прибылью здорова? (дрозофила) |
| 11 Управленческий учёт | Границы цифр (момент закрытия · DuPont) · маржинальный доход и точка безубыточности · операционный рычаг и инвестиции в автоматизацию | Автоматизация сделает всё безопаснее? (условно) |

Итог поединков: дрозофила побеждает 5 раз · АбаБот — 2 · условно — 2.

## Структура страницы каждой недели (для непрофессионалов)

3D-башня головного офиса → обложка → герой → для тех, кто впервые (3 строки) → команда лаборатории → почему эта тема → комнаты ①②③ → дашборд → поединок → итоги → финал → указатель знаний → пакет онтологии и библиографии → подвал.

В каждой комнате: одна вещь, которую стоит унести с собой · почему выбран этот метод · блок для ассистента, который боится формул (школьная тема → части формулы → попробуем на цифрах) · В быту | В учёте · диалог комнаты · эксперимент · разбор и границы этой комнаты · свёрнутый код Python · 2 контрольных вопроса.

Каждая страница — один файл, открывается без внешних файлов (шрифты — Google Fonts, 3D — CDN three.js).

## Данные и точность

- Все цифры «Кафе Коё» и примеров компаний — **примерные значения для иллюстрации**, а не реальные данные компаний. Материалы образовательные и не являются консультацией по учёту, налогам или инвестициям.
- Все цифры пересчитаны заново; места, где они отличаются от исходных данных, перечислены в разделе **«Где цифры отличаются от исходных»** внизу каждой страницы.

| Неделя | Исходные данные | Этот курс |
|---|---|---|
| 3 | Из предоплаты за рекламу в 3 млн вон одновременно встречаются варианты «списать 1 млн вон на расходы» и «3 млн вон на 6 месяцев» | Единообразно: равномерно за 6 месяцев (по 500 000 вон в месяц) |
| 4 | Налог на прибыль 1 760 000 вон в учебном файле (workshop-koi-4q.csv, предполагаемая прибыль до налогов 8 000 000 вон) | Прибыль до налогов 3 800 000 вон по проводкам того же файла × 22% = 836 000 вон |
| 8 | Конечный запас по FIFO: 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Конечный запас по LIFO: 8 000 · себестоимость 10 500 · валовая прибыль 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Средневзвешенная цена 88,75 (конечный запас 7 988, себестоимость 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «До 7-го года линейный и ускоренный методы в сумме дают примерно одинаковый результат» | Линейный метод: 30 000 000 ₽, метод уменьшаемого остатка 20%: около 23 709 000 ₽ |
| 9 | Пример предоплаченных расходов: $2 060 000 / 52 × 4 = $160 000 | Около $158 462 (примерно 160 тысяч долларов) |
| 11 | Запас безопасности 16,2 % (по точке безубыточности до округления) | Как в конспекте — 16,2 %, с пояснением расчётной базы внизу |
| 5·8·9·10·11 | Темы недель из программы курса | Берутся темы из фактических конспектов |

## Что ещё не готово

- Неделя 7 (углублённый отчёт о денежных потоках) будет добавлена, когда будет готов конспект (серый этаж в здании).
- Ссылки из практикума на 12 этаже обратно в головной офис пока нет.

## Файлы

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Текст · Ан Санпсон (www.ahnboat.xyz) · генеральный директор M-Robo. Авторские права на имена персонажей, сеттинг и иллюстрации принадлежат Ан Санпсону (как физическому лицу); использование без разрешения не допускается.

---

<a id="vi"></a>

# Phân tích dữ liệu kế toán bằng Python — Phòng nghiên cứu tư vấn kế toán AI

![Phân tích dữ liệu kế toán bằng Python — Các thành viên phòng nghiên cứu quanh mô hình tòa nhà trụ sở P&A Partners](assets/series_key.jpg)

> Đọc báo cáo tài chính và tính các chỉ số doanh nghiệp bằng Python có được không?

Đây là loạt bài viết tạo lại giáo trình "Phân tích dữ liệu kế toán bằng Python" (học kỳ 2 năm 2026) thành **trang giải thích của phòng nghiên cứu dành cho người không chuyên**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu ruồi giấm · AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài, còn các thành viên bí mật X1·X2·X3 ngồi khán đài. Mọi thí nghiệm đều có thể thao tác trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/python-accounting-analytics/index.vi.html
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **Sách thực hành và bài tập:** [Báo cáo lưu chuyển tiền tệ bằng pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — lập báo cáo lưu chuyển tiền tệ theo phương pháp gián tiếp từ báo cáo kết quả kinh doanh và bảng cân đối kế toán bằng pandas, tải CSV công ty theo mã số sinh viên lên Colab để tạo báo cáo lưu chuyển tiền tệ, biểu đồ và chỉ số tài chính, rồi hoàn thiện báo cáo phân tích bằng AI tạo sinh (36 chương, có hướng dẫn bài tập). Thư mục `pandas-cashflow-lab/`, máy tạo `pandas-cashflow-lab/generator.html`

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — Tòa nhà trụ sở P&A Partners (3D)

Màn hình đầu tiên của mọi trang là tòa nhà trụ sở của công ty tư vấn kế toán AI giả định **P&A Partners (Python & Accounting Partners)**. Mỗi tuần là một đội, mỗi đội là một tầng, và mỗi tầng chẩn đoán khách hàng "Café Koi" bằng công cụ của tuần đó.

- **Mục lục (sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn vào một tầng để mở thẻ giới thiệu nhóm; bảng chỉ dẫn từng tầng bên phải giúp bạn lên tầng đó ngay.
- **Trang tuần:** Tầng đó được tách ra khỏi tòa nhà và trở thành mặt bằng tầng. Mỗi phòng là một mục của trang đó (bàn tiếp tân = tóm tắt 3 dòng, phòng ①②③ = các mục, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, phòng tài liệu).

| tầng | nhóm | trang |
|---|---|---|
| R | Vườn trên mái | — |
| 12F | Phòng thực hành lập báo cáo lưu chuyển tiền tệ tự động | [Báo cáo lưu chuyển tiền tệ bằng pandas](pandas-cashflow-lab/) (giáo án thực hành) |
| 11F | Phòng kế toán quản trị | [11 Kế toán quản trị — Từ giới hạn của con số đến quyết định](11_managerial_accounting.vi.html) |
| 10F | Phòng chẩn đoán lưu chuyển tiền tệ và tỷ số tài chính | [10 Báo cáo lưu chuyển tiền tệ và phân tích tài chính](10_cashflow_ratios.vi.html) |
| 9F | Tổ phân tích vòng quay | [09 Ôn lại báo cáo tài chính — Vòng quay và chênh lệch thời điểm](09_turnover_review.vi.html) |
| 8F | Nhóm xem lại bảng cân đối kế toán | [08 Xem lại bảng cân đối kế toán](08_balance_sheet_review.vi.html) |
| 7F | Nhóm dòng tiền nâng cao | Tuần 7 · Đang chuẩn bị |
| 6M | Phòng ôn giữa kỳ | [Tóm tắt ôn tập giữa kỳ và câu đố](06m_midterm_review.vi.html) |
| 5F | Phòng phân tích dữ liệu | [05 Cơ bản Python — Bốn cái thùng](05_python_basics.vi.html) |
| 4F | Nhóm tài sản·thuế | [04 Tài sản và thuế](04_fixed_assets_tax.vi.html) |
| 3F | Đội chẩn đoán mua·chi phí | [03 Mua hàng và chi phí](03_payables_prepaid.vi.html) |
| 2F | Đội Doanh thu · Hàng tồn | [02 Doanh thu và tồn kho](02_revenue_inventory.vi.html) |
| 1F | Đội chẩn đoán cơ bản | [01 Khái niệm cơ bản của kế toán tài chính và thông tin kế toán](01_accounting_basics.vi.html) |
| L | Sảnh · phòng tiếp khách | [Mục lục](index.vi.html) |

Hình 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải.

## Cấu trúc (10 trang + mục lục + thực hành 12 tầng)

| trang | Mục ① ② ③ | Đối đầu (kết quả) |
|---|---|---|
| 01 Cơ bản kế toán | Phương trình kế toán · cơ sở dồn tích · bảng cân đối thử và báo cáo tài chính | Số dư tài khoản có phải là lợi nhuận? (Ruồi giấm) |
| 02 Doanh thu · tồn kho | Phải thu khách hàng · dự phòng nợ xấu · giá vốn hàng bán và tồn kho | Doanh thu lớn là thắng? (Ruồi giấm) |
| 03 Mua hàng · chi phí | Phải trả người bán và điều kiện thanh toán · chi phí trả trước · chi phí cố định và biến đổi | Mua chịu không chiết khấu, trả ngay? (AbaBot) |
| 04 Tài sản · thuế | Khấu hao đường thẳng · số dư giảm dần · thuế thu nhập doanh nghiệp và lợi nhuận ròng | Tính luôn tiền lò nướng thành chi phí một lần? (Ruồi giấm) |
| 05 Cơ bản Python | list·dict · array·DataFrame · đếm nhóm và vẽ đồ thị | Trung bình hay trung vị? (Ruồi giấm) |
| 06M Kiểm tra giữa kỳ | Phần 1 tóm tắt · Phần 2 bộ đề 20 câu · Phần 3 5 bài tính nghiệp vụ | — |
| 08 Xem lại bảng cân đối kế toán | Đánh giá hàng tồn kho · chi phí vốn hóa · so sánh khấu hao đường thẳng và số dư giảm dần | Phương pháp đánh giá tồn kho làm lợi nhuận lớn hơn? (có điều kiện) |
| 09 Vòng quay | Vòng quay phải thu · vòng quay hàng tồn kho · chênh lệch thời điểm | Rút ngắn số ngày quay vòng tồn kho? (AbaBot) |
| 10 Dòng tiền · tỷ số tài chính | Phương pháp trực tiếp · gián tiếp · tám tỷ số tài chính | Công ty lãi ròng lớn thì khỏe mạnh? (Ruồi giấm) |
| 11 Kế toán quản trị | Giới hạn của con số (thời điểm chốt sổ · DuPont) · lợi nhuận đóng góp và điểm hòa vốn · đòn bẩy kinh doanh và đầu tư tự động hóa | Tự động hóa có an toàn hơn không? (có điều kiện) |

Kết quả đối đầu: Ruồi giấm thắng 5 · AbaBot thắng 2 · có điều kiện 2.

## Cấu trúc mỗi trang tuần (dành cho người không chuyên)

Tòa nhà trụ sở 3D → bìa → phần mở đầu → cho người mới (3 dòng) → thành viên phòng nghiên cứu → vì sao chọn chủ đề này → mục ①②③ → bảng điều khiển toàn cảnh → đối đầu → tổng kết → lời kết → chỉ mục tri thức → gói bản thể học · thư mục → chân trang.

Mỗi mục: Một điều cần mang theo · Vì sao dùng phương pháp này · hộp để trợ lý ngại công thức hỏi thay bạn (đơn vị toán học ở trường → mảnh công thức → thử bằng con số) · Trong đời thường | Trong kế toán · hội thoại của mục · thí nghiệm · lời giải và giới hạn của mục · mã Python gấp lại · 2 câu hỏi kiểm tra.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (phông chữ từ Google Fonts, 3D từ CDN three.js).

## Dữ liệu và độ chính xác

- Các con số của Cà phê Koi và công ty ví dụ đều là **giá trị ví dụ minh họa**, không phải dữ liệu doanh nghiệp thật. Đây là tài liệu giáo dục, không phải tư vấn kế toán, thuế hay đầu tư.
- Mọi con số đều đã được tính lại; những chỗ khác với dữ liệu gốc được ghi trong **"Chỗ đã viết khác với dữ liệu gốc"** ở chân trang mỗi trang.

| Tuần | Dữ liệu gốc | Chuỗi này |
|---|---|---|
| 3 | Trong 3 triệu won chi phí quảng cáo trả trước có "ghi nhận 1 triệu won vào chi phí" và "3 triệu won / 6 tháng" cùng xuất hiện | Thống nhất chia đều 6 tháng (500 nghìn won/tháng) |
| 4 | Thuế thu nhập doanh nghiệp 1.76 triệu won của dữ liệu thực hành (workshop-koi-4q.csv) (giả định lợi nhuận trước thuế 8 triệu won) | Lợi nhuận trước thuế 3.8 triệu won tính từ bút toán của cùng dữ liệu × 22% = 0.836 triệu won |
| 8 | Hàng tồn kho cuối kỳ theo FIFO 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Hàng tồn kho cuối kỳ theo LIFO 8,000 · giá vốn hàng bán 10,500 · lợi nhuận gộp 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Đơn giá bình quân 88.75 (hàng tồn kho cuối kỳ 7,988, giá vốn hàng bán 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Nhìn đến năm thứ 7 thì tổng khấu hao đường thẳng và số dư giảm dần gần bằng nhau" | Phương pháp đường thẳng 30.000.000 won, phương pháp số dư giảm dần 20% khoảng 23.709.000 won |
| 9 | Ví dụ chi phí trả trước $2,060,000 / 52 × 4 = $160,000 | Khoảng $158,462 (khoảng 160 nghìn đô la) |
| 11 | Biên an toàn 16,2% (theo doanh thu hòa vốn trước làm tròn) | Ghi 16,2% như giáo án và nêu rõ cơ sở tính ở chân trang |
| 5·8·9·10·11 | Chủ đề tuần trong đề cương giảng dạy | Theo chủ đề của giáo án thực tế |

## Chưa có

- Tuần 7 (dòng tiền nâng cao) sẽ được thêm khi giáo án sẵn sàng (tầng màu xám của tòa nhà).
- Chưa có liên kết quay lại tòa nhà trụ sở từ giáo án thực hành 12 tầng.

## Tệp

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo. Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun (cá nhân) và không được sử dụng khi chưa có sự cho phép.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Анализ бухгалтерских данных на Python — исследовательская лаборатория бухгалтерского консалтинга на ИИ

![Анализ бухгалтерских данных на Python — сотрудники лаборатории у макета штаб-квартиры P&A Partners](assets/series_key.jpg)

> Можно ли читать финансовую отчётность и вычислять показатели компании на Python?

Это серия, переработанная из учебного пособия университетского курса «Анализ бухгалтерских данных на Python» (2026, осенний семестр) в **пояснительные страницы лаборатории для читателей без специальной подготовки**. Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; в поединках судят стажёры Сия и Моа, а наблюдают закрытые персонажи X1, X2 и X3. Все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/python-accounting-analytics/index.ru.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Практикум и задания:** [Отчёт о движении денежных средств в pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — косвенный метод по отчёту о прибылях и убытках и балансу в pandas; CSV компании с вашим номером студента загружается в Colab, создаются отчёт о движении денежных средств, графики и коэффициенты, затем аналитический отчёт с помощью генеративного ИИ (36 глав, включено задание). Папка `pandas-cashflow-lab/`, генератор `pandas-cashflow-lab/generator.html`

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Адрес переводной версии открывается напрямую.
- Чтобы открыть сразу на нужном языке, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть сразу](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Первый экран — 3D-башня головного офиса P&A Partners

Первый экран каждой страницы — головной офис вымышленной консалтинговой компании по ИИ-учёту **P&A Partners (Python & Accounting Partners)**. Каждая неделя — это одна команда, каждая команда — один этаж, а на каждом этаже клиентская компания «Кафе Коё» разбирается инструментами этой недели.

- **Оглавление (лобби):** здесь показано всё здание в 3D. Нажмите на этаж, чтобы открыть карточку команды; справа есть указатель этажей для быстрого перехода.
- **Страница недели:** этаж «вынимается» из здания и становится планом этажа. Комнаты — это разделы страницы (стойка с кратким резюме, комнаты ①②③ = разделы, пункт управления = дашборд, зал поединков, стол итогов, архив).

| этаж | команда | страница |
|---|---|---|
| R | Крыша-сад | — |
| 12F | Практикум по автоматизации отчёта о движении денежных средств | [Отчёт о движении денежных средств на pandas](pandas-cashflow-lab/) (конспект занятия) |
| 11F | Отдел управленческого учёта | [11 Управленческий учёт — от границ цифр до решений](11_managerial_accounting.ru.html) |
| 10F | Лаборатория денежных потоков и финансовых коэффициентов | [10 Отчёт о движении денежных средств и финансовый анализ](10_cashflow_ratios.ru.html) |
| 9F | Команда анализа оборачиваемости | [09 Обзор отчётности — оборачиваемость и разрыв во времени](09_turnover_review.ru.html) |
| 8F | Команда обзора баланса | [08 Баланс заново](08_balance_sheet_review.ru.html) |
| 7F | Команда углублённых денежных потоков | Неделя 7 · в разработке |
| 6M | Лаунж промежуточной проверки | [Промежуточное резюме и тест](06m_midterm_review.ru.html) |
| 5F | Аналитическая лаборатория | [05 Основы Python — четыре контейнера](05_python_basics.ru.html) |
| 4F | Команда активов и налогов | [04 Активы и налоги](04_fixed_assets_tax.ru.html) |
| 3F | Команда закупок и расходов | [03 Закупки и расходы](03_payables_prepaid.ru.html) |
| 2F | Отдел диагностики выручки и запасов | [02 Продажи и запасы](02_revenue_inventory.ru.html) |
| 1F | Команда базового анализа | [01 Основы финансового учёта и учётная информация](01_accounting_basics.ru.html) |
| L | Лобби · приёмная для клиентов | [Оглавление](index.ru.html) |

3D строится на three.js (CDN jsDelivr). Если библиотека не загрузилась, можно переходить по указателю справа.

## Состав (10 страниц + оглавление + практикум на 12 этаже)

| страница | Комнаты ① ② ③ | Поединок (результаты) |
|---|---|---|
| 01 Основы учёта | Балансовое уравнение · начисление · оборотная ведомость и отчётность | Баланс на счёте — это и есть заработанные деньги? (дрозофила) |
| 02 Продажи и запасы | Дебиторка · резерв по сомнительным долгам · себестоимость и запасы | Побеждает тот, у кого выручка больше? (дрозофила) |
| 03 Закупки и расходы | Кредиторка и условия оплаты · предоплаченные расходы · постоянные и переменные затраты | Беспроцентная отсрочка — сразу платить? (АбаБот) |
| 04 Активы и налоги | Линейный метод · метод уменьшаемого остатка · налог на прибыль и чистая прибыль | Печь целиком в расходы сразу? (дрозофила) |
| 05 Основы Python | list·dict · array·DataFrame · подсчёт по группам и графики | Среднее или медиана? (дрозофила) |
| 06M Промежуточная проверка | Часть 1 — резюме · часть 2 — набор из 20 задач · часть 3 — 5 расчётных задач по работе | — |
| 08 Обзор баланса | Оценка запасов · капитальные затраты · сравнение линейного и ускоренного методов | Какой метод оценки запасов завышает прибыль? (условно) |
| 09 Оборачиваемость | Оборачиваемость дебиторки · оборачиваемость запасов · разрыв во времени | Сократить срок оборота запасов? (АбаБот) |
| 10 Денежные потоки и финансовые коэффициенты | Прямой и косвенный методы · восемь финансовых коэффициентов | Компания с большой чистой прибылью здорова? (дрозофила) |
| 11 Управленческий учёт | Границы цифр (момент закрытия · DuPont) · маржинальный доход и точка безубыточности · операционный рычаг и инвестиции в автоматизацию | Автоматизация сделает всё безопаснее? (условно) |

Итог поединков: дрозофила побеждает 5 раз · АбаБот — 2 · условно — 2.

## Структура страницы каждой недели (для непрофессионалов)

3D-башня головного офиса → обложка → герой → для тех, кто впервые (3 строки) → команда лаборатории → почему эта тема → комнаты ①②③ → дашборд → поединок → итоги → финал → указатель знаний → пакет онтологии и библиографии → подвал.

В каждой комнате: одна вещь, которую стоит унести с собой · почему выбран этот метод · блок для ассистента, который боится формул (школьная тема → части формулы → попробуем на цифрах) · В быту | В учёте · диалог комнаты · эксперимент · разбор и границы этой комнаты · свёрнутый код Python · 2 контрольных вопроса.

Каждая страница — один файл, открывается без внешних файлов (шрифты — Google Fonts, 3D — CDN three.js).

## Данные и точность

- Все цифры «Кафе Коё» и примеров компаний — **примерные значения для иллюстрации**, а не реальные данные компаний. Материалы образовательные и не являются консультацией по учёту, налогам или инвестициям.
- Все цифры пересчитаны заново; места, где они отличаются от исходных данных, перечислены в разделе **«Где цифры отличаются от исходных»** внизу каждой страницы.

| Неделя | Исходные данные | Этот курс |
|---|---|---|
| 3 | Из предоплаты за рекламу в 3 млн вон одновременно встречаются варианты «списать 1 млн вон на расходы» и «3 млн вон на 6 месяцев» | Единообразно: равномерно за 6 месяцев (по 500 000 вон в месяц) |
| 4 | Налог на прибыль 1 760 000 вон в учебном файле (workshop-koi-4q.csv, предполагаемая прибыль до налогов 8 000 000 вон) | Прибыль до налогов 3 800 000 вон по проводкам того же файла × 22% = 836 000 вон |
| 8 | Конечный запас по FIFO: 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Конечный запас по LIFO: 8 000 · себестоимость 10 500 · валовая прибыль 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Средневзвешенная цена 88,75 (конечный запас 7 988, себестоимость 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «До 7-го года линейный и ускоренный методы в сумме дают примерно одинаковый результат» | Линейный метод: 30 000 000 ₽, метод уменьшаемого остатка 20%: около 23 709 000 ₽ |
| 9 | Пример предоплаченных расходов: $2 060 000 / 52 × 4 = $160 000 | Около $158 462 (примерно 160 тысяч долларов) |
| 11 | Запас безопасности 16,2 % (по точке безубыточности до округления) | Как в конспекте — 16,2 %, с пояснением расчётной базы внизу |
| 5·8·9·10·11 | Темы недель из программы курса | Берутся темы из фактических конспектов |

## Что ещё не готово

- Неделя 7 (углублённый отчёт о денежных потоках) будет добавлена, когда будет готов конспект (серый этаж в здании).
- Ссылки из практикума на 12 этаже обратно в головной офис пока нет.

## Файлы

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Текст · Ан Санпсон (www.ahnboat.xyz) · генеральный директор M-Robo. Авторские права на имена персонажей, сеттинг и иллюстрации принадлежат Ан Санпсону (как физическому лицу); использование без разрешения не допускается.

---

<a id="en"></a>

# Python and Accounting Data Analytics — AI Accounting Consulting Lab

![Python and Accounting Data Analytics — lab members around the model of P&A Partners headquarters tower](assets/series_key.jpg)

> Can you read financial statements and calculate a company's value with Python?

This series is a **lab commentary page for non-majors**, rebuilt from the course materials of the university course "Python and Accounting Data Analytics" (2026, Semester 2). The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead; in showdowns, interns Sia and Moa act as judges, and secret members X1, X2, X3 sit in the audience. All experiments can be run directly in the browser.

- **Go to the page:** https://adminmrobo.github.io/python-accounting-analytics/index.en.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Practice and assignment book:** [Cash flow statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement from the income statement and balance sheet using pandas, upload the CSV of a company created from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series is available in the original Korean and six translated languages.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: On first visiting the Korean page, if your browser language is a supported one, you are moved to that language's version. Opening a translated address opens it as-is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Start here](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — P&A Partners headquarters tower (3D)

The first screen of every page is the headquarters tower of **P&A Partners (Python & Accounting Partners)**, a fictional AI accounting consulting firm. Each week is one team, each team is one floor, and on every floor the client **Cafe Koi** is diagnosed with that week's tool.

- **Index (lobby):** Shows the whole building in 3D. Click a floor to open the team card; the floor directory on the right takes you straight up to it.
- **Week page:** The floor is lifted out of the building and becomes a floor plan. The rooms are the page's sections (front desk = 3-line summary, rooms ①②③ = sections, situation room = dashboard, showdown hall, cleanup desk, archive).

| floor | team | page |
|---|---|---|
| R | Rooftop garden | — |
| 12F | Cash flow statement automation lab | [Building a cash flow statement with pandas](pandas-cashflow-lab/) (lab handout) |
| 11F | Managerial accounting team | [11 Managerial accounting — from the limits of numbers to decisions](11_managerial_accounting.en.html) |
| 10F | Cash flow & financial ratio diagnosis room | [10 Cash flow statement and financial analysis](10_cashflow_ratios.en.html) |
| 9F | Turnover analysis team | [09 Reviewing financial statements — turnover and timing differences](09_turnover_review.en.html) |
| 8F | Balance sheet review team | [08 Balance sheet, revisited](08_balance_sheet_review.en.html) |
| 7F | Advanced cash flow team | Week 7 · in preparation |
| 6M | Midterm check lounge | [Midterm summary and quiz](06m_midterm_review.en.html) |
| 5F | Data analysis lab | [05 Python basics — four containers](05_python_basics.en.html) |
| 4F | Assets & tax team | [04 Assets and taxes](04_fixed_assets_tax.en.html) |
| 3F | Purchasing & Cost Diagnostics Team | [03 Purchases and expenses](03_payables_prepaid.en.html) |
| 2F | Sales & inventory diagnosis team | [02 Sales and inventory](02_revenue_inventory.en.html) |
| 1F | Basics diagnosis team | [01 Financial accounting basics and accounting information](01_accounting_basics.en.html) |
| L | Lobby · client reception room | [Index](index.en.html) |

The 3D view is drawn with three.js (jsDelivr CDN). If it fails to load, you can still navigate using the directory panel on the right.

## Contents (10 pages + index + 12-floor lab)

| page | Rooms ① ② ③ | Showdown (results) |
|---|---|---|
| 01 Accounting basics | Accounting equation · accrual basis · trial balance and financial statements | Is the bank balance the money you've earned? (Fruit Fly) |
| 02 Sales and inventory | Accounts receivable · allowance for doubtful accounts · cost of sales and inventory | Does the bigger sales figure win? (Fruit Fly) |
| 03 Purchases and expenses | Accounts payable and payment terms · prepaid expenses · fixed and variable costs | Pay the no-discount credit purchase right away? (AbaBot) |
| 04 Assets and taxes | Straight-line · declining balance · corporate tax and net income | Expense the oven cost all at once? (Fruit Fly) |
| 05 Python basics | list and dict · array and DataFrame · counting by groups and charts | Is it the mean or the median? (Fruit Fly) |
| 06M Midterm check | Part 1 summary · Part 2 problem set of 20 questions · Part 3 five work calculations | — |
| 08 Balance sheet review | Inventory valuation · capital expenditure · straight-line vs. declining balance comparison | Which inventory valuation method gives higher profit? (conditional) |
| 09 Turnover | Receivables turnover · inventory turnover · timing differences | Should you shorten the inventory turnover period? (AbaBot) |
| 10 Cash flow and financial ratios | Direct method · indirect method · eight financial ratios | Is a company with high net income healthy? (Fruit Fly) |
| 11 Managerial accounting | Limits of numbers (closing timing · DuPont) · contribution margin and break-even · operating leverage and automation investment | Will automation make it safer? (conditional) |

The showdown results are Fruit Fly wins 5 · AbaBot wins 2 · conditional 2.

## Structure of each week's page (for non-specialists)

3D headquarters tower → cover → hero → for first-time visitors (3 lines) → lab members → why this topic → rooms ①②③ → dashboard at a glance → showdown → summary → outro → knowledge index → ontology & bibliography package → footer.

In each room: one takeaway · why this method · a box where the assistant, who struggles with formulas, asks for help (school math unit → formula pieces → try it with numbers) · in everyday terms | in accounting terms · room conversation · experiment · worked solution and this room's limits · collapsed Python code · two check questions.

Each page is a single file and opens without external files (fonts from Google Fonts, 3D from the three.js CDN).

## Data and accuracy

- All figures for Cafe Koi and the sample company are **illustrative example values** and not real company data. This is for education only and is not accounting, tax, or investment advice.
- All numbers were recalculated; where they differ from the source, this is noted in the footer of each page under **"Where I wrote differently from the source"**.

| Week | Source | This series |
|---|---|---|
| 3 | Of the 3,000,000 won prepaid advertising, both "1,000,000 won expensed" and "3,000,000 won / 6 months" appear | Unified to 6-month even allocation (500,000 won per month) |
| 4 | Corporate tax of 1,760,000 won in the lab material (assuming pre-tax income of 8,000,000 won) | Pre-tax income of 3,800,000 won calculated from journal entries in the same material × 22% = 836,000 won |
| 8 | FIFO ending inventory 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO ending inventory 8,000 · cost of sales 10,500 · gross profit 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Average-cost unit price 88.75 (ending inventory 7,988, cost of sales 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Looking over seven years, straight-line and declining balance totals are similar" | Straight-line method 30,000,000 KRW; declining balance at 20% about 23,709,000 KRW |
| 9 | Prepaid expense example $2,060,000 / 52 × 4 = $160,000 | About $158,462 (about 160 thousand dollars) |
| 11 | Margin of safety 16.2% (based on break-even sales before rounding) | Recorded as 16.2% as in the handout, with the calculation basis stated in the footer |
| 5·8·9·10·11 | Weekly topics in the course plan | Follows the topics of the actual handouts |

## Not yet available

- Week 7 (advanced cash flow statement) will be added once its handout is ready (the gray floor in the building).
- The link back to the headquarters tower from the 12-floor lab handout does not exist yet.

## Files

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. The copyright to the character names, settings, and illustrations belongs to Ahn Sangsun (individual) and may not be used without permission.

---

<a id="zh"></a>

# Python and Accounting Data Analysis — AI Accounting Consulting Lab

![Python and Accounting Data Analysis — lab members around the P&A Partners headquarters tower model](assets/series_key.jpg)

> Can you read financial statements and compute a company's value with Python?

This series is a **research-lab guide for non-majors** rebuilt from the course material of the university class "Python and Accounting Data Analysis" (2026 Spring). The professor, assistant (Haru), fruit-fly researcher, and Abacus Bot lead the show; in the showdowns the interns Sia and Moa act as judges, and unreleased members X1, X2, X3 take the gallery seats. Every experiment can be run directly in your browser.

- **Open directly:** https://adminmrobo.github.io/python-accounting-analytics/index.zh.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Practice and assignment book:** [Cash Flow Statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement with pandas from the income statement and balance sheet, upload the CSV of a company built from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on first visiting the Korean page, if your browser language is a supported language, it moves to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即查看](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 首页 — P&A Partners 总部大楼（3D）

每个页面的首屏都是虚构的 AI 会计咨询公司 **P&A Partners（Python & Accounting Partners）** 的总部大楼。每个周次对应一个团队，每个团队对应一层，每层都用客户「Cafe Koi」作为该周的工具进行诊断。

- **目录（大厅）：** 以 3D 显示整栋大楼。点击某层会打开团队介绍卡片，也可以通过右侧的楼层指示牌直接上楼。
- **周次页面：** 该层会从楼中取出，变成楼层平面图。房间即该页面的分区（咨询台=三行摘要，房间①②③=分区，指挥室=仪表盘，对决厅，整理台，资料室）。

| 层 | 团队 | 页 |
|---|---|---|
| R | 屋顶花园 | — |
| 12F | 现金流量表自动化实训室 | [用pandas制作现金流量表](pandas-cashflow-lab/)（实习讲义） |
| 11F | 管理会计团队 | [11 管理会计 — 从数字的局限到决策](11_managerial_accounting.zh.html) |
| 10F | 现金流与财务比率诊断室 | [10 现金流量表与财务分析](10_cashflow_ratios.zh.html) |
| 9F | 周转率分析组 | [09 财务报表Review — 周转率与时点差异](09_turnover_review.zh.html) |
| 8F | 资产负债表复盘团队 | [08 资产负债表重温](08_balance_sheet_review.zh.html) |
| 7F | 现金流进阶团队 | 第 7 周 · 筹备中 |
| 6M | 期中复习休息室 | [期中总结与测验](06m_midterm_review.zh.html) |
| 5F | 数据分析室 | [05 Python基础 — 四种容器](05_python_basics.zh.html) |
| 4F | 资产·税务团队 | [04 资产与税务](04_fixed_assets_tax.zh.html) |
| 3F | 采购·费用诊断组 | [03 采购与费用](03_payables_prepaid.zh.html) |
| 2F | 销售·库存诊断团队 | [02 销售与存货](02_revenue_inventory.zh.html) |
| 1F | 基础诊断团队 | [01 财务会计基础概念与会计信息](01_accounting_basics.zh.html) |
| L | 大厅 · 客户接待室 | [目录](index.zh.html) |

3D 由 three.js（jsDelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能正常导航。

## 结构（10 页 + 目录 + 12 层实训）

| 页 | 房间 ① ② ③ | 对决（结果） |
|---|---|---|
| 01 会计基础 | 会计等式 · 权责发生制 · 试算表与财务报表 | 银行存款余额就是赚到的钱吗？（果蝇研究员） |
| 02 销售·库存 | 应收账款 · 坏账准备 · 销售成本与库存 | 销售额大的一方就赢了吗？（果蝇研究员） |
| 03 进货·费用 | 应付账款与付款条件 · 预付费用 · 固定成本与变动成本 | 无折扣的赊购，要马上付吗？（算盘宝） |
| 04 资产·税务 | 直线法 · 余额递减法 · 企业所得税与净利润 | 烤箱费一次性计入费用？（果蝇研究员） |
| 05 Python 基础 | list·dict · array·DataFrame · 分组计数与作图 | 该用平均数还是中位数？（果蝇研究员） |
| 06M 期中复习 | 第一部分摘要 · 第二部分 20 题练习 · 第三部分 5 道业务计算题 | — |
| 08 资产负债表复盘 | 存货计价 · 资本性支出 · 直线法与余额递减法比较 | 哪种存货计价方法利润最大？（有条件） |
| 09 周转率 | 应收账款周转率 · 存货周转率 · 时点差异 | 要缩短存货周转天数吗？（算盘宝） |
| 10 现金流·财务比率 | 直接法 · 间接法 · 八种财务比率 | 净利润高的公司就健康吗？（果蝇研究员） |
| 11 管理会计 | 数字的局限（结算时点·杜邦分析）· 贡献边际与盈亏平衡 · 经营杠杆与自动化投资 | 自动化就一定更安全吗？（有条件） |

对决结果为：果蝇研究员胜 5 · 算盘宝胜 2 · 有条件 2。

## 各周页面的结构（面向非专业读者）

3D 总部大楼 → 封面 → 首屏 → 致初次来访者（三行）→ 研究室成员 → 为何选这个主题 → 房间①②③ → 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个房间包含：带走的一点 · 为何用这个方法 · 为不擅长公式的助手代问的框（学校数学单元 → 式子拆解 → 用数字试算）· 用日常来比喻 | 会计上的含义 · 房间对话 · 实验 · 解答与本房间的局限 · 折叠的 Python 代码 · 两道随堂测验。

每个页面都是单一文件，无需外部文件即可打开（字体来自 Google Fonts，3D 来自 three.js CDN）。

## 数据与准确性

- Cafe Koi 与示例公司的数字均为**仅供说明的示例值**，并非真实企业数据。本内容仅供教育用途，不构成会计、税务或投资建议。
- 所有数字均已重新计算。与原始数据不同之处，已记录在各页页脚的「与原始数据不同之处」中。

| 周次 | 原始数据 | 本系列 |
|---|---|---|
| 3 | 广告费预付 300 万韩元中，同时出现「100 万韩元计入费用」和「300 万韩元 / 6 个月」两种写法 | 统一为 6 个月平均摊销（每月 50 万韩元） |
| 4 | 实训资料（workshop-koi-4q.csv）中的企业所得税 176 万韩元（假设税前利润 800 万韩元） | 按同一资料分录计算的税前利润 380 万韩元 × 22% = 83.6 万韩元 |
| 8 | 先进先出法期末存货 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 后进先出法期末存货 8,000 · 销售成本 10,500 · 毛利 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 加权平均法单价 88.75（期末存货 7,988，销售成本 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「看到第 7 年，直线法与余额递减法合计大致相同」 | 直线法 3,000 万韩元，余额递减法（20%）约 2,370.9 万韩元 |
| 9 | 预付费用示例 $2,060,000 / 52 × 4 = $160,000 | 约 $158,462（约 16 万美元） |
| 11 | 安全边际率 16.2%（以未取整的盈亏平衡销售额为基础） | 与教案一致写作 16.2%，并在页脚说明计算依据 |
| 5·8·9·10·11 | 课程大纲中的周次主题 | 以实际教案的主题为准 |

## 尚未完成的部分

- 第 7 周（现金流量表进阶）待教案准备好后补充（大楼中的灰色层）。
- 12 层实训讲义中尚无返回总部大楼的链接。

## 文件

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

撰文 · 安相善（www.ahnboat.xyz）· M-Robo 公司 CEO。角色名称、设定与插图的版权归安相善（个人）所有，未经许可不得使用。

---

<a id="ja"></a>

# Pythonと会計データ分析 — AI会計コンサルティング研究室

![Pythonと会計データ分析 — P&Aパートナーズ本社タワーの模型を囲む研究室の仲間たち](assets/series_key.jpg)

> 財務諸表を読み、Pythonで企業の価値を計算できるだろうか？

大学講義「Pythonと会計データ分析」（2026年度後期）の教材を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、非公開の仲間X1・X2・X3が傍聴席を担当します。すべての実験をブラウザで直接動かして確かめられます。

- **すぐ見る:** https://adminmrobo.github.io/python-accounting-analytics/index.ja.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **実習・課題の本:** [pandasで作るキャッシュフロー計算書](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 損益計算書・貸借対照表から間接法のキャッシュフロー計算書をpandasで作り、学籍番号で作った会社のCSVをColabに上げてキャッシュフロー計算書・グラフ・財務比率を作り、生成AIで分析レポートまで（36話、課題案内を含む）。フォルダ`pandas-cashflow-lab/`、生成機`pandas-cashflow-lab/generator.html`

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開く。
- 言語版のファイルは`名前.言語コード.html`の形式。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — P&A パートナーズ本社タワー（3D）

どのページの最初の画面も、架空の AI 会計コンサルティング会社 **P&A パートナーズ（Python & Accounting Partners）** の本社タワーです。週ごとに一つのチーム、チームごとに一つの階があり、各階では顧客企業「カフェ・コイ」をその週のツールで診断します。

- **目次（ロビー）：** 建物全体を3Dで見せます。階を押すとチームの案内カードが開き、右の階別案内板からそのまま上がれます。
- **週のページ：** その階が建物の外に取り出され、階の平面図になります。部屋がそのページのスペースです（案内デスク＝3行要約、部屋①②③＝スペース、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。

| 階 | チーム | ページ |
|---|---|---|
| R | 屋上庭園 | — |
| 12F | キャッシュフロー表自動化実習室 | [pandas で作るキャッシュフロー表](pandas-cashflow-lab/)（実習講義案） |
| 11F | 管理会計チーム | [11 管理会計 — 数字の限界から意思決定まで](11_managerial_accounting.ja.html) |
| 10F | キャッシュフロー・財務比率診断室 | [10 キャッシュフロー表と財務分析](10_cashflow_ratios.ja.html) |
| 9F | 回転率分析チーム | [09 財務諸表レビュー — 回転率と時点の違い](09_turnover_review.ja.html) |
| 8F | 貸借対照表レビューチーム | [08 貸借対照表を見直す](08_balance_sheet_review.ja.html) |
| 7F | キャッシュフロー応用チーム | 7週目 · 準備中 |
| 6M | 中間点検ラウンジ | [中間まとめと小テスト](06m_midterm_review.ja.html) |
| 5F | データ分析室 | [05 Python の基礎 — 四つの器](05_python_basics.ja.html) |
| 4F | 資産・税務チーム | [04 資産と税金](04_fixed_assets_tax.ja.html) |
| 3F | 仕入・費用診断チーム | [03 仕入と費用](03_payables_prepaid.ja.html) |
| 2F | 売上・在庫診断チーム | [02 売上と在庫](02_revenue_inventory.ja.html) |
| 1F | 基礎診断チーム | [01 財務会計の基礎概念と会計情報](01_accounting_basics.ja.html) |
| L | ロビー · 顧客応接室 | [目次](index.ja.html) |

3D は three.js（jsdelivr CDN）で描画します。読み込めなくても右の案内板だけで移動できます。

## 構成（10ページ＋目次＋12階の実習）

| ページ | スペース ① ② ③ | 対決（結果） |
|---|---|---|
| 01 会計の基礎 | 会計等式・発生主義・試算表と財務諸表 | 預金残高がそのまま儲けだろうか？（ショウジョウバエ） |
| 02 売上・在庫 | 売掛金・貸倒引当金・売上原価と在庫 | 売上が大きい方が勝ちだろうか？（ショウジョウバエ） |
| 03 仕入・費用 | 買掛金と支払条件・前払費用・固定費と変動費 | 割引のない掛け買い、すぐ払うべき？（アバボット） |
| 04 資産・税金 | 定額法・定率法・法人税と純利益 | オーブン代を一度に費用へ？（ショウジョウバエ） |
| 05 Python の基礎 | list・dict・array・DataFrame・数えて描く | 平均か中央値か？（ショウジョウバエ） |
| 06M 中間点検 | 第1部まとめ・第2部 小テスト20問・第3部 業務計算5問 | — |
| 08 貸借対照表レビュー | 在庫の評価・資本的支出・定額と定率の比較 | 利益が大きくなる在庫評価法は？（条件付き） |
| 09 回転率 | 売掛金回転率・在庫回転率・時点の違い | 在庫回転期間を短くすべき？（アバボット） |
| 10 キャッシュフロー・財務比率 | 直接法・間接法・財務比率8つ | 純利益が大きい会社は健全だろうか？（ショウジョウバエ） |
| 11 管理会計 | 数字の限界（決算時点・DuPont）・貢献利益と損益分岐点・営業レバレッジと自動化投資 | 自動化すればより安全になるか？（条件付き） |

対決の結果はショウジョウバエの勝ち 5・アバボットの勝ち 2・条件付き 2 です。

## 各週ページの構造（非専門家向け）

3D本社タワー → 表紙 → ヒーロー → はじめての方へ（3行） → 研究室の仲間 → なぜこのテーマか → スペース ①②③ → ひと目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

スペースごとに：持ち帰る一つのこと・なぜこの方法か・数式が苦手な助手が代わりに聞く箱（学校の数学の単元 → 式のパーツ → 数字で試す）・身近にたとえると | 会計では · スペースの対話 · 実験 · 解き方とこのスペースの限界 · 折りたたんだ Python コード · 確認クイズ2問。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントは Google Fonts、3D は three.js CDN）。

## データと正確さ

- カフェ・コイと例の会社の数字はすべて **説明用の例示値** で、実際の企業データではありません。教育用であり、会計・税務・投資の助言ではありません。
- 数字はすべて計算し直し、元資料と違う箇所は各ページのフッターの **「元資料と違えて書いた箇所」** に記しました。

| 週 | 元資料 | このシリーズ |
|---|---|---|
| 3 | 広告費の前払い300万ウォンのうち「100万ウォンを費用化」と「300万ウォン / 6か月」が併記されている | 6か月均等（月50万ウォン）に統一 |
| 4 | 実習資料（workshop-koi-4q.csv）の法人税176万ウォン（税引前利益800万ウォンと仮定） | 同資料の仕訳から計算した税引前利益380万ウォン × 22% = 83.6万ウォン |
| 8 | 先入先出法の期末在庫 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 後入先出法の期末在庫 8,000・売上原価 10,500・売上総利益 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 平均法の単価 88.75（期末在庫 7,988、売上原価 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「7年目まで見れば定額法と定率法の合計は似る」 | 定額法 3,000万ウォン、定率法 20% 約 2,370.9万ウォン |
| 9 | 前払費用の例 $2,060,000 / 52 × 4 = $160,000 | 約 $158,462（約16万ドル） |
| 11 | 安全余裕率 16.2%（四捨五入前の損益分岐売上高基準） | 教案どおり 16.2% と書き、フッターに計算基準を明記 |
| 5·8·9·10·11 | 講義計画書の週のテーマ | 実際の教案のテーマに従う |

## まだないもの

- 7週目（キャッシュフロー表応用）は、教案が用意でき次第追加します（建物のグレーの階）。
- 12階の実習講義案から本社タワーへ戻るリンクはまだありません。

## ファイル

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## もう一度ビルドする

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

執筆 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表。キャラクター名・設定・絵の著作権は安相善（個人）にあり、許可なく使用できません。

---

<a id="uz"></a>

# Python va buxgalteriya ma'lumotlarini tahlil qilish — AI buxgalteriya maslahat laboratoriyasi

![Python va buxgalteriya ma'lumotlarini tahlil qilish — P&A Partners bosh ofisi modelini o'rab turgan laboratoriya xodimlari](assets/series_key.jpg)

> Moliyaviy hisobotni o'qib, Python bilan kompaniya qiymatini hisoblash mumkinmi?

Universitet kursi "Python va buxgalteriya ma'lumotlarini tahlil qilish" (2026-yil, 2-semestr) darsligini **bakalavr bo'lmagan o'quvchilar uchun laboratoriya sharhi** ko'rinishida qayta yaratilgan seriyasi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · Hisob-kitob robot boshqaradi; bellashuvda stajyor Sia va Moa hakam, ko'rinmas a'zolar X1·X2·X3 tomoshabin. Barcha tajribalarni brauzerda o'zingiz boshqarib ko'rishingiz mumkin.

- **Bevosita ochish:** https://adminmrobo.github.io/python-accounting-analytics/index.uz.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Amaliy va topshiriq kitobi:** [Pandas bilan pul oqimi hisoboti](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — foyda va zarar hisoboti hamda balans varaqasidan bevosita usul bo'yicha pul oqimi hisobotini pandas bilan tuzish, talaba raqami bilan yaratilgan kompaniya CSVsini Colab ga yuklab pul oqimi hisoboti, grafiklar va moliyaviy koeffitsiyentlarni olish, so'ng sun'iy intellekt bilan tahliliy hisobotgacha (36 bob, topshiriq ko'rsatmasi bilan). Papka `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Til

Bu seriya koreys tilidagi asl nusxasi va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita ochish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita ko‘rish](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Birinchi ekran — P&A Partners bosh minorasi (3D)

Har bir sahifaning birinchi ekrani xayoliy AI buxgalteriya maslahat kompaniyasi **P&A Partners (Python & Accounting Partners)** bosh minorasidir. Har bir hafta bir jamoa, har bir jamoa bir qavat, va har bir qavatda mijoz «Cafe Koi» shu haftaning vositasi bilan tashxis qilinadi.

- **Mundarija (lobbi):** butun bino 3D ko‘rinishda. Qavatni bossangiz jamoa kartasi ochiladi, o‘ngdagi qavat ko‘rsatkichi orqali to‘g‘ridan-to‘g‘ri yuqoriga chiqish mumkin.
- **Hafta sahifasi:** o‘sha qavat binodan tashqariga olinib qavat rejasiga aylanadi. Xonalar sahifaning bo‘limlari bo‘ladi (ma’lumot xonasi=3 qatorli xulosa, ①②③ xonalar=bo‘limlar, boshqaruv xonasi=dashbord, bellashuv zali, yig‘ishtirish stoli, arxiv).

| qavat | jamoa | sahifa |
|---|---|---|
| R | Tom bog‘i | — |
| 12F | Pul oqimi hisobotini avtomatlashtirish laboratoriyasi | [pandas bilan pul oqimi hisoboti](pandas-cashflow-lab/) (amaliy ma’ruza rejasi) |
| 11F | Boshqaruv hisobi jamoasi | [11 Boshqaruv hisobi — raqamlar chegarasidan qarorgacha](11_managerial_accounting.uz.html) |
| 10F | Pul oqimi va moliyaviy koeffitsiyentlar tashxis xonasi | [10 Pul oqimi hisoboti va moliyaviy tahlil](10_cashflow_ratios.uz.html) |
| 9F | Aylanma tahlil jamoasi | [09 Moliyaviy hisobotlar sharhi — aylanma va vaqt farqi](09_turnover_review.uz.html) |
| 8F | Balans hisobotini ko'rib chiqish guruhi | [08 Moliyaviy holat hisobotini qayta ko‘rish](08_balance_sheet_review.uz.html) |
| 7F | Pul oqimi chuqur jamoasi | 7-hafta · tayyorlanmoqda |
| 6M | O'rta nazorat lounge | [Oraliq xulosa va test](06m_midterm_review.uz.html) |
| 5F | Ma'lumot tahlili xonasi | [05 Python asoslari — to‘rt idish](05_python_basics.uz.html) |
| 4F | Aktivlar va soliq jamoasi | [04 Aktivlar va soliq](04_fixed_assets_tax.uz.html) |
| 3F | Xarid va xarajat tashxisi jamoasi | [03 Xaridlar va xarajatlar](03_payables_prepaid.uz.html) |
| 2F | Savdo va zaxira tashxisi jamoasi | [02 Savdo va zaxira](02_revenue_inventory.uz.html) |
| 1F | Asosiy tashxis jamoasi | [01 Moliyaviy hisobotning asosiy tushunchalari va buxgalteriya ma’lumoti](01_accounting_basics.uz.html) |
| L | Lobbi · mijoz qabulxonasi | [Mundarija](index.uz.html) |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa, o‘ngdagi ko‘rsatkich orqali bemalol o‘tish mumkin.

## Tuzilishi (10 sahifa + mundarija + 12-qavat amaliyoti)

| sahifa | bo‘lim ① ② ③ | Bellashuv (natija) |
|---|---|---|
| 01 Buxgalteriya asoslari | Hisob tenglamasi · hisoblash printsipi · sinov balansi va moliyaviy hisobotlar | Bank qoldig‘i daromadmi? (pashsha) |
| 02 Savdo · zaxira | Debitorlik qarzi · shubhali qarz zaxirasi · sotilgan tovar tannarxi va zaxira | Savdo katta bo‘lgan g‘olibmi? (pashsha) |
| 03 Xarid · xarajat | Kreditorlik qarzi va to‘lov shartlari · oldindan to‘langan xarajat · doimiy va o‘zgaruvchan xarajat | Chegirmasiz nasiya — darhol to‘laymi? (AbaBot) |
| 04 Aktivlar · soliq | Chiziqli usul · kamayuvchi qoldiq usuli · foyda solig‘i va sof foyda | Pech narxini bir martada xarajatga yozish? (pashsha) |
| 05 Python asoslari | list·dict · array·DataFrame · sanash va grafik | O‘rtacha yoki mediana? (pashsha) |
| 06M Oraliq tekshiruv | 1-qism xulosa · 2-qism 20 savollik test · 3-qism 5 ta amaliy hisob | — |
| 08 Moliyaviy holat hisoboti sharhi | Zaxirani baholash · kapital xarajat · chiziqli va kamayuvchi qoldiq taqqoslash | Foyda ko‘p ko‘rinadigan zaxira baholash usuli? (shartli) |
| 09 Aylanma | Debitorlik qarzi aylanmasi · zaxira aylanmasi · vaqt farqi | Zaxira aylanish muddatini qisqartiramizmi? (AbaBot) |
| 10 Pul oqimi · moliyaviy koeffitsiyentlar | To‘g‘ri usul · bilvosita usul · moliyaviy koeffitsiyentlar sakkizta | Sof foydasi katta kompaniya sog‘lommi? (pashsha) |
| 11 Boshqaruv hisobi | Raqamlar chegarasi (hisobot sanasi · DuPont) · hissa foydasi va zararsizlik nuqtasi · operatsion leverage va avtomatlashtirish investitsiyasi | Avtomatlashtirish xavfsizroqmi? (shartli) |

Bellashuv natijasi: pashsha g‘olib 5 · AbaBot g‘olib 2 · shartli 2.

## Har bir hafta sahifasining tuzilishi (noqisoblar uchun)

3D bosh minora → muqova → kirish → «Birinchi kelganlarga» (3 qator) → laboratoriya a’zolari → nega bu mavzu → bo‘lim ①②③ → bir qarashda dashbord → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

Har bir bo‘limda: bitta olib ketadigan narsa · nega bu usul · formulalardan qo‘rqadigan yordamchi o‘rniga so‘raydigan quti (maktab matematikasi mavzusi → formula bo‘lagi → raqamlar bilan sinab ko‘rish) · kundalik hayotda | buxgalteriyada · bo‘lim suhbati · tajriba · yechim va bu bo‘limning chegarasi · yig‘ilgan Python kodi · tekshiruv testi 2 savol.

Har bir sahifa bitta fayl va tashqi fayllarsiz ochiladi (shriftlar Google Fonts, 3D three.js CDN).

## Ma’lumotlar va aniqlik

- Cafe Koi va namunaviy kompaniya raqamlari barchasi **tushuntirish uchun misol qiymatlar** bo‘lib, haqiqiy korxona ma’lumotlari emas. Bu o‘quv material bo‘lib, buxgalteriya, soliq yoki investitsiya bo‘yicha maslahat emas.
- Barcha raqamlar qayta hisoblangan; asl manbadan farq qilgan joylar har bir sahifa pastidagi **«asl manbadan farqli qilib yozilgan joylar»** bo‘limida yozilgan.

| Hafta | Asl manba | Bu seriya |
|---|---|---|
| 3 | Reklama uchun oldindan to‘langan 3 000 000 so‘mdan «1 000 000 so‘mi xarajatga» va «3 000 000 / 6 oy» birga keladi | 6 oy teng bo‘linadi (oyiga 500 000 so‘m) |
| 4 | Amaliy material (workshop-koi-4q.csv)dagi foyda solig‘i 1 760 000 so‘m (soliqdan oldingi foyda 8 000 000 deb faraz qilingan) | Shu materialdagi yozuvlar bo‘yicha hisoblangan soliqdan oldingi foyda 3 800 000 × 22% = 836 000 so‘m |
| 8 | FIFO oxirgi zaxira 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO oxirgi zaxira 8 000 · sotilgan tovar tannarxi 10 500 · yalpi foyda 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | O‘rtacha usul birlik narxi 88.75 (oxirgi zaxira 7 988, sotilgan tovar tannarxi 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «7-yilgacha qarasak chiziqli va kamayuvchi qoldiq yig‘indisi bir xil» | Toʻgʻri chiziqli usul 30 million von, kamayuvchi qoldiq usuli 20% taxminan 23,709,000 von |
| 9 | Oldindan to‘langan xarajat misoli $2,060,000 / 52 × 4 = $160,000 | Taxminan $158,462 (taxminan 160 ming dollar) |
| 11 | Xavfsizlik chegarasi 16.2% (yaxlitlashdan oldingi zararsizlik savdosi bo‘yicha) | Darslikdagi kabi 16.2% yoziladi va pastki qismda hisoblash asosi ko‘rsatiladi |
| 5·8·9·10·11 | Ma’ruza rejasidagi hafta mavzusi | Haqiqiy darslik mavzusiga amal qilinadi |

## Hali yo‘q

- 7-hafta (pul oqimi hisoboti chuqur) darslik tayyor bo‘lganda qo‘shiladi (binoning kulrang qavati).
- 12-qavat amaliy ma’ruza rejasidan bosh minoraga qaytish havolasi hali yo‘q.

## Fayllar

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari. Qahramonlar nomi, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Анализ бухгалтерских данных на Python — исследовательская лаборатория бухгалтерского консалтинга на ИИ

![Анализ бухгалтерских данных на Python — сотрудники лаборатории у макета штаб-квартиры P&A Partners](assets/series_key.jpg)

> Можно ли читать финансовую отчётность и вычислять показатели компании на Python?

Это серия, переработанная из учебного пособия университетского курса «Анализ бухгалтерских данных на Python» (2026, осенний семестр) в **пояснительные страницы лаборатории для читателей без специальной подготовки**. Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; в поединках судят стажёры Сия и Моа, а наблюдают закрытые персонажи X1, X2 и X3. Все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/python-accounting-analytics/index.ru.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Практикум и задания:** [Отчёт о движении денежных средств в pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — косвенный метод по отчёту о прибылях и убытках и балансу в pandas; CSV компании с вашим номером студента загружается в Colab, создаются отчёт о движении денежных средств, графики и коэффициенты, затем аналитический отчёт с помощью генеративного ИИ (36 глав, включено задание). Папка `pandas-cashflow-lab/`, генератор `pandas-cashflow-lab/generator.html`

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Адрес переводной версии открывается напрямую.
- Чтобы открыть сразу на нужном языке, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть сразу](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Первый экран — 3D-башня головного офиса P&A Partners

Первый экран каждой страницы — головной офис вымышленной консалтинговой компании по ИИ-учёту **P&A Partners (Python & Accounting Partners)**. Каждая неделя — это одна команда, каждая команда — один этаж, а на каждом этаже клиентская компания «Кафе Коё» разбирается инструментами этой недели.

- **Оглавление (лобби):** здесь показано всё здание в 3D. Нажмите на этаж, чтобы открыть карточку команды; справа есть указатель этажей для быстрого перехода.
- **Страница недели:** этаж «вынимается» из здания и становится планом этажа. Комнаты — это разделы страницы (стойка с кратким резюме, комнаты ①②③ = разделы, пункт управления = дашборд, зал поединков, стол итогов, архив).

| этаж | команда | страница |
|---|---|---|
| R | Крыша-сад | — |
| 12F | Практикум по автоматизации отчёта о движении денежных средств | [Отчёт о движении денежных средств на pandas](pandas-cashflow-lab/) (конспект занятия) |
| 11F | Отдел управленческого учёта | [11 Управленческий учёт — от границ цифр до решений](11_managerial_accounting.ru.html) |
| 10F | Лаборатория денежных потоков и финансовых коэффициентов | [10 Отчёт о движении денежных средств и финансовый анализ](10_cashflow_ratios.ru.html) |
| 9F | Команда анализа оборачиваемости | [09 Обзор отчётности — оборачиваемость и разрыв во времени](09_turnover_review.ru.html) |
| 8F | Команда обзора баланса | [08 Баланс заново](08_balance_sheet_review.ru.html) |
| 7F | Команда углублённых денежных потоков | Неделя 7 · в разработке |
| 6M | Лаунж промежуточной проверки | [Промежуточное резюме и тест](06m_midterm_review.ru.html) |
| 5F | Аналитическая лаборатория | [05 Основы Python — четыре контейнера](05_python_basics.ru.html) |
| 4F | Команда активов и налогов | [04 Активы и налоги](04_fixed_assets_tax.ru.html) |
| 3F | Команда закупок и расходов | [03 Закупки и расходы](03_payables_prepaid.ru.html) |
| 2F | Отдел диагностики выручки и запасов | [02 Продажи и запасы](02_revenue_inventory.ru.html) |
| 1F | Команда базового анализа | [01 Основы финансового учёта и учётная информация](01_accounting_basics.ru.html) |
| L | Лобби · приёмная для клиентов | [Оглавление](index.ru.html) |

3D строится на three.js (CDN jsDelivr). Если библиотека не загрузилась, можно переходить по указателю справа.

## Состав (10 страниц + оглавление + практикум на 12 этаже)

| страница | Комнаты ① ② ③ | Поединок (результаты) |
|---|---|---|
| 01 Основы учёта | Балансовое уравнение · начисление · оборотная ведомость и отчётность | Баланс на счёте — это и есть заработанные деньги? (дрозофила) |
| 02 Продажи и запасы | Дебиторка · резерв по сомнительным долгам · себестоимость и запасы | Побеждает тот, у кого выручка больше? (дрозофила) |
| 03 Закупки и расходы | Кредиторка и условия оплаты · предоплаченные расходы · постоянные и переменные затраты | Беспроцентная отсрочка — сразу платить? (АбаБот) |
| 04 Активы и налоги | Линейный метод · метод уменьшаемого остатка · налог на прибыль и чистая прибыль | Печь целиком в расходы сразу? (дрозофила) |
| 05 Основы Python | list·dict · array·DataFrame · подсчёт по группам и графики | Среднее или медиана? (дрозофила) |
| 06M Промежуточная проверка | Часть 1 — резюме · часть 2 — набор из 20 задач · часть 3 — 5 расчётных задач по работе | — |
| 08 Обзор баланса | Оценка запасов · капитальные затраты · сравнение линейного и ускоренного методов | Какой метод оценки запасов завышает прибыль? (условно) |
| 09 Оборачиваемость | Оборачиваемость дебиторки · оборачиваемость запасов · разрыв во времени | Сократить срок оборота запасов? (АбаБот) |
| 10 Денежные потоки и финансовые коэффициенты | Прямой и косвенный методы · восемь финансовых коэффициентов | Компания с большой чистой прибылью здорова? (дрозофила) |
| 11 Управленческий учёт | Границы цифр (момент закрытия · DuPont) · маржинальный доход и точка безубыточности · операционный рычаг и инвестиции в автоматизацию | Автоматизация сделает всё безопаснее? (условно) |

Итог поединков: дрозофила побеждает 5 раз · АбаБот — 2 · условно — 2.

## Структура страницы каждой недели (для непрофессионалов)

3D-башня головного офиса → обложка → герой → для тех, кто впервые (3 строки) → команда лаборатории → почему эта тема → комнаты ①②③ → дашборд → поединок → итоги → финал → указатель знаний → пакет онтологии и библиографии → подвал.

В каждой комнате: одна вещь, которую стоит унести с собой · почему выбран этот метод · блок для ассистента, который боится формул (школьная тема → части формулы → попробуем на цифрах) · В быту | В учёте · диалог комнаты · эксперимент · разбор и границы этой комнаты · свёрнутый код Python · 2 контрольных вопроса.

Каждая страница — один файл, открывается без внешних файлов (шрифты — Google Fonts, 3D — CDN three.js).

## Данные и точность

- Все цифры «Кафе Коё» и примеров компаний — **примерные значения для иллюстрации**, а не реальные данные компаний. Материалы образовательные и не являются консультацией по учёту, налогам или инвестициям.
- Все цифры пересчитаны заново; места, где они отличаются от исходных данных, перечислены в разделе **«Где цифры отличаются от исходных»** внизу каждой страницы.

| Неделя | Исходные данные | Этот курс |
|---|---|---|
| 3 | Из предоплаты за рекламу в 3 млн вон одновременно встречаются варианты «списать 1 млн вон на расходы» и «3 млн вон на 6 месяцев» | Единообразно: равномерно за 6 месяцев (по 500 000 вон в месяц) |
| 4 | Налог на прибыль 1 760 000 вон в учебном файле (workshop-koi-4q.csv, предполагаемая прибыль до налогов 8 000 000 вон) | Прибыль до налогов 3 800 000 вон по проводкам того же файла × 22% = 836 000 вон |
| 8 | Конечный запас по FIFO: 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Конечный запас по LIFO: 8 000 · себестоимость 10 500 · валовая прибыль 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Средневзвешенная цена 88,75 (конечный запас 7 988, себестоимость 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «До 7-го года линейный и ускоренный методы в сумме дают примерно одинаковый результат» | Линейный метод: 30 000 000 ₽, метод уменьшаемого остатка 20%: около 23 709 000 ₽ |
| 9 | Пример предоплаченных расходов: $2 060 000 / 52 × 4 = $160 000 | Около $158 462 (примерно 160 тысяч долларов) |
| 11 | Запас безопасности 16,2 % (по точке безубыточности до округления) | Как в конспекте — 16,2 %, с пояснением расчётной базы внизу |
| 5·8·9·10·11 | Темы недель из программы курса | Берутся темы из фактических конспектов |

## Что ещё не готово

- Неделя 7 (углублённый отчёт о денежных потоках) будет добавлена, когда будет готов конспект (серый этаж в здании).
- Ссылки из практикума на 12 этаже обратно в головной офис пока нет.

## Файлы

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Текст · Ан Санпсон (www.ahnboat.xyz) · генеральный директор M-Robo. Авторские права на имена персонажей, сеттинг и иллюстрации принадлежат Ан Санпсону (как физическому лицу); использование без разрешения не допускается.

---

<a id="vi"></a>

# Phân tích dữ liệu kế toán bằng Python — Phòng nghiên cứu tư vấn kế toán AI

![Phân tích dữ liệu kế toán bằng Python — Các thành viên phòng nghiên cứu quanh mô hình tòa nhà trụ sở P&A Partners](assets/series_key.jpg)

> Đọc báo cáo tài chính và tính các chỉ số doanh nghiệp bằng Python có được không?

Đây là loạt bài viết tạo lại giáo trình "Phân tích dữ liệu kế toán bằng Python" (học kỳ 2 năm 2026) thành **trang giải thích của phòng nghiên cứu dành cho người không chuyên**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu ruồi giấm · AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài, còn các thành viên bí mật X1·X2·X3 ngồi khán đài. Mọi thí nghiệm đều có thể thao tác trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/python-accounting-analytics/index.vi.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Sách thực hành và bài tập:** [Báo cáo lưu chuyển tiền tệ bằng pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — lập báo cáo lưu chuyển tiền tệ theo phương pháp gián tiếp từ báo cáo kết quả kinh doanh và bảng cân đối kế toán bằng pandas, tải CSV công ty theo mã số sinh viên lên Colab để tạo báo cáo lưu chuyển tiền tệ, biểu đồ và chỉ số tài chính, rồi hoàn thiện báo cáo phân tích bằng AI tạo sinh (36 chương, có hướng dẫn bài tập). Thư mục `pandas-cashflow-lab/`, máy tạo `pandas-cashflow-lab/generator.html`

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — Tòa nhà trụ sở P&A Partners (3D)

Màn hình đầu tiên của mọi trang là tòa nhà trụ sở của công ty tư vấn kế toán AI giả định **P&A Partners (Python & Accounting Partners)**. Mỗi tuần là một đội, mỗi đội là một tầng, và mỗi tầng chẩn đoán khách hàng "Café Koi" bằng công cụ của tuần đó.

- **Mục lục (sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn vào một tầng để mở thẻ giới thiệu nhóm; bảng chỉ dẫn từng tầng bên phải giúp bạn lên tầng đó ngay.
- **Trang tuần:** Tầng đó được tách ra khỏi tòa nhà và trở thành mặt bằng tầng. Mỗi phòng là một mục của trang đó (bàn tiếp tân = tóm tắt 3 dòng, phòng ①②③ = các mục, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, phòng tài liệu).

| tầng | nhóm | trang |
|---|---|---|
| R | Vườn trên mái | — |
| 12F | Phòng thực hành lập báo cáo lưu chuyển tiền tệ tự động | [Báo cáo lưu chuyển tiền tệ bằng pandas](pandas-cashflow-lab/) (giáo án thực hành) |
| 11F | Phòng kế toán quản trị | [11 Kế toán quản trị — Từ giới hạn của con số đến quyết định](11_managerial_accounting.vi.html) |
| 10F | Phòng chẩn đoán lưu chuyển tiền tệ và tỷ số tài chính | [10 Báo cáo lưu chuyển tiền tệ và phân tích tài chính](10_cashflow_ratios.vi.html) |
| 9F | Tổ phân tích vòng quay | [09 Ôn lại báo cáo tài chính — Vòng quay và chênh lệch thời điểm](09_turnover_review.vi.html) |
| 8F | Nhóm xem lại bảng cân đối kế toán | [08 Xem lại bảng cân đối kế toán](08_balance_sheet_review.vi.html) |
| 7F | Nhóm dòng tiền nâng cao | Tuần 7 · Đang chuẩn bị |
| 6M | Phòng ôn giữa kỳ | [Tóm tắt ôn tập giữa kỳ và câu đố](06m_midterm_review.vi.html) |
| 5F | Phòng phân tích dữ liệu | [05 Cơ bản Python — Bốn cái thùng](05_python_basics.vi.html) |
| 4F | Nhóm tài sản·thuế | [04 Tài sản và thuế](04_fixed_assets_tax.vi.html) |
| 3F | Đội chẩn đoán mua·chi phí | [03 Mua hàng và chi phí](03_payables_prepaid.vi.html) |
| 2F | Đội Doanh thu · Hàng tồn | [02 Doanh thu và tồn kho](02_revenue_inventory.vi.html) |
| 1F | Đội chẩn đoán cơ bản | [01 Khái niệm cơ bản của kế toán tài chính và thông tin kế toán](01_accounting_basics.vi.html) |
| L | Sảnh · phòng tiếp khách | [Mục lục](index.vi.html) |

Hình 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải.

## Cấu trúc (10 trang + mục lục + thực hành 12 tầng)

| trang | Mục ① ② ③ | Đối đầu (kết quả) |
|---|---|---|
| 01 Cơ bản kế toán | Phương trình kế toán · cơ sở dồn tích · bảng cân đối thử và báo cáo tài chính | Số dư tài khoản có phải là lợi nhuận? (Ruồi giấm) |
| 02 Doanh thu · tồn kho | Phải thu khách hàng · dự phòng nợ xấu · giá vốn hàng bán và tồn kho | Doanh thu lớn là thắng? (Ruồi giấm) |
| 03 Mua hàng · chi phí | Phải trả người bán và điều kiện thanh toán · chi phí trả trước · chi phí cố định và biến đổi | Mua chịu không chiết khấu, trả ngay? (AbaBot) |
| 04 Tài sản · thuế | Khấu hao đường thẳng · số dư giảm dần · thuế thu nhập doanh nghiệp và lợi nhuận ròng | Tính luôn tiền lò nướng thành chi phí một lần? (Ruồi giấm) |
| 05 Cơ bản Python | list·dict · array·DataFrame · đếm nhóm và vẽ đồ thị | Trung bình hay trung vị? (Ruồi giấm) |
| 06M Kiểm tra giữa kỳ | Phần 1 tóm tắt · Phần 2 bộ đề 20 câu · Phần 3 5 bài tính nghiệp vụ | — |
| 08 Xem lại bảng cân đối kế toán | Đánh giá hàng tồn kho · chi phí vốn hóa · so sánh khấu hao đường thẳng và số dư giảm dần | Phương pháp đánh giá tồn kho làm lợi nhuận lớn hơn? (có điều kiện) |
| 09 Vòng quay | Vòng quay phải thu · vòng quay hàng tồn kho · chênh lệch thời điểm | Rút ngắn số ngày quay vòng tồn kho? (AbaBot) |
| 10 Dòng tiền · tỷ số tài chính | Phương pháp trực tiếp · gián tiếp · tám tỷ số tài chính | Công ty lãi ròng lớn thì khỏe mạnh? (Ruồi giấm) |
| 11 Kế toán quản trị | Giới hạn của con số (thời điểm chốt sổ · DuPont) · lợi nhuận đóng góp và điểm hòa vốn · đòn bẩy kinh doanh và đầu tư tự động hóa | Tự động hóa có an toàn hơn không? (có điều kiện) |

Kết quả đối đầu: Ruồi giấm thắng 5 · AbaBot thắng 2 · có điều kiện 2.

## Cấu trúc mỗi trang tuần (dành cho người không chuyên)

Tòa nhà trụ sở 3D → bìa → phần mở đầu → cho người mới (3 dòng) → thành viên phòng nghiên cứu → vì sao chọn chủ đề này → mục ①②③ → bảng điều khiển toàn cảnh → đối đầu → tổng kết → lời kết → chỉ mục tri thức → gói bản thể học · thư mục → chân trang.

Mỗi mục: Một điều cần mang theo · Vì sao dùng phương pháp này · hộp để trợ lý ngại công thức hỏi thay bạn (đơn vị toán học ở trường → mảnh công thức → thử bằng con số) · Trong đời thường | Trong kế toán · hội thoại của mục · thí nghiệm · lời giải và giới hạn của mục · mã Python gấp lại · 2 câu hỏi kiểm tra.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (phông chữ từ Google Fonts, 3D từ CDN three.js).

## Dữ liệu và độ chính xác

- Các con số của Cà phê Koi và công ty ví dụ đều là **giá trị ví dụ minh họa**, không phải dữ liệu doanh nghiệp thật. Đây là tài liệu giáo dục, không phải tư vấn kế toán, thuế hay đầu tư.
- Mọi con số đều đã được tính lại; những chỗ khác với dữ liệu gốc được ghi trong **"Chỗ đã viết khác với dữ liệu gốc"** ở chân trang mỗi trang.

| Tuần | Dữ liệu gốc | Chuỗi này |
|---|---|---|
| 3 | Trong 3 triệu won chi phí quảng cáo trả trước có "ghi nhận 1 triệu won vào chi phí" và "3 triệu won / 6 tháng" cùng xuất hiện | Thống nhất chia đều 6 tháng (500 nghìn won/tháng) |
| 4 | Thuế thu nhập doanh nghiệp 1.76 triệu won của dữ liệu thực hành (workshop-koi-4q.csv) (giả định lợi nhuận trước thuế 8 triệu won) | Lợi nhuận trước thuế 3.8 triệu won tính từ bút toán của cùng dữ liệu × 22% = 0.836 triệu won |
| 8 | Hàng tồn kho cuối kỳ theo FIFO 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Hàng tồn kho cuối kỳ theo LIFO 8,000 · giá vốn hàng bán 10,500 · lợi nhuận gộp 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Đơn giá bình quân 88.75 (hàng tồn kho cuối kỳ 7,988, giá vốn hàng bán 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Nhìn đến năm thứ 7 thì tổng khấu hao đường thẳng và số dư giảm dần gần bằng nhau" | Phương pháp đường thẳng 30.000.000 won, phương pháp số dư giảm dần 20% khoảng 23.709.000 won |
| 9 | Ví dụ chi phí trả trước $2,060,000 / 52 × 4 = $160,000 | Khoảng $158,462 (khoảng 160 nghìn đô la) |
| 11 | Biên an toàn 16,2% (theo doanh thu hòa vốn trước làm tròn) | Ghi 16,2% như giáo án và nêu rõ cơ sở tính ở chân trang |
| 5·8·9·10·11 | Chủ đề tuần trong đề cương giảng dạy | Theo chủ đề của giáo án thực tế |

## Chưa có

- Tuần 7 (dòng tiền nâng cao) sẽ được thêm khi giáo án sẵn sàng (tầng màu xám của tòa nhà).
- Chưa có liên kết quay lại tòa nhà trụ sở từ giáo án thực hành 12 tầng.

## Tệp

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo. Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun (cá nhân) và không được sử dụng khi chưa có sự cho phép.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phân tích dữ liệu kế toán bằng Python — Phòng nghiên cứu tư vấn kế toán AI

![Phân tích dữ liệu kế toán bằng Python — Các thành viên phòng nghiên cứu quanh mô hình tòa nhà trụ sở P&A Partners](assets/series_key.jpg)

> Đọc báo cáo tài chính và tính các chỉ số doanh nghiệp bằng Python có được không?

Đây là loạt bài viết tạo lại giáo trình "Phân tích dữ liệu kế toán bằng Python" (học kỳ 2 năm 2026) thành **trang giải thích của phòng nghiên cứu dành cho người không chuyên**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu ruồi giấm · AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài, còn các thành viên bí mật X1·X2·X3 ngồi khán đài. Mọi thí nghiệm đều có thể thao tác trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/python-accounting-analytics/index.vi.html
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **Sách thực hành và bài tập:** [Báo cáo lưu chuyển tiền tệ bằng pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — lập báo cáo lưu chuyển tiền tệ theo phương pháp gián tiếp từ báo cáo kết quả kinh doanh và bảng cân đối kế toán bằng pandas, tải CSV công ty theo mã số sinh viên lên Colab để tạo báo cáo lưu chuyển tiền tệ, biểu đồ và chỉ số tài chính, rồi hoàn thiện báo cáo phân tích bằng AI tạo sinh (36 chương, có hướng dẫn bài tập). Thư mục `pandas-cashflow-lab/`, máy tạo `pandas-cashflow-lab/generator.html`

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — Tòa nhà trụ sở P&A Partners (3D)

Màn hình đầu tiên của mọi trang là tòa nhà trụ sở của công ty tư vấn kế toán AI giả định **P&A Partners (Python & Accounting Partners)**. Mỗi tuần là một đội, mỗi đội là một tầng, và mỗi tầng chẩn đoán khách hàng "Café Koi" bằng công cụ của tuần đó.

- **Mục lục (sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn vào một tầng để mở thẻ giới thiệu nhóm; bảng chỉ dẫn từng tầng bên phải giúp bạn lên tầng đó ngay.
- **Trang tuần:** Tầng đó được tách ra khỏi tòa nhà và trở thành mặt bằng tầng. Mỗi phòng là một mục của trang đó (bàn tiếp tân = tóm tắt 3 dòng, phòng ①②③ = các mục, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, phòng tài liệu).

| tầng | nhóm | trang |
|---|---|---|
| R | Vườn trên mái | — |
| 12F | Phòng thực hành lập báo cáo lưu chuyển tiền tệ tự động | [Báo cáo lưu chuyển tiền tệ bằng pandas](pandas-cashflow-lab/) (giáo án thực hành) |
| 11F | Phòng kế toán quản trị | [11 Kế toán quản trị — Từ giới hạn của con số đến quyết định](11_managerial_accounting.vi.html) |
| 10F | Phòng chẩn đoán lưu chuyển tiền tệ và tỷ số tài chính | [10 Báo cáo lưu chuyển tiền tệ và phân tích tài chính](10_cashflow_ratios.vi.html) |
| 9F | Tổ phân tích vòng quay | [09 Ôn lại báo cáo tài chính — Vòng quay và chênh lệch thời điểm](09_turnover_review.vi.html) |
| 8F | Nhóm xem lại bảng cân đối kế toán | [08 Xem lại bảng cân đối kế toán](08_balance_sheet_review.vi.html) |
| 7F | Nhóm dòng tiền nâng cao | Tuần 7 · Đang chuẩn bị |
| 6M | Phòng ôn giữa kỳ | [Tóm tắt ôn tập giữa kỳ và câu đố](06m_midterm_review.vi.html) |
| 5F | Phòng phân tích dữ liệu | [05 Cơ bản Python — Bốn cái thùng](05_python_basics.vi.html) |
| 4F | Nhóm tài sản·thuế | [04 Tài sản và thuế](04_fixed_assets_tax.vi.html) |
| 3F | Đội chẩn đoán mua·chi phí | [03 Mua hàng và chi phí](03_payables_prepaid.vi.html) |
| 2F | Đội Doanh thu · Hàng tồn | [02 Doanh thu và tồn kho](02_revenue_inventory.vi.html) |
| 1F | Đội chẩn đoán cơ bản | [01 Khái niệm cơ bản của kế toán tài chính và thông tin kế toán](01_accounting_basics.vi.html) |
| L | Sảnh · phòng tiếp khách | [Mục lục](index.vi.html) |

Hình 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải.

## Cấu trúc (10 trang + mục lục + thực hành 12 tầng)

| trang | Mục ① ② ③ | Đối đầu (kết quả) |
|---|---|---|
| 01 Cơ bản kế toán | Phương trình kế toán · cơ sở dồn tích · bảng cân đối thử và báo cáo tài chính | Số dư tài khoản có phải là lợi nhuận? (Ruồi giấm) |
| 02 Doanh thu · tồn kho | Phải thu khách hàng · dự phòng nợ xấu · giá vốn hàng bán và tồn kho | Doanh thu lớn là thắng? (Ruồi giấm) |
| 03 Mua hàng · chi phí | Phải trả người bán và điều kiện thanh toán · chi phí trả trước · chi phí cố định và biến đổi | Mua chịu không chiết khấu, trả ngay? (AbaBot) |
| 04 Tài sản · thuế | Khấu hao đường thẳng · số dư giảm dần · thuế thu nhập doanh nghiệp và lợi nhuận ròng | Tính luôn tiền lò nướng thành chi phí một lần? (Ruồi giấm) |
| 05 Cơ bản Python | list·dict · array·DataFrame · đếm nhóm và vẽ đồ thị | Trung bình hay trung vị? (Ruồi giấm) |
| 06M Kiểm tra giữa kỳ | Phần 1 tóm tắt · Phần 2 bộ đề 20 câu · Phần 3 5 bài tính nghiệp vụ | — |
| 08 Xem lại bảng cân đối kế toán | Đánh giá hàng tồn kho · chi phí vốn hóa · so sánh khấu hao đường thẳng và số dư giảm dần | Phương pháp đánh giá tồn kho làm lợi nhuận lớn hơn? (có điều kiện) |
| 09 Vòng quay | Vòng quay phải thu · vòng quay hàng tồn kho · chênh lệch thời điểm | Rút ngắn số ngày quay vòng tồn kho? (AbaBot) |
| 10 Dòng tiền · tỷ số tài chính | Phương pháp trực tiếp · gián tiếp · tám tỷ số tài chính | Công ty lãi ròng lớn thì khỏe mạnh? (Ruồi giấm) |
| 11 Kế toán quản trị | Giới hạn của con số (thời điểm chốt sổ · DuPont) · lợi nhuận đóng góp và điểm hòa vốn · đòn bẩy kinh doanh và đầu tư tự động hóa | Tự động hóa có an toàn hơn không? (có điều kiện) |

Kết quả đối đầu: Ruồi giấm thắng 5 · AbaBot thắng 2 · có điều kiện 2.

## Cấu trúc mỗi trang tuần (dành cho người không chuyên)

Tòa nhà trụ sở 3D → bìa → phần mở đầu → cho người mới (3 dòng) → thành viên phòng nghiên cứu → vì sao chọn chủ đề này → mục ①②③ → bảng điều khiển toàn cảnh → đối đầu → tổng kết → lời kết → chỉ mục tri thức → gói bản thể học · thư mục → chân trang.

Mỗi mục: Một điều cần mang theo · Vì sao dùng phương pháp này · hộp để trợ lý ngại công thức hỏi thay bạn (đơn vị toán học ở trường → mảnh công thức → thử bằng con số) · Trong đời thường | Trong kế toán · hội thoại của mục · thí nghiệm · lời giải và giới hạn của mục · mã Python gấp lại · 2 câu hỏi kiểm tra.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (phông chữ từ Google Fonts, 3D từ CDN three.js).

## Dữ liệu và độ chính xác

- Các con số của Cà phê Koi và công ty ví dụ đều là **giá trị ví dụ minh họa**, không phải dữ liệu doanh nghiệp thật. Đây là tài liệu giáo dục, không phải tư vấn kế toán, thuế hay đầu tư.
- Mọi con số đều đã được tính lại; những chỗ khác với dữ liệu gốc được ghi trong **"Chỗ đã viết khác với dữ liệu gốc"** ở chân trang mỗi trang.

| Tuần | Dữ liệu gốc | Chuỗi này |
|---|---|---|
| 3 | Trong 3 triệu won chi phí quảng cáo trả trước có "ghi nhận 1 triệu won vào chi phí" và "3 triệu won / 6 tháng" cùng xuất hiện | Thống nhất chia đều 6 tháng (500 nghìn won/tháng) |
| 4 | Thuế thu nhập doanh nghiệp 1.76 triệu won của dữ liệu thực hành (workshop-koi-4q.csv) (giả định lợi nhuận trước thuế 8 triệu won) | Lợi nhuận trước thuế 3.8 triệu won tính từ bút toán của cùng dữ liệu × 22% = 0.836 triệu won |
| 8 | Hàng tồn kho cuối kỳ theo FIFO 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Hàng tồn kho cuối kỳ theo LIFO 8,000 · giá vốn hàng bán 10,500 · lợi nhuận gộp 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Đơn giá bình quân 88.75 (hàng tồn kho cuối kỳ 7,988, giá vốn hàng bán 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Nhìn đến năm thứ 7 thì tổng khấu hao đường thẳng và số dư giảm dần gần bằng nhau" | Phương pháp đường thẳng 30.000.000 won, phương pháp số dư giảm dần 20% khoảng 23.709.000 won |
| 9 | Ví dụ chi phí trả trước $2,060,000 / 52 × 4 = $160,000 | Khoảng $158,462 (khoảng 160 nghìn đô la) |
| 11 | Biên an toàn 16,2% (theo doanh thu hòa vốn trước làm tròn) | Ghi 16,2% như giáo án và nêu rõ cơ sở tính ở chân trang |
| 5·8·9·10·11 | Chủ đề tuần trong đề cương giảng dạy | Theo chủ đề của giáo án thực tế |

## Chưa có

- Tuần 7 (dòng tiền nâng cao) sẽ được thêm khi giáo án sẵn sàng (tầng màu xám của tòa nhà).
- Chưa có liên kết quay lại tòa nhà trụ sở từ giáo án thực hành 12 tầng.

## Tệp

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo. Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun (cá nhân) và không được sử dụng khi chưa có sự cho phép.

---

<a id="en"></a>

# Python and Accounting Data Analytics — AI Accounting Consulting Lab

![Python and Accounting Data Analytics — lab members around the model of P&A Partners headquarters tower](assets/series_key.jpg)

> Can you read financial statements and calculate a company's value with Python?

This series is a **lab commentary page for non-majors**, rebuilt from the course materials of the university course "Python and Accounting Data Analytics" (2026, Semester 2). The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead; in showdowns, interns Sia and Moa act as judges, and secret members X1, X2, X3 sit in the audience. All experiments can be run directly in the browser.

- **Go to the page:** https://adminmrobo.github.io/python-accounting-analytics/index.en.html
- **Café · quiz room:** [Mock final exam quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — in the café on the left of the headquarters tower. 107 questions (60 multiple choice · 15 candidate-selection · 32 true/false); when you answer correctly, the Assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected through GitHub issues in this repository (`[Hall of Fame]`, `[Quiz error]`). Because this was built quickly, errors may exist.
- **Practice and assignment book:** [Cash flow statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement from the income statement and balance sheet using pandas, upload the CSV of a company created from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series is available in the original Korean and six translated languages.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: On first visiting the Korean page, if your browser language is a supported one, you are moved to that language's version. Opening a translated address opens it as-is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Start here](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — P&A Partners headquarters tower (3D)

The first screen of every page is the headquarters tower of **P&A Partners (Python & Accounting Partners)**, a fictional AI accounting consulting firm. Each week is one team, each team is one floor, and on every floor the client **Cafe Koi** is diagnosed with that week's tool.

- **Index (lobby):** Shows the whole building in 3D. Click a floor to open the team card; the floor directory on the right takes you straight up to it.
- **Week page:** The floor is lifted out of the building and becomes a floor plan. The rooms are the page's sections (front desk = 3-line summary, rooms ①②③ = sections, situation room = dashboard, showdown hall, cleanup desk, archive).

| floor | team | page |
|---|---|---|
| R | Rooftop garden | — |
| 12F | Cash flow statement automation lab | [Building a cash flow statement with pandas](pandas-cashflow-lab/) (lab handout) |
| 11F | Managerial accounting team | [11 Managerial accounting — from the limits of numbers to decisions](11_managerial_accounting.en.html) |
| 10F | Cash flow & financial ratio diagnosis room | [10 Cash flow statement and financial analysis](10_cashflow_ratios.en.html) |
| 9F | Turnover analysis team | [09 Reviewing financial statements — turnover and timing differences](09_turnover_review.en.html) |
| 8F | Balance sheet review team | [08 Balance sheet, revisited](08_balance_sheet_review.en.html) |
| 7F | Advanced cash flow team | Week 7 · in preparation |
| 6M | Midterm check lounge | [Midterm summary and quiz](06m_midterm_review.en.html) |
| 5F | Data analysis lab | [05 Python basics — four containers](05_python_basics.en.html) |
| 4F | Assets & tax team | [04 Assets and taxes](04_fixed_assets_tax.en.html) |
| 3F | Purchasing & Cost Diagnostics Team | [03 Purchases and expenses](03_payables_prepaid.en.html) |
| 2F | Sales & inventory diagnosis team | [02 Sales and inventory](02_revenue_inventory.en.html) |
| 1F | Basics diagnosis team | [01 Financial accounting basics and accounting information](01_accounting_basics.en.html) |
| L | Lobby · client reception room | [Index](index.en.html) |

The 3D view is drawn with three.js (jsDelivr CDN). If it fails to load, you can still navigate using the directory panel on the right.

## Contents (10 pages + index + 12-floor lab)

| page | Rooms ① ② ③ | Showdown (results) |
|---|---|---|
| 01 Accounting basics | Accounting equation · accrual basis · trial balance and financial statements | Is the bank balance the money you've earned? (Fruit Fly) |
| 02 Sales and inventory | Accounts receivable · allowance for doubtful accounts · cost of sales and inventory | Does the bigger sales figure win? (Fruit Fly) |
| 03 Purchases and expenses | Accounts payable and payment terms · prepaid expenses · fixed and variable costs | Pay the no-discount credit purchase right away? (AbaBot) |
| 04 Assets and taxes | Straight-line · declining balance · corporate tax and net income | Expense the oven cost all at once? (Fruit Fly) |
| 05 Python basics | list and dict · array and DataFrame · counting by groups and charts | Is it the mean or the median? (Fruit Fly) |
| 06M Midterm check | Part 1 summary · Part 2 problem set of 20 questions · Part 3 five work calculations | — |
| 08 Balance sheet review | Inventory valuation · capital expenditure · straight-line vs. declining balance comparison | Which inventory valuation method gives higher profit? (conditional) |
| 09 Turnover | Receivables turnover · inventory turnover · timing differences | Should you shorten the inventory turnover period? (AbaBot) |
| 10 Cash flow and financial ratios | Direct method · indirect method · eight financial ratios | Is a company with high net income healthy? (Fruit Fly) |
| 11 Managerial accounting | Limits of numbers (closing timing · DuPont) · contribution margin and break-even · operating leverage and automation investment | Will automation make it safer? (conditional) |

The showdown results are Fruit Fly wins 5 · AbaBot wins 2 · conditional 2.

## Structure of each week's page (for non-specialists)

3D headquarters tower → cover → hero → for first-time visitors (3 lines) → lab members → why this topic → rooms ①②③ → dashboard at a glance → showdown → summary → outro → knowledge index → ontology & bibliography package → footer.

In each room: one takeaway · why this method · a box where the assistant, who struggles with formulas, asks for help (school math unit → formula pieces → try it with numbers) · in everyday terms | in accounting terms · room conversation · experiment · worked solution and this room's limits · collapsed Python code · two check questions.

Each page is a single file and opens without external files (fonts from Google Fonts, 3D from the three.js CDN).

## Data and accuracy

- All figures for Cafe Koi and the sample company are **illustrative example values** and not real company data. This is for education only and is not accounting, tax, or investment advice.
- All numbers were recalculated; where they differ from the source, this is noted in the footer of each page under **"Where I wrote differently from the source"**.

| Week | Source | This series |
|---|---|---|
| 3 | Of the 3,000,000 won prepaid advertising, both "1,000,000 won expensed" and "3,000,000 won / 6 months" appear | Unified to 6-month even allocation (500,000 won per month) |
| 4 | Corporate tax of 1,760,000 won in the lab material (assuming pre-tax income of 8,000,000 won) | Pre-tax income of 3,800,000 won calculated from journal entries in the same material × 22% = 836,000 won |
| 8 | FIFO ending inventory 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO ending inventory 8,000 · cost of sales 10,500 · gross profit 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Average-cost unit price 88.75 (ending inventory 7,988, cost of sales 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Looking over seven years, straight-line and declining balance totals are similar" | Straight-line method 30,000,000 KRW; declining balance at 20% about 23,709,000 KRW |
| 9 | Prepaid expense example $2,060,000 / 52 × 4 = $160,000 | About $158,462 (about 160 thousand dollars) |
| 11 | Margin of safety 16.2% (based on break-even sales before rounding) | Recorded as 16.2% as in the handout, with the calculation basis stated in the footer |
| 5·8·9·10·11 | Weekly topics in the course plan | Follows the topics of the actual handouts |

## Not yet available

- Week 7 (advanced cash flow statement) will be added once its handout is ready (the gray floor in the building).
- The link back to the headquarters tower from the 12-floor lab handout does not exist yet.

## Files

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc. The copyright to the character names, settings, and illustrations belongs to Ahn Sangsun (individual) and may not be used without permission.

---

<a id="zh"></a>

# Python and Accounting Data Analysis — AI Accounting Consulting Lab

![Python and Accounting Data Analysis — lab members around the P&A Partners headquarters tower model](assets/series_key.jpg)

> Can you read financial statements and compute a company's value with Python?

This series is a **research-lab guide for non-majors** rebuilt from the course material of the university class "Python and Accounting Data Analysis" (2026 Spring). The professor, assistant (Haru), fruit-fly researcher, and Abacus Bot lead the show; in the showdowns the interns Sia and Moa act as judges, and unreleased members X1, X2, X3 take the gallery seats. Every experiment can be run directly in your browser.

- **Open directly:** https://adminmrobo.github.io/python-accounting-analytics/index.zh.html
- **Café · quiz room:** [Midterm mock quiz](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — the café on the left side of the headquarters tower. 107 questions (60 multiple-choice · 15 candidate-select · 32 true/false); when you get one right, the assistant (Haru) smiles, and when wrong, cries. The [Hall of Fame](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) and per-question error reports are collected in this repository's GitHub issues (`[Hall of Fame]`, `[Quiz error]`). Since it was made quickly, there may be errors.
- **Practice and assignment book:** [Cash Flow Statement with pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — build an indirect-method cash flow statement with pandas from the income statement and balance sheet, upload the CSV of a company built from your student ID to Colab to produce the cash flow statement, charts, and financial ratios, then complete an analysis report with generative AI (36 cards, includes assignment guide). Folder `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Language

This series can be viewed in the Korean original and six foreign-language editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Auto switch: on first visiting the Korean page, if your browser language is a supported language, it moves to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (or similar) to the end of the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Open directly](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [立即查看](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 首页 — P&A Partners 总部大楼（3D）

每个页面的首屏都是虚构的 AI 会计咨询公司 **P&A Partners（Python & Accounting Partners）** 的总部大楼。每个周次对应一个团队，每个团队对应一层，每层都用客户「Cafe Koi」作为该周的工具进行诊断。

- **目录（大厅）：** 以 3D 显示整栋大楼。点击某层会打开团队介绍卡片，也可以通过右侧的楼层指示牌直接上楼。
- **周次页面：** 该层会从楼中取出，变成楼层平面图。房间即该页面的分区（咨询台=三行摘要，房间①②③=分区，指挥室=仪表盘，对决厅，整理台，资料室）。

| 层 | 团队 | 页 |
|---|---|---|
| R | 屋顶花园 | — |
| 12F | 现金流量表自动化实训室 | [用pandas制作现金流量表](pandas-cashflow-lab/)（实习讲义） |
| 11F | 管理会计团队 | [11 管理会计 — 从数字的局限到决策](11_managerial_accounting.zh.html) |
| 10F | 现金流与财务比率诊断室 | [10 现金流量表与财务分析](10_cashflow_ratios.zh.html) |
| 9F | 周转率分析组 | [09 财务报表Review — 周转率与时点差异](09_turnover_review.zh.html) |
| 8F | 资产负债表复盘团队 | [08 资产负债表重温](08_balance_sheet_review.zh.html) |
| 7F | 现金流进阶团队 | 第 7 周 · 筹备中 |
| 6M | 期中复习休息室 | [期中总结与测验](06m_midterm_review.zh.html) |
| 5F | 数据分析室 | [05 Python基础 — 四种容器](05_python_basics.zh.html) |
| 4F | 资产·税务团队 | [04 资产与税务](04_fixed_assets_tax.zh.html) |
| 3F | 采购·费用诊断组 | [03 采购与费用](03_payables_prepaid.zh.html) |
| 2F | 销售·库存诊断团队 | [02 销售与存货](02_revenue_inventory.zh.html) |
| 1F | 基础诊断团队 | [01 财务会计基础概念与会计信息](01_accounting_basics.zh.html) |
| L | 大厅 · 客户接待室 | [目录](index.zh.html) |

3D 由 three.js（jsDelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能正常导航。

## 结构（10 页 + 目录 + 12 层实训）

| 页 | 房间 ① ② ③ | 对决（结果） |
|---|---|---|
| 01 会计基础 | 会计等式 · 权责发生制 · 试算表与财务报表 | 银行存款余额就是赚到的钱吗？（果蝇研究员） |
| 02 销售·库存 | 应收账款 · 坏账准备 · 销售成本与库存 | 销售额大的一方就赢了吗？（果蝇研究员） |
| 03 进货·费用 | 应付账款与付款条件 · 预付费用 · 固定成本与变动成本 | 无折扣的赊购，要马上付吗？（算盘宝） |
| 04 资产·税务 | 直线法 · 余额递减法 · 企业所得税与净利润 | 烤箱费一次性计入费用？（果蝇研究员） |
| 05 Python 基础 | list·dict · array·DataFrame · 分组计数与作图 | 该用平均数还是中位数？（果蝇研究员） |
| 06M 期中复习 | 第一部分摘要 · 第二部分 20 题练习 · 第三部分 5 道业务计算题 | — |
| 08 资产负债表复盘 | 存货计价 · 资本性支出 · 直线法与余额递减法比较 | 哪种存货计价方法利润最大？（有条件） |
| 09 周转率 | 应收账款周转率 · 存货周转率 · 时点差异 | 要缩短存货周转天数吗？（算盘宝） |
| 10 现金流·财务比率 | 直接法 · 间接法 · 八种财务比率 | 净利润高的公司就健康吗？（果蝇研究员） |
| 11 管理会计 | 数字的局限（结算时点·杜邦分析）· 贡献边际与盈亏平衡 · 经营杠杆与自动化投资 | 自动化就一定更安全吗？（有条件） |

对决结果为：果蝇研究员胜 5 · 算盘宝胜 2 · 有条件 2。

## 各周页面的结构（面向非专业读者）

3D 总部大楼 → 封面 → 首屏 → 致初次来访者（三行）→ 研究室成员 → 为何选这个主题 → 房间①②③ → 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个房间包含：带走的一点 · 为何用这个方法 · 为不擅长公式的助手代问的框（学校数学单元 → 式子拆解 → 用数字试算）· 用日常来比喻 | 会计上的含义 · 房间对话 · 实验 · 解答与本房间的局限 · 折叠的 Python 代码 · 两道随堂测验。

每个页面都是单一文件，无需外部文件即可打开（字体来自 Google Fonts，3D 来自 three.js CDN）。

## 数据与准确性

- Cafe Koi 与示例公司的数字均为**仅供说明的示例值**，并非真实企业数据。本内容仅供教育用途，不构成会计、税务或投资建议。
- 所有数字均已重新计算。与原始数据不同之处，已记录在各页页脚的「与原始数据不同之处」中。

| 周次 | 原始数据 | 本系列 |
|---|---|---|
| 3 | 广告费预付 300 万韩元中，同时出现「100 万韩元计入费用」和「300 万韩元 / 6 个月」两种写法 | 统一为 6 个月平均摊销（每月 50 万韩元） |
| 4 | 实训资料（workshop-koi-4q.csv）中的企业所得税 176 万韩元（假设税前利润 800 万韩元） | 按同一资料分录计算的税前利润 380 万韩元 × 22% = 83.6 万韩元 |
| 8 | 先进先出法期末存货 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 后进先出法期末存货 8,000 · 销售成本 10,500 · 毛利 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 加权平均法单价 88.75（期末存货 7,988，销售成本 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「看到第 7 年，直线法与余额递减法合计大致相同」 | 直线法 3,000 万韩元，余额递减法（20%）约 2,370.9 万韩元 |
| 9 | 预付费用示例 $2,060,000 / 52 × 4 = $160,000 | 约 $158,462（约 16 万美元） |
| 11 | 安全边际率 16.2%（以未取整的盈亏平衡销售额为基础） | 与教案一致写作 16.2%，并在页脚说明计算依据 |
| 5·8·9·10·11 | 课程大纲中的周次主题 | 以实际教案的主题为准 |

## 尚未完成的部分

- 第 7 周（现金流量表进阶）待教案准备好后补充（大楼中的灰色层）。
- 12 层实训讲义中尚无返回总部大楼的链接。

## 文件

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

撰文 · 安相善（www.ahnboat.xyz）· M-Robo 公司 CEO。角色名称、设定与插图的版权归安相善（个人）所有，未经许可不得使用。

---

<a id="ja"></a>

# Pythonと会計データ分析 — AI会計コンサルティング研究室

![Pythonと会計データ分析 — P&Aパートナーズ本社タワーの模型を囲む研究室の仲間たち](assets/series_key.jpg)

> 財務諸表を読み、Pythonで企業の価値を計算できるだろうか？

大学講義「Pythonと会計データ分析」（2026年度後期）の教材を、**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、非公開の仲間X1・X2・X3が傍聴席を担当します。すべての実験をブラウザで直接動かして確かめられます。

- **すぐ見る:** https://adminmrobo.github.io/python-accounting-analytics/index.ja.html
- **カフェ · クイズ部屋:** [期末試験の模擬クイズ](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 本社タワー左のカフェ。107問（選択式60 · 候補選択式15 · ○×32）、正解すると助手（ハル）が笑い、不正解だと泣きます。[殿堂入り](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)と問題ごとの誤り報告は、このリポジトリのGitHub Issue（`[殿堂入り]`、`[クイズ誤り]`）に集まります。急いで作ったため誤りがあるかもしれません。
- **実習・課題の本:** [pandasで作るキャッシュフロー計算書](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — 損益計算書・貸借対照表から間接法のキャッシュフロー計算書をpandasで作り、学籍番号で作った会社のCSVをColabに上げてキャッシュフロー計算書・グラフ・財務比率を作り、生成AIで分析レポートまで（36話、課題案内を含む）。フォルダ`pandas-cashflow-lab/`、生成機`pandas-cashflow-lab/generator.html`

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開く。
- 言語版のファイルは`名前.言語コード.html`の形式。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — P&A パートナーズ本社タワー（3D）

どのページの最初の画面も、架空の AI 会計コンサルティング会社 **P&A パートナーズ（Python & Accounting Partners）** の本社タワーです。週ごとに一つのチーム、チームごとに一つの階があり、各階では顧客企業「カフェ・コイ」をその週のツールで診断します。

- **目次（ロビー）：** 建物全体を3Dで見せます。階を押すとチームの案内カードが開き、右の階別案内板からそのまま上がれます。
- **週のページ：** その階が建物の外に取り出され、階の平面図になります。部屋がそのページのスペースです（案内デスク＝3行要約、部屋①②③＝スペース、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。

| 階 | チーム | ページ |
|---|---|---|
| R | 屋上庭園 | — |
| 12F | キャッシュフロー表自動化実習室 | [pandas で作るキャッシュフロー表](pandas-cashflow-lab/)（実習講義案） |
| 11F | 管理会計チーム | [11 管理会計 — 数字の限界から意思決定まで](11_managerial_accounting.ja.html) |
| 10F | キャッシュフロー・財務比率診断室 | [10 キャッシュフロー表と財務分析](10_cashflow_ratios.ja.html) |
| 9F | 回転率分析チーム | [09 財務諸表レビュー — 回転率と時点の違い](09_turnover_review.ja.html) |
| 8F | 貸借対照表レビューチーム | [08 貸借対照表を見直す](08_balance_sheet_review.ja.html) |
| 7F | キャッシュフロー応用チーム | 7週目 · 準備中 |
| 6M | 中間点検ラウンジ | [中間まとめと小テスト](06m_midterm_review.ja.html) |
| 5F | データ分析室 | [05 Python の基礎 — 四つの器](05_python_basics.ja.html) |
| 4F | 資産・税務チーム | [04 資産と税金](04_fixed_assets_tax.ja.html) |
| 3F | 仕入・費用診断チーム | [03 仕入と費用](03_payables_prepaid.ja.html) |
| 2F | 売上・在庫診断チーム | [02 売上と在庫](02_revenue_inventory.ja.html) |
| 1F | 基礎診断チーム | [01 財務会計の基礎概念と会計情報](01_accounting_basics.ja.html) |
| L | ロビー · 顧客応接室 | [目次](index.ja.html) |

3D は three.js（jsdelivr CDN）で描画します。読み込めなくても右の案内板だけで移動できます。

## 構成（10ページ＋目次＋12階の実習）

| ページ | スペース ① ② ③ | 対決（結果） |
|---|---|---|
| 01 会計の基礎 | 会計等式・発生主義・試算表と財務諸表 | 預金残高がそのまま儲けだろうか？（ショウジョウバエ） |
| 02 売上・在庫 | 売掛金・貸倒引当金・売上原価と在庫 | 売上が大きい方が勝ちだろうか？（ショウジョウバエ） |
| 03 仕入・費用 | 買掛金と支払条件・前払費用・固定費と変動費 | 割引のない掛け買い、すぐ払うべき？（アバボット） |
| 04 資産・税金 | 定額法・定率法・法人税と純利益 | オーブン代を一度に費用へ？（ショウジョウバエ） |
| 05 Python の基礎 | list・dict・array・DataFrame・数えて描く | 平均か中央値か？（ショウジョウバエ） |
| 06M 中間点検 | 第1部まとめ・第2部 小テスト20問・第3部 業務計算5問 | — |
| 08 貸借対照表レビュー | 在庫の評価・資本的支出・定額と定率の比較 | 利益が大きくなる在庫評価法は？（条件付き） |
| 09 回転率 | 売掛金回転率・在庫回転率・時点の違い | 在庫回転期間を短くすべき？（アバボット） |
| 10 キャッシュフロー・財務比率 | 直接法・間接法・財務比率8つ | 純利益が大きい会社は健全だろうか？（ショウジョウバエ） |
| 11 管理会計 | 数字の限界（決算時点・DuPont）・貢献利益と損益分岐点・営業レバレッジと自動化投資 | 自動化すればより安全になるか？（条件付き） |

対決の結果はショウジョウバエの勝ち 5・アバボットの勝ち 2・条件付き 2 です。

## 各週ページの構造（非専門家向け）

3D本社タワー → 表紙 → ヒーロー → はじめての方へ（3行） → 研究室の仲間 → なぜこのテーマか → スペース ①②③ → ひと目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

スペースごとに：持ち帰る一つのこと・なぜこの方法か・数式が苦手な助手が代わりに聞く箱（学校の数学の単元 → 式のパーツ → 数字で試す）・身近にたとえると | 会計では · スペースの対話 · 実験 · 解き方とこのスペースの限界 · 折りたたんだ Python コード · 確認クイズ2問。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントは Google Fonts、3D は three.js CDN）。

## データと正確さ

- カフェ・コイと例の会社の数字はすべて **説明用の例示値** で、実際の企業データではありません。教育用であり、会計・税務・投資の助言ではありません。
- 数字はすべて計算し直し、元資料と違う箇所は各ページのフッターの **「元資料と違えて書いた箇所」** に記しました。

| 週 | 元資料 | このシリーズ |
|---|---|---|
| 3 | 広告費の前払い300万ウォンのうち「100万ウォンを費用化」と「300万ウォン / 6か月」が併記されている | 6か月均等（月50万ウォン）に統一 |
| 4 | 実習資料（workshop-koi-4q.csv）の法人税176万ウォン（税引前利益800万ウォンと仮定） | 同資料の仕訳から計算した税引前利益380万ウォン × 22% = 83.6万ウォン |
| 8 | 先入先出法の期末在庫 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | 後入先出法の期末在庫 8,000・売上原価 10,500・売上総利益 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | 平均法の単価 88.75（期末在庫 7,988、売上原価 9,763） | 87.5 (7,875 · 9,625) |
| 8 | 「7年目まで見れば定額法と定率法の合計は似る」 | 定額法 3,000万ウォン、定率法 20% 約 2,370.9万ウォン |
| 9 | 前払費用の例 $2,060,000 / 52 × 4 = $160,000 | 約 $158,462（約16万ドル） |
| 11 | 安全余裕率 16.2%（四捨五入前の損益分岐売上高基準） | 教案どおり 16.2% と書き、フッターに計算基準を明記 |
| 5·8·9·10·11 | 講義計画書の週のテーマ | 実際の教案のテーマに従う |

## まだないもの

- 7週目（キャッシュフロー表応用）は、教案が用意でき次第追加します（建物のグレーの階）。
- 12階の実習講義案から本社タワーへ戻るリンクはまだありません。

## ファイル

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## もう一度ビルドする

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

執筆 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表。キャラクター名・設定・絵の著作権は安相善（個人）にあり、許可なく使用できません。

---

<a id="uz"></a>

# Python va buxgalteriya ma'lumotlarini tahlil qilish — AI buxgalteriya maslahat laboratoriyasi

![Python va buxgalteriya ma'lumotlarini tahlil qilish — P&A Partners bosh ofisi modelini o'rab turgan laboratoriya xodimlari](assets/series_key.jpg)

> Moliyaviy hisobotni o'qib, Python bilan kompaniya qiymatini hisoblash mumkinmi?

Universitet kursi "Python va buxgalteriya ma'lumotlarini tahlil qilish" (2026-yil, 2-semestr) darsligini **bakalavr bo'lmagan o'quvchilar uchun laboratoriya sharhi** ko'rinishida qayta yaratilgan seriyasi. Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · Hisob-kitob robot boshqaradi; bellashuvda stajyor Sia va Moa hakam, ko'rinmas a'zolar X1·X2·X3 tomoshabin. Barcha tajribalarni brauzerda o'zingiz boshqarib ko'rishingiz mumkin.

- **Bevosita ochish:** https://adminmrobo.github.io/python-accounting-analytics/index.uz.html
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **Amaliy va topshiriq kitobi:** [Pandas bilan pul oqimi hisoboti](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — foyda va zarar hisoboti hamda balans varaqasidan bevosita usul bo'yicha pul oqimi hisobotini pandas bilan tuzish, talaba raqami bilan yaratilgan kompaniya CSVsini Colab ga yuklab pul oqimi hisoboti, grafiklar va moliyaviy koeffitsiyentlarni olish, so'ng sun'iy intellekt bilan tahliliy hisobotgacha (36 bob, topshiriq ko'rsatmasi bilan). Papka `pandas-cashflow-lab/`, generator `pandas-cashflow-lab/generator.html`

## Til

Bu seriya koreys tilidagi asl nusxasi va 6 ta chet tilidagi variantda ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxati yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi variantga o'tiladi. Tarjima manzili orqali kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita ochish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita ochish](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita ko‘rish](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Birinchi ekran — P&A Partners bosh minorasi (3D)

Har bir sahifaning birinchi ekrani xayoliy AI buxgalteriya maslahat kompaniyasi **P&A Partners (Python & Accounting Partners)** bosh minorasidir. Har bir hafta bir jamoa, har bir jamoa bir qavat, va har bir qavatda mijoz «Cafe Koi» shu haftaning vositasi bilan tashxis qilinadi.

- **Mundarija (lobbi):** butun bino 3D ko‘rinishda. Qavatni bossangiz jamoa kartasi ochiladi, o‘ngdagi qavat ko‘rsatkichi orqali to‘g‘ridan-to‘g‘ri yuqoriga chiqish mumkin.
- **Hafta sahifasi:** o‘sha qavat binodan tashqariga olinib qavat rejasiga aylanadi. Xonalar sahifaning bo‘limlari bo‘ladi (ma’lumot xonasi=3 qatorli xulosa, ①②③ xonalar=bo‘limlar, boshqaruv xonasi=dashbord, bellashuv zali, yig‘ishtirish stoli, arxiv).

| qavat | jamoa | sahifa |
|---|---|---|
| R | Tom bog‘i | — |
| 12F | Pul oqimi hisobotini avtomatlashtirish laboratoriyasi | [pandas bilan pul oqimi hisoboti](pandas-cashflow-lab/) (amaliy ma’ruza rejasi) |
| 11F | Boshqaruv hisobi jamoasi | [11 Boshqaruv hisobi — raqamlar chegarasidan qarorgacha](11_managerial_accounting.uz.html) |
| 10F | Pul oqimi va moliyaviy koeffitsiyentlar tashxis xonasi | [10 Pul oqimi hisoboti va moliyaviy tahlil](10_cashflow_ratios.uz.html) |
| 9F | Aylanma tahlil jamoasi | [09 Moliyaviy hisobotlar sharhi — aylanma va vaqt farqi](09_turnover_review.uz.html) |
| 8F | Balans hisobotini ko'rib chiqish guruhi | [08 Moliyaviy holat hisobotini qayta ko‘rish](08_balance_sheet_review.uz.html) |
| 7F | Pul oqimi chuqur jamoasi | 7-hafta · tayyorlanmoqda |
| 6M | O'rta nazorat lounge | [Oraliq xulosa va test](06m_midterm_review.uz.html) |
| 5F | Ma'lumot tahlili xonasi | [05 Python asoslari — to‘rt idish](05_python_basics.uz.html) |
| 4F | Aktivlar va soliq jamoasi | [04 Aktivlar va soliq](04_fixed_assets_tax.uz.html) |
| 3F | Xarid va xarajat tashxisi jamoasi | [03 Xaridlar va xarajatlar](03_payables_prepaid.uz.html) |
| 2F | Savdo va zaxira tashxisi jamoasi | [02 Savdo va zaxira](02_revenue_inventory.uz.html) |
| 1F | Asosiy tashxis jamoasi | [01 Moliyaviy hisobotning asosiy tushunchalari va buxgalteriya ma’lumoti](01_accounting_basics.uz.html) |
| L | Lobbi · mijoz qabulxonasi | [Mundarija](index.uz.html) |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa, o‘ngdagi ko‘rsatkich orqali bemalol o‘tish mumkin.

## Tuzilishi (10 sahifa + mundarija + 12-qavat amaliyoti)

| sahifa | bo‘lim ① ② ③ | Bellashuv (natija) |
|---|---|---|
| 01 Buxgalteriya asoslari | Hisob tenglamasi · hisoblash printsipi · sinov balansi va moliyaviy hisobotlar | Bank qoldig‘i daromadmi? (pashsha) |
| 02 Savdo · zaxira | Debitorlik qarzi · shubhali qarz zaxirasi · sotilgan tovar tannarxi va zaxira | Savdo katta bo‘lgan g‘olibmi? (pashsha) |
| 03 Xarid · xarajat | Kreditorlik qarzi va to‘lov shartlari · oldindan to‘langan xarajat · doimiy va o‘zgaruvchan xarajat | Chegirmasiz nasiya — darhol to‘laymi? (AbaBot) |
| 04 Aktivlar · soliq | Chiziqli usul · kamayuvchi qoldiq usuli · foyda solig‘i va sof foyda | Pech narxini bir martada xarajatga yozish? (pashsha) |
| 05 Python asoslari | list·dict · array·DataFrame · sanash va grafik | O‘rtacha yoki mediana? (pashsha) |
| 06M Oraliq tekshiruv | 1-qism xulosa · 2-qism 20 savollik test · 3-qism 5 ta amaliy hisob | — |
| 08 Moliyaviy holat hisoboti sharhi | Zaxirani baholash · kapital xarajat · chiziqli va kamayuvchi qoldiq taqqoslash | Foyda ko‘p ko‘rinadigan zaxira baholash usuli? (shartli) |
| 09 Aylanma | Debitorlik qarzi aylanmasi · zaxira aylanmasi · vaqt farqi | Zaxira aylanish muddatini qisqartiramizmi? (AbaBot) |
| 10 Pul oqimi · moliyaviy koeffitsiyentlar | To‘g‘ri usul · bilvosita usul · moliyaviy koeffitsiyentlar sakkizta | Sof foydasi katta kompaniya sog‘lommi? (pashsha) |
| 11 Boshqaruv hisobi | Raqamlar chegarasi (hisobot sanasi · DuPont) · hissa foydasi va zararsizlik nuqtasi · operatsion leverage va avtomatlashtirish investitsiyasi | Avtomatlashtirish xavfsizroqmi? (shartli) |

Bellashuv natijasi: pashsha g‘olib 5 · AbaBot g‘olib 2 · shartli 2.

## Har bir hafta sahifasining tuzilishi (noqisoblar uchun)

3D bosh minora → muqova → kirish → «Birinchi kelganlarga» (3 qator) → laboratoriya a’zolari → nega bu mavzu → bo‘lim ①②③ → bir qarashda dashbord → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

Har bir bo‘limda: bitta olib ketadigan narsa · nega bu usul · formulalardan qo‘rqadigan yordamchi o‘rniga so‘raydigan quti (maktab matematikasi mavzusi → formula bo‘lagi → raqamlar bilan sinab ko‘rish) · kundalik hayotda | buxgalteriyada · bo‘lim suhbati · tajriba · yechim va bu bo‘limning chegarasi · yig‘ilgan Python kodi · tekshiruv testi 2 savol.

Har bir sahifa bitta fayl va tashqi fayllarsiz ochiladi (shriftlar Google Fonts, 3D three.js CDN).

## Ma’lumotlar va aniqlik

- Cafe Koi va namunaviy kompaniya raqamlari barchasi **tushuntirish uchun misol qiymatlar** bo‘lib, haqiqiy korxona ma’lumotlari emas. Bu o‘quv material bo‘lib, buxgalteriya, soliq yoki investitsiya bo‘yicha maslahat emas.
- Barcha raqamlar qayta hisoblangan; asl manbadan farq qilgan joylar har bir sahifa pastidagi **«asl manbadan farqli qilib yozilgan joylar»** bo‘limida yozilgan.

| Hafta | Asl manba | Bu seriya |
|---|---|---|
| 3 | Reklama uchun oldindan to‘langan 3 000 000 so‘mdan «1 000 000 so‘mi xarajatga» va «3 000 000 / 6 oy» birga keladi | 6 oy teng bo‘linadi (oyiga 500 000 so‘m) |
| 4 | Amaliy material (workshop-koi-4q.csv)dagi foyda solig‘i 1 760 000 so‘m (soliqdan oldingi foyda 8 000 000 deb faraz qilingan) | Shu materialdagi yozuvlar bo‘yicha hisoblangan soliqdan oldingi foyda 3 800 000 × 22% = 836 000 so‘m |
| 8 | FIFO oxirgi zaxira 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | LIFO oxirgi zaxira 8 000 · sotilgan tovar tannarxi 10 500 · yalpi foyda 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | O‘rtacha usul birlik narxi 88.75 (oxirgi zaxira 7 988, sotilgan tovar tannarxi 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «7-yilgacha qarasak chiziqli va kamayuvchi qoldiq yig‘indisi bir xil» | Toʻgʻri chiziqli usul 30 million von, kamayuvchi qoldiq usuli 20% taxminan 23,709,000 von |
| 9 | Oldindan to‘langan xarajat misoli $2,060,000 / 52 × 4 = $160,000 | Taxminan $158,462 (taxminan 160 ming dollar) |
| 11 | Xavfsizlik chegarasi 16.2% (yaxlitlashdan oldingi zararsizlik savdosi bo‘yicha) | Darslikdagi kabi 16.2% yoziladi va pastki qismda hisoblash asosi ko‘rsatiladi |
| 5·8·9·10·11 | Ma’ruza rejasidagi hafta mavzusi | Haqiqiy darslik mavzusiga amal qilinadi |

## Hali yo‘q

- 7-hafta (pul oqimi hisoboti chuqur) darslik tayyor bo‘lganda qo‘shiladi (binoning kulrang qavati).
- 12-qavat amaliy ma’ruza rejasidan bosh minoraga qaytish havolasi hali yo‘q.

## Fayllar

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari. Qahramonlar nomi, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib bo‘lmaydi.

---

<a id="ru"></a>

# Анализ бухгалтерских данных на Python — исследовательская лаборатория бухгалтерского консалтинга на ИИ

![Анализ бухгалтерских данных на Python — сотрудники лаборатории у макета штаб-квартиры P&A Partners](assets/series_key.jpg)

> Можно ли читать финансовую отчётность и вычислять показатели компании на Python?

Это серия, переработанная из учебного пособия университетского курса «Анализ бухгалтерских данных на Python» (2026, осенний семестр) в **пояснительные страницы лаборатории для читателей без специальной подготовки**. Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; в поединках судят стажёры Сия и Моа, а наблюдают закрытые персонажи X1, X2 и X3. Все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/python-accounting-analytics/index.ru.html
- **Кафе · викторина:** [пробный квиз к экзамену](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — кафе слева в штаб-квартире. 107 вопросов (60 с выбором ответа · 15 с выбором кандидата · 32 да/нет). Правильный ответ — ассистент (Хару) улыбается, неправильный — плачет. [Зал славы](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall) и сообщения об ошибках в вопросах собираются в Issues этого репозитория на GitHub (`[Зал славы]`, `[Ошибка в вопросе]`). Квиз сделан быстро, поэтому возможны ошибки.
- **Практикум и задания:** [Отчёт о движении денежных средств в pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — косвенный метод по отчёту о прибылях и убытках и балансу в pandas; CSV компании с вашим номером студента загружается в Colab, создаются отчёт о движении денежных средств, графики и коэффициенты, затем аналитический отчёт с помощью генеративного ИИ (36 глав, включено задание). Папка `pandas-cashflow-lab/`, генератор `pandas-cashflow-lab/generator.html`

## Язык

Эту серию можно читать на корейском языке (оригинал) и на шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или значок 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется в соответствующей языковой версии. Адрес переводной версии открывается напрямую.
- Чтобы открыть сразу на нужном языке, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть сразу](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Первый экран — 3D-башня головного офиса P&A Partners

Первый экран каждой страницы — головной офис вымышленной консалтинговой компании по ИИ-учёту **P&A Partners (Python & Accounting Partners)**. Каждая неделя — это одна команда, каждая команда — один этаж, а на каждом этаже клиентская компания «Кафе Коё» разбирается инструментами этой недели.

- **Оглавление (лобби):** здесь показано всё здание в 3D. Нажмите на этаж, чтобы открыть карточку команды; справа есть указатель этажей для быстрого перехода.
- **Страница недели:** этаж «вынимается» из здания и становится планом этажа. Комнаты — это разделы страницы (стойка с кратким резюме, комнаты ①②③ = разделы, пункт управления = дашборд, зал поединков, стол итогов, архив).

| этаж | команда | страница |
|---|---|---|
| R | Крыша-сад | — |
| 12F | Практикум по автоматизации отчёта о движении денежных средств | [Отчёт о движении денежных средств на pandas](pandas-cashflow-lab/) (конспект занятия) |
| 11F | Отдел управленческого учёта | [11 Управленческий учёт — от границ цифр до решений](11_managerial_accounting.ru.html) |
| 10F | Лаборатория денежных потоков и финансовых коэффициентов | [10 Отчёт о движении денежных средств и финансовый анализ](10_cashflow_ratios.ru.html) |
| 9F | Команда анализа оборачиваемости | [09 Обзор отчётности — оборачиваемость и разрыв во времени](09_turnover_review.ru.html) |
| 8F | Команда обзора баланса | [08 Баланс заново](08_balance_sheet_review.ru.html) |
| 7F | Команда углублённых денежных потоков | Неделя 7 · в разработке |
| 6M | Лаунж промежуточной проверки | [Промежуточное резюме и тест](06m_midterm_review.ru.html) |
| 5F | Аналитическая лаборатория | [05 Основы Python — четыре контейнера](05_python_basics.ru.html) |
| 4F | Команда активов и налогов | [04 Активы и налоги](04_fixed_assets_tax.ru.html) |
| 3F | Команда закупок и расходов | [03 Закупки и расходы](03_payables_prepaid.ru.html) |
| 2F | Отдел диагностики выручки и запасов | [02 Продажи и запасы](02_revenue_inventory.ru.html) |
| 1F | Команда базового анализа | [01 Основы финансового учёта и учётная информация](01_accounting_basics.ru.html) |
| L | Лобби · приёмная для клиентов | [Оглавление](index.ru.html) |

3D строится на three.js (CDN jsDelivr). Если библиотека не загрузилась, можно переходить по указателю справа.

## Состав (10 страниц + оглавление + практикум на 12 этаже)

| страница | Комнаты ① ② ③ | Поединок (результаты) |
|---|---|---|
| 01 Основы учёта | Балансовое уравнение · начисление · оборотная ведомость и отчётность | Баланс на счёте — это и есть заработанные деньги? (дрозофила) |
| 02 Продажи и запасы | Дебиторка · резерв по сомнительным долгам · себестоимость и запасы | Побеждает тот, у кого выручка больше? (дрозофила) |
| 03 Закупки и расходы | Кредиторка и условия оплаты · предоплаченные расходы · постоянные и переменные затраты | Беспроцентная отсрочка — сразу платить? (АбаБот) |
| 04 Активы и налоги | Линейный метод · метод уменьшаемого остатка · налог на прибыль и чистая прибыль | Печь целиком в расходы сразу? (дрозофила) |
| 05 Основы Python | list·dict · array·DataFrame · подсчёт по группам и графики | Среднее или медиана? (дрозофила) |
| 06M Промежуточная проверка | Часть 1 — резюме · часть 2 — набор из 20 задач · часть 3 — 5 расчётных задач по работе | — |
| 08 Обзор баланса | Оценка запасов · капитальные затраты · сравнение линейного и ускоренного методов | Какой метод оценки запасов завышает прибыль? (условно) |
| 09 Оборачиваемость | Оборачиваемость дебиторки · оборачиваемость запасов · разрыв во времени | Сократить срок оборота запасов? (АбаБот) |
| 10 Денежные потоки и финансовые коэффициенты | Прямой и косвенный методы · восемь финансовых коэффициентов | Компания с большой чистой прибылью здорова? (дрозофила) |
| 11 Управленческий учёт | Границы цифр (момент закрытия · DuPont) · маржинальный доход и точка безубыточности · операционный рычаг и инвестиции в автоматизацию | Автоматизация сделает всё безопаснее? (условно) |

Итог поединков: дрозофила побеждает 5 раз · АбаБот — 2 · условно — 2.

## Структура страницы каждой недели (для непрофессионалов)

3D-башня головного офиса → обложка → герой → для тех, кто впервые (3 строки) → команда лаборатории → почему эта тема → комнаты ①②③ → дашборд → поединок → итоги → финал → указатель знаний → пакет онтологии и библиографии → подвал.

В каждой комнате: одна вещь, которую стоит унести с собой · почему выбран этот метод · блок для ассистента, который боится формул (школьная тема → части формулы → попробуем на цифрах) · В быту | В учёте · диалог комнаты · эксперимент · разбор и границы этой комнаты · свёрнутый код Python · 2 контрольных вопроса.

Каждая страница — один файл, открывается без внешних файлов (шрифты — Google Fonts, 3D — CDN three.js).

## Данные и точность

- Все цифры «Кафе Коё» и примеров компаний — **примерные значения для иллюстрации**, а не реальные данные компаний. Материалы образовательные и не являются консультацией по учёту, налогам или инвестициям.
- Все цифры пересчитаны заново; места, где они отличаются от исходных данных, перечислены в разделе **«Где цифры отличаются от исходных»** внизу каждой страницы.

| Неделя | Исходные данные | Этот курс |
|---|---|---|
| 3 | Из предоплаты за рекламу в 3 млн вон одновременно встречаются варианты «списать 1 млн вон на расходы» и «3 млн вон на 6 месяцев» | Единообразно: равномерно за 6 месяцев (по 500 000 вон в месяц) |
| 4 | Налог на прибыль 1 760 000 вон в учебном файле (workshop-koi-4q.csv, предполагаемая прибыль до налогов 8 000 000 вон) | Прибыль до налогов 3 800 000 вон по проводкам того же файла × 22% = 836 000 вон |
| 8 | Конечный запас по FIFO: 9 000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Конечный запас по LIFO: 8 000 · себестоимость 10 500 · валовая прибыль 23 400 − 10 500 = 12 900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Средневзвешенная цена 88,75 (конечный запас 7 988, себестоимость 9 763) | 87.5 (7,875 · 9,625) |
| 8 | «До 7-го года линейный и ускоренный методы в сумме дают примерно одинаковый результат» | Линейный метод: 30 000 000 ₽, метод уменьшаемого остатка 20%: около 23 709 000 ₽ |
| 9 | Пример предоплаченных расходов: $2 060 000 / 52 × 4 = $160 000 | Около $158 462 (примерно 160 тысяч долларов) |
| 11 | Запас безопасности 16,2 % (по точке безубыточности до округления) | Как в конспекте — 16,2 %, с пояснением расчётной базы внизу |
| 5·8·9·10·11 | Темы недель из программы курса | Берутся темы из фактических конспектов |

## Что ещё не готово

- Неделя 7 (углублённый отчёт о денежных потоках) будет добавлена, когда будет готов конспект (серый этаж в здании).
- Ссылки из практикума на 12 этаже обратно в головной офис пока нет.

## Файлы

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Текст · Ан Санпсон (www.ahnboat.xyz) · генеральный директор M-Robo. Авторские права на имена персонажей, сеттинг и иллюстрации принадлежат Ан Санпсону (как физическому лицу); использование без разрешения не допускается.

---

<a id="vi"></a>

# Phân tích dữ liệu kế toán bằng Python — Phòng nghiên cứu tư vấn kế toán AI

![Phân tích dữ liệu kế toán bằng Python — Các thành viên phòng nghiên cứu quanh mô hình tòa nhà trụ sở P&A Partners](assets/series_key.jpg)

> Đọc báo cáo tài chính và tính các chỉ số doanh nghiệp bằng Python có được không?

Đây là loạt bài viết tạo lại giáo trình "Phân tích dữ liệu kế toán bằng Python" (học kỳ 2 năm 2026) thành **trang giải thích của phòng nghiên cứu dành cho người không chuyên**. Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu ruồi giấm · AbaBot dẫn dắt; trong phần đối đầu, thực tập sinh Sia và Moa làm trọng tài, còn các thành viên bí mật X1·X2·X3 ngồi khán đài. Mọi thí nghiệm đều có thể thao tác trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/python-accounting-analytics/index.vi.html
- **카페 · 퀴즈방:** [기말고사 모의 퀴즈](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/) — 본사 타워 왼쪽 카페. 107문항(객관식 60 · 후보선택형 15 · OX 32), 맞히면 조수(하루)가 웃고 틀리면 웁니다. [명예의 전당](https://adminmrobo.github.io/python-accounting-analytics/cafe-quiz/#hall)과 문항별 오류 제보는 이 저장소의 GitHub 이슈(`[명예의 전당]`, `[퀴즈 오류]`)로 모입니다. 빠르게 만든 관계로 오류가 있을 수 있습니다.
- **Sách thực hành và bài tập:** [Báo cáo lưu chuyển tiền tệ bằng pandas](https://adminmrobo.github.io/python-accounting-analytics/pandas-cashflow-lab/) — lập báo cáo lưu chuyển tiền tệ theo phương pháp gián tiếp từ báo cáo kết quả kinh doanh và bảng cân đối kế toán bằng pandas, tải CSV công ty theo mã số sinh viên lên Colab để tạo báo cáo lưu chuyển tiền tệ, biểu đồ và chỉ số tài chính, rồi hoàn thiện báo cáo phân tích bằng AI tạo sinh (36 chương, có hướng dẫn bài tập). Thư mục `pandas-cashflow-lab/`, máy tạo `pandas-cashflow-lab/generator.html`

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/python-accounting-analytics/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — Tòa nhà trụ sở P&A Partners (3D)

Màn hình đầu tiên của mọi trang là tòa nhà trụ sở của công ty tư vấn kế toán AI giả định **P&A Partners (Python & Accounting Partners)**. Mỗi tuần là một đội, mỗi đội là một tầng, và mỗi tầng chẩn đoán khách hàng "Café Koi" bằng công cụ của tuần đó.

- **Mục lục (sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn vào một tầng để mở thẻ giới thiệu nhóm; bảng chỉ dẫn từng tầng bên phải giúp bạn lên tầng đó ngay.
- **Trang tuần:** Tầng đó được tách ra khỏi tòa nhà và trở thành mặt bằng tầng. Mỗi phòng là một mục của trang đó (bàn tiếp tân = tóm tắt 3 dòng, phòng ①②③ = các mục, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, phòng tài liệu).

| tầng | nhóm | trang |
|---|---|---|
| R | Vườn trên mái | — |
| 12F | Phòng thực hành lập báo cáo lưu chuyển tiền tệ tự động | [Báo cáo lưu chuyển tiền tệ bằng pandas](pandas-cashflow-lab/) (giáo án thực hành) |
| 11F | Phòng kế toán quản trị | [11 Kế toán quản trị — Từ giới hạn của con số đến quyết định](11_managerial_accounting.vi.html) |
| 10F | Phòng chẩn đoán lưu chuyển tiền tệ và tỷ số tài chính | [10 Báo cáo lưu chuyển tiền tệ và phân tích tài chính](10_cashflow_ratios.vi.html) |
| 9F | Tổ phân tích vòng quay | [09 Ôn lại báo cáo tài chính — Vòng quay và chênh lệch thời điểm](09_turnover_review.vi.html) |
| 8F | Nhóm xem lại bảng cân đối kế toán | [08 Xem lại bảng cân đối kế toán](08_balance_sheet_review.vi.html) |
| 7F | Nhóm dòng tiền nâng cao | Tuần 7 · Đang chuẩn bị |
| 6M | Phòng ôn giữa kỳ | [Tóm tắt ôn tập giữa kỳ và câu đố](06m_midterm_review.vi.html) |
| 5F | Phòng phân tích dữ liệu | [05 Cơ bản Python — Bốn cái thùng](05_python_basics.vi.html) |
| 4F | Nhóm tài sản·thuế | [04 Tài sản và thuế](04_fixed_assets_tax.vi.html) |
| 3F | Đội chẩn đoán mua·chi phí | [03 Mua hàng và chi phí](03_payables_prepaid.vi.html) |
| 2F | Đội Doanh thu · Hàng tồn | [02 Doanh thu và tồn kho](02_revenue_inventory.vi.html) |
| 1F | Đội chẩn đoán cơ bản | [01 Khái niệm cơ bản của kế toán tài chính và thông tin kế toán](01_accounting_basics.vi.html) |
| L | Sảnh · phòng tiếp khách | [Mục lục](index.vi.html) |

Hình 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải.

## Cấu trúc (10 trang + mục lục + thực hành 12 tầng)

| trang | Mục ① ② ③ | Đối đầu (kết quả) |
|---|---|---|
| 01 Cơ bản kế toán | Phương trình kế toán · cơ sở dồn tích · bảng cân đối thử và báo cáo tài chính | Số dư tài khoản có phải là lợi nhuận? (Ruồi giấm) |
| 02 Doanh thu · tồn kho | Phải thu khách hàng · dự phòng nợ xấu · giá vốn hàng bán và tồn kho | Doanh thu lớn là thắng? (Ruồi giấm) |
| 03 Mua hàng · chi phí | Phải trả người bán và điều kiện thanh toán · chi phí trả trước · chi phí cố định và biến đổi | Mua chịu không chiết khấu, trả ngay? (AbaBot) |
| 04 Tài sản · thuế | Khấu hao đường thẳng · số dư giảm dần · thuế thu nhập doanh nghiệp và lợi nhuận ròng | Tính luôn tiền lò nướng thành chi phí một lần? (Ruồi giấm) |
| 05 Cơ bản Python | list·dict · array·DataFrame · đếm nhóm và vẽ đồ thị | Trung bình hay trung vị? (Ruồi giấm) |
| 06M Kiểm tra giữa kỳ | Phần 1 tóm tắt · Phần 2 bộ đề 20 câu · Phần 3 5 bài tính nghiệp vụ | — |
| 08 Xem lại bảng cân đối kế toán | Đánh giá hàng tồn kho · chi phí vốn hóa · so sánh khấu hao đường thẳng và số dư giảm dần | Phương pháp đánh giá tồn kho làm lợi nhuận lớn hơn? (có điều kiện) |
| 09 Vòng quay | Vòng quay phải thu · vòng quay hàng tồn kho · chênh lệch thời điểm | Rút ngắn số ngày quay vòng tồn kho? (AbaBot) |
| 10 Dòng tiền · tỷ số tài chính | Phương pháp trực tiếp · gián tiếp · tám tỷ số tài chính | Công ty lãi ròng lớn thì khỏe mạnh? (Ruồi giấm) |
| 11 Kế toán quản trị | Giới hạn của con số (thời điểm chốt sổ · DuPont) · lợi nhuận đóng góp và điểm hòa vốn · đòn bẩy kinh doanh và đầu tư tự động hóa | Tự động hóa có an toàn hơn không? (có điều kiện) |

Kết quả đối đầu: Ruồi giấm thắng 5 · AbaBot thắng 2 · có điều kiện 2.

## Cấu trúc mỗi trang tuần (dành cho người không chuyên)

Tòa nhà trụ sở 3D → bìa → phần mở đầu → cho người mới (3 dòng) → thành viên phòng nghiên cứu → vì sao chọn chủ đề này → mục ①②③ → bảng điều khiển toàn cảnh → đối đầu → tổng kết → lời kết → chỉ mục tri thức → gói bản thể học · thư mục → chân trang.

Mỗi mục: Một điều cần mang theo · Vì sao dùng phương pháp này · hộp để trợ lý ngại công thức hỏi thay bạn (đơn vị toán học ở trường → mảnh công thức → thử bằng con số) · Trong đời thường | Trong kế toán · hội thoại của mục · thí nghiệm · lời giải và giới hạn của mục · mã Python gấp lại · 2 câu hỏi kiểm tra.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (phông chữ từ Google Fonts, 3D từ CDN three.js).

## Dữ liệu và độ chính xác

- Các con số của Cà phê Koi và công ty ví dụ đều là **giá trị ví dụ minh họa**, không phải dữ liệu doanh nghiệp thật. Đây là tài liệu giáo dục, không phải tư vấn kế toán, thuế hay đầu tư.
- Mọi con số đều đã được tính lại; những chỗ khác với dữ liệu gốc được ghi trong **"Chỗ đã viết khác với dữ liệu gốc"** ở chân trang mỗi trang.

| Tuần | Dữ liệu gốc | Chuỗi này |
|---|---|---|
| 3 | Trong 3 triệu won chi phí quảng cáo trả trước có "ghi nhận 1 triệu won vào chi phí" và "3 triệu won / 6 tháng" cùng xuất hiện | Thống nhất chia đều 6 tháng (500 nghìn won/tháng) |
| 4 | Thuế thu nhập doanh nghiệp 1.76 triệu won của dữ liệu thực hành (workshop-koi-4q.csv) (giả định lợi nhuận trước thuế 8 triệu won) | Lợi nhuận trước thuế 3.8 triệu won tính từ bút toán của cùng dữ liệu × 22% = 0.836 triệu won |
| 8 | Hàng tồn kho cuối kỳ theo FIFO 9,000 | 8,600 (40 × 90 + 50 × 100) |
| 8 | Hàng tồn kho cuối kỳ theo LIFO 8,000 · giá vốn hàng bán 10,500 · lợi nhuận gộp 23,400 − 10,500 = 12,900 | 7,200 · 10,300 · 21,000 − 10,300 = 10,700 |
| 8 | Đơn giá bình quân 88.75 (hàng tồn kho cuối kỳ 7,988, giá vốn hàng bán 9,763) | 87.5 (7,875 · 9,625) |
| 8 | "Nhìn đến năm thứ 7 thì tổng khấu hao đường thẳng và số dư giảm dần gần bằng nhau" | Phương pháp đường thẳng 30.000.000 won, phương pháp số dư giảm dần 20% khoảng 23.709.000 won |
| 9 | Ví dụ chi phí trả trước $2,060,000 / 52 × 4 = $160,000 | Khoảng $158,462 (khoảng 160 nghìn đô la) |
| 11 | Biên an toàn 16,2% (theo doanh thu hòa vốn trước làm tròn) | Ghi 16,2% như giáo án và nêu rõ cơ sở tính ở chân trang |
| 5·8·9·10·11 | Chủ đề tuần trong đề cương giảng dạy | Theo chủ đề của giáo án thực tế |

## Chưa có

- Tuần 7 (dòng tiền nâng cao) sẽ được thêm khi giáo án sẵn sàng (tầng màu xám của tòa nhà).
- Chưa có liên kết quay lại tòa nhà trụ sở từ giáo án thực hành 12 tầng.

## Tệp

```
index.html                       목차 (로비)
01_…html ~ 05_…html, 08 ~ 11     주차 해설 (한 파일, 그림·데이터·코드 포함)
06m_midterm_review.html          중간 요약정리 및 퀴즈
KG_00_registry.json              시리즈 지식 그래프 등록부
docs/IMG_PROMPTS_all.md          표지 그림 지시문 12장 (Genspark용)
assets/series_key.jpg, og_series.jpg, og/   대표 그림과 공유 미리보기
src/build/covers/                표지 원본(WebP 1600×900), 빌드할 때 각 쪽에 내장
cafe-quiz/index.html             카페 퀴즈방 — 기말고사 모의 퀴즈 (따로 만든 한 파일, 이 빌드 도구로 만들지 않음)
pandas-cashflow-lab/             12층 실습 강의안 (따로 만든 책, 이 빌드 도구로 만들지 않음)
src/pages/p*.py                  페이지 데이터
src/build/                       빌드 도구 (build.py, tower.py·js·css, sims.js, dash.js, lab.js, make_docs.py, check.js)
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# ahnboat_lab_explainer 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 11쪽 생성
python3 src/build/make_docs.py        # docs/IMG_PROMPTS_all.md 생성
node src/build/check.js               # 390·1280px 가로 넘침·콘솔 오류·계산 오류 점검 (Playwright)
```

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo. Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun (cá nhân) và không được sử dụng khi chưa có sự cho phép.
