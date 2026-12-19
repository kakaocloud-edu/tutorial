# Kubeflow 실습 순서

공유 클러스터에서는 강사가 [Lab 01](Lab01.md), [Lab 02](Lab02.md), [Lab 03](Lab03.md)을 미리 구성합니다. Kubeflow와 File Storage, Object Storage를 연결하고 참여자마다 별도 네임스페이스를 준비합니다. 이미 구성이 끝났다면 학생은 강사에게 받은 대시보드 주소와 본인 계정으로 로그인합니다.

| 구분 | 순서 | 준비 사항 |
| --- | --- | --- |
| 학생 실습 | [Lab 04](Lab04.md) → [Lab 05](Lab05.md) → [Lab 08](Lab08.md) | 본인 네임스페이스에서 CPU 노트북 1개를 만들고 계속 사용합니다. |
| 강사 데모 | [Lab 06](Lab06.md) → [Lab 07](Lab07.md) → [Lab 09](Lab09.md) | Lab 06은 Docker를 쓸 수 없으면 CPU 대안을 선택합니다. Lab 07은 별도의 PyTorch 노트북을 사용합니다. |

각 Lab의 다운로드 명령은 JupyterLab의 Terminal에서 실행하세요. 이전 실습 파일이 있다면 새 폴더에서 시작하세요. 같은 이름의 파일이 있으면 덮어쓰거나 파일명 뒤에 숫자가 붙을 수 있습니다. 수업 후에는 본인이 만든 실습 리소스만 정리하고 공유 클러스터와 Kubeflow는 유지합니다.
