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
3. `fmnist-kserve.ipynb` 파일 다운로드
    - 아래 명령어 입력
    #### **lab2-3-2**
    ```bash
    wget -O fmnist-kserve.ipynb https://raw.githubusercontent.com/kakaocloud-edu/tutorial/dd8927b33bd7793a7b9f7bba038a3073d4c211a3/Kubeflow/src/ipynb/fmnist-kserve_v4_cpu.ipynb
    ```
    - `fmnist-kserve.ipynb` 파일 생성 확인
4. `fmnist-kserve.ipynb`를 열고 1절에서 네임스페이스와 PVC 확인
5. 노트북 2절에서 `EXECUTION = "kfp"`를 유지합니다. 자동 선택이 안 되면 `STORAGE_CLASS_OVERRIDE`에 File Storage 클래스 이름을 입력합니다.
6. 3절에서 이미지를 확인하고 4~5절에서 학습, MAR 패키징, KServe 배포 컴포넌트와 파이프라인을 정의합니다.
7. 6절의 셀을 순서대로 실행해 컴파일, 전용 PVC 생성, 파이프라인 제출과 Ready 상태를 확인합니다. 로그인 안내가 나오면 Lab 08과 같이 입력합니다.

## 3. 모델 서빙 API 테스트
1. 노트북 7절에서 이미지 한 장으로 내부 API를 호출하고 HTTP 200과 클래스별 확률을 확인합니다.

## 4. K8s 측면 분석
1. 노트북 8절의 조회 셀에서 InferenceService와 서빙 Pod, 전용 PVC 상태를 확인합니다.

## 5. 자원 정리
1. Run 종료 후 같은 커널에서 8절 마지막 셀만 `CLEAN_UP = True`로 실행합니다. PVC가 Terminating 상태로 남으면 [해당 실행의 정리 절차](https://github.com/kakaocloud-edu/tutorial/blob/dd8927b33bd7793a7b9f7bba038a3073d4c211a3/Kubeflow/PracticalTextbook/Lab09.md#5-자원-정리)를 확인합니다.
