# Training Operator를 활용한 병렬 학습
Training Operator를 사용하여 병렬 학습 환경을 구축하고 PyTorchJob을 통해 FashionMNIST 데이터를 학습하는 과정을 이해하는 실습입니다.

## 1. pytorch용 CPU 기반 노트북 생성
1.  `Notebooks` 탭  클릭 
2. `+ New Notebook` 클릭
    - 노트북 설정 정보
        - Name
            - Name: `train-test`
            - Namespace: `본인 네임스페이스` (드롭다운에 본인 계정 것만 뜨므로 그대로 선택)
        - Docker Image
            - Image: `kc-kubeflow-registry/jupyter-pyspark-pytorch:v1.10.0.py311.1a`
        - CPU/RAM
            - Requested CPUs: `2`
            - Requested memory in Gi: `6`
        - GPUs
            - Number of GPUs: `None`
        - Workspace Valume, Data Valumes, Configurations : `모두 기본값 사용`
        - Affiinity/Tolerations
    
            - Affiinity : `pool-worker 선택`
            - Tolerations: `None`
        - Miscellaneous Settings : Enable Shared Memory
    - `LAUNCH` 클릭
4. `train-test` > `CONNECT` 버튼 클릭
5. Other 중 `Terminal` 클릭
6. 실습을 위해 터미널에 아래 명령어를 입력하여 `fashionmnist_pytorch_parallel_train_with_tj.ipynb` 파일 다운
    #### **lab7-1-6**
    ```bash
    wget -O fashionmnist_pytorch_parallel_train_with_tj.ipynb https://objectstorage.kr-central-2.kakaocloud.com/v1/4e2300eecdb740cda1c10041b204b3f3/kbm-files/guide_docs/hands_on/fashion-mnist-parallel-train/fashionmnist_pytorch_parallel_train_with_tj.ipynb
    ```
    - `fashionmnist_pytorch_parallel_train_with_tj.ipynb` 파일 생성 확인
    - 아래 3~4절의 셀 번호와 변수명은 [단계별 CPU 실습본](https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-minimal/Kubeflow/src/ipynb/fashionmnist_pytorch_parallel_train_with_tj_cpu.ipynb) 기준입니다. 내려받은 파일의 구성이 다르면 CPU 실습본을 열어 진행하세요.

## 2. 모델 학습 코드 살펴보기 
1. 우측 화면 영역에 실습 내용 확인
    - `class NeuralNetwork`
    - `load_train_dataset_model_and_opt()`
    
## 3. 노트북 코드 결과 확인 
1. 1~2절에서 프로세스 수와 학습 코드를 확인합니다. 3-1~3-3에서 Job 명세와 제출 방법을 확인하고 3-4에서 한 번만 제출합니다.
2. 4-1에서 현재 Job의 Pod 배치를 확인하고, 4-2에서 완료를 기다리며 로그를 수집합니다.
3. 4-3~4-5에서 rank별 학습 완료 여부와 Master의 시험 정확도, 실제 Pod 수를 확인합니다.
4. 노트북 4절까지 실행하고 5절의 정리는 아래 실습 후 진행합니다.
   - **Note**: Traing Job을 삭제하면 뒷 부분 실습이 진행이 안되기 때문에 ‘K8s 내부 동작 확인’ 실습 후 삭제 진행합니다

## 4. K8s 내부 동작 확인
   - 4-5 다음에 코드 셀을 추가하고 한 명령씩 실행합니다. 같은 커널의 `NAMESPACE`, `JOB_NAME`, `SELECTOR` 값을 그대로 사용합니다.
1. 앞에서 쓰던 노트북 하단(코드 셀)에 명령어 입력해서 PytorchJob 내용 확인
    #### **lab7-4-1**
    ```bash
    !kubectl get pytorchjobs {JOB_NAME} -n {NAMESPACE} -o yaml
    ```
    - `pytorchReplicaSpecs` 하위에 각각 `Master` 1개, `Worker` 2개 확인
        - `containers` 필드에 수행 학습 코드 확인 가능 (args 필드)

2. 현재 Job에 속한 파드를 확인
    #### **lab7-4-2**
    ```bash
    !kubectl get po -n {NAMESPACE} -l {SELECTOR}
    ```

3. 노트북 5절 마지막 셀에서 `CONFIRM_CLEANUP = True`로 변경하고 해당 셀만 실행
    - 실행 결과 확인
