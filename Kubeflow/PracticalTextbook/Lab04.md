# K8s의 내부 동작 확인

쿠버네티스 위에서 동작하는 Kubeflow의 리소스들이 어떤 것들이 있는지 확인해 보는 실습입니다.

## 1. 쿠버네티스에서 kubeflow와 관련된 namespace들을 확인해 보기 (Demo)

1. 강사가 클러스터 조회 권한이 있는 터미널에서 Kubeflow 네임스페이스 확인
   - **Note**: 터미널에서 명령어 입력
   #### **Lab4-1-1**
   ```bash
   kubectl get ns
   ```

## 2. CPU 기반 Notebook 생성 (약 3분 소요)
   - **Note** : Kubeflow 콘솔에서 진행하는 실습입니다.

1. 본인 네임스페이스 선택 > 좌측 메뉴바의 `Notebooks` 탭 클릭
2. `cpu-notebook`이 있으면 필요할 때 `START`를 누른 뒤 3번으로 이동합니다. 처음이면 `+ New Notebook`을 클릭합니다.
   - 노트북 설정 정보
      - Name
         - Name : `cpu-notebook`
         - Namespace : 본인에게 배정된 네임스페이스
      - Docker Image
         - Image : `kc-kubeflow-registry/jupyter-tensorflow-full:v1.10.0.py311.1a`
         - **Note**: 이미지 이름 정확하게 확인하기
      - CPU/RAM
         -  Requested CPUs : `2`
         - Requested memory in Gi : `8`
      - GPUs
         - Number of GPUs : `None`
      - Workspace Volume은 기본 10Gi를 확인합니다. Data Volumes와 Configurations는 기본값을 사용합니다.
      - Affinity를 선택할 수 있으면 교육용 CPU 풀 `pool-worker`를 지정합니다.
   - `LAUNCH` 클릭
3. Notebook이 실행되면 홈 디렉터리에 연결된 Workspace Volume의 PVC 이름을 기록합니다. 기본값은 `cpu-notebook-workspace`입니다.

## 3. 생성된 Notebook에 접속하여 namespace 내의 리소스들 확인
- 3-1의 노트북을 실행하거나 3-2의 학생용 명령을 같은 Notebook 터미널에서 순서대로 실행하세요. 데모 항목은 강사가 별도로 진행합니다.

### 3-1. 각 노트북에 .ipynb 파일 업로드
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 클릭
2. Other 중 `Terminal` 클릭
3. kubectl.ipynb 파일 다운로드
   #### **Lab4-3**
   ```bash
   wget https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-handson-cpu/Kubeflow/src/ipynb/kubectl.ipynb
   ```
   - kubectl.ipynb 파일 생성 확인 및 더블 클릭 후 내부 코드 실행

### 3-2-1. cpu-notebook과 관련된 k8s 리소스 확인하기
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 클릭
2. Other 중 `Terminal` 클릭
3. 특정 네임스페이스의 리소스 확인
   - 본인 네임스페이스의 Pod, Service, StatefulSet, PVC 조회
   - **Note**: 위에서 생성한 Notebook(`cpu-notebook`)에서 입력
   #### **lab4-3-1**
   ```bash
   NS=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace)
   echo "$NS"
   kubectl get pods,svc,sts,pvc -n "$NS"
   ```

   - `cpu-notebook`에 대한 Kubernetes StatefulSet 리소스를 YAML 형식으로 출력
   - **Note**: 위에서 생성한 Notebook(`cpu-notebook`)에서 입력
   #### **lab4-3-2**
   ```bash
   kubectl get sts cpu-notebook -n "$NS" -o yaml
   ```

### 3-2-2. Service Accounts 목록 조회
1. Kubernetes ServiceAccount 리소스 조회 
   - **Note**: 위에서 생성한 Notebook(`cpu-notebook`)에서 입력
   #### **lab4-3-3**
   ```bash
   kubectl get sa -n "$NS"
   ```
2. 매핑된 바인딩 확인 (데모)
   - 학생은 3-2-3으로 이동합니다. 일반 Notebook에서 2~3번 조회는 `Forbidden`이 발생할 수 있습니다.
   - 강사가 조회 권한이 있는 터미널에서 실습 네임스페이스의 RoleBinding 목록을 확인합니다.
   #### **lab4-3-4**
   ```bash
   NS="실습 네임스페이스 이름"  # 실제 이름으로 바꿔 입력
   kubectl get rolebinding -n "$NS"
   ```

3. 특정 RoleBinding의 상세 정보 출력 (데모)
   - 강사가 같은 터미널에서 `default-editor` RoleBinding의 세부 정보를 YAML 형식으로 조회합니다.
   #### **lab4-3-5**
   ```bash
   kubectl get rolebinding default-editor -n "$NS" -o yaml
   ```

### 3-2-3. PVC 리소스 조회
1. 현재 Namespace에서 모든 PersistentVolumeClaim(PVC) 리소스 조회
   - **Note**: 위에서 생성한 Notebook(`cpu-notebook`)에서 입력
   #### **lab4-3-6**
   ```bash
   kubectl get pvc -n "$NS"
   ```
   - 홈 PVC의 상태가 `Bound`인지 확인합니다. Lab 05에서 이 PVC를 선택하세요. 이름이 기본값과 다르면 실제 연결된 이름을 사용합니다.
