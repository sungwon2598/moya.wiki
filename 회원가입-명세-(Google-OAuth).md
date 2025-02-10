# MOYA 인증 시스템 API 명세서

## 1. API 공통 사항

### 1.1 Base URL
```
개발 서버: https://api.dev.moya.com
운영 서버: https://api.moya.com
```

### 1.2 공통 Response 형식
```typescript
interface ApiResponse<T> {
  data?: T;
  meta: {
    status: 'SUCCESS' | 'ERROR';
    pagination?: {
      page: number;
      size: number;
    };
  };
  error?: {
    code: string;
    message: string;
    details?: any;
  };
}
```

### 1.3 공통 HTTP Status Code
- 200: 성공
- 400: 잘못된 요청 (유효성 검사 실패)
- 401: 인증 실패
- 403: 권한 없음
- 404: 리소스 없음
- 409: 리소스 충돌
- 429: 요청 횟수 초과
- 500: 서버 오류

## 2. Google OAuth 인증

### 2.1 Google 토큰 검증 및 상태 확인
```typescript
POST /api/auth/google/verify

Request:
{
  token: string;  // Google OAuth에서 받은 access token
}

// 미가입 사용자 Response (200 OK)
{
  status: 'SUCCESS',
  data: {
    isRegistered: false,
    googleProfile: {
      email: string;
      name: string;
      picture?: string;
    },
    requiredFields: ['nickname', 'termsAgreed', 'marketingAgreed']
  }
}

// 기존 회원 Response (200 OK)
{
  status: 'SUCCESS',
  data: {
    isRegistered: true,
    tokens: {
      accessToken: string;
      refreshToken: string;
    },
    user: {
      id: number;
      email: string;
      nickname: string;
      profileImage?: string;
      accountStatus: 'ACTIVE' | 'BLOCKED' | 'DORMANT';
      lastLoginAt: string;
      marketingAgreed: boolean;
    }
  }
}

// 에러 Response (400)
{
  status: 'ERROR',
  error: {
    code: 'INVALID_GOOGLE_TOKEN',
    message: '유효하지 않은 Google 토큰입니다.'
  }
}
```

### 2.2 회원가입
```typescript
POST /api/auth/register

Request:
{
  googleToken: string;
  nickname: string;
  email: string;
  termsAgreed: boolean;
  marketingAgreed: boolean;  // 선택
}

Response (200 OK):
{
  status: 'SUCCESS',
  data: {
    tokens: {
      accessToken: string;
      refreshToken: string;
    },
    user: {
      id: number;
      email: string;
      nickname: string;
      profileImage?: string;
      accountStatus: 'ACTIVE';
      createdAt: string;
      marketingAgreed: boolean;
    }
  }
}

// 중복 닉네임 에러 (409)
{
  status: 'ERROR',
  error: {
    code: 'DUPLICATE_NICKNAME',
    message: '이미 사용 중인 닉네임입니다.'
  }
}
```

## 3. 일반 로그인

### 3.1 로그인 요청
```typescript
POST /api/auth/login

Request:
{
  email: string;
  password: string;
}

// 성공 Response (200 OK)
{
  status: 'SUCCESS',
  data: {
    tokens: {
      accessToken: string;
      refreshToken: string;
    },
    user: {
      id: number;
      email: string;
      nickname: string;
      profileImage?: string;
      accountStatus: 'ACTIVE' | 'BLOCKED' | 'DORMANT';
      lastLoginAt: string;
    }
  }
}

// 유효성 검사 실패 (400)
{
  status: 'ERROR',
  error: {
    code: 'VALIDATION_ERROR',
    message: '입력값이 올바르지 않습니다.',
    details: {
      email?: string[];    // 이메일 관련 오류 메시지
      password?: string[]  // 비밀번호 관련 오류 메시지
    }
  }
}

// 인증 실패 (401)
{
  status: 'ERROR',
  error: {
    code: 'INVALID_CREDENTIALS',
    message: '이메일 또는 비밀번호가 올바르지 않습니다.',
    details: {
      remainingAttempts: number;  // 남은 시도 횟수
    }
  }
}

// 계정 상태 오류 (403)
{
  status: 'ERROR',
  error: {
    code: 'ACCOUNT_BLOCKED' | 'ACCOUNT_DORMANT',
    message: string,
    details?: {
      blockReason?: string;        // 차단 사유
      dormantSince?: string;       // 휴면 전환일
      reactivationUrl?: string;    // 휴면 해제 페이지 URL
    }
  }
}

// 로그인 시도 횟수 초과 (429)
{
  status: 'ERROR',
  error: {
    code: 'MAX_ATTEMPTS_EXCEEDED',
    message: '로그인 시도 횟수를 초과했습니다.',
    details: {
      blockDuration: number;    // 차단 시간(초)
      remainingTime: number;    // 남은 차단 시간(초)
    }
  }
}
```

### 3.2 휴면 계정 해제
```typescript
POST /api/auth/reactivate

Request:
{
  email: string;
  reactivationToken: string;  // 이메일로 발송된 토큰
}

Response (200 OK):
{
  status: 'SUCCESS',
  data: {
    message: '계정이 활성화되었습니다. 다시 로그인해주세요.'
  }
}

// 토큰 오류 (400)
{
  status: 'ERROR',
  error: {
    code: 'INVALID_REACTIVATION_TOKEN',
    message: '유효하지 않은 활성화 토큰입니다.'
  }
}
```

## 4. 토큰 갱신

### 4.1 Access Token 갱신
```typescript
POST /api/auth/token/refresh

Request:
{
  refreshToken: string;
}

Response (200 OK):
{
  status: 'SUCCESS',
  data: {
    accessToken: string;
    refreshToken: string;  // 새로운 refresh token (선택적)
  }
}

// 토큰 만료/오류 (401)
{
  status: 'ERROR',
  error: {
    code: 'INVALID_REFRESH_TOKEN',
    message: '유효하지 않은 갱신 토큰입니다. 다시 로그인해주세요.'
  }
}
```

## 5. 보안 요구사항

### 5.1 토큰 관리
- Access Token 유효기간: 1시간
- Refresh Token 유효기간: 2주
- Token 형식: JWT

### 5.2 로그인 시도 제한
- 5회 실패 시 10분간 차단
- IP 기반 차단 적용
- 차단 기록 관리

### 5.3 휴면 계정 정책
- 최종 로그인 후 1년 경과 시 휴면 전환
- 휴면 예정 30일 전 이메일 알림
- 휴면 해제는 이메일 인증 필수

### 5.4 보안 헤더
```
Authorization: Bearer {accessToken}
Content-Type: application/json
X-API-KEY: {clientApiKey}
```