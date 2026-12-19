# Training Operator를 활용한 병렬 학습
Training Operator를 사용하여 병렬 학습 환경을 구축하고 PyTorchJob을 통해 FashionMNIST 데이터를 학습하는 과정을 이해하는 실습입니다.

## 1. pytorch용 CPU 기반 노트북 생성
1.  `Notebooks` 탭  클릭 
2. `train-test`가 있으면 설정을 확인하고 필요할 때 `START`를 누른 뒤 4번으로 이동합니다. 처음이면 `+ New Notebook`을 클릭합니다.
    - 노트북 설정 정보
        - Name
            - Name: `train-test`
            - Namespace는 Lab 04와 같은 개인 네임스페이스를 선택합니다.
        - Docker Image
            - Image: `kc-kubeflow-registry/jupyter-pyspark-pytorch:v1.10.0.py311.1a`
        - CPU/RAM
            - Requested CPUs: `2`
            - Requested memory in Gi: `6`
        - GPUs
            - Number of GPUs: `None`
        - Workspace Volume, Data Volumes, Configurations : `모두 기본값 사용`
        - Affinity/Tolerations
    
            - Affinity : `pool-worker 선택`
            - Tolerations: `None`
        - Miscellaneous Settings : Enable Shared Memory
3. 새로 만드는 경우 `LAUNCH` 클릭
4. `train-test` > `CONNECT` 버튼 클릭
5. Other 중 `Terminal` 클릭
6. 실습을 위해 터미널에 아래 명령어를 입력하여 `fashionmnist_pytorch_parallel_train_with_tj.ipynb` 파일 다운
    #### **lab7-1-6**
    ```bash
    wget -O fashionmnist_pytorch_parallel_train_with_tj.ipynb "https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-handson-cpu/Kubeflow/src/ipynb/fashionmnist_pytorch_parallel_train_with_tj_cpu.ipynb"
    ```
    - `fashionmnist_pytorch_parallel_train_with_tj.ipynb` 파일 생성 확인
    - **Note**: 노트북을 열고 `RUN_MODE = "cpu"`, `WORKERS = 2`, `EPOCHS = 3`을 유지합니다. Master 1개와 Worker 2개가 Gloo로 학습합니다.

## 2. 모델 학습 코드 살펴보기 
1. 우측 화면 영역에 실습 내용 확인
    - `class NeuralNetwork`
    - `load_train_dataset_model_and_opt(device, rank, world_size)`
    
## 3. 노트북 코드 결과 확인 
1. 노트북 1~3절의 코드 셀을 순서대로 실행하여 `TrainingClient`로 PyTorchJob 생성
2. 노트북 4절의 첫 셀을 실행해 학습이 끝나면 `get_job_pod_names`로 Pod 3개 확인
3. `get_job_logs`로 각 Pod의 rank(0, 1, 2)와 3 epoch의 학습 로그, Master의 테스트 정확도 확인
   - **Note**: 아래 K8s 내부 동작을 확인할 때까지 마지막 셀의 `CONFIRM_CLEANUP = False`를 유지합니다.

## 4. K8s 내부 동작 확인
   - **Note**: 노트북 4절의 두 번째 셀에서 Job 명세와 Pod 목록을 확인합니다. `kubectl`을 사용할 수 있으면 같은 커널의 코드 셀에서 아래 명령으로도 확인할 수 있습니다. `NAMESPACE`와 `JOB_NAME`은 첫 코드 셀에서 설정됩니다.

1. 앞에서 쓰던 노트북 하단(코드 셀)에 명령어 입력해서 PytorchJob 내용 확인
    #### **lab7-4-1**
    ```bash
    !kubectl get pytorchjobs {JOB_NAME} -n {NAMESPACE} -o yaml
    ```
    - `pytorchReplicaSpecs` 하위에 각각 `Master` 1개, `Worker` 2개 확인
        - `containers` 필드에 수행 학습 코드 확인 가능 (args 필드)

2. 본인 네임스페이스에서 이번 Job의 Pod 3개 확인
    #### **lab7-4-2**
    ```bash
    !kubectl get po -n {NAMESPACE} -l {SELECTOR}
    ```

3. 노트북 5절의 마지막 셀에서 `CONFIRM_CLEANUP = True`로 바꾼 뒤 해당 셀만 실행
    - `delete_job`으로 이번 PyTorchJob과 하위 Pod를 삭제하고 `정리 완료` 메시지 확인

설정을 다시 `False`로 저장하고 `train-test`를 `STOP`합니다. Lab 08은 기존 `cpu-notebook`에서 진행합니다.

<details>
<summary>강사 선택 데모 · Lab07_GPU_MIG.ipynb</summary>

위와 같은 CPU Notebook `train-test`에서 실행합니다. 클러스터에 여유 `nvidia.com/mig-1g.10gb`가 3개 이상이고 강사 네임스페이스에서 모두 요청할 수 있을 때만 진행하세요. CPU 실습을 정리한 뒤 새 커널에서 아래 파일을 순서대로 실행합니다. Master 1개와 Worker 2개가 각각 MIG 1개로 학습하고 Gloo로 CPU에서 기울기를 평균 냅니다. 세 rank의 로그와 성공 상태를 확인하고 마지막 셀의 `CONFIRM_CLEANUP`을 `True`로 바꿔 해당 셀만 실행한 뒤 다시 `False`로 저장하고 서버를 중지하세요.

```bash
wget https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-handson-cpu/Kubeflow/src/ipynb/Lab07_GPU_MIG.ipynb
```

</details>
