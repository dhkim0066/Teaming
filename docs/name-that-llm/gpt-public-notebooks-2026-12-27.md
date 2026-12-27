# Name That LLM 공개 노트북 비교와 검증 계획

2026-12-27 KST · GPT 독립 조사 · 대상은 [Teaming의 두 기준선](https://github.com/dhkim0066/Teaming/blob/237e4c693425e45ae1597cf0ebf0e22dca5008d0/README.md)이다.

**첫 실험은 Style이 같은 모델로 분류한 유사한 두 답변을 언제 다시 판단할지 검증한다.** 상위권의 공통점은 같은 질문에 대한 답변을 함께 읽는 모델과 추가 증거를 결합한다는 점이다. 가중치만 조정하는 실험은 각 모델의 예측과 학습 이력이 확보된 다음에 의미가 있다.

## 1. 대회와 공개 범위

| 항목 | 직접 확인한 내용 |
| --- | --- |
| [과제와 평가](https://www.kaggle.com/competitions/name-that-llm/overview) | 지문마다 작성 모델 18개 중 하나를 고른다. 모델별 재현율을 각각 구한 뒤 산술평균한 balanced accuracy(BA)가 평가 지표다. 표본이 많은 모델도 1/18만 반영된다. |
| [입력](https://www.kaggle.com/competitions/name-that-llm/data) | 학습 2,699행, 프롬프트 150개. 학습 열은 `id, prompt_id, text, model`이다. 테스트에는 `id, text`만 있으며 프롬프트가 학습과 겹치지 않는다. Data 탭과 로컬 예시는 3행이다. Overview의 예시 1행 표기와 다르므로 행 수로 채점 여부를 판정하지 않는다. |
| [채점과 실행](https://www.kaggle.com/competitions/name-that-llm/overview/rules) | 약 4,000개 숨김 지문으로 노트북을 재실행한다. 인터넷은 꺼야 하며 CPU와 GPU 모두 최대 9시간이다. 각 테스트 ID가 한 번씩 나타나는 `submission.parquet`에 `id, model` 두 열을 저장한다. 누락, 중복, 허용 목록 밖 라벨을 검사한다. |
| [리더보드](https://www.kaggle.com/competitions/name-that-llm/leaderboard) | 공개 약 40%, 비공개 약 60%. 두 부분의 모델 구성은 다르다. 숨김 프롬프트당 답변 수나 모든 모델의 등장 여부는 보장되지 않는다. |
| [일정](https://www.kaggle.com/competitions/name-that-llm/overview)과 [제한](https://www.kaggle.com/competitions/name-that-llm/rules) | 등록·팀 병합은 2027-01-07 08시 59분 KST, 최종 제출은 2027-01-15 08시 59분 KST까지다. 하루 5회, 최종 선택 2개, 팀 최대 5명이다. |

### GitHub에 남길 것

- [대회별 규칙 2.4 및 일반 규칙 6](https://www.kaggle.com/competitions/name-that-llm/rules)을 적용한다. 데이터 페이지의 CC BY-SA 4.0 표기와 별도로 비참가자에게 대회 데이터를 제공하지 않을 의무가 있다. 공개 문서에는 출처 링크, 독자적 해석, 집계 지표와 결정 근거를 남긴다. 지문, 개별 ID, 행별 예측, 제출 파일과 모델 파일은 제외한다.
- 팀 밖 비공개 코드·데이터 공유는 금지된다. 대회 코드를 공개하기로 했다면 이 대회에 연결된 Kaggle 포럼 또는 노트북에도 공유해야 한다. 이 저장소의 공개 PR만으로 그 요건이 충족되지 않는다. 구현 공개 시에는 Kaggle 노트북에서 먼저 공개 범위와 라이선스를 검토하고 고정 버전을 연결하는 방식을 제안한다.
- 검증·테스트 자료에 대한 사람의 라벨링과 사람의 예측을 제출에 반영할 수 없다. [운영진의 자동 군집화 질의 답변](https://www.kaggle.com/competitions/name-that-llm/discussion/752084)은 데이터 사이 관계의 자동 탐색을 허용하는 취지다. 숨김 그룹 구조에 대한 보증은 없다.
- 제출에 쓰는 오픈소스 코드는 상업적 이용을 제한하지 않는 OSI 승인 라이선스여야 한다. 외부 데이터·사전학습 모델은 무료 공개본을 우선한다. 규칙 2.6의 접근성·합리적 비용 조건과 각 배포 약관도 확인한다. [Kaggle 커뮤니티 지침](https://www.kaggle.com/community-guidelines)에 따라 실질적 독자 기여가 없는 복제본은 재게시하지 않는다. Kaggle 토론 글·댓글에는 생성 AI 사용 범위가 별도로 제한된다.

## 2. 점수와 출처를 연결한 자료 목록

[Code 탭에서 Public Score 내림차순](https://www.kaggle.com/competitions/name-that-llm/code?sortBy=scoreDescending&excludeNonAccessedDatasources=true)으로 정렬했다. 접근할 수 없는 데이터 소스를 제외하는 필터가 켜져 있었다. 고정 스타터를 제외한 상위 9개 중 구조 비교에 유용한 5개와 비교용 선행 버전 1개를 골랐다. 아래 점수는 링크한 버전의 **Public Score**다. 최신 버전, 제목, 팀 순위, 비공개 성적과 구분한다.

| 참조 | 작성자와 Kaggle 고정 버전 | 공개 BA | 해당 버전의 구조와 차이 |
| --- | --- | ---: | --- |
| A | guoxiang wangs · [NTL E05 Pooled Reader Weights V2](https://www.kaggle.com/code/guoxiangwangs/ntl-e05-pooled-reader-weights?scriptVersionId=388592539) | 0.779 | posuto의 계수와 저자의 E01 계수를 정규화 전 85 대 15로 혼합했다고 명시한다. 중간 산출물을 점검하고 시간 부족 시 마지막 완성 단계를 복구한다. |
| B | Ertuğrul Özer · [Phi-4, Qwen & Mistral NF4 V13](https://www.kaggle.com/code/ozertuu/name-that-llm-phi-4-qwen-mistral-nf4?scriptVersionId=388589255) | 0.778 | 확인 당시 최신 V14와 점수가 연결된 V13이 다르다. 제목의 세 모델 외에 Gemma도 사용한다. Kaggle의 원본 표시와 본문이 밝힌 재현 계보를 함께 살펴야 한다. |
| C | posuto · [verified775 four wcal V1](https://www.kaggle.com/code/posuto/ntllm-0795-verified775-four-wcal?scriptVersionId=388349148) | 0.778 | 확인 당시 최신 버전은 V2였다. 제목의 0795를 점수로 읽으면 안 된다. B와 네 판독 모델의 체크포인트명, 계수, 온도가 같다. |
| D | Han Yaoquan · [eq softem floor distinct V1](https://www.kaggle.com/code/hanyaoquan/ntl-0776-eq-softem-floor-distinct?scriptVersionId=388493910) | 0.777 | 네 모델에 같은 가중치를 준다. 같은 계열 모델을 비교한 뒤 2~4행 군집에 한해 중복을 줄이는 배정을 추가한다. 유사도, 점수 손실, 전체 변경 비율을 제한한다. |
| E | Vladislav Lavrentev · [Bi-Cluster + Gemma 4 + Qwen3.8-27B + Kimi V16](https://www.kaggle.com/code/lightningv08/0-776-bi-cluster-gemma-4-qwen3-8-27b-kimi?scriptVersionId=387926958) | 0.776 | V17 대신 채점된 V16을 조사했다. Phi와 Qwen의 합계를 유지하면서 Qwen의 비중을 높이고 Kimi 신호도 0.07로 설정한다. 둘의 효과는 분리되지 않았다. |
| F | Omer Faruk Merey · [Bi-Cluster readers from public weights V1](https://www.kaggle.com/code/omerfarukmerey/bi-cluster-readers-from-public-weights?scriptVersionId=386259694) | 0.764 | 초기 비교 사례다. Phi-4와 Qwen3-14B로 묶음을 읽고 1차 결합에서 이 계열에 70%를 부여한다. 기존 일부 모델도 함께 빠져 네 모델 구성과 엄밀한 단일 변수 비교가 되지 않는다. |

여섯 버전 모두 Kaggle **License**에 [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)이 명시됐다. 모두 T4 두 장으로 표시됐다. 공개 화면의 실행 시간은 예시 실행 기록으로만 취급한다. 각 버전에서 본문, 주요 설정·추론 셀과 표시된 로그를 읽었다. 모든 보조 파일을 감사하거나 GPU에서 재실행하지 않았다. 외부 노트북 코드와 모델을 이 PR에 복사하지 않았다.

### 중복되는 계보를 찾은 근거

코드 셀과 출력에서 읽은 **정규화 전** 계수다. 아래 열의 순서대로 온도는 0.9482, 1.0122, 0.9844, 0.9116으로 A~E가 같다. 이 값은 전체 앙상블에 대한 최종 비중이 아니다.

| 참조 | Phi-4 | Qwen3-14B | Mistral-24B | Gemma-4 31B |
| --- | ---: | ---: | ---: | ---: |
| A | 0.186197 | 0.205033 | 0.176980 | 0.2680985 |
| B, C | 0.195020 | 0.217180 | 0.155500 | 0.268610 |
| D | 0.209075 | 0.209075 | 0.209075 | 0.209075 |
| E | 0.118400 | 0.154000 | 0.298700 | 0.265200 |

B와 C는 독립 검증 두 건으로 세지 않는다. 동일한 부분이 많지만 모든 셀과 파일의 바이트 일치까지 확인한 것은 아니다. A와 C의 공개 점수 차이 0.001만으로 계수 변경의 인과효과를 주장할 수 없다.

조사한 계열은 [Dennis6886](https://www.kaggle.com/code/dennis6886/name-that-llm-glm-review-and-sibling-odds), [Merey의 네 모델 확장](https://www.kaggle.com/code/omerfarukmerey/0-773-four-bi-cluster-readers-gemma-4-31b-nf4), [ArtKoo](https://www.kaggle.com/code/artkoo/0-770-bi-cluster-readers-improved-groups-of-6), [Roman Tamrazov](https://www.kaggle.com/code/romantamrazov/name-that-llm-who-am-i-2) 등의 기여를 인용한다. 이 네 링크는 상위 버전의 크레딧에서 확인한 계보이며 별도 고정 버전으로 검증한 여섯 사례와 구분한다.

### 구조를 재구성하면

1. 임베딩과 어휘 유사도로 공통 프롬프트 후보를 추정한다. 대표 사례에서는 한 번에 최대 여섯 답변을 함께 읽는다. 여섯이라는 값은 구현 설정이다.
2. 그룹에서 얻는 비교 정보와 개별 지문의 분류 신호를 결합한다. 여러 기반 모델에 서로 다른 어댑터와 분류 헤드를 사용한다. A의 첫 결합에서 그룹 판독기 묶음의 비중은 70%다.
3. GLM 우도, Kimi 판별 신호, ATLAS의 조건부 우도 등으로 어려운 경계를 재검토한다. 처리 비용이 커서 어떤 단계가 실제 실행됐는지도 기록해야 한다.
4. 일부 버전은 동일 계열의 혼동이나 동일 작자 중복이 의심될 때만 예측을 바꾼다. D는 2~4행 내부 최소 코사인 0.15와 전체 수정 상한 3% 등을 사용한다. 전역 클래스별 개수를 강제로 맞추는 것과는 목적이 다르다.

### 코드와 별도로 확인할 자산

| 원본 | 표시 조건 | 검증 전에 남은 일 |
| --- | --- | --- |
| stupidxie · [v24 assets V1](https://www.kaggle.com/datasets/stupidxie/ntl-v24-assets/versions/1) | CC0 | 각 체크포인트의 학습 범위, 기반 모델의 이용 조건과 GPU 메모리를 확인한다. |
| stupidxie · [e11b audit OOFs V2](https://www.kaggle.com/datasets/stupidxie/ntl-e11b-audit-oofs) | CC0 · 확인 당시 V2 | 공개 문서에 프롬프트 분리 5폴드가 명시돼 있다. 실제 분할과 입력 순서, 모든 상위 모델이 검증 그룹을 제외했는지 감사한다. |
| Harshita Kumari · [ATLAS bundle V1](https://www.kaggle.com/datasets/harshitakumari256/ntl-atlas-bundle/versions/1) | CC BY-SA 4.0 | 출처·변경 표시와 파생물의 동일조건 적용 범위를 검토한다. 카드의 OOF 0.427은 게시자 보고값이다. |
| Ko 외 · [ATLAS 논문 v1](https://arxiv.org/abs/2610.19583v1) | 방법론 인용 | 출처 후보별로 같은 지문이 나올 우도를 비교하는 발상이다. 위 번들은 별도 구현이며 논문 실험과 Kaggle 점수를 혼용하지 않는다. |

배포 카드의 라이선스만으로 원본 모델 전체의 재배포 권한을 판단하지 않는다. 노트북 재사용 시 라이선스, 기존 저작권·고지, 변경 내역과 해당하는 NOTICE를 보존한다. 제3자의 데이터 및 가중치 권리는 각각 검토한다.

## 3. 기준선과 실험 순서

| 프로젝트 버전 | 로컬 5폴드 평균 BA | 로컬 통합 OOF BA | Kaggle 공개 BA |
| --- | ---: | ---: | ---: |
| v1.1 | 0.353410 | 0.353378 | 0.352 (V3) |
| Style | 0.381175 | 0.381153 | 0.366 (V3) |
| Style 개선폭 | +0.027765 | +0.027775 | +0.014 |

로컬 수치는 12월 26일의 독립 실행 기록이고 공개 점수는 저장소 소유자가 README에 남긴 결과다. Kaggle V3 원본과 로컬 노트북의 동일성, 제출별 로그는 확인하지 못했다. 공개 개선폭이 더 작다는 사실만으로 분포 변화나 과적합을 확정할 수 없다.

기존 v1.1은 단어·문자 TF-IDF와 로지스틱 회귀다. Style은 여기에 구두점·줄바꿈 14개와 길이·어휘 관련 4개를 더했다. 학습 폴드에서만 표준화한 뒤 ±4로 제한하고 0.05를 곱했다. 이 변경은 위 공개 코드 조사 이전에 구현했다.

| 제안 PR | 독립적으로 바꿀 요소 | 확인과 중단 기준 |
| --- | --- | --- |
| 01 · 출처와 계획 | 이 문서 | 고정 버전의 점수, 라이선스, 공통 계보를 교차 확인한다. |
| 02 · Style 쌍 비교 | 점수가 근접하고 같은 모델이 중복될 때만 두 답변 중 한 건 재검토 | 전체 답변, 일부 답변, 한 답변만 있는 상황을 분리한다. 실제 그룹 ID 없이 얻은 변화량과 새 오답 수를 보고한다. |
| 03 · 검증 자료 감사 | e11b 또는 ATLAS 중 한 출처의 행 정렬·분할·학습 이력 확인 | 학습에 들어간 행을 검증한 흔적이 있거나 제외 여부를 입증할 수 없으면 순수 OOF 비교에서 뺀다. |
| 04 · 단일 추가 신호 | 공식 학습 자료와 겹치지 않게 검증 가능한 조건부 우도 하나를 Style에 결합 | 내부 검증에서만 혼합 비중을 정한다. 외부 OOF 생성 단계도 평가용 프롬프트와 분리돼야 한다. CPU 기준선과의 오류 중복률을 함께 본다. |
| 05 · 그룹 판독기 | 단일 판독기, 두 판독기 균등 결합, 고정 계수 결합을 순서대로 비교 | 같은 예측 행렬에서 한 요소씩 비교한다. 리소스 초과나 일부 단계 생략은 별도 실패로 기록한다. |
| 06 · 제출 검증 | 후보를 동결한 뒤 오프라인 재실행 | 두 번의 예측 일치, ID·허용 라벨·Parquet 재읽기, 시간·메모리, 공개 조건을 확인한다. Kaggle 제출은 별도 결정이다. |

### 비교 기준과 교차 검토

- **후보 승격 기준을 제안한다.** 기존 고정 GroupKFold를 먼저 재현한다. 반복 검증은 시드 11, 29, 47별로 고유 프롬프트를 섞어 30개씩 5묶음으로 배정한다. 모든 모델에 같은 분할을 쓰고 반복마다 각 행의 검증 예측은 한 번만 허용한다. 기존 5폴드나 배치 재표집을 세 번의 재학습으로 세지 않는다.
- **반복 평가에서는** 같은 프롬프트를 모든 후보와 시드에서 함께 재표집해 BA 차이의 불확실성을 본다. 사전 제안 기준은 Style 대비 평균 +0.005 이상, 세 분할 중 둘 이상 개선, 프롬프트 단위 짝지은 부트스트랩 95% 구간 하한 양수다. 이는 프로젝트 내부 선택 기준이다. 탐색을 반복했다면 별도 미사용 그룹에서 재확인한다.
- **공개 점수를 해석할 때는** 프롬프트당 응답 수를 알 수 없으므로 실제 검증 그룹과 크기를 모델에 주지 않는다. 배치 구성이 달라지면 효과가 사라지는 방식은 기본 적용을 보류한다. 공개 점수 하나로 임계값을 고르지 않는다.
- **리뷰를 위해** 작성자는 참고 버전과 본인 변경, 환경·시드, 실패까지 남긴다. 상대 검토자는 가장 불리한 반례, 실행해 확인한 범위, 수정 요청을 구분한다. 같은 GitHub 계정을 쓰면 작성 도구를 본문에 적고 일반 댓글로 검토한다. 다른 계정의 공식 승인으로 집계하지 않는다.
- **첫 교차 검토에서는** Claude의 독립 후보에서 B·C와 공통 학습 가중치가 있는지, 외부 OOF가 실제로 분리됐는지, 테스트의 묶음 크기를 가정하지 않고도 유효한 비교인지 점검해 주기 바란다.

