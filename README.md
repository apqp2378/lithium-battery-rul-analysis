# 리튬 이온 배터리 열화 요인 분석 및 잔존수명 예측

NASA 배터리 데이터를 측정 타입별로 나누고 SOH/RUL을 정의해 배터리 열화 흐름과 점검 우선순위를 분석한 프로젝트입니다.

## 문제 정의

리튬 이온 배터리는 충전과 방전을 반복할수록 성능이 떨어집니다. 이 프로젝트에서는 배터리 열화 신호를 조기에 파악하고, 잔존수명(RUL)을 예측해 어떤 배터리를 먼저 점검해야 하는지 판단할 수 있는 기준을 만들었습니다.

## 분석 흐름

1. charge, discharge, impedance 측정 타입을 분리했습니다.
2. Capacity, Re, Rct처럼 측정 타입별로 의미가 다른 컬럼을 구분했습니다.
3. 구조적 결측과 실제 결측을 나누어 처리했습니다.
4. SOH와 EOL 기준을 정의하고 RUL 파생변수를 생성했습니다.
5. 예측 시점 이후 정보가 들어가지 않도록 모델링 데이터셋을 구성했습니다.

## 주요 결과

- 34개 배터리와 7,565개 사이클 데이터를 측정 타입별로 정리했습니다.
- Capacity는 discharge 데이터, Re/Rct는 impedance 데이터에서 의미가 있다는 기준을 정리했습니다.
- SOH와 RUL을 생성해 배터리별 열화 흐름을 비교할 수 있도록 만들었습니다.
- 예측 시점 이후의 impedance 정보가 들어가지 않도록 과거 시점 데이터만 연결했습니다.
- 대시보드에서 배터리 상태와 점검 우선순위를 확인할 수 있도록 결과를 정리했습니다.

## 결과 이미지

### 1. 프로젝트 목표
![프로젝트 목표](images/01_project_goal.png)

### 2. 데이터 구조
![데이터 구조](images/02_data_structure.png)

### 3. EDA 결과
![EDA 결과](images/03_analysis_result.png)

### 4. RUL 예측 결과
![RUL 예측 결과](images/04_model_result.png)

### 5. 대시보드 설계
![대시보드 설계](images/05_dashboard_application.png)

## 데이터 출처 및 공개 범위

NASA Ames Prognostics Center of Excellence의 Li-ion Battery Aging Dataset을 기반으로 한 공개 데이터셋을 사용했습니다.

- [Kaggle - NASA Battery Dataset](https://www.kaggle.com/datasets/patrickfleith/nasa-battery-dataset)
- [NASA Open Data - Li-ion Battery Aging Datasets](https://data.nasa.gov/dataset/li-ion-battery-aging-datasets)

상세 원천 cycle 데이터는 저장소에 포함하지 않았습니다. 실행 시 원본 데이터를 `data/` 폴더에 별도로 배치해야 합니다.

## 노트북 구성

| 파일 | 내용 |
|---|---|
| `notebooks/01_preprocessing_soh_rul_dataset.ipynb` | 측정 타입 분리, SOH/RUL 생성, 모델링 데이터셋 구성 |

## 사용 기술

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Tableau

## 폴더 구조

```text
lithium-battery-rul-analysis/
├─ README.md
├─ requirements.txt
├─ .gitignore
├─ notebooks/
├─ docs/
├─ data/
└─ images/
```

## 실행 참고

노트북은 상대경로 기준으로 정리했습니다. 원본 데이터는 저장소에 포함하지 않았기 때문에 실행하려면 `data/` 폴더에 별도 배치가 필요합니다.
