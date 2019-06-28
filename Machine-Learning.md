# Introduction

## What is Machine Learning?
_the field of study that gives computers the ability to learn without being explicitly programmed_

_A computer program is said to learn from experience E with respect to some class of tasks T and performance measure P, if its performance at tasks in T, as measured by P, improves with experience E._

## 지도학습(Supervised Learning)
지도학습에서, 주어진 데이터 셋이 있고 입력과 출력 사이에 관계가 있다는 아이디어를 가지고 정확한 출력이 어떻게 보여야하는지 이미 알고 있습니다.
In supervised learning, we are given a data set and already know what our correct output should look like, having the idea that there is a relationship between the input and the output.

지도학습 문제는 "회귀"와 "분류" 문제로 분류됩니다. 회귀 문제에서, 연속되는 츨력내에서 결과를 예측하려고 합니다, 즉 입력 변수를 연속되는 함수에 매핑하려고 합니다. 분류문제에서, 이산적인 결과를 예측하려고 합니다. 다시말해 입력 변수를 이산적인 범주로 매핑하려고 한다. 
Supervised learning problems are categorized into "regression" and "classification" problems. In a regression problem, we are trying to predict results within a continuous output, meaning that we are trying to map input variables to some continuous function. In a classification problem, we are instead trying to predict results in a discrete output. In other words, we are trying to map input variables into discrete categories.

### 예시1
- 부동산 시장 크기에 대한 데이터로 예측하기. 크기의 함수로의 가격은 연속적인 출력이기 때문에 회귀문제입니다.
- 제시 가격보다 가격이 많거나 적음에 따른 판매 뷴류하기. 가격에 따라 두 이산적 범주로 집을 분류합니다.

### 예시2
- 회귀 : 사람 그림으로, 주어진 사진을 바탕으로 그들의 나이를 예측할 수 있습니다.
- 분류 : 환자의 종양 데이터로, 종양이 악성인지 음성인지 예측할 수 있습니다.


## 비지도학습(Unsupervised Learning)
비지도학습은 거의 또는 우리의 결과로 보이는 어떤 아이디어도 아닌 상태로 문제에 접근하게 합니다. 우리는 변수의 효과를 반드시 알 필요가 없으며 데이터로부터 구조를 이끌어 낼 수 있습니다.

데이터안의 변수 사이의 관계를 바탕으로 클러스터링 구조를 이끌어낼 수 있습니다.

비지도학습은 예측 결과를 바탕으로 어떤 피드백도 없습니다.

### 예시1
클러스터링(Clustering): 백만개의 다른 유전자 컬렉션, 수명, 위치, 역할 기타 등등 과 같은 변수들의 관계되거나 비슷한 그룹으ㅡㄹ 자동으로 찾아냅니다. 
논클러스터링(Non-clustering): 칵테일 파티 알고리즘 카오틱 환경에서 구조를 찾을 수 있습니다.
