# 파이프라인 생성 및 예측 모델 학습
기존 노트북을 활용하여 간단한 계산 파이프라인을 Kubeflow로 실행하고, SDK와 대시보드 UI를 통해 파이프라인을 관리하는 실습입니다. 각 컴포넌트의 입력과 출력, 실행 로그 등을 확인하여 파이프라인의 동작을 이해합니다.

## 1. .ipynb 파일 업로드
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 버튼 클릭
2. 좌측 상단의 `+` 클릭
3. Other 중 `Terminal` 클릭
4. `simple_pipeline.ipynb` 파일 다운
    - 터미널에 아래 명령어 입력
    #### **lab9-1-4**
    ```bash
    wget -O simple_pipeline.ipynb https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-minimal/Kubeflow/src/ipynb/simple_pipeline_v2.ipynb
    ```
    - `simple_pipeline.ipynb` 파일 생성 확인
5. 필요한 라이브러리 import 
    - `simple_pipeline.ipynb` 파일 더블 클릭
    - 노트북 0~3절의 코드 셀을 위에서부터 실행해 컴포넌트와 파이프라인을 정의하고 컴파일합니다.
    - 생성된 `math_pipeline_latest.yaml` 확인
6. 생성된 math_pipeline_latest.yaml 파일 내용 확인하기
    - 생성된 math_pipeline_latest.yaml 더블 클릭

## 2. SDK를 통한 파이프라인 실행
1. SDK를 통해 파이프라인을 실행
    - **Note**: SDK를 통해 파이프라인을 실행하는 블록
    - 노트북 4절을 실행한 뒤 대시보드 주소(`https://호스트`), 인증서 확인 방식(기본 Enter, 강사가 확인한 자체 서명 인증서만 `SELF`), 이메일, 비밀번호를 순서대로 입력합니다.
    - 파이프라인이 생성되고 실행됨을 확인 
2. `Experiments(KFP)` 탭 > 생성된 `Simple Math Test` experiment 확인
3. Runs 탭 > 생성된 `run-a10-b20-c5` 클릭
4. `Add` 컴포넌트 클릭 후 내용 확인 
5. `Multiply` 컴포넌트 클릭 후 내용 확인

## 3. Kubeflow 대시보드 UI를 통한 파이프라인 실행

캐시를 끈 상태로 실행하려면 이번에 컴파일한 YAML을 업로드하고 Run 생성 시 캐시 사용 옵션을 켜지 않습니다.

1. cpu-notebook > `math_pipeline_latest.yaml` 우클릭 > `Download` 클릭
2. `Pipelines` 탭 > `+ Upload pipeline` 클릭
3. 파이프라인 생성
    - `Create a new pipeline`과 `Private` 선택
    - Pipeline name : `second math_pipeline`
    - Pipeline description : `this is second math_pipeline`
    - `Upload a file` 선택 후 `Choose file` 클릭하여 다운받은 `math_pipeline_latest.yaml` 업로드
    - Create 클릭
4. `+ Create run` 클릭
5. This run will be associated with the following experiment > `Choose` 클릭
    - Experiment 부분 `Choose` 클릭
6. Experiment 업로드
    - SDK를 통해 만들어진 `Simple Math Test` 선택
    - `Use this experiment` 클릭
7. 파라미터 설정
    - Run parameters
        - a : `4`
        - b : `5`
        - c : `6` 
    - `Start` 클릭
8. `Experiments(KFP)` 탭 > `Simple Math Test` 클릭
9. 실행되었던 Run 항목들 확인
    - Run의 이름, 상태, Duration, 버전 확인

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
    - 계산 결과는 파라미터입니다. 4절의 Artifacts와 Executions는 5절 MNIST 실행 후 확인하세요.
8. 각 컴포넌트의 `Graph` - `Detail` 클릭 후 정보 확인 
    - 내부적으로 수행된 Task에 대한 정보들을 확인할 수 있음
        - Task ID
        - Task name
        - Status
        - Started at
        - Finished at
        - Duration
9. 각 컴포넌트의 `Graph` - `Volumes` 정보 확인
    - 마운트 된 볼륨 정보를 확인 가능
10. 각 컴포넌트의 `Graph` - `Logs` 정보 확인
    - 각 컴포넌트들의 로그들 확인 가능
11. 각 컴포넌트의 `Graph` - `Pod` 정보 확인
    - Run이 실제로 실행된 Pod YAML 정보 확인 가능
12. `Config` 선택 후 정보 확인
    - Run에 대한 세부 정보 확인 가능

### 2. Pipelines
1. `Pipelines` 탭 클릭
    - SDK를 활용하여 생성한 파이프라인과 Kubeflow UI 환경에서 생성한 파이프라인 각각을 확인할 수 있음
2. `second math_pipeline` 클릭
3. `Graph` 선택 후 컴포넌트 및 컴포넌트 간 연결 확인
    - 각 컴포넌트들과 컴포넌트 간의 연결을 확인할 수 있음
4. `YAML` 선택 후 Argo Workflows Yaml 형식의 파이프라인 정의 확인
    - Argo Workflows YAML 형식으로 Kubeflow 파이프라인의 정의를 확인 할 수 있음
        - **Note**: 해당 파일은 카카오클라우드의 Object Storage에 생성되어 있는 Bucket > pipeline 폴더에서도 확인 가능

### 3. Artifacts
1. `Artifacts` 탭 클릭
    - 각 Run에 의해서 얻을 수 있었던 결과물 Output 목록을 확인 가능
2. MNIST 실행에서 생성된 Dataset 또는 Model 클릭
3. `Overview` 선택 후 정보 확인
    - 저장 경로와 속성 정보를 확인 가능
4. `Lineage Explorer` 선택 후 정보 확인
    - 그래프 형태로 확인 가능

### 4. Executions

1. `Executions` 탭에서 실행 이름과 상태 확인
    - Run 내에서 각 작업의 실행 단위 확인 가능(Add, Multiply)

## 5. 실제 머신러닝 워크플로우를 위한 파이프라인 실습
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 버튼 클릭
2. 좌측 상단의 ` + ` 버튼 클릭
3. Other 중 `Terminal` 클릭
4. `mnist-pipeline.ipynb` 파일 다운로드
    - **Note**: 터미널에 아래 명령어를 입력하세요.
    #### **lab8-5-4**
    ```bash
    wget -O mnist-pipeline.ipynb https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-minimal/Kubeflow/src/ipynb/mnist-pipeline.ipynb
    ```
    - mnist-pipeline.ipynb 파일 생성 확인
5. 필요한 라이브러리 import
    - **Note**: 필요한 라이브러리를 import 하는 블록
    - `mnist-pipeline.ipynb` 파일 더블 클릭
    - 위에서부터 데이터 다운로드, 학습, 평가, 파이프라인 정의 셀까지 순서대로 실행
6. 마지막 실행 셀에서 2절과 같은 방식으로 로그인
7. `Experiments (KFP)` > `MNIST 심플` > `파이프라인_실행`에서 다운로드, 학습, 평가 노드의 상태와 Input / Output 확인
