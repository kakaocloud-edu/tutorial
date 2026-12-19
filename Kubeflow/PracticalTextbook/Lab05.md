# 간단한 Notebook 실습
   - **Note** : Kubeflow 콘솔에서 진행하는 실습입니다.
   - **Note** : 원본 실습은 CPU/GPU 노트북 속도를 비교하는 구성이었으나, GPU 리소스 없이 진행할 수 있도록 CPU 노트북(cpu-notebook) 단일 구성으로 변경했습니다.

Lab 04에서 만든 CPU Notebook으로 CIFAR-10 이미지를 분류하고 TensorBoard에서 학습 결과를 확인합니다.

## 1. 노트북에 .ipynb 파일 업로드
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 클릭
2. Other 중 `Terminal` 클릭
3. speed_check.ipynb 파일 다운로드
   #### **Lab5-1-3**
   ```bash
   wget https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-handson-cpu/Kubeflow/src/ipynb/speed_check.ipynb
   ```
   - speed_check.ipynb 파일 생성 확인

## 2. 노트북 실행
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 클릭
2. `speed_check.ipynb`를 열고 새 Python 3 커널에서 `Run` → `Run All Cells` 클릭
   - **Note**: CIFAR-10 원본은 처음 실행할 때 자동으로 내려받아 파일을 검증합니다. 학습 이미지 50,000장으로 10 epoch를 학습하고 시험 이미지 10,000장으로 평가합니다.
   - 진행 상황 확인
3. 결과 값 확인
   - 학습 소요 시간과 `Test accuracy` 확인

## 3. Kubeflow TensorBoard (약 3분 소요)
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 클릭\
   **Note**: 홈 디렉터리의 `logs/fit/` 아래에 실행 시각별 폴더가 생성됐는지 확인합니다.
2. Tensorboards에서 같은 PVC와 경로를 사용하는 서버가 있으면 4번으로 이동합니다. 처음이면 `+ New TensorBoard`를 클릭합니다.
3. TensorBoard 설정 정보 작성
   - 이름 : `tensorboard`
   - Storage Type : `PVC` 클릭
   - PVC name : Lab 04에서 확인한 본인 노트북의 홈 PVC 선택 (기본값 `cpu-notebook-workspace`)
   - Mount Path : `logs/fit/`
   - `CREATE` 클릭
4. 생성된 TensorBoard의 `CONNECT` 클릭
5. TensorBoard에서 다음 항목 확인
   - Scalars (스칼라)
      - 정확도 (Accuracy)와 손실 (Loss) 값 체크
      - TensorBoard 콜백을 설정하면, 모델 학습 시 각 에포크마다 loss와 accuracy 같은 지표가 자동으로 로그에 저장됨
   - Graphs (그래프)
      - `Run` 목록에서 노트북에 표시된 로그 시각의 `/train`을 선택합니다. `Malformed GraphDef`가 보이면 과거 실행이 선택돼 있는지 확인합니다.
   - Distributions (분포)
      - 가중치 및 편향 분포 (Weights and Biases Distribution)
   - Histogram (히스토그램)
      - 가중치 및 편향 히스토그램 (Weights and Biases Histograms)

결과를 저장한 뒤 `Kernel` → `Shut Down Kernel`로 이 학습 커널을 종료합니다. `cpu-notebook`과 홈 볼륨은 다음 실습에도 사용합니다.

<details>
<summary>강사 선택 데모 · Lab05_GPU.ipynb</summary>

별도 GPU Notebook에서 CPU 2개, 메모리 8Gi, 이미지 `kc-kubeflow-registry/jupyter-tensorflow-cuda-full:v1.10.0.py311.1a`, Affinity `pool-gpu`, NVIDIA MIG `7g.80gb` 1개로 확인했습니다. 풀이 `1g.10gb`로 분할되어 있으면 이 요청은 배정되지 않으므로 이 데모를 건너뛰세요. 새 Python 커널에서 실행하고 학습 결과를 확인한 뒤 GPU Notebook을 중지하세요.

```bash
wget https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-handson-cpu/Kubeflow/src/ipynb/Lab05_GPU.ipynb
```

</details>
