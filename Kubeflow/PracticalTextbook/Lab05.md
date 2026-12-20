# 간단한 Notebook 실습
   - **Note** : Kubeflow 콘솔에서 진행하는 실습입니다.
   - **Note** : 기본 실습은 `cpu-notebook`에서 진행합니다. 속도를 비교할 때는 GPU 또는 MIG를 할당받은 TensorFlow CUDA 노트북에서도 같은 파일을 실행합니다.

CPU Notebook에서 CIFAR-10 이미지 분류 모델을 학습하고 예측 결과와 TensorBoard 기록을 확인합니다.

## 1. 노트북에 .ipynb 파일 업로드
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 클릭
2. Other 중 `Terminal` 클릭
3. speed_check.ipynb 파일 다운로드
   #### **Lab5-1-3**
   ```bash
   wget -O speed_check.ipynb https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-minimal/Kubeflow/src/ipynb/speed_check.ipynb
   ```
   - speed_check.ipynb 파일 생성 확인

## 2. 노트북 실행
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 클릭
2. `speed_check.ipynb` 파일을 더블 클릭합니다.
   - **Note**: 새 커널에서 Shift + Enter로 1~13단계를 한 셀씩 실행합니다. 각 출력을 확인하고 9단계 학습은 한 번만 실행하세요. 12단계만 반복하면 새 이미지의 예측을 확인할 수 있습니다. 첫 실행에는 TensorFlow 패키지와 CIFAR-10 다운로드가 필요합니다.
   - 기존 커널은 재시작하고 1단계부터 실행합니다. 2단계와 6단계의 Conv2D 실행 장치가 CPU는 `CPU:0`, GPU는 `GPU:0`인지 확인하세요.
   - GPU 노트북에서 `CUDA_ERROR_NO_DEVICE`가 발생하면 해당 터미널에서 `nvidia-smi -L`로 할당을 확인하세요. GPU가 표시되는데 TensorFlow가 인식하지 못하면 CUDA 지원 이미지와 커널을 확인하세요.
   - 9단계는 기본 10 epoch, 배치 크기 256입니다. 두 노트북의 총 소요 시간을 기록하고 CPU 시간 ÷ GPU 시간으로 속도 차이를 계산하세요. 초기화 영향을 줄이려면 첫 epoch를 제외한 평균도 비교하세요.
3. 결과 값 확인
   - 10~11단계에서 학습 시간, 시험 정확도, 학습 곡선을 확인하고 13단계에서 로그 폴더와 이벤트 파일을 확인합니다.

## 3. Kubeflow Tensorboard (약 3분 소요)
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 클릭\
   **Note**: 위 실행에 의하여 `logs/fit/` 아래에 장치와 실행 시각별로 로그가 생성되는지 확인
2. Tensorboards 탭 > `+ New TensorBoard` 클릭
3. Tensorboard 설정 정보 작성
   - 이름 : `tensorboard`
   - Storage Type : `PVC` 클릭
   - PVC name : `cpu-notebook`의 홈 PVC 선택 (기본값 `cpu-notebook-workspace`)
   - Mount Path : `logs/fit/`
   - `CREATE` 클릭
4. 생성된 TensorBoard의 `CONNECT` 클릭
5. 생성된 Tensorboards 목록 확인
   - Scalars (스칼라)
      - 정확도 (Accuracy)와 손실 (Loss) 값 체크
      - TensorBoard 콜백을 설정하면, 모델 학습 시 각 에포크마다 loss와 accuracy 같은 지표가 자동으로 로그에 저장됨
   - Graphs (그래프)
      - 모델 그래프 시각화 (Model Graph Visualization)
   - Distributions (분포)
      - 가중치 및 편향 분포 (Weights and Biases Distribution)
   - Histogram (히스토그램)
      - 가중치 및 편향 히스토그램 (Weights and Biases Histograms)
