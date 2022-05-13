# EC2서버에 프로젝트를 배포하는 방법

## 1) EC2에 프로젝트 Clone
- PuTTY를 이용하여 [Amazon Linux 서버 설정](https://github.com/yeseong31/NFT_backend/wiki/Amazon-EC2#5-amazon-linux-%EC%84%9C%EB%B2%84-%EC%84%A4%EC%A0%95)을 모두 마친 후 진행한다.

1. `sudo yum install git`으로 서버에 Git을 설치한다.
    - `git --version`으로 설치 상태를 확인할 수 있다.
 
2. `mkdir` 명령어로 프로젝트를 저장할 위치를 생성한 뒤 `cd` 명령어로 해당 위치로 이동한다.

3. 프로젝트의 GitHub Https 주소를 복사하여 `git clone` 명령으로 Clone을 진행한다.

4. Clone된 프로젝트로 이동하여 `ll` 명령 등으로 파일들이 정상적으로 서버에 생성되었는지 확인한다.

5. 코드들이 잘 수행되는지 `./gradlew test` 명령으로 검증한다.
    - gradlew 실행 권한이 없다는 메시지가 뜬다면 `chmod +x ./gradlew` 명령으로 권한을 추가한다.
    - EC2에 Gradle을 설치하지 않았음에도 테스트가 가능한 이유는 프로젝트 내부에 포함된 gradlew 파일 덕분이다.
    - **gradlew 파일**은 Gradle을 설치하지 않아도 해당 프로젝트에 한하여 Gradle을 사용할 수 있도록 하는 Wrapper 파일이다.
    - .gitignore 등으로 실행에 필요한 .properties 파일 등이 GitHub Repository에 없는 경우 에러가 발생할 수 있다.

      <img width="624" alt="image" src="https://user-images.githubusercontent.com/66625672/168272640-69acf32a-40a3-4488-8d98-1fb397b0dffc.png">
    
---

## 2) 배포 스크립트 만들기
- 배포를 수행할 때마다 위 명령어들을 일일이 실행하는 것은 번거롭기 때문에 이를 **쉘 스크립트**로 작성하여 스크립트 실행으로 대체할 수 있다.
- Clone을 진행한 위치에 `vim ~/app/step1/NFT_backend/deploy.sh` 명령으로 **deploy.sh 파일**을 생성하여 vim으로 편집한다.

  ```linux
  #!/bin/bash

  REPOSITORY=/home/ec2-user/app/step1
  PROJECT_NAME=NFT_backend

  cd $REPOSITORY/$PROJECT_NAME/

  echo "> Git pull"
  git pull

  echo "> 프로젝트 Build 시작"
  ./gradlew build

  echo "> app 디렉토리로 이동"
  cd $REPOSITORY

  echo "> Build 파일 복사"
  cp $REPOSITORY/$PROJECT_NAME/build/libs/*.jar $REPOSITORY/

  echo "> 현재 구동 중인 애플리케이션 pid 확인"
  CURRENT_PID=$(pgrep -f ${PROJECT_NAME}.*.jar)

  echo "현재 구동 중인 애플리케이션 pid: $CURRENT_PID"

  if [ -z "$CURRENT_PID" ]; then
          echo "> 현재 구동 중인 애플리케이션이 없으므로 종료하지 않습니다."
  else
          echo "> kill -15 $CURRENT_PID"
          kill -15 $CURRENT_PID
          sleep 5
  fi

  echo "> 새 애플리케이션 배포"
  JAR_NAME=$(ls -tr $REPOSITORY/ | grep *.jar | tail -n 1)

  echo "> JAR Name: $JAR_NAME"

  nohup java -jar $REPOSITORY/$JAR_NAME 2>&1 &
  ```
  
  - `REPOSITORY=/home/ec2-user/app과 PROJECTNAME=NFT_backend`
    - 프로젝트 디렉토리의 주소와 프로젝트명은 자주 쓰이므로 따로 변수로 저장
    - 쉘에서는 타입 없이 `$변수명`으로 변수 선언 가능
  - `cp $REPOSITORY/$PROJECT_NAME/build/libs/*.jar $REPOSITORY/`
    - build의 결과물인 jar 파일을 복사하여 jar 파일을 모아둔 위치로 복사
  - `CURRENT_PID=$(pgrep -f ${PROJECT_NAME}.*.jar)`
    - 기존에 수행 중이던 Spring Boot Application을 종료함
    - `pgrep`은 Process id만 추출하는 명령어이며, `-f`은 process의 이름을 찾는 용도로 사용
  - `JAR_NAME=$(ls -tr $REPOSITORY/ | grep jar | tail -n 1)`
    - 새로 실행할 jar 파일명을 찾고, 이 과정에서 여러 jar 파일이 생기기 때문에 `tail -n`으로 가장 나중의 jar 파일을 변수에 저장함
  - `nohup java -jar $REPOSITORY/$JAR_NAME 2>&1 &`
    - 찾은 jar 파일명으로 해당 jar 파일을 nohub으로 실행함
    - 내장 Tomcat을 사용하여 jar 파일만 있으면 바로 Web Application Server를 실행할 수 있음
    - 일반적으로 Java 실행 시 `java -jar` 명령을 사용하지만, 이는 사용자가 Terminal 접속을 끊을 때 Application도 종료되는 문제가 있음
    - 이러한 문제를 해결하기 위해 `nohub` 명령어로 Application이 계속 구동되도록 함

- 생성한 스크립트에 `chmod +x ./deploy.sh` 명령으로 실행 권한을 주고 `./deploy.sh` 명령으로 실행할 수 있다.
- 실행 시 로그가 출력되고, Application이 실행되면 `vim nohub.out` 명령으로 **nohub.out 파일**을 열어 로그를 확인할 수 있다. 

---

## 3) 외부 SECURITY 파일 등록
- 현재 GitHub Repository에는 application.properties 등의 파일이 .gitignore에 등록되어 있는 상태이기 때문에 서버가 비정상적으로 동작한다.
- Application의 정상적인 실행을 위해 **서버에서 직접 이 설정들을 가지고 있도록** 해야 한다.