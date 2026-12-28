<p align="center"><img src="https://raw.githubusercontent.com/Gansaw/website/main/assets/img/logo.svg" width="72" alt="CHJ 로고"></p>

<h1 align="center">Modelab</h1>

<p align="center">머신러닝 · 딥러닝 · 강화학습을 코드 없이 한 화면에서 학습하고 비교하는 데스크톱 프로그램</p>

<p align="center"><a href="https://github.com/Gansaw/Modelab/releases/latest"><b>⬇ 최신 버전 다운로드</b></a></p>

---

표·이미지·텍스트 데이터를 열면 프로그램이 데이터를 자동으로 읽고 검증한 뒤, 맞는 모델을 추천합니다.
버튼으로 모델을 학습·비교하고, 학습 과정이 실시간으로 그려지며, 학습한 모델로 새 데이터를 예측합니다.
오른쪽의 **AI 도우미**에게 말로 요청하면 이 작업을 직접 실행하고 결과를 설명합니다.
설치 없이 압축만 풀면 실행되고, 화면은 한국어입니다.

![머신러닝 탭](docs/machine-learning.png)

## 다운로드

[Releases 페이지](https://github.com/Gansaw/Modelab/releases/latest)에서 내 컴퓨터에 맞는 파일을 받으세요.

| 컴퓨터 | NVIDIA GPU 없음 | NVIDIA GPU 있음 |
|---|---|---|
| Windows 10/11 (64비트) | `windows-cpu.zip` | `windows-gpu.7z` |
| Linux (64비트, Ubuntu 22.04 이상) | `linux-cpu.tar.gz` | `linux-gpu.tar.gz` |

- **CPU 버전**: 파일이 작고 어느 컴퓨터에서나 실행됩니다. 머신러닝·강화학습과 작은 딥러닝 모델에는 충분합니다.
- **GPU 버전**: NVIDIA GPU로 딥러닝을 빠르게 학습합니다 (CUDA 12.8, 최신 NVIDIA 드라이버 필요). 화면 오른쪽 위 **GPU 사용**으로 켜고 끌 수 있습니다.
- GPU 버전은 2GB 업로드 제한 때문에 여러 조각(`.001`, `.part0` 등)으로 나뉠 수 있습니다. 모든 조각을 같은 폴더에 받으세요.

### 실행 방법

**Windows**
1. zip은 마우스 오른쪽 → **압축 풀기**. GPU 버전은 [7-Zip](https://www.7-zip.org/)으로 `.7z`(또는 `.7z.001`) 파일을 풉니다.
2. `Modelab` 폴더의 `Modelab.exe`를 실행합니다.
3. "Windows의 PC 보호" 창이 나오면 **추가 정보 → 실행**을 누르세요. 코드 서명 인증서가 없는 개인 프로그램이라 나오는 경고입니다.

**Linux**
```bash
cat Modelab-*-linux-gpu.tar.gz.part* > Modelab-linux-gpu.tar.gz   # 나뉜 파일일 때만
tar -xzf Modelab-*.tar.gz
./Modelab/Modelab
```
화면이 뜨지 않으면 `sudo apt install libxcb-cursor0 libxkbcommon-x11-0`을 설치하세요.

### 인터넷이 필요한 때

기본 모델의 학습·비교·예측은 인터넷 없이 동작합니다. 아래 기능만 처음 한 번 인터넷이 필요합니다.

- **모델 검색**에서 최신 모델 라이브러리 설치 (PyPI·GitHub)
- 사전학습 가중치 내려받기 (이미지·텍스트 모델은 Hugging Face, YOLO는 GitHub)
- AI 도우미의 **내장 모델** 내려받기, 또는 외부 무료 LLM 서비스 연결

## 탭 구성

| 탭 | 하위 탭 | 기능 |
|---|---|---|
| 데이터 | | CSV·Excel 자동 읽기(인코딩·구분자·열 이름 행·천 단위·날짜 감지)와 수동 수정, 목표·입력 열, 분할 방식, **데이터 검증** |
| 추천 | | 데이터 분야에 맞는 분할·평가 방식과 논문 근거가 있는 추천 모델 |
| 머신러닝 | 회귀·분류 | 모델 비교, 특성 중요도, 예측-실제 그래프·혼동 행렬 |
| | 군집 | 군집 수 찾기(실루엣·관성), 군집별 평균, 2차원 지도, 데이터에 군집 열 추가 |
| | 차원 축소 | 설명 분산·누적 곡선, 열 기여(로딩), 이웃 보존 점수 |
| | 이상 탐지 | 이상 비율, 점수 분포와 기준선, 이상 행 목록, 정답이 있으면 정밀도·재현율·ROC AUC |
| 딥러닝 | 표·시계열 | MLP·LSTM·Transformer·TabNet 등, 실시간 손실 그래프 |
| | 이미지 분류 | 클래스별 폴더 읽기, 사전학습 모델 미세조정, 증강, 혼동 행렬, 틀린 이미지 |
| | 객체 탐지 | YOLO 형식 데이터, mAP50·mAP50-95, 클래스별 AP, 예측 상자 그리기 |
| | 텍스트 분류 | BERT 계열 미세조정, 라벨·길이 분포, 틀린 문장, 문장 입력 예측 |
| 강화학습 | | Q-러닝·DQN, PPO(Stable-Baselines3), 3가지 환경, 에이전트 동작 재생 |
| 모델 검색 | | PyPI·GitHub·설치된 라이브러리에서 모델을 찾아 설치하고 알맞은 탭에 추가 |
| 모델 | | 학습한 모델 저장·열기, 새 표 예측, 결과 CSV 저장 |
| AI 도우미 | (오른쪽 패널) | 말로 요청하면 LLM이 위의 작업을 직접 실행하고 결과를 설명 |

## 기본 모델과 설치형 최신 모델

교육용 기본 모델은 처음부터 들어 있고, 최신·고급 모델은 **모델 검색** 탭에서 설치합니다.

| 하위 탭 | 기본 모델 | 모델 검색에서 설치 |
|---|---|---|
| 회귀·분류 | 선형·로지스틱 회귀, 결정 트리, K-최근접 이웃, 나이브 베이즈, 랜덤 포레스트 | XGBoost, LightGBM, CatBoost, EBM … |
| 군집 | K-평균, 계층적 군집, DBSCAN | HDBSCAN, 가우시안 혼합, OPTICS, BIRCH … |
| 차원 축소 | PCA, t-SNE | UMAP, Kernel PCA, Isomap … |
| 이상 탐지 | Isolation Forest, LOF | ECOD·COPOD·HBOS (PyOD), One-Class SVM … |
| 표·시계열 | MLP | LSTM, BiLSTM + 어텐션, Transformer, 1D CNN, TabNet |
| 이미지 분류 | 작은 CNN | timm: MobileNetV4, EfficientNet, ConvNeXt V2, ViT, ResNet-50 … |
| 객체 탐지 | — | Ultralytics YOLO26, YOLO11 (AGPL-3.0) |
| 텍스트 분류 | TF-IDF + 로지스틱 회귀 | KLUE BERT·RoBERTa, KcELECTRA, KoELECTRA, XLM-R, ModernBERT … |
| 강화학습 | Q-러닝, DQN | PPO, A2C (Stable-Baselines3) |

## 데이터 검증

데이터 탭의 **데이터 검증** 버튼은 불러온 데이터에 문제가 없는지, 학습할 만한 데이터인지를 자동으로 판별하고 100점 만점 점수와 판정을 보여 줍니다.

| 검사 | 방법 |
|---|---|
| 구조·품질 | 중복 행·열, 빈 열, 값이 하나뿐인 열, ID 같은 열, 숫자 열의 글자, 다르게 적힌 같은 값, 극단값, 클래스 불균형 |
| 데이터 누수 | 혼자서 목표를 거의 맞히는 열 (값이 비어 있는지 여부까지 확인) |
| 의미 있는 데이터인지 | 교차 검증 점수를 목표를 무작위로 섞은 경우와 비교하는 순열 검정 (Ojala & Garriga, 2010) |
| 라벨 오류 | Confident Learning (Northcutt 외, 2021) |
| 학습·시험 분포 차이 | 적대적 검증 (adversarial validation) |

찾은 문제는 버튼 하나로 고칠 수 있습니다 (입력 열 정리, 중복 행 제거, 문제 유형 바꾸기).

| 문제 목록 | 신호·열 중요도 |
|---|---|
| ![데이터 검증](docs/data-check.png) | ![신호 검사](docs/data-check-signal.png) |

## AI 도우미

말로 요청하면 LLM이 프로그램의 도구(데이터 열기·검증, 목표 열·분할 설정, 추천, 모델 검색·설치, 학습·비교, 특성 중요도, 군집·차원 축소·이상 탐지, 이미지·텍스트 학습, 강화학습 등)를 골라 직접 실행하고, 실제로 실행한 결과만 설명합니다. 모델 설치는 매번 확인을 받습니다.

- **내장 모델 (기본)**: Qwen 공개 모델(Qwen3.5 4B·9B·2B, Qwen3 8B·4B)을 내 PC에서 직접 돌립니다. 설정에서 **엔진·모델 받기**를 한 번 누르면 llama.cpp 엔진과 모델 파일을 내려받고, 그 뒤로는 API 키도 사용량 한도도 인터넷도 필요 없습니다. 데이터가 PC 밖으로 나가지 않습니다. 그래픽카드 메모리를 보고 맞는 모델을 추천합니다 (6GB면 Qwen3.5 4B).
- **무료 외부 서비스**: Google Gemini 무료 등급, Groq, OpenRouter 무료 모델, Ollama, OpenAI 호환 주소. API 키는 직접 발급해 넣으며 기본으로 저장하지 않습니다.

## 화면

| 데이터 읽기 | 추천 |
|---|---|
| ![데이터 읽기](docs/data-reading.png) | ![추천](docs/recommend.png) |
| **모델 검색** | **딥러닝** |
| ![모델 검색](docs/model-search.png) | ![딥러닝 탭](docs/deep-learning.png) |
| **군집** | **이상 탐지** |
| ![군집](docs/ml-cluster.png) | ![이상 탐지](docs/ml-anomaly.png) |
| **텍스트 분류** | **강화학습** |
| ![텍스트 분류](docs/dl-text.png) | ![강화학습 탭](docs/reinforcement-learning.png) |

## 평가를 정직하게 하기 위한 장치

- 스케일링과 결측값 채우기는 **학습 행에서만** 계산합니다.
- 분할 방식을 고를 수 있습니다: 무작위 행, 행 순서 (마지막 행이 테스트), 그룹 단위 (그룹 전체를 분리).
- 윈도우 신경망은 **무작위 행 분할을 거부**합니다. 겹치는 윈도우 때문에 테스트 데이터가 학습에 섞이기 때문입니다.
- 모델 순위는 검증 점수로 매기고, 테스트 점수는 최종 확인에만 씁니다.
- 데이터 검증이 누수 열, 신호 없는 데이터, 라벨 오류 후보를 학습 전에 알려 줍니다.

## 알아 둘 점

- 저장한 모델(`.aimodel`)과 에이전트(`.aiagent`) 파일은 신뢰할 수 있는 파일만 여세요. 열 때 코드를 실행할 수 있는 형식입니다.
- 내장 모델은 작은 모델이라 도구를 잘못 고를 수 있습니다. 결과가 이상하면 더 큰 모델이나 외부 서비스로 바꿔 보세요.
- 모든 다운로드 파일은 GitHub Actions에서 빌드한 뒤, 실행 파일 안에서 학습·저장·화면까지 자체 점검을 통과한 것만 올립니다.
- 소스 코드는 현재 공개하지 않습니다.
- 기술 스택: Python · PySide6 (Qt) · PyTorch · scikit-learn · pandas · NumPy · llama.cpp · PyInstaller

> UI 등 일부 기능은 AI의 도움을 받아 제작되었으며, 아이디어와 설계, 그리고 이후 업데이트는 개발자가 직접 수행합니다.
