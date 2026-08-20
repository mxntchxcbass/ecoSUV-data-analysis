<br/>
<br/>

# 0. Getting Started (시작하기)
```bash
# 소스 코드_7팀(모빌리티 - 친환경 SUV 개발 전략).zip.zip 내부 .ipynb 를 Colab에서 실행
pip install pandas numpy seaborn matplotlib plotly
```
분산분석(ANOVA)은 R 코드로 별도 수행합니다 (노트북 마지막 셀 주석 참고).

<br/>
<br/>

# 1. Project Overview (프로젝트 개요)
- 프로젝트 이름: **[모빌리티] 친환경 SUV 개발 전략**
- 프로젝트 설명: 캐나다 정부 차량 연비·배출량 공개 데이터(2000~2022)에서 SUV 클래스만 추출해, 엔진 배기량·실린더 수·변속기 종류가 CO2 배출량에 미치는 영향을 EDA + ANOVA로 검증하고 친환경 SUV 설계 방향을 제안
- 기간: 2026.06 (1~6일차: 문제정의/데이터이해 → 전처리 → EDA·시각화 → 결과해석·보고)
- 데이터 출처: [Kaggle · Fuel Consumption 2000-2022](https://www.kaggle.com/datasets/ahmettyilmazz/fuel-consumption/data)

<br/>
<br/>

# 2. Team Members (팀원 및 팀 소개)
- **팀명**: 7조 「7272뱅뱅」· 5인 · 임** 튜터

| 이** | 최지호 | 전** | 이** | 박** |
|:---:|:---:|:---:|:---:|:---:|

> 팀 산출물에 개별 담당 업무가 인물별로 세분 기재되어 있지 않아, 4번 항목은 생략합니다.

<br/>
<br/>

# 3. Key Features (주요 기능)
- **데이터 전처리**:
  - 중복값 42건, 결측치 제거
  - `SUV` / `SUV: Small` / `SUV: Standard` 표기를 `SUV - SMALL` / `SUV - STANDARD`로 통일
  - 클래스 표기 변경 이전(2013년 이전) `SUV - STANDARD` 이상치 제거
  - 2014년 캐나다 연료 소비 가이드를 근거로, 2015년 이후 배출량 테스트 기준 변경분 **15% 하향 보정**
  - 그 외 이상치는 임의로 제거하지 않음

- **파생변수 검토**: `eco_score = EMISSIONS / COMB(L/100km)` 시도 → 상관관계가 무너져 **채택하지 않고** 원본 변수를 그대로 사용

- **EDA 및 시각화**:
  - 엔진 배기량과 배출량의 **정비례 구조** + 시간 흐름에 따른 배출량 감소 추세
  - 실린더 수와 배출량의 정비례 구조, 5기통 특유의 진동 증가 특성 확인
  - 변속기 종류별 배출량 — **무단·자동변속기는 반비례**, **더블클러치·수동은 정비례**, 7단 변속기만 경향성 이탈

- **결론 및 제안**: 엔진 배기량 축소, 실린더 수 축소, 무단/자동변속기는 다단화, 더블클러치/수동변속기는 소단화를 친환경 SUV 설계 방향으로 제안 (연료 종류와 무관하게 적용)

<br/>
<br/>

# 4. Tasks & Responsibilities (작업 및 역할 분담)
팀 산출물에 인물별 개별 담당이 기재되어 있지 않아 생략합니다. (수행 절차: 문제정의/데이터이해 1일차 → 전처리 1~3일차 → EDA·시각화 4일차 → 결과해석·보고 5~6일차)

<br/>
<br/>

# 5. Technology Stack (기술 스택)
## 5.1 Language
| | |
|---|---|
| Python | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| R (ANOVA) | ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) |

<br/>

## 5.2 분석 / 시각화
| | | |
|---|---|---|
| Pandas / NumPy | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) | 전처리 |
| Seaborn / Matplotlib | ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) | 상관관계 히트맵 · 추세 시각화 |
| Plotly | ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white) | 인터랙티브 시각화 |

<br/>

## 5.3 Cooperation
| | |
|---|---|
| Git | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| Google Colab | ![Colab](https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white) |

<br/>
<br/>

# 6. Project Structure (프로젝트 구조)
```plaintext
친환경SUV개발전략/
├── 소스 코드_7팀(모빌리티 - 친환경 SUV 개발 전략).zip.zip   # EDA(Python) + ANOVA(R) 분석 코드
├── 결과 보고서_7팀(모빌리티 - 친환경 SUV 개발 전략).pdf (최종).pdf
├── 발표용 PPT 7팀(모빌리티 - 친환경 SUV 개발 전략).ppt (1).pptx
├── 발표영상_7팀(모빌리티 - 친환경 SUV 개발 전략).mp4.mp4
└── 친환경 SUV 피드백.docx
```

<br/>
<br/>

# 7. Development Workflow (분석 워크플로우)
```
1일차  문제 정의 / 데이터 이해
1~3일차 데이터 전처리 (중복·결측 제거 → 표기 통일 → 이상치 정리 → 배출량 보정)
4일차  EDA 및 시각화 (엔진 배기량 · 실린더 수 · 변속기 종류별 배출량 분석)
5~6일차 결과 해석 및 보고
```

<br/>
<br/>

# 8. Coding Convention
## 파생변수 채택 기준
```
파생변수를 만들었더라도 원본 대비 상관관계·해석력이 무너지면 채택하지 않는다.
가공보다 원본 변수의 안정성을 우선한다.
```

## 이상치 처리 원칙
```
표기 체계가 바뀌며 생긴 이상치(예: 클래스명 변경 이전 데이터)만 정리하고,
통계적으로만 튀는 값은 임의로 제거하지 않는다.
```

## 외부 기준 반영
```
데이터의 측정 기준이 연도별로 바뀌었다면(배출량 테스트 규제 변경 등),
공식 가이드 문서를 근거로 보정값을 명시하고 출처를 남긴다.
```

<br/>
<br/>

# 9. 커밋 컨벤션
## 기본 구조
```
type : subject

body
```

## type 종류
```
feat : 새로운 분석/기능 추가
fix : 로직 수정
docs : 문서 수정
refactor : 코드 리팩토링
chore : 환경/패키지 설정
```

## 커밋 이모지
```
📝 코드 작성   🔨 리팩토링   🐛 버그 리포트   🚑 버그 수정
📚 문서 작성   ✨ 새 기능    🚀 배포
```

<br/>
<br/>

# 10. 결과 요약

- 배출량에 유의한 영향을 미치는 요인을 R `aov(EMISSIONS ~ VEHICLE.CLASS + ENGINE.SIZE + CYLINDERS + TRANSMISSION + FUEL + YEAR)` 분산분석으로 검증
- **엔진 배기량 ↑ → 배출량 ↑** (정비례), 시간 흐름에 따라 전반적 배출량은 감소 추세
- **실린더 수 ↑ → 배출량 ↑** (정비례), 5기통은 구조적 진동 증가 특성 확인
- **변속기**: 무단·자동변속기는 배출량과 반비례, 더블클러치·수동변속기는 정비례 — 7단 변속기만 예외
- 제안: 엔진 다운사이징 + 실린더 수 축소 + 변속기 단수 최적화(무단·자동은 다단화, 더블클러치·수동은 소단화)
