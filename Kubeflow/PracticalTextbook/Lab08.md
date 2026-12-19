# 파이프라인 생성 및 예측 모델 학습
기존 노트북을 활용하여 간단한 계산 파이프라인을 Kubeflow로 실행하고, SDK와 대시보드 UI를 통해 파이프라인을 관리하는 실습입니다. 각 컴포넌트의 입력과 출력, 실행 로그 등을 확인하여 파이프라인의 동작을 이해합니다.

## 1. .ipynb 파일 업로드
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 버튼 클릭
2. 좌측 상단의 `+` 클릭
3. Other 중 `Terminal` 클릭
4. `simple_pipeline_v2.ipynb` 파일 다운
    - 터미널에 아래 명령어 입력
    #### **lab8-1-4**
    ```bash
    wget https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-handson-cpu/Kubeflow/src/ipynb/simple_pipeline_v2.ipynb
    ```
    - `simple_pipeline_v2.ipynb` 파일 생성 확인
5. `simple_pipeline_v2.ipynb`를 열고 **0번** 셀을 실행해 KFP 2.x 버전을 확인합니다.
6. **1번** 셀에서 덧셈(`add_op`)과 곱셈(`multiply_op`) 컴포넌트를 정의합니다.
7. **2번** 셀에서 두 컴포넌트를 연결하는 파이프라인을 정의합니다.
8. **3번** 셀을 실행해 `math_pipeline_latest.yaml`을 생성하고 더블 클릭해 내용을 확인합니다.

## 2. SDK를 통한 파이프라인 실행

1. **4번** 셀을 실행하고 입력창에 순서대로 접속 정보를 입력합니다.
    - 주소는 대시보드 주소에서 `https://호스트`까지만 입력합니다. 뒤의 경로와 쿼리는 제외합니다.
    - 표시된 서버와 본인 네임스페이스를 확인합니다. 인증서는 기본값인 Enter로 검증합니다. 강사가 확인한 자체 서명 인증서를 쓰는 실습 서버에서만 `SELF`를 입력합니다.
    - 본인의 Kubeflow 이메일과 비밀번호를 입력합니다. 비밀번호는 마스킹되며 코드에 적지 않습니다.
2. `Experiments(KFP)` 탭 > 생성된 `Simple Math Test` experiment 확인
3. `Runs` 탭에서 `run-a10-b20-c5`를 선택하고 상태가 `Succeeded`인지 확인합니다. 이름이 같으면 셀에 표시된 Run ID로 구분합니다.
4. 덧셈(`add-op`)의 출력이 `30`인지 확인합니다.
5. 곱셈(`multiply-op`)의 출력이 `150`인지 확인합니다. 계산식은 `(10 + 20) × 5`입니다.

## 3. Kubeflow 대시보드 UI를 통한 파이프라인 실행

1. cpu-notebook > `math_pipeline_latest.yaml` 우클릭 > `Download` 클릭
2. `Pipelines` 탭 > `+ Upload pipeline` 클릭
3. 파이프라인 생성
    - `Create a new pipeline`과 `Private` 선택
    - Pipeline name은 `second math_pipeline`을 입력합니다. 같은 이름이 있으면 날짜나 회차를 붙이고 이하 단계에서도 그 이름의 Run을 사용합니다.
    - Pipeline description : `this is second math_pipeline`
    - `Upload a file` 선택 후 `Choose file` 클릭하여 다운받은 `math_pipeline_latest.yaml` 업로드
    - Create 클릭
4. `+ Create run` 클릭
5. This run will be associated with the following experiment > `Choose` 클릭
    - Experiment 부분 `Choose` 클릭
6. Experiment 선택
    - SDK를 통해 만들어진 `Simple Math Test` 선택
    - `Use this experiment` 클릭
7. Experiment 선택 후 Run parameters를 입력합니다. 선택을 바꾸면 값이 초기화될 수 있습니다.
    - a : `4`
    - b : `5`
    - c : `6`
    - `Start` 클릭
8. `Experiments(KFP)` 탭 > `Simple Math Test`에서 새 Run을 열고 곱셈 출력이 `54`인지 확인합니다. 계산식은 `(4 + 5) × 6`입니다.

## 4. 파이프라인 실행 이후 각 항목 확인

### 1. Experiments (KFP)
1. `Experiments(KFP)` 탭 > `Simple Math Test` 클릭
2. 실행되었던 `Run` 항목들 확인
    - Run의 이름, 상태, Duration 버전 확인
3. 실행된 `Run of second math_pipeline`의 `Pipeline Version` 클릭
4. 실행된 `Run of second math_pipeline`이 참조한 파이프라인 확인
    - 실행된 Run이 참조한 파이프라인을 확인할 수 있음
    - 확인 후 뒤로가기 클릭
