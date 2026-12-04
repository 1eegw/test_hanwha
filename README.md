# Argo CD 사용 설명서

이 문서는 Kubernetes 애플리케이션을 Argo CD로 등록하고, 배포 상태를 확인하며, 동기화와 장애 대응을 수행하는 기본 절차를 설명합니다. 클러스터 주소, 저장소 URL, 네임스페이스 등 `<...>`로 표시된 값은 환경에 맞게 바꿔 사용하세요.

## 1. Argo CD 개요

Argo CD는 Git 저장소에 선언된 Kubernetes 리소스와 실제 클러스터 상태를 비교하고 동기화하는 GitOps 도구입니다.

- **Desired state**: Git 저장소에 커밋된 Helm 차트, Kustomize 설정 또는 Kubernetes 매니페스트
- **Live state**: 대상 Kubernetes 클러스터에 현재 적용된 리소스
- **Sync**: Git의 desired state를 클러스터에 적용하는 작업
- **Health**: 애플리케이션과 주요 리소스의 현재 상태
- **Drift**: Git에 선언된 상태와 클러스터 상태 사이의 차이

변경은 가능하면 Git에 커밋하고 리뷰한 뒤 반영하세요. 클러스터에서 직접 수정한 내용은 자동 동기화 또는 다음 동기화 때 덮어써질 수 있습니다.

## 2. 준비 사항

다음 항목이 준비되어 있어야 합니다.

1. 접근 가능한 Argo CD 웹 UI 주소 또는 API 서버 주소
2. Argo CD에 로그인할 수 있는 계정과 권한
3. 애플리케이션 매니페스트가 있는 Git 저장소와 경로
4. 배포 대상 클러스터와 네임스페이스
5. 터미널에서 사용할 경우 설치된 `argocd` CLI

CLI 버전은 운영 중인 Argo CD 서버 버전과 호환되는 버전을 사용하세요. 로그인할 때는 조직에서 제공하는 SSO 등 승인된 인증 방식을 우선 사용하고, 계정이나 토큰을 명령 기록, 문서, Git 저장소에 저장하지 마세요.

## 3. 로그인 및 연결 확인

### 웹 UI

브라우저에서 관리자가 제공한 Argo CD 주소로 접속한 뒤 승인된 인증 방식으로 로그인합니다. 애플리케이션 목록에서 상태와 동기화 여부를 확인할 수 있습니다.

### CLI

```sh
argocd login <ARGOCD_SERVER>
argocd app list
```

`<ARGOCD_SERVER>`에는 프로토콜을 제외한 호스트명과 필요한 포트를 입력합니다(예: `argocd.example.com`). 로그인 옵션은 조직의 SSO 및 보안 정책에 따라 다를 수 있습니다.

## 4. 애플리케이션 상태 확인

```sh
argocd app get <APP_NAME>
argocd app diff <APP_NAME>
argocd app history <APP_NAME>
```

- `app get`: 동기화 상태, Health, 리소스 및 최근 작업을 확인합니다.
- `app diff`: Git에 선언된 상태와 클러스터 상태의 차이를 확인합니다. 적용 전에 변경 내용을 검토하세요.
- `app history`: 이전 배포 이력을 확인합니다.

웹 UI에서는 애플리케이션을 선택해 리소스 트리, 이벤트, 동기화 상태를 확인할 수 있습니다.

## 5. 애플리케이션 등록

### CLI로 등록

아래 예시는 Git 저장소의 `<MANIFEST_PATH>` 경로에 있는 매니페스트를 `<DESTINATION_SERVER>` 클러스터의 `<NAMESPACE>` 네임스페이스에 배포합니다.

```sh
argocd app create <APP_NAME> `
  --repo <GIT_REPOSITORY_URL> `
  --path <MANIFEST_PATH> `
  --dest-server <DESTINATION_SERVER> `
  --dest-namespace <NAMESPACE>
```

PowerShell이 아닌 셸에서는 줄 연결 기호를 해당 셸 문법에 맞게 바꾸거나 명령을 한 줄로 입력하세요. Argo CD에 아직 등록되지 않은 저장소나 클러스터는 관리자에게 연결을 요청해야 할 수 있습니다.

### 선언형 Application 매니페스트

Application 자체를 Git으로 관리하려면 다음 예시를 환경에 맞게 수정하세요.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <APP_NAME>
  namespace: argocd
spec:
  project: default
  source:
    repoURL: <GIT_REPOSITORY_URL>
    targetRevision: <BRANCH_TAG_OR_COMMIT>
    path: <MANIFEST_PATH>
  destination:
    server: <DESTINATION_SERVER>
    namespace: <NAMESPACE>
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

이 매니페스트는 예시이며, 운영 환경에서는 승인된 AppProject를 지정하고 저장소·대상 클러스터·네임스페이스 범위를 최소 권한으로 제한하세요. 자동 동기화나 자동 prune은 리소스 삭제 및 변경이 자동 실행될 수 있으므로 운영 정책에 따라 별도로 검토한 뒤 설정하세요.

