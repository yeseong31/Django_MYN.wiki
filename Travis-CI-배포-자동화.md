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
  
    ```yml
    language: java
    jdk:
      - openjdk11

    # 어느 branch에 push될 때 Travis CI를 실행할지 결정
    branches:
      only:
        - master

    # gradlew에 대항 실행 권한을 추가
    before_install:
      - chmod +x ./gradlew

    # Travis CI 서버의 Home
    # Gradle을 통해 의존성을 받으면 이를 해당 디렉터리에 cache하여 같은 의존성은 다음 배포 때부터 다시 받지 않도록 설정
    cache:
      directories:
        - '$HOME/.m2/repository'
        - '$HOME/.gradle'

    # master 브랜치에 Push되었을 때 수행하는 명령어
    # 여기에서는 프로젝트 내부에 둔 gradlew 파일을 통해 clean & build를 수행
    script: "./gradlew clean build"

    # CI 실행 완료 시 메일로 알람
    notifications:
      email:
        recipients:
          - yeseong31@naver.com
    ```
    
---

## 3) Travis CI와 AWS S3 연동
- **S3**란 AWS에서 제공하는 파일 서버로, 이미지 파일을 비롯한 정적 하일 및 배포 파일들을 관리할 수 있는 서버이다.

  ![image](https://user-images.githubusercontent.com/66625672/168425653-40f178c9-8cc5-46be-8b62-c3c1159655e0.png)
  
    - 실제 배포는 **AWS CodeDeploy 서비스**를 이용하는데 그 전에 **Jar 파일을 전달하기 위해** S3 연동이 필요하다.
    - CodeDeploy는 저장 기능이 없어 Travis CI의 빌드 결과물을 받아서 보관할 수 없기 때문에 S3가 필요하기도 하다.
    - 웬만하면 빌드와 배포는 분리하여 작업을 수행하는 것이 좋다.

### [AWS Key 발급]
- AWS 서비스에는 외부 서비스가 접근할 수 없기 때문에 **접근 가능한 권한을 가진 key**를 생성할 필요가 있다.
- AWS에는 인증 관련 기능 서비스인 **IAM**(Identity and Access Management)이 있다.

1. AWS IAM 서비스 홈페이지로 이동하여 '사용자' 탭의 '사용자 추가' 버튼을 클릭한다.
2. 생성할 사용자의 이름과 액세스 유형을 선택한다.

    ![image](https://user-images.githubusercontent.com/66625672/168425962-aa7b72d1-f770-40a1-9e7b-f00cb52e9ca4.png)
    
3. 권한 설정 방식은 '기존 정책 직접 연결'을 선택하여 다음의 항목을 추가한다.
    - AmazonS3FullAccess
    - AWSCodeDeployFullAccess

4. 태그는 선택사항이므로 필요하다면 값을 지정한다.
    - **Name**: springboot_travis_deploy_project_nft

5. 입력한 정보를 확인한 후 '사용자 만들기' 버튼을 클릭하여 과정을 완료한다.
6. 사용자를 만들면 **액세스 키**와 **비밀 액세스 키**가 생성되는 것을 확인할 수 있다.

### [Travis CI에 Key 등록]
1. [Travis CI](https://www.travis-ci.com/)의 설정 화면으로 이동한다.
2. 'Environment Variables' 항목에 다음의 변수를 등록한다.
    - **AWS_ACCESS_KEY**: IAM 액세스 키 ID
    - **AWS_SECRET_KEY**: IAM 비밀 액세스 키

### [S3 버킷 생성]
- S3가 Travis CI에 생성된 Build 파일을 저장하도록 구성하고, AWS CodeDeploy에서 배포 파일로 가져가도록 구성한다.

1. [AWS S3 서비스 홈페이지](http://s3.console.aws.amazon.com/s3/home)로 이동하여 '버밋 만들기' 버튼을 클릭한다.
2. 버킷 생성을 위한 과정을 진행한다.

    ![image](https://user-images.githubusercontent.com/66625672/168426573-080af704-3dbb-44ba-b4e1-a504f042e0ed.png)
    
    - 버킷명은 배포할 zip 파일이 모여 있는 장소임을 의미하도록 작성하는 것이 좋다.
    - '퍼블릭 액세스 설정'은 **모든 퍼블릭 액세스 차단**으로 설정해야 한다.
      - 실제 서비스에서 Jar 파일이 퍼블릭일 경우 코드나 설정값, 주요 키 값들이 모두 공개될 수 있기 때문

3. **.travis.yml 파일**의 내용을 수정한다.

    ```yml
    language: java
    jdk:
      - openjdk11

    # 어느 branch에 push될 때 Travis CI를 실행할지 결정
    branches:
      only:
        - master

    # gradlew에 대항 실행 권한을 추가
    before_install:
      - chmod +x ./gradlew

    # Travis CI 서버의 Home
    # Gradle을 통해 의존성을 받으면 이를 해당 디렉터리에 cache하여 같은 의존성은 다음 배포 때부터 다시 받지 않도록 설정
    cache:
      directories:
        - '$HOME/.m2/repository'
        - '$HOME/.gradle'

    # master 브랜치에 Push되었을 때 수행하는 명령어
    # 여기에서는 프로젝트 내부에 둔 gradlew 파일을 통해 clean & build를 수행
    script: "./gradlew clean build"

    # Travis CI에서 빌드하여 만든 Jar 파일을 S3에 올릴 수 있도록 하는 코드를 추가
    # CodeDeploy는 JAR 팡리을 인식하지 못하므로 zip 파일로 압축함 (본인의 프로젝트 이름:  myn)
    before_deploy:
      - zip -r myn *
      - mkdir -p deploy
      - mv myn.zip deploy/myn.zip

    # S3로 파일 업로드 혹은 CodeDeploy로 배포 등 외부 서비스와 연동될 행위들을 선언
    deploy:
      - provider: s3
        access_key_id: $AWS_ACCESS_KEY        # Travis repo settings에 설정된 값
        secret_access_key: $AWS_SECRET_KEY # Travis repo settings에 설정된 값
        bucket: myn-springboot-build              # S3 버킷
        region: ap-northeast-2
        skip_cleanup: true
        acl: private           # zip 파일 접근을 private으로
        local_dir: deploy   # before_deploy에서 생성한 디렉토리
        wait-until-deployed: true

    # CI 실행 완료 시 메일로 알람
    notifications:
      email:
        recipients:
          - yeseong31@naver.com
    ```
  
- `git push`를 진행하면 Travis CI에서 자동으로 빌드가 진행되는 것을 확인할 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/168427011-1cbf05dc-6675-4583-9619-b2e42a604d3b.png)
  
  ![image](https://user-images.githubusercontent.com/66625672/168427035-b1c92b06-71c2-4d68-8196-608c5d40f310.png)
  
---

## 4) Travis CI와 S3, CodeDeploy 연동
- CodeDeploy를 이용하기 전에 배포 대상인 EC2가 CodeDeploy를 연동 받을 수 있도록 IAM 역할을 하나 생성해야 한다.

  > **IAM 사용자와 역할의 차이**
  > 
  > **역할**은 AWS 서비스에만 할당할 수 있는 권한을 말한다. (EC2, CodeDeploy, SQS 등)
  > 
  > **사용자**는 AWS 서비스 외에 사용할 수 있는 권한을 말한다. (로컬 PC, IDC 서버 등)

### [EC2에 IAM 역할 추가하기]
1. AWS IAM 서비스 홈페이지로 이동하여 '역할' 탭의 '역할 만들기' 버튼을 클릭한다.
2. 신뢰할 수 있는 엔티티를 선택한다.
    
    ![image](https://user-images.githubusercontent.com/66625672/168427349-cbeae4af-b5c2-4285-ad41-9261d9fff98f.png)
    
3. 권한 정책으로는 다음의 항목을 선택한다.
    - AmazonEC2RoleforAWSCodeDeploy

4. 태그를 추가한 후 역할의 이름까지 등록하는 것으로 과정을 완료한다.

5. 해당 역할을 EC2 인스턴스의 역할로 등록한다.

    ![image](https://user-images.githubusercontent.com/66625672/168427597-f33d10cc-8cc1-4d8c-9d85-c1b0105c85c1.png)

6. 인스턴스를 재부팅한다.

### [CodeDeploy Agent 설치]
- **CodeDeploy**는 AWS의 배포 서비스로 오토 스케일링 그룹/블루 그린/롤링/EC2 단독 배포 등을 지원한다.
- PuTTY를 실행하여 다음의 명령을 순차적으로 입력한다.

  ```console
  wget https://aws-codedeploy-ap-northeast-2.s3.ap-northeast-2.amazonaws.com/latest/install
  chmod +x ./install
  sudo ./install auto
  ```
  
  - `/usr/bin/env: ruby: No such file or directory` 문구가 출력된다면 다음의 명령을 입력한다.
  
    ```console
    sudo yum install ruby
    ```
  
- 설치가 완료된다면 다음의 명령으로 Agent가 정상적으로 실행되는지 확인할 수 있다.

  ```console
  sudo service codedeploy-agent status
  ```
  
  ![image](https://user-images.githubusercontent.com/66625672/168428062-261febef-adc5-4aab-98f4-80ba7b9525a1.png)
  
### [CodeDeploy를 위한 권한 생성]
- IAM 역할 추가 과정을 통해 CodeDeploy 권한을 생성한다.
  
  - **역할 이름**: codedeploy-myn-role
  - **권한 정책**: AWSCodeDeployRole

### [CodeDeploy Application 생성]
- AWS CodeDeploy 서비스 홈페이지로 이동하여 '애플리케이션' 탭을 눌러 생성한다.

  ![image](https://user-images.githubusercontent.com/66625672/168429133-9a6f52a0-88a5-466e-9055-8c1e32464607.png)
  
- 애플리케이션과 함께 배포 그룹도 생성한다.

  ![image](https://user-images.githubusercontent.com/66625672/168429184-fafc30e8-ff18-4f1a-b380-07fe41eb70f6.png)
  
  - '로드 밸런서' 항목은 비활성화 하는 것으로 진행한다.


### [Travis CI, S3, CodeDeploy 연동]
- PuTTY를 실행하여 다음과 같이 디렉토리를 생성한다.

  ```console
  mkdir ~/app/step2 && mkdir ~/app/step2/zip
  ```

- AWS CodeDeploy 설정은 **appspec.yml 파일**을 생성하여 진행한다.

  ```yml
  version: 0.0
  os: linux
  files:
    - source:  /
      destination: /home/ec2-user/app/step2/zip/
      overwrite: yes
  ```
  
- **.travis.yml 파일**에 다음의 내용을 추가한다.

  ```yml
  deploy:
    - provider: s3
      access_key_id: $AWS_ACCESS_KEY           # Travis repo settings에 설정된 값
      secret_access_key: $AWS_SECRET_KEY    # Travis repo settings에 설정된 값
      bucket: myn-springboot-build                 # S3 버킷
      region: ap-northeast-2
      skip_cleanup: true
      acl: private                # zip 파일 접근을 private으로
      local_dir: deploy        # before_deploy에서 생성한 디렉토리
      wait-until-deployed: true
    - provider: codedeploy
      access_key_id: $AWS_ACCESS_KEY         # Travis repo settings에 설정된 값
      secret_access_key: $AWS_SECRET_KEY  # Travis repo settings에 설정된 값
      bucket: myn-springboot-build               # S3 버킷
      key: myn.zip                          # 빌드 파일을 압축해서 전달
      bundle_type: zip                    # 압축 확장자
      application: myn-application                           # 웹 콘솔에서 등록한 CodeDeploy 애플리케이션
      deployment_group: myn-application-group         # 웹 콘솔에서 등록한 CodeDeploy 배포 그룹
      region: ap-northeast-2
      wait-until-deployed: true
  ```

- 배포가 정상적으로 이루어진 것은 배포 그룹의 배포 내역을 통해 확인할 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/168429331-c93ed72c-1e9e-4a04-908f-7dae19451fc7.png)
  
- 또한 EC2 서버에서 방금 생성한 zip 디렉토리로도 확인할 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/168429402-5eeed0f7-231e-47ef-a835-0675fe7e72da.png)

---

## 5) 배포 자동화 구성
- Travis CI, S3, CodeDeploy 연동까지 구현되었으므로 실제로 **War 파일**을 배포하여 실행해 보도록 한다.

1. 프로젝트의 최상위 디렉토리에 'scripts' 디렉토리를 생성한 후 **deploy.sh** 파일을 다음과 같이 작성한다.

    ```console
    #!/bin/bash

    REPOSITORY=/home/ec2-user/app/step2
    PROJECT_NAME=NFT_backend

    echo "> Build 파일 복사"
    cp $REPOSITORY/zip/*.war $REPOSITORY/

    echo "> 현재 구동 중인 애플리케이션 pid 확인"
    CURRENT_PID=$(pgrep -fl $PROJECT_NAME | grep jar | awk '{pring $1}')

    echo "> 현재 구동 중인 애플리케이션 pid: $CURRENT_PID"

    if [ -z "$CURRENT_PID" ]; then
      echo "> 현재 구동 중인 애플리케이션이 없으므로 종료하지 않습니다."
    else
      echo "> kill -15 $CURRENT_PID"
      kill -15 $CURRENT_PID
      sleep 5
    fi

    echo "> 새 애플리케이션 배포"
    JAR_NAME=$(ls -tr $REPOSITORY/*.war | tail -n 1)

    echo "> JAR Name: $JAR_NAME"

    echo "> $JAR_NAME 에 실행 권한 추가"
    chmod +x $JAR_NAME

    echo "> $JAR_NAME 실행"
    nohup java -jar \
      -Dspring.config.location=/home/ec2-user/app/application.properties,/home/ec2-user/app/application-oauth.properties \
      $JAR_NAME > $REPOSITORY/nohup.out 2>&1 &
    ```

    - `CURRENT_PID`
      - 현재 수행 중인 Spring Boot Application의 process id
      - 실행 중인 Application을 종료시키기 위해 필요
    - `chmod +x $JAR_NAME`
      - nohup으로 실행할 수 있도록 권한을 추가
    - `$JAR_NAME > $REPOSITORY/nohup.out 2>&1 &`
      - nohup 실행 시 CodeDeploy는 무한 대기 상태에 빠지게 되므로 **nohup.out 파일**을 표준 입출력용을 별도로 사용함
      - 이렇게 하지 않으면 nohup.out 파일이 생기지 않고, CodeDeploy 로그에 표준 입출력이 됨
  
- **.travis.yml 파일**의 내용을 수정한다.

  ```yml
  # Travis CI에서 빌드하여 만든 Jar 파일을 S3에 올릴 수 있도록 하는 코드를 추가
  before_deploy:
  #  - zip -r myn *
  #  - mkdir -p deploy
  #  - mv myn.zip deploy/myn.zip
    - mkdir -p before-deploy           # zip에 포함시킬 파일들을 담을 디렉토리를 생성
    - cp scripts/*.sh before-deploy/   # before-deploy에는 zip 파일에 포함시킬 파일들을 저장함
    - cp appspec.yml before-deploy/
    - cp build/libs/*.war before-deploy/
    - cd before-deploy && zip -r before-deploy *  # before-deploy로 이동 후 전체 파일을 압축
    - cd ../ && mkdir -p deploy   # 상위 디렉토리로 이동 후 deploy 디렉토리 생성
    - mv before-deploy/before-deploy.zip deploy/myn.zip   # deploy로 zip 파일 이동
  ```
  
- 이어서 **appspec.yml 파일**의 내용을 수정한다.

  ```yml
  version: 0.0
  os: linux
  files:
    - source:  /
      destination: /home/ec2-user/app/step2/zip/
      overwrite: yes
  
  # CodeDeploy에서 EC2 서버로 넘겨준 파일들을 모두 'ec2-user' 권한을 가지도록 함
  permissions:
    - object: /
      pattern: "**"
      owner: ec2-user
      group: ec2-user

  # CodeDeploy 배포 단계에서 실행할 명령어를 저장
  # ApplicationStart 단계에서 deploy.sh를 'ec2-user' 권한으로 실행
  hooks:
    ApplicationStart:
      - location: deploy.sh
        timeout: 60
        runas: ec2-user
  ```
  
- 이후 `git push` 명령으로 Travis CI가 동작한다면 다음처럼 war 파일이 배포됨을 확인할 수 있다.

  <img width="617" alt="image" src="https://user-images.githubusercontent.com/66625672/168439322-6d660b15-4e31-4f9b-a198-a1a9ce56c25b.png">
  

### 5-1) Jar 파일 배포 불가 ▶ War 파일 배포 진행
- EC2에 프로젝트를 배포할 때 Jar 파일로 배포할 경우 다음과 같이 에러가 발생한다.

  <img width="520" alt="image" src="https://user-images.githubusercontent.com/66625672/168439629-c6b0ad8d-d789-4b6d-8b9a-74bc079e05e7.png">
  
- 이 문제는 프로젝트를 생성할 당시 'Packaging' 방법을 War로 선택한 것과 연관되어 있다. 

  ![image](https://user-images.githubusercontent.com/66625672/168439493-7e2fd2c6-b059-4c27-9cba-ccb6bfedf408.png)

- 본인의 경우 Jar 파일로 배포가 불가능하여 War 파일로 배포하도록 코드를 수정하였고, 정상적으로 배포가 이루어졌다.
- 상기 코드(deploy.sh 파일과 .travis.yml 파일)는 **War 파일로 배포를 진행하도록 수정된 코드**인 점을 참고하자.
- Jar 파일로 배포하고자 할 경우 코드 내에 포함된 'war'을 'jar'로 바꾸어 진행하면 된다.

  <img width="624" alt="image" src="https://user-images.githubusercontent.com/66625672/168440045-105d4c66-616a-4d77-a2f9-46fa09a8a91c.png">

---

## 6) CodeDeploy 로그 확인
- CodeDeploy와 같이 AWS 서비스에서는 오류가 발생했을 때 로그를 찾는 방법을 모르면 문제를 해결하기 어렵다.
- CodeDeploy에 대한 대부분의 내용은 PuTTY에서 `/opt/codedeploy-agent/deployment-root`의 위치로 이동하여 확인할 수 있다.
  
  <img width="680" alt="image" src="https://user-images.githubusercontent.com/66625672/168440160-5dd75e7d-d9b7-4606-9d41-93f3659268cf.png">

  - 이 위치에는 CodeDeploy로 이루어지는 배포 내용 중 표준 입출력 내용에 대한 내용이 저장된다.
  - 표시된 이름 중 최상단의 디렉토리명은 **CodeDeploy ID**이다.
    - 해당 위치에는 **배포한 단위별로 배포 파일들이 저장**되어 있으며 사용자마다 고유한 ID가 생성되어 각자 다른 ID가 발급된다.
