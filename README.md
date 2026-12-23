# 반려동물 증상 분류 · Flask 데모

한국과학기술정보연구원의 동물 질병 데이터를 이용해 개와 고양이의 증상을 분류하는 교육용 프로젝트입니다. [AnimalAI 원본](https://github.com/AnimalAI/DecisionTree-Diagnosis-Flask)에서 포크했습니다. 현재 학습 코드는 동물별로 랜덤 포레스트를 학습합니다.

## 데이터 준비와 실행

원본 CSV와 학습된 모델은 이 저장소에 포함되어 있지 않습니다. [공공데이터](https://www.data.go.kr/data/15050442/fileData.do)의 열 이름과 EUC-KR 인코딩을 확인하고 `data/animal_diseaseV0.csv`를 준비합니다.

1. [symtom_list_create.py](symtom_list_create.py)에서 개와 고양이 데이터를 분리하고 증상 목록을 만듭니다.
2. [generate_model.py](generate_model.py)에서 학습을 진행합니다. `data/cat/`과 `data/dog/`에 각각 `labeledData.csv`와 `diagnose.pkl`이 필요합니다.
3. `python app.py`로 로컬 서버를 시작하고 [입력 화면](http://127.0.0.1:5000/)을 엽니다. `POST /predict`는 동물 종류와 증상 세 칸을 받아 상위 예측 결과를 보여 줍니다.

[학습 기록](data/fine_tuning_result.md)과 [트리 시각화](data/image/tree_visualization.png)를 참고하세요. 모델 출력은 실험용이며 진료 판단에 사용할 수 없습니다.

## 통합 프로젝트

[**Vet AI Assistant**](https://github.com/qowngus33/vet-ai-assistant)에서 전체 구조와 로컬 연동 테스트를 확인할 수 있습니다. 이 포크는 기존 HTML 응답 방식을 유지합니다. 챗봇과 연동할 때는 통합 저장소의 [JSON 분류 서버](https://github.com/qowngus33/vet-ai-assistant/tree/main/classifier)를 사용하세요.

[공공데이터 전처리](https://github.com/qowngus33/vet-ai-assistant/tree/main/preprocessing) · [Kochat 챗봇](https://github.com/qowngus33/vet-ai-assistant/tree/main/chatbot) · [Android 앱](https://github.com/qowngus33/vet-ai-assistant/tree/main/android)
