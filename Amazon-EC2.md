## 클라우드 서비스란?
- 서버나 소프트웨어 등 IT 자원을 인터넷을 기반으로 이용자에게 제공해 주는 서비스

### [ 클라우드 서비스를 제공하는 방법 ]

1. **IaaS** (Infrastructure as a Service)
    - 기존 물리 장비를 미들웨어와 함께 묶어둔 추상화 서비스
    - 가상머신, 스토리지, 네트워크, 운영체제 등 IT 인프라를 대여해 주는 서비스
    - AWS EC2, S3 등
2. **PaaS** (Platform as a Service)
    - IaaS에서 한 번 더 추상화 한 서비스
    - 한 번 더 추상화했기 때문에 많은 기능이 자동화되어 있음
    - AWS Beanstalk, Heroku 등
3. **SaaS** (Software as a Service)
    - 소프트웨어 서비스
    - Google Drive, Drobbox 등

---

## 1) AWS EC2 인스턴스 생성
- **EC2**는 AWS에서 제공하는 성능, 용량 등을 유동적으로 사용할 수 있는 서버이다.
- 무료로 제공되는 프리 티어 플랜의 제한은 **월 750시간**이며 **t2.micro**만 사용 가능하다.

### [ EC2 인스턴스 생성 ]
1. [AWS 홈페이지](https://aws.amazon.com/ko/)로 이동하여 '인스턴스 시작' 버튼을 클릭한다.

2. AMI를 생성한다.
    - 프리 티어로 사용 가능한 **Amazon Linux 2 AMI** 선택

3. 인스턴스 유형으로 **t2.micro**를 선택한다.

4. **키 페어**를 생성한다.

    ![image](https://user-images.githubusercontent.com/66625672/168078017-d2269a31-3159-40ca-bd25-5d1298a17f5f.png)

    - 인스턴스 접근을 위해 **pem 키** 할당
    - 인스턴스는 지정된 pem 키와 매칭되는 공개 키를 가지고 있음
    - pem 키는 이후 EC2 서버에 접속할 때 필수로 요구되므로 개별 관리가 필요함

5. 스토리지의 크기를 프리 티어가 사용할 수 있는 최대 크기인 **30GB**로 설정한다.

6. 세부 정보 구성 등의 세부 설정은 기본 설정대로 진행한다.

---

## 2) 보안 그룹 설정

### [ 보안 그룹 생성 ]

1. '보안 그룹' 탭으로 이동하여 '보안 그룹 생성' 버튼을 클릭한다.

2. 보안 그룹 이름 및 설명, 인바운드 규칙을 다음과 같이 정의한다.
    - 아웃바운드 규칙은 기본 설정으로 두고 진행

    ![image](https://user-images.githubusercontent.com/66625672/168082527-328f1356-ab9e-4a41-8905-cd0b87e901f9.png)

3. 생성한 인스턴스의 보안 그룹을 변경한다.
    - 기존에 설정되어 있는 launch-wizard-1 보안 그룹은 제거함

---

## 3) 탄력적 IP 설정
- AWS의 고정 IP를 **탄력적 IP**(Elastic IP)라고 한다.

### [ 탄력적 IP 생성 ]
1. '네트워크 및 보안' 탭으로 이동하여 '탄력적 IP 주소 할당' 버튼 클릭

2. 별다른 설정 없이 '할당' 버튼을 클릭한다.. 
  
    ![image](https://user-images.githubusercontent.com/66625672/168080069-55dca944-9230-4d37-ba58-84e89bbe51eb.png)
    
3. 생성된 탄력적 IP에 대해 이전에 생성한 인스턴스와 연결한다.
    - 탄력적 IP는 _EC2 서버에 연결하지 않으면 비용이 발생_ 하므로 곧바로 EC2와 연결해야 한다.
  
---
 
## 4) EC2 서버에 접속하기

### [ PuTTY 설정 ]
1. [PuTTY](https://www.putty.org/)와 [PuTTYgen](https://www.puttygen.com/)을 다운로드한다.

2. PuTTYgen을 실행하고 이전에 생성한 pem 키를 ppk 파일로 생성한다.
    - 상단 'Conversions' → 'Import key'로 pem 키 선택 → 'Save private key' 버튼 클릭

3. PuTTY를 실행하여 각 항목을 다음과 같이 구성한다.
    - Hostname: ec2-user@탄력적 IP 주소
    - Port: 22
    - Connection type: SSH

4. Connection → SSH → Auth에서 ppk 파일을 불러온다.

5. 현재의 설정을 저장한 뒤 PuTTY로 Open한다.
  
---

## 5) Amazon Linux 서버 설정
### 1. Java 설치

- 다음의 명령어로 프로젝트에서 사용하는 Java 버전에 맞춰 Java를 설치한다.

  - Java 8 설치

    ```linux
    sudo yum install -y java-1.8.0-openjdk-devel.x86_64
     sudo /usr/sbin/alternatives --config java
     sudo yum remove java-1.7.0-openjdk
    ```

  - Java 11 설치

    ```console
    sudo yum install java-11-amazon-corretto-headless
     sudo alternatives --config java
    ```

2. Timezone 변경

    ```console
    sudo rm /etc/localtime
    sudo ln -s /usr/share/zoneinfo/Asia/Seoul /etc/localtime
    ```
  
3. Hostname 변경
    - [Amazon EC2의 Linux 인스턴스용 사용 설명서](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/set-hostname.html) 참고

    ```console
    sudo hostnamectl set-hostname webserver.mynproject.com
    sudo reboot
    ```
  
    ![image](https://user-images.githubusercontent.com/66625672/168092568-eb79d2db-84f3-4ace-80a4-c6a4aa1799a9.png)
  