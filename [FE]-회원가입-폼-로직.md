# MOYA 회원가입 모달 시스템 분석

## 1. 컴포넌트 구조

```
components/
├── signup/
│   ├── SignupModal.tsx        # 메인 회원가입 모달
│   ├── GoogleLoginButton.tsx  # 구글 로그인 버튼 컴포넌트
│   └── AdditionalInfoModal.tsx # 추가 정보 입력 모달
```

## 2. 회원가입 플로우

### 2.1 전체 플로우
1. SignupModal 표시 (초기 회원가입 화면)
2. Google 로그인 시도
3. Google 인증 성공 시 사용자 정보 확인
4. 추가 정보 입력 필요 시 AdditionalInfoModal 표시
5. 회원가입 완료

```mermaid
flowchart TD
    A[SignupModal] --> B[Google 로그인]
    B --> C{이메일 인증 확인}
    C -->|실패| D[에러 표시]
    C -->|성공| E[백엔드 인증]
    E --> F{추가 정보 필요?}
    F -->|Yes| G[AdditionalInfoModal]
    F -->|No| H[회원가입 완료]
    G --> I[추가 정보 입력]
    I --> J[회원가입 완료]
```

## 3. 컴포넌트별 상세 분석

### 3.1 SignupModal
```typescript
핵심 기능:
- 회원가입 초기 화면 표시
- Google 로그인 버튼 렌더링
- 모달 상태 관리
- 에러 메시지 표시

주요 Props & Hooks:
- useModal(): 모달 컨트롤
- useAuth(): 인증 상태 관리
```

### 3.2 GoogleLoginButton
```typescript
핵심 기능:
- Google OAuth 로그인 처리
- 사용자 정보 획득
- 백엔드 인증 연동
- 추가 정보 입력 필요 여부 확인

Props:
- isLoading: boolean
- onGoogleLoginSuccess: (userInfo: GoogleUserInfo) => void

API 호출:
1. Google 사용자 정보: 
   GET 'https://www.googleapis.com/oauth2/v3/userinfo'
2. 백엔드 인증: 
   POST '/api/auth/google/verify'
```

### 3.3 AdditionalInfoModal
```typescript
핵심 기능:
- 추가 사용자 정보 입력 폼
- 비밀번호 유효성 검사
- 회원가입 완료 처리

Props:
- initialNickname: string
- email: string
- googleToken: string

상태 관리:
- nickname
- password
- passwordConfirm
- termsAgreed

API 호출:
- POST '/api/auth/register/complete'
```

## 4. 데이터 흐름

### 4.1 Google 인증 데이터
```typescript
interface GoogleUserInfo {
    email: string;
    name: string;
    picture?: string;
    email_verified?: boolean;
}
```

### 4.2 추가 정보 Form 데이터
```typescript
interface AdditionalInfoForm {
    nickname: string;
    password: string;
    passwordConfirm: string;
    termsAgreed: boolean;
}
```

## 5. 유효성 검사

### 5.1 비밀번호 규칙
- 최소 8자 이상
- 영문 대문자 1자 이상 포함
- 영문 소문자 1자 이상 포함
- 특수문자 1자 이상 포함
- 이메일과 연속 일치 문자열 불가

### 5.2 기타 검증
- 이메일 인증 여부 확인
- 비밀번호 일치 여부
- 필수 약관 동의

## 6. 에러 처리

### 6.1 에러 시나리오
1. Google 로그인 실패
2. 이메일 미인증
3. 백엔드 인증 실패
4. 비밀번호 유효성 검사 실패
5. 약관 미동의
6. 회원가입 API 오류

### 6.2 에러 표시
- 각 모달에서 독립적으로 에러 메시지 표시
- 적절한 사용자 피드백 제공

## 7. API 통신

### 7.1 Endpoints
```typescript
// Google 인증
GET 'https://www.googleapis.com/oauth2/v3/userinfo'
  Headers: { Authorization: `Bearer ${token}` }

// 백엔드 인증
POST '/api/auth/google/verify'
  Body: {
    googleToken: string;
    email: string;
    name: string;
    picture?: string;
  }

// 회원가입 완료
POST '/api/auth/register/complete'
  Body: {
    nickname: string;
    password: string;
    googleToken: string;
    email: string;
  }
```

## 8. 보안 고려사항

### 8.1 구현된 보안 기능
- Google OAuth 활용
- 이메일 인증 확인
- 안전한 비밀번호 정책
- HTTPS 통신

### 8.2 추가 고려사항
- 토큰 관리 및 갱신
- XSS 방지
- CSRF 보호
- Rate Limiting

## 9. 접근성 및 UX

### 9.1 구현된 기능
- 로딩 상태 표시
- 에러 메시지 가시성
- 키보드 접근성
- 명확한 폼 레이블

### 9.2 개선 가능 사항
- 비밀번호 강도 표시
- 실시간 유효성 검사
- 폼 자동완성 지원
- 접근성 ARIA 속성 추가