## 6. 동기화 및 배포

수동 동기화를 실행하기 전에 차이를 확인합니다.

```sh
argocd app diff <APP_NAME>
argocd app sync <APP_NAME>
argocd app wait <APP_NAME> --sync --health
argocd app get <APP_NAME>
```

동기화가 완료되더라도 Health가 정상인지 확인하세요. 애플리케이션 설정에 따라 동기화가 리소스를 생성·수정·삭제할 수 있으므로, 특히 prune이 활성화된 경우 변경 사항을 먼저 검토해야 합니다.

## 7. 동기화 옵션과 주의 사항

- **자동 동기화**: Git 변경을 감지해 자동 적용합니다. 적용 전 검토 절차와 배포 정책에 맞는지 확인하세요.
- **자동 prune**: Git에서 제거된 리소스를 클러스터에서도 삭제합니다. 데이터가 있는 리소스에 영향을 줄 수 있으므로 신중히 활성화하세요.
- **self-heal**: 클러스터에서 수동으로 변경된 리소스를 Git 선언 상태로 되돌립니다.
- **네임스페이스 생성**: `CreateNamespace=true`는 대상 네임스페이스가 없을 때 생성하도록 합니다. 계정 권한 및 플랫폼 정책을 확인하세요.

기능 이름만 보고 운영 설정을 변경하지 말고, 해당 애플리케이션의 정책과 영향 범위를 확인하세요.

## 8. 장애 확인 및 대응

### 동기화 실패 또는 OutOfSync

```sh
argocd app get <APP_NAME>
argocd app diff <APP_NAME>
```

웹 UI의 애플리케이션 이벤트와 리소스 오류도 확인합니다. 흔한 원인은 잘못된 저장소 경로, 매니페스트 오류, 권한 부족, 대상 클러스터 연결 문제 또는 리소스 검증 오류입니다. 원인을 수정한 뒤 다시 동기화하세요.

### Health가 Degraded 또는 Progressing에서 멈춤

문제가 발생한 리소스의 이벤트와 워크로드 상태를 확인합니다.

```sh
kubectl -n <NAMESPACE> get pods
kubectl -n <NAMESPACE> get events --sort-by=.metadata.creationTimestamp
kubectl -n <NAMESPACE> describe <RESOURCE_TYPE> <RESOURCE_NAME>
```

로그나 이벤트에 민감한 값이 포함될 수 있으므로 공유 전에 비밀정보를 제거하세요. 클러스터 권한이 없거나 상태를 판단하기 어려우면 플랫폼 운영자에게 애플리케이션 이름, 오류 메시지, 발생 시각을 전달합니다.

### 이전 배포로 되돌리기

먼저 배포 이력을 검토합니다.

```sh
argocd app history <APP_NAME>
argocd app rollback <APP_NAME> <HISTORY_ID>
```

`<HISTORY_ID>`는 이력에서 확인한 배포 ID입니다. 롤백은 자동 동기화가 활성화된 애플리케이션에서 제한될 수 있으므로, 실행 전에 sync 정책과 운영 절차를 확인하세요. 롤백이 Git 선언 상태와 불일치하면 이후 동기화로 다시 덮어써질 수 있습니다. 지속적인 복구가 필요하면 Git에서 원하는 버전으로 되돌리고 리뷰·배포 절차를 따르세요.

## 9. 운영 보안 수칙

- 저장소 접근 토큰, 비밀번호, kubeconfig 및 기타 비밀정보를 Git이나 문서에 커밋하지 마세요.
- 사용자에게 필요한 최소 권한만 부여하고, 운영 권한은 승인된 절차로 사용하세요.
- 운영 배포 전 `diff`와 변경 리뷰를 수행하고, prune 및 자동 동기화의 영향을 확인하세요.
- Argo CD 서버를 인터넷에 공개하거나 TLS 검증을 우회하지 말고, 조직의 네트워크·인증 정책을 따르세요.
- 문제가 발생하면 리소스를 임의로 삭제하기보다 동기화 정책과 변경 이력을 먼저 확인하세요.

## 10. 자주 사용하는 명령

| 작업 | 명령 |
|---|---|
| 애플리케이션 목록 | `argocd app list` |
| 애플리케이션 상세 | `argocd app get <APP_NAME>` |
| 변경 사항 비교 | `argocd app diff <APP_NAME>` |
| 수동 동기화 | `argocd app sync <APP_NAME>` |
| 동기화 및 Health 대기 | `argocd app wait <APP_NAME> --sync --health` |
| 배포 이력 확인 | `argocd app history <APP_NAME>` |
| 네임스페이스의 Pod 확인 | `kubectl -n <NAMESPACE> get pods` |
