# Kubeflow 모델 서빙 API 생성
카카오클라우드의 Kubeflow 환경에서 KServe를 이용하여 모델 서빙 API를 구축하고 API를 테스트해보는 실습입니다. 

## 1. 사전 작업

### 1. 로드밸런서 IP 와 준비된 도메인 주소 연결 (선택, 내부 API 실습은 2번으로 이동)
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
1. 내부 API 호출에는 도메인이 필요하지 않습니다. 본인 네임스페이스에서 전용 PVC 10Gi와 학습·서빙 자원을 확보합니다.
2. 기존에 사용하던 CPU 이미지 기반의 노트북(cpu-notebook) 사용

## 2. 노트북에서 모델 학습 및 서빙 API 생성 파이프라인 만들기
1. Notebooks 탭 > `cpu-notebook`의 `CONNECT` 버튼 클릭
2. Other 중 Terminal 클릭
3. `fmnist-kserve_v4_cpu.ipynb` 파일 다운로드
    - 아래 명령어 입력
    #### **lab9-2-3**
    ```bash
    wget -O fmnist-kserve_v4_cpu.ipynb https://raw.githubusercontent.com/kakaocloud-edu/tutorial/kubeflow-minimal/Kubeflow/src/ipynb/fmnist-kserve_v4_cpu.ipynb
    ```
    - `fmnist-kserve_v4_cpu.ipynb` 파일 생성 확인
4. `fmnist-kserve_v4_cpu.ipynb`를 열고 1절에서 네임스페이스와 PVC 확인
5. 노트북 2절에서 `EXECUTION = "kfp"`를 유지합니다. 자동 선택이 안 되면 `STORAGE_CLASS_OVERRIDE`에 File Storage 클래스 이름을 입력합니다.
6. 3절에서 이미지를 확인하고 4~5절에서 학습, MAR 패키징, KServe 배포 컴포넌트를 정의합니다.
7. 6-1~6-4에서 파이프라인을 연결하고 컴파일한 뒤 접속 정보를 확인합니다. 6-5에서 PVC를 만들고 6-6에서 한 번만 제출합니다. 상태는 6-7에서 조회합니다. 기본 KFP 모드에서는 6-8을 건너뜁니다.

## 3. 모델 서빙 API 테스트
1. 7-1에서 사진을 선택하고 7-2~7-5에서 PNG 변환, 내부 API 호출, HTTP 200, 예측과 확률 그래프를 확인합니다. 다른 사진은 7절만 다시 실행하세요.

## 4. K8s 측면 분석
1. 노트북 8절의 조회 셀에서 InferenceService와 서빙 Pod, 전용 PVC 상태를 확인합니다.

## 5. 자원 정리
1. Run 종료 후 같은 커널에서 8절 마지막 셀만 `CLEAN_UP = True`로 실행합니다. PVC가 Terminating 상태로 남으면 [해당 실행의 정리 절차](https://github.com/kakaocloud-edu/tutorial/blob/dd8927b33bd7793a7b9f7bba038a3073d4c211a3/Kubeflow/PracticalTextbook/Lab09.md#5-자원-정리)를 확인합니다.
