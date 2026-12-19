# Kubeflow 모델 서빙 API 생성

**강사 데모** · CPU에서 Fashion-MNIST 모델을 학습하고 KServe로 배포한 뒤, 같은 네임스페이스의 노트북에서 예측 API를 호출합니다.

## 1. 사전 작업

### 1. 로드밸런서 IP와 도메인 주소 연결 (선택)

기본 API 테스트는 클러스터 내부 주소를 사용하므로 외부 DNS 설정 없이 2번으로 넘어갑니다. 도메인으로 Kubeflow에 접속할 때만 강사가 아래 작업을 진행합니다.

1. 카카오 클라우드 콘솔 > Beyond Networking Service > DNS > DNS Zone
2. DNS Zone 탭 > `DNS Zone 만들기` 버튼 클릭
3.  DNS Zone 생성
    - DNS Zone 설정 정보
        - DNS Zone 이름: kakaocloud-edu.com 입력
        - DNS Zone 설명(선택) : 빈칸
    - `만들기` 버튼 클릭
4. 생성된 `DNS(kakaocloud-edu.com)` 클릭
5. `레코드 추가` 버튼 클릭
6. 레코드 추가 설정 값 입력
    - 레코드 타입: `A`
    - 레코드 이름: 빈칸
    - TTL(초): `300`
    - 값: `LB의 퍼블릭 IP 입력`
    - `추가` 버튼 클릭
7. 웹 브라우저를 통한 접속 확인
    - 주소 창에 `kakaocloud-edu.com` 입력
    - 접속 확인

### 2. Serving 환경 준비

1. 강사가 준비한 Kubeflow에 접속해 본인 네임스페이스를 선택합니다.
2. Lab 3-1 네임스페이스 쿼터 설정 시 원활한 실습이 어려울 수 있으므로, ‘쿼터 미 설정’ 된 사용자로 실습 진행
3. 기존에 사용하던 CPU 이미지 기반의 노트북(cpu-notebook) 사용

## 2. 노트북에서 모델 학습 및 서빙 API 생성 파이프라인 만들기

1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 버튼 클릭
2. Other 중 Terminal 클릭
3. `fmnist-kserve.ipynb` 파일 다운로드
    - 아래 명령어 입력

    ```bash
    wget -O fmnist-kserve.ipynb "https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-handson-cpu/Kubeflow/src/ipynb/fmnist-kserve_v4_cpu.ipynb"
    ```

4. `fmnist-kserve.ipynb`를 열고 **1절**을 실행해 네임스페이스와 PVC를 확인합니다.
5. **2절**에서 `EXECUTION = "kfp"`를 유지하고 실행합니다. File Storage 클래스가 자동 선택되지 않으면 `STORAGE_CLASS_OVERRIDE`에 본인 네임스페이스의 NFS 클래스 이름을 입력합니다.
6. **3절**에서 Fashion-MNIST 이미지와 라벨을 확인하고 **4~5절**을 실행해 다운로드, CPU 학습, MAR 패키징, KServe 배포 컴포넌트를 정의합니다.
7. **6절 첫 번째 셀**에서 파이프라인을 컴파일합니다.
8. **6절 두 번째 셀**에서 전용 PVC(10Gi)를 만들고 파이프라인을 제출합니다.
    - `KUBEFLOW_HOST`와 `KUBEFLOW_USERNAME`이 설정되어 있지 않으면 안내에 따라 Kubeflow 주소(`https://호스트`)와 이메일을 입력합니다.
    - 강사가 확인한 실습용 자체 서명 인증서를 사용할 때만 `SELF`를 입력합니다. 비밀번호는 마스킹된 입력창에만 입력합니다.
9. **6절 세 번째 셀**을 실행합니다. `Run details`에서 네 단계가 모두 성공하고 노트북에 `InferenceService Ready 상태 도달`이 표시되는지 확인합니다. 네 번째 셀은 Pod 모드 전용이므로 건너뜁니다.

## 3. 모델 서빙 API 테스트

1. **7절**을 실행해 3절에서 선택한 이미지 한 장을 TorchServe 예측 API로 보냅니다.
2. 응답이 `HTTP 200`이고 10개 클래스의 확률 합계가 1에 가까운지 확인하고 실제 라벨과 예측 결과를 비교합니다.

## 4. K8s 측면 분석

1. **8절 첫 번째 셀**을 실행해 이번 실행의 InferenceService YAML을 확인합니다.
2. 서빙 Pod가 `Running`이고 전용 PVC가 `Bound`인지 확인합니다.

## 5. 자원 정리

1. Run이 종료되면 같은 커널에서 **8절 마지막 셀**의 `CLEAN_UP`을 `True`로 바꾸고 실행합니다. 정리 전에는 실행 이름이 바뀌는 2절을 다시 실행하지 마세요.
2. 이번 실행의 InferenceService, ServingRuntime, 전용 PVC가 삭제되고 `Lab 09 정리 완료`가 표시되는지 확인합니다.
3. PVC가 `Terminating` 상태로 남으면 해당 Run이 종료됐는지, 관련 Pod가 아직 그 PVC를 사용 중인지 확인합니다.
