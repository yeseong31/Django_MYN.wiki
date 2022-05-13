# CI / CD

### CI (Continuous Integration) 
- 코드 버전을 관리하는 VCS 시스템에 Push 되면 자동으로 테스트와 빌드가 수행되어 **안정적인 배포 파일을 만드는 과정**을 말한다.
- CI에 대해서는 다음의 [4가지 규칙](https://www.martinfowler.com/articles/originalContinuousIntegration.html)이 있다.
  1. 모든 소스 코드가 살아 있고, 누구든 현재의 소스에 접근할 수 있는 단일 지점을 유지할 것
  2. 빌드 프로세스를 자동화해서 누구든 소스로부터 시스템을 빌드하는 단일 명령어를 사용할 수 있게 할 것
  3. 테스팅을 자동화해서 단일 명령어로 언제든 시스템에 대한 건전한 테스트 수트를 실행할 수 있게 할 것
  4. 누구나 현재 실행 파일을 얻으면 지금까지 가장 완전한 실행 파일을 얻었다는 확신을 하게 할 것

- 여기서 중요한 것은 테스팅 자동화인데, 지속적으로 통합하기 위해서는 이 프로젝트가 완전한 상태임을 보장하는 테스트 코드가 필요하다.

### CD (Continuous Deployment)
- CI 빌드 결과를 자동으로 운영 서버에 무중단 배포하는 과정

---

## 1) Travis CI 연동
- **Travis CI**는 GitHub에서 제공하는 무료 CI 서비스이다.

### [Travis CI 웹 서비스 설정]
1. [Travis CI 홈페이지](travis-ci.com)로 이동하여 'Settings'를 클릭한다.
2. GitHub Repository의 이름을 찾고, 상태바를 활성화 한 뒤 Reposotiry 진입

    <img width="636" alt="image" src="https://user-images.githubusercontent.com/66625672/168221650-b5e2a456-1bd5-412f-b00d-cc062b1582bc.png">

---

## 2) 프로젝트  설정
- Travis CI에 대한 상세한 설정은 프로젝트에 존재하는 **.travis.yml 파일**에서 진행한다.
- 여기서 YAML 형식은 JSON에서 중괄호를 제거한 형식이다.

### [.travis.yml 파일 설정]
1. 프로젝트의 build.gradle과 같은 위치(최상위 디렉터리)에 .travis.yml 파일을 생성한다.
  
    ```java
    
    ```