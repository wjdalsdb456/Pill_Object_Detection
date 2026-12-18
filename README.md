# 💊 알약 객체 탐지 프로젝트

> 진행 중인 프로젝트입니다.

## 📌 프로젝트 개요

한 이미지에 2~4개의 알약이 놓인 사진에서 알약의 위치와 종류를 찾는 객체 탐지 프로젝트입니다.

## 역할

- 데이터 정제 및 구성
- 모델 학습과 실험
- 실험 결과 및 중간 과정 정리

## 📝 협업일지

[프로젝트 협업일지 보러 가기](https://app.notion.com/p/Part2_5-_-_Daily-42c259dfc82e80149b0ffa33b17a0252?source=copy_link)

## 🏆 주요 실험 결과

| 실험 | 주요 설정 | 퍼블릭 점수 |
| --- | --- | ---: |
| v4 기준 모델 | YOLO26m, 입력 크기 640 | 0.99834 |
| 입력 크기 변경 | YOLO26m, 입력 크기 1280 | 0.99856 |
| v5 데이터 추가 | YOLO26m, 입력 크기 1280 | 0.99825 |
| WBF 앙상블 | 세 모델 균등 비중 `[1, 1, 1]` | **0.99879** |
| WBF 앙상블 | 검증셋 탐색 비중 `[0, 3, 1]` | 0.99821 |
| 최종 WBF 앙상블 | YOLO 3개 + Cascade R-CNN, 균등 비중 | **0.99943** |

v4에서 해상도와 증강 설정을 비교한 뒤, 부족한 약 종류를 보완하기
위해 v5를 구성했습니다. 이후 서로 다른 모델의 예측을 결합하는
WBF 앙상블 실험을 진행했습니다.

## 📂 프로젝트 과정

### 1. 🗂️ 데이터셋 구성 및 버전 관리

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

#### v5 — 부족한 약 종류를 중심으로 학습 이미지 추가

AI Hub의 추가 조합 데이터를 확인하고, v4 학습셋에서 적게 등장하는 약을 보충할 수 있는지 살펴봤습니다.

라벨 검사와 모델 예측 비교로 오류 후보를 제외한 뒤, 클래스별 등장 횟수를 고려해 이미지 188장을 선별했습니다.

기존에 많이 등장하던 세 약이 포함된 사진을 모두 제외하면 36종을, 함께 찍힌 사진까지 허용하면 52종을 보충할 수 있었습니다. 이번에는 최다 등장 횟수가 149장에서 177장으로 늘어나는 것을 감수하고 더 많은 종류의 약을 보충하는 쪽을 선택했습니다.

- 학습 이미지 1,500장
- 검증 이미지 326장
- 검증셋은 v4와 동일하게 유지

[v5 데이터 선별 및 구성 과정](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/blob/experiment/experiments/data/v5_data_selection.md)


### 2. ⚙️ 학습 및 제출 파일 생성 코드

팀원이 작성한 학습 코드를 바탕으로, 추가한 데이터와 클래스 연결표를 사용할 수 있도록 수정했습니다.

학습부터 검증, 테스트 이미지 예측, submission.csv 생성까지 한 번에 진행할 수 있습니다.

[학습 및 제출 파일 생성 코드](https://github.com/HA-yiji/codeit16_beginner_project_team5/tree/%EB%B0%95%EC%84%B1%ED%98%B8/%ED%95%99%EC%8A%B5%EC%BD%94%EB%93%9C_%EC%9A%9C%EB%A1%9C)

### 3. 🔬 모델 학습 및 실험

#### YOLO11 기준 실험

기본 데이터로 모델 학습과 검증을 진행했습니다.

[YOLO11 실험 커밋](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/0ccdd3cb889694818af5ad72697ea182007608e5)

#### YOLO26 모델 및 데이터셋 비교

v2와 v3 데이터셋을 사용해 YOLO26m을 학습하고 결과를 비교했습니다. 이후 v2 데이터셋으로 YOLO26l 실험도 진행했습니다.

[YOLO26 실험 커밋]

[1차: yolo26m - v2 - 35epoch](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/fad5fd698aa1f0d1fb419ee7921a9fd6ba6266eb)

[2차: yolo26m - v2 - 50epoch](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/48794b795841b7f07321a1c135b4d25f489c1a4a)

[3차: yolo26m - v3 - 35epoch, 50epoch](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/e6b03f466639eb21c95c72ee9808e717223f7be6)

[4차: yolo26l - v2 - 50epoch](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/d252dfd9c473384d39cfaec81949bc0e63f76e92)

#### 학습률 탐색 및 회전 증강 실험

학습 사진에서 알약의 각인이 여러 방향으로 놓인 것을 보고, 회전 증강이 도움이 될지 확인했습니다. Optuna로 선택한 학습률을 적용하고 회전 범위를 ±180도에서 ±45도로 줄여봤지만, 두 실험 모두 회전 전보다 검증 점수가 낮았습니다.

예측 사진에서는 알약을 대체로 잘 찾고 있어, 정답 박스와 예측 박스가 적게 겹친 사진을 직접 확인했습니다. 그런데 정답으로 표시된 박스부터 알약에서 크게 벗어나 있었습니다.

이 사진을 계기로 v2의 학습·검증 이미지에서도 비슷한 사례를 찾았습니다. 모델 예측과 정답을 비교해 후보를 추리고 직접 확인한 뒤, 학습 11장과 검증 7장을 제외해 v4를 만들었습니다.

[학습률 탐색 실험](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/d70fa2f7693b5a2ad472a4ed506e8937e21f7ea9)

[회전 증강 실험](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/64f333170e0388768af74aa9cfc750f511b70c77)

#### v4 데이터셋 학습 실험

v2 데이터셋에서 직접 확인한 라벨 오류 이미지 18장을 제외해 v4를 구성했습니다.

YOLO26m으로 학습률과 에폭을 변경하며 실험했습니다. 100에폭을 학습한 실험에서 최고 퍼블릭 점수 0.99834를 기록했습니다.

#### 입력 이미지 크기 비교

알약의 위치를 더 정확히 찾을 수 있는지 확인하기 위해 입력 크기 640과 1280을 비교했습니다.

1280 실험에서는 GPU 메모리를 고려해 배치 크기를 8에서 4로 변경했습니다. 검증 점수는 640보다 낮았지만, 퍼블릭 점수는 0.99856으로 기존보다 높았습니다.

YOLO26n과 좌우 반전을 제외한 YOLO26m 실험도 진행했습니다.

[640·960·1280 입력 크기 비교](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/blob/experiment/experiments/models/image_size_experiment.md)

[1280 후속 실험 — 모델 크기 및 좌우 반전 비교](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/blob/experiment/experiments/models/resolution_1280_experiment.md)

#### 데이터 증강 비교

알약의 각인과 색상을 고려해 반전을 끄고 색상 변화, 확대·축소, 위치 이동을 줄이는 실험을 진행했습니다.

이후 같은 증강 설정에서 모자이크 적용 여부를 바꿔 결과를 비교했습니다.

[데이터 증강 비교 실험](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/77ca9b1)

#### 평가 기준 확인

기존 최고 퍼블릭 점수를 기록했던 YOLO26m의 1280 조건으로 다시 학습하고, mAP75–95가 가장 높았던 가중치로 제출 CSV를 생성했습니다.

[mAP75–95 기준 학습 코드](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/commit/f55308e)

#### v5 데이터셋 학습 실험

부족한 약 종류를 보완하기 위해 v4 학습셋에 이미지 188장을 추가하고,
YOLO26m으로 학습했습니다.

v4와 동일한 검증 이미지를 사용했으며, 퍼블릭 점수는 0.99825를
기록했습니다. 기존 v4 실험과의 차이가 작아 데이터 추가의 효과를
단정하기 어렵다고 판단했습니다.

[v5 데이터 선별 및 구성 과정](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/blob/experiment/v5_data_selection.md)

#### WBF 앙상블 실험

서로 다른 모델의 예측 박스를 결합했을 때 성능이 개선되는지
확인하기 위해 WBF 앙상블을 진행했습니다.

먼저 YOLO26m 두 모델과 YOLO12m을 결합해 균등 비중과
검증셋에서 탐색한 비중을 비교했습니다.

| 조합 | 모델 비중 | 퍼블릭 점수 |
| --- | --- | ---: |
| YOLO 3개 | 균등 `[1, 1, 1]` | 0.99879 |
| YOLO 3개 | 검증셋 탐색 `[0, 3, 1]` | 0.99821 |

이후 팀원이 학습한 Cascade R-CNN을 추가해 4개 모델의
예측을 결합했습니다. YOLO12m을 다른 YOLO26m으로
교체한 조합도 비교했습니다.

| 조합 | 모델 비중 | 퍼블릭 점수 |
| --- | --- | ---: |
| YOLO 3개 + Cascade R-CNN | 균등 `[1, 1, 1, 1]` | **0.99943** |
| YOLO12m을 YOLO26m으로 교체 + Cascade R-CNN | 균등 `[1, 1, 1, 1]` | 0.99847 |

최종적으로 퍼블릭 점수가 가장 높았던 YOLO 3개와
Cascade R-CNN의 균등 앙상블을 선택했습니다.

[WBF 앙상블 실험 과정](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/blob/experiment/experiments/models/wbf_ensemble_experiment.md)

#### D-FINE-M 적용 시도

YOLO와 다른 구조의 모델을 비교하기 위해 D-FINE-M 적용을
시도했습니다. v4 데이터셋을 COCO 형식으로 변환하고,
학습과 검증 및 가중치 저장을 확인했습니다.

1280 해상도와 배치 크기 4로도 학습을 시작했지만, 예상 학습 시간을
고려해 중단했습니다. 검증을 완료하지 않아 기존 YOLO 모델과의
성능 비교는 진행하지 못했습니다.

[D-FINE-M 실험 시도 과정](https://github.com/wjdalsdb456/codeit16_beginner_project_team5/blob/experiment/experiments/models/dfine_experiment.md)

## 📊 실험 결과 관리

데이터 버전, 모델, 학습 조건과 평가 결과를 기록하고 비교했습니다.

[실험 결과 정리](https://app.notion.com/p/431e9d9ab05180e899cad87428446667?source=copy_link)

## 🚧 현재 진행 중인 작업

- 최종모델 선정완료
- 실험 보고서 정리와 발표자료 준비