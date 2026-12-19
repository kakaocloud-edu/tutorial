# Kubeflow 실습 순서

**공유 수업은 Kubeflow가 생성된 상태에서 시작합니다.** 강사는 [Lab 03](Lab03.md)에서 사용자 상태, 개인 네임스페이스와 File Storage 경로를 확인합니다. [Lab 01](Lab01.md)과 [Lab 02](Lab02.md)는 인프라 준비용입니다. 학생은 받은 대시보드 주소와 본인 계정으로 로그인해 개인 네임스페이스를 선택하세요.

| 구분 | 순서 | 준비 사항 |
| --- | --- | --- |
| 학생 실습 | [Lab 04](Lab04.md) → [Lab 05](Lab05.md) → [Lab 08](Lab08.md) | 본인 네임스페이스에서 CPU 노트북 1개를 만들고 계속 사용합니다. |
| 강사 데모 | [Lab 06](Lab06.md) → [Lab 07](Lab07.md) → [Lab 09](Lab09.md) | Lab 06은 Docker를 쓸 수 없으면 CPU 대안을 선택합니다. Lab 07은 별도의 PyTorch 노트북을 사용합니다. |

각 Lab의 다운로드 명령은 JupyterLab의 Terminal에서 실행하세요. 이전 실습 파일이 있다면 새 폴더에서 시작하세요. 같은 이름의 파일이 있으면 덮어쓰거나 파일명 뒤에 숫자가 붙을 수 있습니다. 수업 후에는 본인이 만든 실습 리소스만 정리하고 공유 클러스터와 Kubeflow는 유지합니다.

### 노트북과 완료 기준

`kubeflow-handson-cpu` 브랜치에서 각 Lab의 `wget` 명령을 사용하세요. Lab 07과 09는 다운로드하면서 교재의 파일명으로 바뀝니다.

| Lab | 노트북 원본 | 확인할 결과 |
| --- | --- | --- |
| [04](Lab04.md) | [kubectl](../src/ipynb/kubectl.ipynb) | 본인 Pod가 Running, 홈 PVC가 Bound |
| [05](Lab05.md) | [speed_check](../src/ipynb/speed_check.ipynb) | 10 epoch 완료 후 TensorBoard에서 이번 학습 곡선 확인 |
| [06](Lab06.md) | [Katib CPU](../src/ipynb/lab06_katib_cpu.ipynb) | 실험 완료 후 최적 Trial과 정확도 확인 |
| [07](Lab07.md) | [PyTorchJob CPU](../src/ipynb/fashionmnist_pytorch_parallel_train_with_tj_cpu.ipynb) | Master 1개와 Worker 2개로 3 epoch 완료 |
| [08](Lab08.md) | [계산](../src/ipynb/simple_pipeline_v2.ipynb) → [MNIST](../src/ipynb/mnist-pipeline.ipynb) | 교재 입력값으로 SDK 결과 150, UI 결과 54 확인 후 MNIST 데이터셋과 모델 확인 |
| [09](Lab09.md) | [KServe CPU](../src/ipynb/fmnist-kserve_v4_cpu.ipynb) | 내부 API 응답 HTTP 200과 10개 클래스 확률 확인 |

### 같은 서버에서 다시 실습할 때

기존 서버는 `START` → `CONNECT`로 엽니다. 처음이면 Lab 04에서 서버를 만듭니다. 서버별로 JupyterLab의 `+` → `Terminal`에서 아래 명령을 한 번 실행합니다.

```bash
work="$HOME/handson-$(date +%Y%m%d-%H%M%S)"
mkdir "$work" && cd "$work" && pwd
```

왼쪽 파일 탐색기에서 방금 만든 폴더를 여세요. 같은 서버에서는 이 터미널을 계속 사용하고, 터미널을 새로 열면 출력했던 경로로 이동한 뒤 다운로드합니다. Lab 07의 `train-test`에는 별도 폴더를 만들고, Lab 08부터 `cpu-notebook`으로 돌아옵니다.

**종료 지점** · [Lab 10의 공유 실습 종료](Lab10.md)까지만 진행합니다. 사용자·그룹과 공유 인프라는 그대로 둡니다.
