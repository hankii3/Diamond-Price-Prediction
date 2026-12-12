# 다이아몬드 무게에 등급 정보를 더하면 가격 예측이 얼마나 개선될까?

무게(carat)가 같은 다이아몬드도 가격이 다르다. 컷(cut), 색상(color), 투명도(clarity)를 추가했을 때 가격(price, 미국 달러) 예측 오차가 얼마나 줄어드는지 비교했다.

## Google Colab 실행 방법

1. GitHub에서 Code → Download ZIP을 누르고 압축을 푼다.
2. [Colab](https://colab.research.google.com/)에서 파일 → 노트 업로드로 diamond.ipynb를 연다. 기본 CPU 런타임을 사용한다. 별도 패키지 설치나 Google Drive 연결은 필요 없다.
3. 런타임 → 모두 실행을 누른다. 첫 셀에 파일 선택 버튼이 나오면 압축을 푼 폴더의 data/diamonds.csv 한 개를 선택한다. 파일 이름은 그대로 둔다. 이미 /content/diamonds.csv 또는 /content/data/diamonds.csv가 있으면 해당 파일을 바로 읽는다.
4. 그래프 2개와 모델별 평가 결과를 확인한다. 마지막 셀에서 /content/answer.csv를 생성한다. 왼쪽 파일 탭을 새로고침하면 내려받을 수 있다. index는 원본 데이터의 0부터 시작하는 행 번호다.

## 실험 결과

원본 53,940행에서 완전히 중복된 146행을 제외했다. 결측치는 없었다. 학습 43,035행과 테스트 10,759행으로 나눴다(random_state=42).

|모델|입력|MAE ($)|RMSE ($)|R²|
|---|---|---:|---:|---:|
|랜덤 포레스트|무게|801.79|1395.50|0.8722|
|선형회귀|무게와 세 등급|789.02|1132.12|0.9159|
|랜덤 포레스트|무게와 세 등급|290.58|566.53|0.9789|

같은 랜덤 포레스트에서 세 등급을 추가하자 평균 절대오차가 약 64% 줄었다. 다만 실제 가격이 1만 달러 이상인 975건에서는 평균 1,007달러의 오차가 발생했다. 같은 특성 조합이 학습과 테스트 양쪽에 포함될 수 있어 처음 보는 조합이나 현재 시세에 대한 성능은 별도 검증이 필요하다.

## 데이터

[plotnine 0.15.9 diamonds](https://plotnine.org/reference/diamonds.html) 패키지에 포함된 diamonds.csv 원본. [변수 설명](https://ggplot2.tidyverse.org/reference/diamonds.html). 패키지 라이선스는 plotnine-LICENSE.txt에 포함했다. 로컬 검증 환경은 Python 3.12, scikit-learn 1.8.0이며 버전에 따라 소수점 차이가 있을 수 있다.
