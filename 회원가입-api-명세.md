# MOYA 인증 시스템 명세서

## 1. 회원가입 요구사항

### 1.1 필수 정보
- Google OAuth 연동 (필수)
- 닉네임 설정
- 비밀번호 설정
- 필수 약관 동의

### 1.2 선택 정보
- 마케팅 수신 동의

### 1.3 비밀번호 규칙
```
- 최소 8자 이상
- 영문 대문자 1자 이상 포함
- 영문 소문자 1자 이상 포함
- 특수문자 1자 이상 포함
- Google 이메일과 4자 이상 연속 일치하는 문자열 사용 불가
```

## 2. API 엔드포인트

### 2.1 인증 관련
```
POST /api/auth/google/login      # Google OAuth 로그인
POST /api/auth/google/callback   # Google OAuth 콜백
POST /api/auth/register          # 추가 회원정보 등록
POST /api/auth/login             # 일반 로그인
POST /api/auth/logout            # 로그아웃
GET  /api/auth/me               # 현재 사용자 정보 조회
```

### 2.2 회원가입 Flow
1. Google OAuth 인증
2. 추가 정보 입력
   - 닉네임
   - 비밀번호 설정
   - 약관 동의
3. 회원가입 완료

## 3. 데이터 구조

### 3.1 회원가입 요청 데이터
```typescript
interface RegisterRequest {
  googleId: string;           // Google OAuth ID
  email: string;             // Google 이메일
  nickname: string;          // 사용자 설정 닉네임
  password: string;          // 비밀번호
  passwordConfirm: string;   // 비밀번호 확인
  termsAgreed: boolean;      // 필수 약관 동의
  marketingAgreed: boolean;  // 마케팅 수신 동의 (선택)
}
```

### 3.2 회원정보 응답 데이터
```typescript
interface UserResponse {
  id: number;
  email: string;
  nickname: string;
  profileImage: string;      // Google 프로필 이미지 URL
  marketingAgreed: boolean;
  createdAt: string;
}
```

## 4. 보안 요구사항

### 4.1 토큰 관리
- JWT 사용
- Access Token 유효기간: 1시간
- Refresh Token 유효기간: 2주

### 4.2 패스워드 보안
- bcrypt 해싱 알고리즘 사용
- Salt rounds: 12

## 5. 프론트엔드 검증

### 5.1 실시간 유효성 검사
```typescript
interface ValidationRules {
  password: RegExp;          // 비밀번호 정규식
  nickname: RegExp;          // 닉네임 정규식
  emailPattern: RegExp;      // 이메일 정규식
}

// 비밀번호 검증 순서
1. 길이 검사 (8자 이상)
2. 대소문자 포함 검사
3. 특수문자 포함 검사
4. 이메일 연속문자열 검사
```