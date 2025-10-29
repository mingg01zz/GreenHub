# GreenHub 🌱

**지역 특산품과 레시피를 연결하는 농산물 플랫폼**

GreenHub는 지역 농산물의 특산품을 소개하고, 이를 활용한 레시피를 제공하는 웹 플랫폼입니다. 사용자는 지역별 특산품을 구매하고, 다양한 레시피를 통해 맛있는 요리를 만들 수 있습니다.

## 🚀 주요 기능

### 👥 사용자 기능
- **회원가입/로그인**: 일반 사용자 및 기업 회원가입
- **소셜 로그인**: 카카오, 구글 OAuth 연동
- **레시피 관리**: 개인 레시피 작성, 수정, 삭제
- **쇼핑카트**: 상품 장바구니 기능
- **주문 관리**: 주문 내역 조회 및 관리
- **리뷰 시스템**: 상품 및 레시피 리뷰 작성

### 🏢 기업 기능
- **기업 회원가입**: 사업자 등록번호 인증
- **상품 관리**: 농산물 상품 등록 및 관리
- **주문 처리**: 고객 주문 처리 및 배송 관리
- **통계 대시보드**: 매출 및 주문 통계 확인

### 🌾 상품 및 레시피
- **지역별 특산품**: 전국 지역별 농산물 소개
- **계절 상품**: 제철 농산물 추천
- **레시피 추천**: "오늘 뭐먹지?" 랜덤 레시피 추천
- **상품 검색**: 카테고리별 상품 검색

## 🛠 기술 스택

### Backend
- **Java 17**
- **Spring Boot 3.5.5**
- **Spring Data JPA**
- **Spring Mail**
- **Thymeleaf** (템플릿 엔진)
- **MySQL** (데이터베이스)
- **Maven** (빌드 도구)
- **Lombok** (코드 간소화)

### Frontend
- **HTML5/CSS3**
- **JavaScript (ES6+)**
- **Thymeleaf** (서버사이드 렌더링)
- **반응형 웹 디자인**

### Infrastructure
- **AWS RDS** (MySQL 데이터베이스)
- **Gmail SMTP** (이메일 서비스)
- **파일 업로드** (로컬 스토리지)

## 📁 프로젝트 구조

```
greenhub/
├── src/main/java/com/apiround/greenhub/
│   ├── cart/                    # 장바구니 기능
│   ├── config/                  # 설정 클래스
│   ├── controller/              # 컨트롤러
│   │   ├── auth/               # 인증 관련
│   │   ├── item/               # 상품 관련
│   │   ├── mypage/             # 마이페이지
│   │   └── review/             # 리뷰 관련
│   ├── delivery/               # 배송 관리
│   ├── dto/                    # 데이터 전송 객체
│   ├── entity/                 # JPA 엔티티
│   │   ├── item/              # 상품 엔티티
│   ├── repository/             # 데이터 접근 계층
│   ├── service/                # 비즈니스 로직
│   ├── util/                   # 유틸리티
│   └── web/                    # 웹 관련 기능
├── src/main/resources/
│   ├── static/                 # 정적 리소스
│   │   ├── css/               # 스타일시트
│   │   ├── images/            # 이미지 파일
│   │   ├── js/                # JavaScript
│   │   └── videos/            # 비디오 파일
│   ├── templates/              # Thymeleaf 템플릿
│   └── application*.properties # 설정 파일
└── upload-dir/                 # 업로드 파일 저장소
```

## 🗄 데이터베이스 구조

### 주요 엔티티
- **User**: 일반 사용자 정보
- **Company**: 기업 회원 정보
- **Recipe**: 레시피 정보
- **ProductListing**: 상품 목록
- **Order**: 주문 정보
- **ProductReview**: 상품 리뷰
- **Cart**: 장바구니

## 🚀 실행 방법

### 1. 환경 요구사항
- Java 17 이상
- Maven 3.6 이상
- MySQL 8.0 이상

### 2. 데이터베이스 설정
```sql
CREATE DATABASE GreenHub;
```

### 3. 설정 파일 구성
`src/main/resources/application-local.properties` 파일을 생성하고 다음 내용을 설정:

```properties
# 데이터베이스 설정
spring.datasource.url=jdbc:mysql://localhost:3306/GreenHub?useSSL=false&allowPublicKeyRetrieval=true&characterEncoding=utf8&serverTimezone=Asia/Seoul
spring.datasource.username=your_username
spring.datasource.password=your_password

# 이메일 설정
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email@gmail.com
spring.mail.password=your_app_password
```

### 4. 애플리케이션 실행
```bash
# Maven을 통한 실행
./mvnw spring-boot:run

# 또는 JAR 파일 빌드 후 실행
./mvnw clean package
java -jar target/greenhub-0.0.1-SNAPSHOT.jar
```

### 5. 접속
- 로컬: http://localhost:8000
- 프로덕션: https://apiround.store

## 🔧 주요 설정

### 프로파일
- **local**: 로컬 개발 환경
- **prod**: 프로덕션 환경

### 파일 업로드
- 최대 파일 크기: 50MB
- 업로드 디렉토리: `./upload-dir/`

### 이메일 서비스
- Gmail SMTP 사용
- 비밀번호 재설정, 알림 메일 발송

## 📱 주요 페이지

### 사용자 페이지
- **메인 페이지** (`/`): 특산품 및 레시피 소개
- **레시피 페이지** (`/recipe`): 레시피 목록 및 상세
- **마이페이지** (`/mypage`): 개인 정보 및 레시피 관리
- **쇼핑카트** (`/shoppinglist`): 장바구니 관리

### 기업 페이지
- **기업 마이페이지** (`/mypage-company`): 기업 정보 관리
- **상품 관리** (`/item-management`): 상품 등록 및 관리
- **주문 관리** (`/customerOrder`): 고객 주문 처리

## 🔐 보안

- **비밀번호 암호화**: BCrypt 사용
- **세션 관리**: HttpSession 기반
- **파일 업로드 보안**: 파일 타입 및 크기 제한

## 📈 향후 계획

- [ ] 실시간 알림 시스템
- [ ] 모바일 앱 개발
- [ ] AI 기반 레시피 추천
- [ ] 결제 시스템 연동
- [ ] 소셜 로그인 확장

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 📞 문의

mmn12358@naver.com

---

**GreenHub** - 지역 농산물의 가치를 높이는 플랫폼 🌱
