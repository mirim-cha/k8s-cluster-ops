# ☸️ Kubernetes 클러스터 구축 & 장애 대응

> kubeadm으로 멀티노드 클러스터를 직접 구성하고, 다양한 **장애를 주입·진단·복구**하며 쿠버네티스의 동작 원리를 밑바닥부터 익힌 실습 기록.
> 단순 배포가 아니라 **"깨졌을 때 원인을 어느 계층에서 가를 것인가"**에 초점을 맞췄습니다.

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.29-326CE5?logo=kubernetes&logoColor=white)
![kubeadm](https://img.shields.io/badge/kubeadm-multi--node-326CE5)
![containerd](https://img.shields.io/badge/containerd-CRI-575757?logo=containerd&logoColor=white)
![Calico](https://img.shields.io/badge/Calico-CNI-F7652F)
![Ubuntu](https://img.shields.io/badge/Ubuntu-VM-E95420?logo=ubuntu&logoColor=white)

---

## 📋 개요

| | |
|---|---|
| **환경** | VMware 기반 VM · Ubuntu · kubeadm (Master 1 + Worker 1~2) |
| **런타임/CNI** | containerd · Calico |
| **다룬 오브젝트** | Deployment · ReplicaSet · Service(ClusterIP/NodePort) · Ingress · ConfigMap · Secret |
| **핵심 역량** | 클러스터 구축 · Rolling Update/Rollback · **장애 진단·복구** |

## 🏗️ 클러스터 구축

kubeadm으로 컨트롤 플레인과 워커 노드를 직접 구성했다.

- **사전 준비** — swap 비활성화, 커널 모듈(`overlay`·`br_netfilter`), sysctl(`ip_forward` 등)
- **런타임** — containerd 설치 후 `SystemdCgroup = true` (kubelet과 cgroup 드라이버 일치)
- **초기화/조인** — `kubeadm init`(Pod CIDR 지정) → Calico(CNI) 설치 → `kubeadm join`으로 워커 등록
- **검증** — `kubectl get nodes` Ready, `describe node`로 Conditions·Taints·Capacity 확인

> minikube(단노드)와 kubeadm(멀티노드)을 모두 구성해 "노드의 실체(컨테이너 vs VM)"와 control-plane taint 차이까지 비교했다.

## 📄 핵심 매니페스트

실습에서 작성한 쿠버네티스 매니페스트는 [`manifests/`](manifests/)에 있다.

| 파일 | 내용 |
|---|---|
| `nginx-deployment.yaml` | Deployment (replicas 3 · requests/limits) |
| `nginx-service.yaml` | NodePort Service |
| `ingress-path.yaml` | path 기반 라우팅 (/app1 · /app2) |
| `configmap-secret.yaml` | ConfigMap·Secret 환경변수 주입 (비밀값은 미커밋) |
| `oom-test.yaml` | OOMKilled 재현용 Pod (트러블슈팅 ③) |

## 🧩 트러블슈팅

> **진단 원칙** — 증상을 먼저 계층으로 가른다. `NotReady`는 kubelet/노드, `CrashLoopBackOff`는 컨테이너 실행 후 종료, `Pending`은 스케줄링(자원·taint·CNI), `ImagePullBackOff`는 이미지 단계.

<details>
<summary><b>① SystemdCgroup 불일치 → Pod 재시작 반복 (CrashLoopBackOff)</b></summary>

- **증상** — rollout은 성공했는데 Pod의 `RESTARTS`가 계속 증가하고 `CrashLoopBackOff`. 같은 Pod의 **IP까지 바뀜**(sandbox 재생성).
- **원인** — 워커의 containerd 설정이 `SystemdCgroup = false`(마스터는 `true`). kubelet은 cgroup을 systemd 방식으로 관리하는데 런타임이 cgroupfs 방식 → **드라이버 불일치로 노드 불안정**.
- **단서** — containerd 로그에 `TearDown network for sandbox` → `RemovePodSandbox`가 반복.
- **조치** — `SystemdCgroup = true`로 수정 후 containerd·kubelet 재시작 → 재시작 멈추고 Running 유지.
- **교훈** — kubelet과 컨테이너 런타임의 **cgroup 드라이버는 반드시 일치**해야 한다. "Pod가 왜 자꾸 죽지"를 앱이 아니라 **노드 런타임 설정**에서 찾은 사례.

</details>

<details>
<summary><b>② 재부팅 후 swap 재활성화 → 노드 NotReady</b></summary>

- **증상** — 워커 재부팅 후 노드가 `NotReady`, Conditions가 모두 `Unknown`.
- **원인** — `swapoff -a`는 **런타임 상태만** 바꾼다. `/etc/fstab`의 swap 줄을 주석 처리하지 않아 재부팅 때 swap이 다시 켜졌고, kubelet이 `running with swap on is not supported`로 시작 실패.
- **조치** — `swapoff -a` + `/etc/fstab` swap 줄 주석 처리 + kubelet 재시작 → Ready 복구.
- **교훈** — "런타임 적용"과 "영속화(디스크 설정)"는 별개다. 재부팅 후 재현되는 장애는 **부팅 시 읽는 파일**을 의심한다.

</details>

<details>
<summary><b>③ 메모리 limit 초과 → OOMKilled 재현</b></summary>

- **증상** — memory `limits: 100Mi`인 컨테이너에서 200M 할당 → `OOMKilled`, Exit Code **137**, `CrashLoopBackOff` 반복.
- **확인** — `kubectl describe pod`의 State/Last State에 `Reason: OOMKilled`. Exit 137 = 128 + 9(SIGKILL). 워커 `dmesg`에 `memory cgroup out of memory`.
- **원리** — 컨테이너가 limit을 넘으면 커널 OOM Killer가 **노드 전체가 아니라 컨테이너 cgroup 단위**로 프로세스를 강제 종료한다.
- **교훈** — 리소스 `requests/limits`와 cgroup·종료 코드를 연결해 이해.

</details>

**그 외 재현·복구 사례** — CNI 설치 전 `coredns` Pending(static Pod vs 일반 Pod·not-ready taint), 존재하지 않는 이미지로 `ImagePullBackOff`, Ingress Controller Pod Pending(자원 부족·control-plane taint), yaml 들여쓰기 오류와 `--dry-run` 검증, Rolling Update 중 오류 이미지 배포 → `rollout undo` 롤백.

## 🚀 다음 단계 — PaaS 플랫폼 설계 *(구축 예정 · 설계 단계)*

실습으로 익힌 클러스터 위에, 운영 가능한 PaaS 플랫폼을 **NHN Cloud 기반으로 설계**했다. *(아직 종합 구축 전 — 설계 산출물)*

- **GitOps 배포** — GitHub(manifests) → Argo CD sync → 클러스터 (Helm 차트)
- **모니터링** — Prometheus(scrape) · Grafana(시각화) · Alertmanager(Slack/Mail 알림) · node-exporter · kube-state-metrics
- **스토리지** — NFS 기반 CSI(동적 PVC 프로비저닝), Prometheus TSDB를 PVC에 영속화
- **네트워크/접근** — NHN Cloud LB(80/443 → NodePort) · Bastion(kubectl·Helm) · Security Group 계층 분리

![PaaS 플랫폼 설계 구성도](paas-design.png)

## 💡 배운 점

- 쿠버네티스는 "배포"보다 **"왜 안 뜨는지"를 계층으로 가르는 진단**이 핵심임을 체득
- 노드 안정성은 앱이 아니라 **kubelet·containerd·swap·cgroup 같은 노드 설정**에서 결정되는 경우가 많음
- 런타임 적용과 **영속화(재부팅 생존)**를 구분하는 습관
