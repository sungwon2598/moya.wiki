# MOYA 회원가입 시스템 백엔드 API 요구사항

## 1. Google OAuth 인증 API

### 1.1 Google 토큰 검증 API
```typescript
Endpoint: POST /api/auth/google/verify
Description: Google OAuth 토큰 검증 및 사용자 상태 확인
Request:
{
  googleToken: string;    // Google OAuth Access Token
  email: string;         // 사용자 이메일
  name: string;          // Google 계정 이름
  picture?: string;      // 프로필 이미지 URL (옵션)
}

Response:
{
  status: 200 | 400 | 401;
  data: {
    requiresAdditionalInfo: boolean;  // 추가 정보 입력 필요 여부
    isRegistered: boolean;           // 기존 회원 여부
    userId?: number;                 // 기존 회원인 경우 사용자 ID
  };
  error?: {
    code: string;
    message: string;
  }
}
```

### 1.2 회원가입 완료 API
```typescript
Endpoint: POST /api/auth/register/complete
Description: 추가 정보를 포함한 최종 회원가입 처리
Request:
{
  nickname: string;      // 사용자 닉네임 (2~20자)
  password: string;      // 암호화된 비밀번호
  googleToken: string;   // Google OAuth Token
  email: string;        // 사용자 이메일
  termsAgreed: boolean; // 필수 약관 동의 여부
  marketingAgreed?: boolean; // 마케팅 수신 동의 (선택)
}

Response:
{
  status: 200 | 400 | 401;
  data: {
    userId: number;
    accessToken: string;    // JWT Access Token
    refreshToken: string;   // JWT Refresh Token
    expiresIn: number;     // 토큰 만료 시간 (초)
  };
  error?: {
    code: string;
    message: string;
  }
}
```

## 2. API 세부 요구사항

### 2.1 공통 헤더 요구사항
```typescript
Headers:
{
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer {token}' // 필요한 경우
}
```

### 2.2 유효성 검사 요구사항

#### 닉네임 검증
- 길이: 2~20자
- 허용 문자: 한글, 영문, 숫자
- 중복 확인 필요

#### 비밀번호 검증
- 최소 8자 이상
- 영문 대문자 1자 이상
- 영문 소문자 1자 이상
- 특수문자 1자 이상
- 이메일 주소와 연속 일치 문자열 포함 불가

### 2.3 에러 코드 정의
```typescript
enum ErrorCodes {
  INVALID_TOKEN = 'AUTH001',         // 유효하지 않은 토큰
  TOKEN_EXPIRED = 'AUTH002',         // 만료된 토큰
  EMAIL_ALREADY_EXISTS = 'REG001',   // 이메일 중복
  NICKNAME_ALREADY_EXISTS = 'REG002', // 닉네임 중복
  INVALID_PASSWORD = 'REG003',       // 유효하지 않은 비밀번호
  INVALID_NICKNAME = 'REG004',       // 유효하지 않은 닉네임
  TERMS_NOT_AGREED = 'REG005',       // 약관 미동의
  SERVER_ERROR = 'SRV001'           // 서버 에러
}
```

## 3. 보안 요구사항

### 3.1 토큰 관리
```typescript
JWT Token 요구사항:
{
  accessToken: {
    expiresIn: '1h',    // 1시간
    algorithm: 'HS256'
  },
  refreshToken: {
    expiresIn: '14d',   // 14일
    algorithm: 'HS256'
  }
}
```

### 3.2 보안 처리
- 비밀번호 해싱 (bcrypt 권장)
- XSS 방지를 위한 입력값 검증
- CSRF 토큰 적용
- Rate Limiting 적용 (요청 제한)
- SQL Injection 방지

## 4. 응답 시간 요구사항

### 4.1 성능 기준
```typescript
응답시간 기준:
- Google 토큰 검증: < 1초
- 회원가입 완료: < 2초
- 닉네임 중복 체크: < 500ms
```

## 5. 에러 응답 포맷

### 5.1 기본 에러 응답
```typescript
{
  status: number;       // HTTP 상태 코드
  error: {
    code: string;       // 에러 코드
    message: string;    // 사용자용 에러 메시지
    details?: string;   // 개발자용 상세 메시지 (개발 환경에서만 전송)
  }
}
```

### 5.2 유효성 검사 에러
```typescript
{
  status: 400;
  error: {
    code: string;
    message: string;
    validation: {
      field: string;    // 오류가 발생한 필드
      reason: string;   // 구체적인 오류 사유
    }[]
  }
}
```

## 6. 추가 고려사항

### 6.1 확장성
- 소셜 로그인 추가 지원 가능성 (카카오, 네이버 등)
- 회원 정보 수정 API 추가 예정
- 프로필 이미지 업로드 지원 예정

### 6.2 모니터링
- API 호출 로깅
- 에러 발생 모니터링
- 성능 메트릭 수집

### 6.3 문서화
- Swagger/OpenAPI 문서 제공
- API 변경 이력 관리
- 테스트 케이스 문서화