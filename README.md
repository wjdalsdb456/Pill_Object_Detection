# 알약 객체 탐지 프로젝트

> 진행 중인 프로젝트입니다.

## 프로젝트 개요

한 이미지에 2~4개의 알약이 놓인 사진에서 알약의 위치와 종류를 찾는 객체 탐지 프로젝트입니다.

## 역할

- 데이터 정제 및 구성
- 모델 학습과 실험
- 실험 결과 및 중간 과정 정리

## 프로젝트 과정

### 1. 데이터셋 구성 및 버전 관리

#### v1 — 기본 제공 데이터

대회에서 기본으로 제공한 학습 데이터입니다.

- [대회 데이터 페이지](https://www.kaggle.com/competitions/ai-16-object-detection/overview)

#### v2 — AI Hub 데이터 추가

기본 제공 데이터에 없는 알약 종류를 보완하기 위해, 사용이 허용된 AI Hub 조합 이미지를 추가했습니다.

클래스별 이미지 수를 고려해 데이터를 선별하고, 같은 알약 조합이 학습과 검증에 함께 들어가지 않도록 분할했습니다.

- 학습: 1,323장
- 검증: 333장
- 알약 종류: 118종

[데이터 선별 및 출처 확인 과정](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/268925e5dfe1ba9c40c8fb3430566809f9323a6a)

#### v3 — 학습 데이터 추가

v2에서 사용하지 않은 이미지 중 오류 검사를 통과한 이미지를 추가했습니다.

기존 v2 검증셋은 유지하고 학습 이미지를 늘려, 데이터 추가에 따른 차이를 비교할 수 있도록 구성했습니다.

- 학습: 1,667장
- 검증: 333장
- 알약 종류: 118종

[v3 데이터 구성 및 YOLO 변환 과정](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/27c4eeb6d389c978a76633f3ac2cb6da05071085)

#### v4 — 라벨 오류 후보 제외

회전 실험 결과를 시각화하던 중 정답 박스가 알약에서 벗어난 사진을 발견했습니다.

이후 모델 예측과 정답 라벨을 비교해 후보를 찾고 직접 확인한 뒤, v2에서 후보 이미지 18장을 제외해 v4를 구성했습니다.

- 학습: 1,312장
- 검증: 326장

[v2 오류 탐색 및 v4 구성 과정](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/fee9743b8fddc08a7c43a69dff13fc9ba0f1e704)

### 2. 학습 및 제출 파일 생성 코드

팀원이 작성한 학습 코드를 바탕으로, 추가한 데이터와 클래스 연결표를 사용할 수 있도록 수정했습니다.

학습부터 검증, 테스트 이미지 예측, submission.csv 생성까지 한 번에 진행할 수 있습니다.

[학습 및 제출 파일 생성 코드](https://github.com/HA-yiji/codeit16_beginner_project_team5/tree/%EB%B0%95%EC%84%B1%ED%98%B8/%ED%95%99%EC%8A%B5%EC%BD%94%EB%93%9C_%EC%9A%9C%EB%A1%9C)

### 3. 모델 학습 및 실험

#### YOLO11 기준 실험

기본 데이터로 모델 학습과 검증을 진행했습니다.

[YOLO11 실험 커밋](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/0ccdd3cb889694818af5ad72697ea182007608e5)

#### YOLO26 모델 및 데이터셋 비교

v2와 v3 데이터셋을 사용해 YOLO26m을 학습하고 결과를 비교했습니다. 이후 v2 데이터셋으로 YOLO26l 실험도 진행했습니다.

[YOLO26 실험 커밋]

[1차] yolo26m - v2 - 35epoch (https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/fad5fd698aa1f0d1fb419ee7921a9fd6ba6266eb)

[2차] yolo26m - v2 - 50epoch (https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/48794b795841b7f07321a1c135b4d25f489c1a4a)

[3차] yolo26m - v3 - 35epoch, 50epoch (https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/e6b03f466639eb21c95c72ee9808e717223f7be6)

[4차] yolo26l - v2 - 50epoch (https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/d252dfd9c473384d39cfaec81949bc0e63f76e92)

#### 학습률 탐색 및 회전 증강 실험

Optuna를 이용해 YOLO26m의 학습률을 탐색했습니다. 이후 선택한 학습률을 사용해 회전 범위를 다르게 설정하고 검증 결과를 비교했습니다.

[학습률 실험 커밋](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/d70fa2f7693b5a2ad472a4ed506e8937e21f7ea9)
[회전 증강 실험 커밋](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/64f333170e0388768af74aa9cfc750f511b70c77)

## 실험 결과 관리

데이터 버전, 모델, 학습 조건과 평가 결과를 기록하고 비교했습니다.

[실험 결과 정리](https://app.notion.com/p/431e9d9ab05180e899cad87428446667?source=copy_link)

## 현재 진행 중인 작업

- 팀원들의 실험 결과 확인 및 비교
- v4 데이터셋을 활용한 실험 검토
- 실험 기록과 브랜치 정리