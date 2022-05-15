# 무중단 배포
- 이전에 [Travis CI를 이용한 배포 자동화](https://github.com/yeseong31/NFT_backend/wiki/Travis-CI-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)를 통해 master 브랜치에 push할 때 자동으로 빌드 및 테스트, 배포가 이루어지도록 했다.
-  하지만 **배포하는 시간 동안 애플리케이션이 종료되는** 문제가 있기 때문에 **Nginx**를 이용하여 무중단 배포를 진행하기로 한다.

## Nginx
- Nginx 무중단 배포의 운영 과정은 다음과 같다.

1. EC2에 Nginx 1대와 Spring Boot jar(war) 2대를 사용한다.
2. 