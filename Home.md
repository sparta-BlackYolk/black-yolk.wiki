Welcome to the black-yolk wiki!

## API Document
https://nyunglog.notion.site/API-59a309cb02a34331ad96a25633496ad9?pvs=4

## 프로젝트 패키지 구조
```
/black-yolk
│
├── auth-service/ #사용자 인증 및 권한 관리를 담당
│
├── delivery-service/ #배송 서비스에 대한 로직을 처리
│
├── eureka-service/ #서비스 등록 및 발견을 위한 Eureka 서버를 운영
│
├── gateway/ #API Gateway 역할을 수행
│
├── logistic-service/ #물류 관리(허브, 업체, 상품)를 담당
│
├── order-service/ #주문 관련 비즈니스 로직을 관리
│
├── slack-service/ #Slack API와의 통신
│
├── postgres/ #데이터베이스 설정 및 스키마 관리
│
└── redis/ #Redis 설정 관리 
```

## 인프라 설계도
<img width="1404" alt="인프라 설계도 수정 수정" src="https://github.com/user-attachments/assets/d5006b18-8e72-43f1-84dc-efb0436ec029" />

## 시작하기
### 필수 요구사항
- Java OpenJDK 17
- Gradle
- PostgreSQL

### 🔍 How To Start

1. git clone 
   ```
   git clone https://github.com/sparta-BlackYolk/black-yolk.git
   ```

2. .env, schema.sql, redis.conf 파일 만들기

- 보안과 유지보수를 용이하게 하기 위해 .env 파일을 생성했습니다. 
- .env 파일은 각 서비스 프로젝트의 루트 디렉토리에 생성합니다.
- database에 테이블을 생성하기 위한 schema.sql을 postgres 폴더 하위에 생성합니다. 
- redis 컨테이너를 만들기 위해 redis.conf.example을 기반으로 redis.conf를 만듭니다. 

  ```
  /black-yolk
  │
  ├── auth-service/ #사용자 인증 및 권한 관리를 담당
  │    └── .env
  │
  ├── delivery-service/ #배송 서비스에 대한 로직을 처리
  │    └── .env
  │
  ├── eureka-service/ #서비스 등록 및 발견을 위한 Eureka 서버를 운영
  │
  ├── gateway/ #API Gateway 역할을 수행
  │    └── .env
  │
  ├── logistic-service/ #물류 관리(허브, 업체, 상품)를 담당
  │    └── .env
  │
  ├── order-service/ #주문 관련 비즈니스 로직을 관리
  │    └── .env
  │
  ├── slack-service/ #Slack API와의 통신
  │    └── .env
  │
  ├── postgres/ #데이터베이스 설정 및 스키마 관리
  │    ├── schema.sql
  │    └── .env
  │
  └── redis/ #Redis 설정 관리 
       └── redis.conf
  ```

- .env 파일의 template은 이래와 같습니다. 
    ```
    DB_NAME=                 # DB 명 
    DB_USER=                 # 사용자 명 
    DB_PW=                   # 비밀번호
    JWT_SECRET_KEY=          # JWT Key
    REDIS_PW=                # 비밀번호
    AI_KEY=                  # AI Key
    X-NCP-APIGW-API-KEY-ID=  # Naver Cloud API Key ID
    X-NCP-APIGW-API-KEY=     # Naver Cloud API Key
    SLACK_BOT_TOKEN=         # Slack Bot Token
    GEMINI_TOKEN=            # GEMINI Token
    ```


<br>

3. docker-compose를 실행합니다.
    ```
    docker-compose up -d --build
    ```
    - Dockerfile이 빌드되고 docker container 들이 생성되고 실행됩니다.