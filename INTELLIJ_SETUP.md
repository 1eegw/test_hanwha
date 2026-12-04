# IntelliJ IDEA 환경 설정

이 저장소는 Gradle Wrapper 기반의 Java 17 프로젝트입니다. IntelliJ IDEA에서 저장소 루트를 Gradle 프로젝트로 열어 사용합니다.

## 사전 준비

- IntelliJ IDEA
- JDK 17
- 저장소에 포함된 Gradle Wrapper가 Gradle 8.10.2를 사용합니다. 별도의 Gradle 설치는 필요하지 않습니다.

현재 개발 환경에서 `java`와 `gradle` 명령이 감지되지 않았습니다. IntelliJ에서 JDK 17을 설치하거나, 이미 설치된 JDK 17 경로를 지정한 뒤 프로젝트를 동기화하세요.

## IntelliJ에서 열기

1. IntelliJ IDEA에서 **File → Open**을 선택하고 저장소 루트를 엽니다.
2. `settings.gradle`을 Gradle 프로젝트로 가져옵니다.
3. JDK가 없다면 **File → Project Structure → SDKs → Add SDK → Download JDK**에서 버전 17을 설치합니다.
4. **Project SDK**와 Gradle 설정의 **Gradle JVM**을 JDK 17로 지정합니다.
5. Gradle 동기화가 완료되면 `src/main/java`와 `src/test/java`에 소스 및 테스트를 추가합니다.

IntelliJ 버전에 따라 메뉴 이름은 다를 수 있습니다. Gradle 설정에서 **Use Gradle from: Wrapper**를 선택하세요. Gradle JVM은 **Settings → Build, Execution, Deployment → Build Tools → Gradle**에서 설정할 수 있습니다.

## 빌드 확인

Windows:

```powershell
.\gradlew.bat clean build
```

macOS/Linux:

```sh
sh ./gradlew clean build
```

Gradle Wrapper가 Gradle 8.10.2 배포본을 받아 사용하며, Java toolchain은 JDK 17을 요구합니다. 이 설정은 `tekton/tasks/gradle-build.yaml`의 빌드 환경과 맞춰져 있습니다.