5. 실행된 `Run of second math_pipeline` 클릭 
6. Graph 확인
    - Graph로 각 컴포넌트들과 컴포넌트간의 연결 및 실행 상태를 확인 가능
    - Graph에서 Visualizations,  Events, ML Metadata 등의 정보들도 확인 가능 
7. 각 컴포넌트의 `Graph` - `Input / Output` 클릭 후 정보 확인
    - 컴포넌트에 어떤 파라미터가 입력되었고 출력되었는지 알 수 있음
    - 산술 결과는 `Output Parameters`에서 확인합니다. 파일 아티팩트는 아래 5절 MNIST 실습에서 확인합니다.
8. 노드의 `Task Details`에서 상태와 시작·종료 시각을 확인합니다.
9. `Logs`에서 실행 로그를 확인합니다. `Content is not available yet`가 남으면 Run 완료 후 다시 엽니다.
10. Run 상단의 `Detail`에서 실행 세부 정보를 확인합니다.

### 2. Pipelines
1. `Pipelines` 탭 클릭
    - UI에서 업로드한 파이프라인을 확인합니다. SDK로 직접 제출한 실행은 `Runs`에서 확인합니다.
2. `second math_pipeline` 클릭
3. `Graph` 선택 후 컴포넌트 및 컴포넌트 간 연결 확인
    - 각 컴포넌트들과 컴포넌트 간의 연결을 확인할 수 있음
4. `YAML`에서 KFP v2 파이프라인 정의(`PipelineSpec`)를 확인합니다.

### 3. Artifacts

5절의 MNIST 실행이 성공한 뒤 다음 항목을 확인합니다.
1. `Artifacts` 탭 클릭
    - 각 Run에 의해서 얻을 수 있었던 결과물 Output 목록을 확인 가능
2. 평가 노드 `Input/Output`에서 `dataset_in`과 `model_in`의 ID를 확인하고 `Artifacts`에서 같은 ID의 `dataset_out`과 `model_out` 이름을 클릭합니다.
3. `Overview` 선택 후 정보 확인
    - 저장 경로와 속성 정보를 확인 가능
4. `Lineage Explorer` 선택 후 정보 확인
    - 그래프 형태로 확인 가능

### 4. Executions

1. `Executions`에서 실행 이름과 상태를 확인합니다. 항목이 많으면 아래 `Rows per page`를 늘립니다.
    - Run 내에서 각 작업의 실행 단위 확인 가능(Add, Multiply)

## 5. 실제 머신러닝 워크플로우를 위한 파이프라인 실습
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 버튼 클릭
2. 좌측 상단의 ` + ` 버튼 클릭
3. Other 중 `Terminal` 클릭
4. `mnist-pipeline.ipynb` 파일 다운로드
    - **Note**: 터미널에 아래 명령어를 입력하세요.
    #### **lab8-5-4**
    ```bash
    wget https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-handson-cpu/Kubeflow/src/ipynb/mnist-pipeline.ipynb
    ```
    - mnist-pipeline.ipynb 파일 생성 확인
5. `mnist-pipeline.ipynb`를 열고 첫 셀에서 라이브러리를 불러옵니다.
6. **1~3번** 셀을 순서대로 실행해 데이터 다운로드, TensorFlow 학습, 평가 컴포넌트를 정의합니다.
7. **4번** 셀을 실행해 세 단계를 연결합니다.
8. 바로 다음 셀을 실행하고 2절과 같은 방법으로 대시보드 주소, 인증서 확인 방식, 이메일과 비밀번호를 입력합니다.
9. `Experiments(KFP)` > `MNIST 심플`에서 `파이프라인_실행`을 열고 `Succeeded`를 확인합니다.
10. `Graph`에서 각 단계를 클릭해 `Input / Output`과 `Logs`를 확인합니다.
    - `download-mnist-if-needed`에서 MNIST 데이터셋 출력을 확인합니다.
    - `train-mnist`에서 5 epoch 학습과 모델 출력을 확인합니다.
    - `evaluate-mnist`에서 시험 정확도를 확인합니다. 캐시된 단계는 이전 실행의 로그를 확인하세요.
11. 4절의 `Artifacts`에서 데이터셋과 모델 경로를 확인합니다. Object Storage 키를 학생이 별도로 입력할 필요는 없습니다.

**선택 실습** · `This step output is taken from cache.`는 이전 결과가 재사용됐다는 뜻입니다. 다운로드부터 새로 시연할 때만 기존 Run이 끝난 뒤 같은 커널에 아래 셀을 추가해 한 번 실행합니다. 이름이 같은 Run은 출력된 ID로 구분합니다.

```python
fresh_run = client.create_run_from_pipeline_func(
    mnist_pipeline,
    namespace=namespace,
    experiment_name="MNIST 심플",
    run_name="mnist-fresh-replay",
    enable_caching=False,
)
print(fresh_run.run_id)
```
