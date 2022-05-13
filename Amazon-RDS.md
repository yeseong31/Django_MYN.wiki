## 1) RDS 인스턴스 생성
- AWS에서는 클라우드 기반 관계형 데이터베이스인 RDS를 제공한다.
- RDS는 하드웨어 프로비저닝, 데이터베이스 설정, 패치 및 백업과 같이 잦은 운영 작업을 자동화할 수 있다.

### [RDS 인스턴스 생성]
1. Amazon RDS 대시보드의 '데이터베이스' 탭을 누른 뒤 '데이터베이스 생성' 버튼을 클릭한다.
2. 기본 설정은 다음과 같이 한다.
    - **데이터베이스 생성 방식 선택**: 표준 생성
    - **엔진 옵션**: MariaDB
    - **템플릿**: 프리 티어

3. 데이터베이스의 설정(인스턴스 식별자, 사용자 이름, 암호 등)을 입력한다.
    ![image](https://user-images.githubusercontent.com/66625672/168194764-7c718cd2-70f8-4794-a6e2-6397226b0889.png)

4. 스토리지의 유형은 '범용 SSD(gp2)'로 하고, 스토리지 자동 조정 활성화 옵션을 해제한다.

    ![image](https://user-images.githubusercontent.com/66625672/168194877-c011f2e7-a027-418f-bc24-6909a9476d45.png)

    - 프리 티어에서는 별다른 선택권이 없지만, **스토리지 자동 조정 옵션**을 해제하지 않으면 과금의 우려가 있음

5. 보안 그룹을 설정한다.
   
    ![image](https://user-images.githubusercontent.com/66625672/168194989-d45ce0c6-3661-4a32-ad00-0c22c88c59d5.png)
    
6. 추가 구성을 설정한다.

    ![image](https://user-images.githubusercontent.com/66625672/168195044-9b54c2b2-3973-491f-b689-5e4a2140c781.png)
    
---

## 2) RDS 보안 그룹 설정
- 현재의 보안 그룹은 RDS 인스턴스 정보로 들어가면 확인할 수 있다.
- RDS 보안 그룹은 EC2 보안 그룹과 같은 곳에서 관리하므로, EC2 대시보드로 이동하여 정보를 수정한다.

### [보안 그룹 설정]
1. [EC2 보안 그룹 설정](https://github.com/Make-your-NFT/backend/wiki/Amazon-EC2#2-%EB%B3%B4%EC%95%88-%EA%B7%B8%EB%A3%B9-%EC%84%A4%EC%A0%95)의 인바운드 규칙에 내용을 추가한다.

2. 유형을 MYSQL/Aurora로 선택하고 '사용자 지정'으로 **EC2 보안 그룹의 ID**를 추가한 뒤 저장한다.

    ![image](https://user-images.githubusercontent.com/66625672/168195505-3447eae5-0ec5-46e8-97c6-533860f9f16b.png)

---

## 3) RDS 파라미터 그룹 설정
- RDS를 처음 생성하면 몇 가지 설정을 필수로 진행해야 한다.

### [파라미터 설정]
1. '파라미터 그룹' 탭으로 이동하여 '파라미터 그룹 생성' 버튼을 클릭한다.

2. 파라미터 그룹 패밀리는 RDS DB와 맞춰서 선택한 뒤 이름과 설명을 입력한다.

    ![image](https://user-images.githubusercontent.com/66625672/168195972-d15a8490-2b79-4361-bace-56eb483c38fc.png)

3. 변경할 파라미터를 검색하여 값을 수정한다.
    - **time_zone**: Asia/Seoul
    - **character_set_client**: utf8mb4
    - **character_set_connection**: utf8mb4
    - **character_set_database**: utf8mb4
    - **character_set_filesystem**: utf8mb4
    - **character_set_results**: utf8mb4
    - **character_set_server**: utf8mb4
    - **collation_connection**: utf8mb4_general_ci
    - **collation_server**: utf8mb4_general_ci
    - **max_connections**: 150

4. RDS 인스턴스로 이동하여 RDS 파라미터 그룹을 현재의 파라미터 그룹으로 변경한다.

---

## 4) PuTTY를 이용하여 RDS 접근
- MySQL 접근 테스트를 위해 MySQL CLI를 설치한다.
  ```
  sudo yum install mysql
  ```

- 설치 후 계정, 비밀번호, 호스트 주소를 사용하여 RDS에 접속한다.
  ```
  mysql -u 사용자이름 -p -h 호스트주소
  ```

  ![image](https://user-images.githubusercontent.com/66625672/168197275-9ccbcad6-086c-4a03-ab5f-f411a3dd64ae.png)