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
2. 강사 네임스페이스에 전용 PVC 10Gi와 학습·서빙 자원을 할당할 수 있는지 확인합니다.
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

1. Run 종료 후 예측 결과를 저장합니다. 임시 모델 PVC에서 보존할 파일이 있다면 복사합니다. 같은 커널에서 **8절 마지막 셀**의 `CLEAN_UP`을 `True`로 바꿔 실행합니다. 2절은 다시 실행하지 않습니다.
2. 이번 실행의 InferenceService, ServingRuntime, 전용 PVC가 삭제되고 `Lab 09 정리 완료`가 표시되는지 확인합니다.
3. PVC가 `Terminating` 상태로 남으면 해당 Run이 종료됐는지, 관련 Pod가 아직 그 PVC를 사용 중인지 확인합니다.

서빙 Pod가 종료되는 데 수 분이 걸릴 수 있습니다. `Lab 09 정리 완료` 확인 후 설정을 `False`로 되돌려 저장합니다.

<details>
<summary>강사 전용 · 서비스와 런타임 삭제 후 전용 PVC만 Terminating에 남은 경우</summary>

검증 중 성공한 KFP Pod 세 개가 전용 PVC를 계속 참조했습니다. 아래는 동일한 상황에서만 사용하는 강사용 절차입니다. 노트북 셀이 기다리는 동안 **같은 cpu-notebook의 새 Terminal**을 열고 실습 폴더로 돌아갑니다. 이 예시는 확인한 정리 과정을 수업용으로 일반화한 코드입니다. 실제 검증 때는 해당 실행의 이름과 UID를 직접 대조했습니다. 아래 코드는 모의 테스트를 거쳤습니다.

- Runs에서 해당 실행이 Succeeded인지 먼저 확인합니다. 실행 중이면 기다립니다. 서비스와 런타임 삭제 확인 문구가 모두 출력돼야 합니다.
- 6절에서 기록한 두 값만 입력합니다. `fmnist-…-pvc`는 이번 데모 전용입니다. 홈 PVC와 공용 볼륨은 대상이 아닙니다.
- 코드는 이 실행의 성공한 Pod와 로그 백업을 확인합니다. 마지막에 실행 ID를 다시 입력해야 해당 Pod를 정리합니다. 조건이 다르면 멈춥니다. 보호 설정 변경이나 전체 Pod 삭제는 하지 않습니다.

```bash
read -r -p "이번 실습 PVC 이름: " LAB_PVC
read -r -p "이번 KFP Run ID: " LAB_RUN
export LAB_PVC LAB_RUN
python - <<'PY'
import os, re, uuid
from pathlib import Path
from kubernetes import client, config

def check(ok, message):
    if not ok:
        raise SystemExit(message)

config.load_incluster_config()
api = client.CoreV1Api()
ns = Path("/var/run/secrets/kubernetes.io/serviceaccount/namespace").read_text().strip()
name = os.environ["LAB_PVC"].strip()
run = str(uuid.UUID(os.environ["LAB_RUN"].strip()))
match = re.fullmatch(r"fmnist-([0-9a-f]{10})-pvc", name)
check(match, "Lab 09 전용 PVC 이름을 확인하세요.")
short_id = match[1]

def claim_uid():
    pvc = api.read_namespaced_persistent_volume_claim(name, ns)
    meta = pvc.metadata
    check(meta.deletion_timestamp, "PVC 삭제 대기 상태에서만 사용합니다.")
    check((meta.annotations or {}).get("lab.kubeflow.org/run") == short_id and
          (meta.labels or {}).get("app.kubernetes.io/instance") == name[:-4],
          "PVC 소유 정보를 확인할 수 없습니다.")
    return meta.uid

def pod_uids():
    found = {}
    for p in api.list_namespaced_pod(ns).items:
        if not any(v.persistent_volume_claim and v.persistent_volume_claim.claim_name == name
                   for v in p.spec.volumes or []):
            continue
        check(p.status.phase == "Succeeded" and
              (p.metadata.labels or {}).get("pipeline/runid") == run,
              "종료되지 않았거나 다른 실행의 Pod가 있습니다. 정리를 중단합니다.")
        found[p.metadata.name] = p.metadata.uid
    check(found, "참조 Pod가 없습니다. Volumes에서 PVC 상태를 다시 확인하세요.")
    return found

target = claim_uid()
pods = pod_uids()
folder = Path("lab09-logs-" + short_id)
folder.mkdir(exist_ok=True)
for pod in pods:
    content = api.read_namespaced_pod_log(pod, ns, container="main")
    check(content, "로그가 비어 있습니다.")
    path = folder / (pod + ".log")
    if not path.exists():
        with path.open("x", encoding="utf-8") as out:
            out.write(content)
    check(path.read_text(encoding="utf-8") == content, "백업을 확인하세요.")
    print("백업 확인", pod, path)
print(ns, name, run)
with open("/dev/tty", "r", encoding="utf-8") as tty:
    print("위 Pod만 정리합니다. 동의하면 Runs에서 확인한 전체 Run ID를 다시 입력하세요.", flush=True)
    check(tty.readline().strip() == run, "취소했습니다.")
check(claim_uid() == target and pod_uids() == pods, "리소스가 변경됐습니다.")
for pod, uid in pods.items():
    api.delete_namespaced_pod(pod, ns, body=client.V1DeleteOptions(
        preconditions=client.V1Preconditions(uid=uid)))
    print("완료 Pod 정리 요청", pod)
PY
```

기다리던 정리 셀이 완료되는지 확인합니다. 이미 시간 초과가 발생했다면 같은 커널에서 8절의 마지막 셀만 다시 실행합니다. 정리가 끝나면 임시 서비스의 API 호출은 종료됩니다.

</details>
