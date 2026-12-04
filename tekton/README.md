# Tekton Java/Gradle CI

이 디렉터리는 Java 소스를 Git에서 가져와 Gradle 빌드와 테스트를 실행하는 Tekton CI 리소스입니다.

## 구성

```text
tekton/
  tasks/
    git-fetch.yaml       # 지정 revision을 git fetch 후 checkout
    gradle-build.yaml    # Gradle Wrapper로 clean build 실행
  dev/
    java-gradle-ci.yaml  # 개발용 Pipeline
  prd/
    java-gradle-ci.yaml  # 운영용 CI Pipeline
```

dev와 prd Pipeline은 Task를 공유하며, 각각 `java-gradle-ci-dev`와 `java-gradle-ci-prd` 이름으로 생성됩니다. 현재 둘 다 요청된 `hvc-nbs-app-dev` 네임스페이스에 생성됩니다. prd 리소스를 별도 운영 네임스페이스에 둘 경우 해당 Pipeline의 `metadata.namespace`와 실행 명령의 네임스페이스를 운영 환경에 맞게 변경하세요. 이 Pipeline은 CI만 수행하며 운영 배포는 포함하지 않습니다.

## Kubernetes 및 etcd

Tekton의 Task와 Pipeline은 Kubernetes Custom Resource입니다. `kubectl apply`로 Kubernetes API에 등록하면 클러스터의 etcd에 저장·관리됩니다. etcd에 직접 값을 쓰지 마세요. Pipeline이 실행되는 Task Pod, 로그, 소스 workspace는 별도 클러스터 저장소 및 런타임에 의해 관리되며, etcd에 빌드 파일이 저장되는 것은 아닙니다.

클러스터에는 호환되는 Tekton Pipelines가 설치되어 있어야 하고, `hvc-nbs-app-dev` 네임스페이스가 이미 존재해야 합니다.

## 리소스 등록

Task를 먼저 등록한 후 필요한 Pipeline을 등록합니다.

```sh
kubectl apply -f tekton/tasks/ -n hvc-nbs-app-dev
kubectl apply -f tekton/dev/ -n hvc-nbs-app-dev
kubectl apply -f tekton/prd/ -n hvc-nbs-app-dev
```

등록된 리소스를 확인합니다.

```sh
kubectl get tasks,pipelines -n hvc-nbs-app-dev
```

## Pipeline 실행 예시

`tkn` CLI, 대상 네임스페이스에 생성된 PVC, 그리고 Git 저장소 URL과 브랜치/태그/커밋을 준비한 뒤 실행합니다. PVC는 각 실행에 새로 만든 빈 workspace를 사용하세요.

```sh
tkn pipeline start java-gradle-ci-dev `
  -n hvc-nbs-app-dev `
  -p repo-url="<GIT_REPOSITORY_URL>" `
  -p revision="<GIT_REF>" `
  -w "name=source,claimName=<FRESH_PVC_NAME>" `
  --showlog
```

PowerShell이 아닌 셸에서는 줄 연결 기호를 해당 셸 문법에 맞게 바꾸거나 명령을 한 줄로 입력하세요. prd 빌드는 Pipeline 이름을 `java-gradle-ci-prd`로 바꾸어 실행합니다. 실제 저장소 URL과 Git revision은 환경의 브랜치 정책에 맞게 입력하세요.

## Task 동작

1. `java-git-fetch`는 `repo-url`과 `revision`을 받아 workspace의 `source/` 디렉터리에 `git fetch --depth=1`을 수행하고 지정 커밋을 checkout합니다. 처리한 commit SHA를 Pipeline 결과로 노출합니다.
2. `java-gradle-build`는 동일 workspace에서 커밋된 `./gradlew`를 이용해 `clean build`를 실행합니다. Gradle의 일반적인 build lifecycle에 따라 테스트도 수행됩니다.
3. Pipeline은 fetch가 성공한 다음에만 Gradle 빌드를 실행합니다. 빌드 산출물은 해당 실행의 workspace에 생성됩니다.

## 인증과 운영 시 주의 사항

- 공개 저장소를 사용하거나 Tekton 실행에 사용하는 ServiceAccount에 조직의 Git 인증 Secret을 안전하게 연결하세요. 인증 정보를 URL, Task 매니페스트, Pipeline 매개변수 또는 Git에 넣지 마세요.
- 각 PipelineRun에는 비어 있는 전용 PVC를 workspace로 바인딩하세요. 기존 `source/` 디렉터리가 있으면 fetch Task는 덮어쓰지 않고 실패합니다.
- Gradle Wrapper(`gradlew`, `gradle/wrapper/`)를 애플리케이션 저장소에 커밋해야 합니다. 현재 빌드 이미지는 Java 17 및 Gradle 8.10.2 기반입니다.
- prd Pipeline을 운영 브랜치에 연결하기 전에 revision과 실행 권한을 검토하세요. 현재 구성은 빌드·테스트만 수행하고 배포하지 않습니다.
