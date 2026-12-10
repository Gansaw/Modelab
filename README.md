<p align="center"><img src="https://raw.githubusercontent.com/Gansaw/website/main/assets/img/logo.svg" width="72" alt="CHJ 로고"></p>

<h1 align="center">Modelab</h1>

<p align="center">머신러닝 · 딥러닝 · 강화학습을 코드 없이 한 화면에서 학습하고 비교하는 데스크톱 프로그램</p>

<p align="center"><a href="https://github.com/Gansaw/Modelab/releases/latest"><b>⬇ 최신 버전 다운로드</b></a></p>

---

표 데이터를 열고, 예측할 열과 평가 방식을 고른 뒤, 버튼으로 모델을 학습합니다.
학습 과정(손실 곡선, 보상 곡선, 에이전트 동작)이 실시간으로 그려지고, 학습한 모델로 새 데이터를 예측할 수 있습니다.
설치 없이 압축만 풀면 실행되고, 인터넷 연결 없이 동작합니다. 화면은 한국어입니다.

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

## 주요 기능

| 탭 | 기능 |
|---|---|
| 데이터 | CSV·Excel 열기 (UTF-8, CP949 자동 인식), 목표 열·입력 열 선택, 학습/검증/테스트 분할 방식 설정, 열 요약과 분포 차트 |
| 머신러닝 | 모델 하나 학습 또는 전체 비교, 예측값과 실제값 산점도·혼동 행렬, 특성 중요도 |
| 딥러닝 | 신경망 5종, 에폭별 손실 실시간 그래프, 조기 종료, GPU 사용 토글 |
| 강화학습 | 알고리즘 3종 × 환경 3종, 에이전트 동작 애니메이션, 무작위 행동과 비교 |
| 모델 | 학습한 모델 저장·열기, 새 표 예측, 예측 결과 CSV 저장 |

## 탑재된 알고리즘

- **머신러닝** (분류·회귀): 선형 모델, 랜덤 포레스트, 그래디언트 부스팅, 서포트 벡터 머신, 최근접 이웃, 비교용 기준선
- **딥러닝**: MLP, 1D CNN, LSTM, BiLSTM + 어텐션, Transformer
- **강화학습**: DQN, PPO, Q-러닝 / 환경: 카트폴 균형, 격자 미로, 연착륙

## 화면

| 데이터 | 딥러닝 |
|---|---|
| ![데이터 탭](docs/data.png) | ![딥러닝 탭](docs/deep-learning.png) |
| **강화학습** | **모델** |
| ![강화학습 탭](docs/reinforcement-learning.png) | ![모델 탭](docs/models.png) |

## 샘플 데이터로 해 본 결과

프로그램에 들어 있는 샘플로 학습한 테스트 결과입니다 (CPU, 시드 고정).

| 샘플 | 기준선 | 가장 좋은 머신러닝 | 가장 좋은 딥러닝 |
|---|---|---|---|
| 와인 종류 (분류, Macro F1) | 0.19 | 1.00 (그래디언트 부스팅) | 1.00 (MLP) |
| 유방암 진단 (분류, Macro F1) | 0.39 | 0.97 (선형 모델) | 0.98 (MLP) |
| 당뇨병 진행도 (회귀, R2) | 0.00 | 0.48 (서포트 벡터 머신) | 0.51 (MLP) |
| 모의 센서 데이터 (시계열 회귀, R2) | 0.00 | 0.67 (선형 모델) | 0.98 (Transformer) |

| 강화학습 환경 | 무작위 행동 | 학습된 에이전트 | 학습 시간 |
|---|---|---|---|
| 카트폴 균형 (최대 500) | 22.8 | 494~500 (PPO) | 3~6초 |
| 격자 미로 (목표 8) | -10.4 | 8.1~9.1 (Q-러닝) | 0.1초 |
| 연착륙 (목표 80) | -132.7 | 87~108 (PPO) | 2~3초 |

## 평가를 정직하게 하기 위한 장치

- 스케일링과 결측값 채우기는 **학습 행에서만** 계산합니다.
- 분할 방식을 고를 수 있습니다: 무작위 행, 행 순서 (마지막 행이 테스트), 그룹 단위 (그룹 전체를 분리).
- 윈도우 신경망은 **무작위 행 분할을 거부**합니다. 겹치는 윈도우 때문에 테스트 데이터가 학습에 섞이기 때문입니다.
- 모델 순위는 검증 점수로 매기고, 테스트 점수는 최종 확인에만 씁니다.

## 알아 둘 점

- 저장한 모델(`.aimodel`)과 에이전트(`.aiagent`) 파일은 신뢰할 수 있는 파일만 여세요. 열 때 코드를 실행할 수 있는 형식입니다.
- 모든 다운로드 파일은 GitHub Actions에서 빌드한 뒤, 실행 파일 안에서 학습·저장·화면까지 자체 점검을 통과한 것만 올립니다.
- 소스 코드는 현재 공개하지 않습니다.

## 만든 사람

**최호진** · [포트폴리오](https://gansaw.github.io/website) · [GitHub](https://github.com/Gansaw)

> 일부 기능은 AI의 도움을 받아 제작되었으며, 아이디어와 설계, 그리고 이후 업데이트는 개발자가 직접 수행합니다.

기술 스택: Python · PySide6 (Qt) · PyTorch · scikit-learn · pandas · NumPy · PyInstaller
