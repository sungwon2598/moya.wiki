# MOYA Project Structure Guide

## 디렉토리 구조 개요

```bash
src/
├── core/                 # 핵심 설정 및 타입
│   ├── config/          # 애플리케이션 설정
│   ├── providers/       # 전역 Context Provider
│   ├── store/           # 전역 상태 관리
│   └── types/           # 공통 타입 정의
│
├── features/            # 기능별 모듈
│   ├── auth/           # 인증 관련 기능
│   ├── layout/         # 레이아웃 관련 기능
│   ├── profile/        # 프로필 관련 기능
│   └── roadmap/        # 로드맵 관련 기능
│
├── pages/              # 페이지 컴포넌트
│   ├── auth/          
│   ├── main/          
│   └── roadmap/       
│
└── shared/             # 공통 컴포넌트 및 유틸리티
    ├── components/     # 재사용 가능한 UI 컴포넌트
    ├── hooks/          # 공통 커스텀 훅
    └── utils/          # 유틸리티 함수
```

## 각 디렉토리 역할

### core/
핵심 설정과 공통 타입을 관리합니다.
- `config/`: API 설정, 환경 변수 등
- `providers/`: Context Provider 관리
- `store/`: Redux 등 전역 상태 관리
- `types/`: 공통으로 사용되는 타입 정의

### features/
기능별로 독립적인 모듈을 관리합니다. 각 기능은 다음 구조를 따릅니다:
```bash
feature-name/
├── api/          # API 관련 로직
├── components/   # 해당 기능의 컴포넌트
├── hooks/        # 기능 관련 커스텀 훅
├── store/        # 기능별 상태 관리
├── types/        # 기능 관련 타입
└── utils/        # 기능 관련 유틸리티
```

### pages/
페이지 단위의 컴포넌트를 관리합니다.
- 각 페이지는 features의 컴포넌트들을 조합하여 구성
- 라우팅 관련 로직 포함
- 페이지별 레이아웃 관리

### shared/
재사용 가능한 공통 요소들을 관리합니다.
- `components/`: UI 컴포넌트 (버튼, 입력창 등)
- `hooks/`: 공통 커스텀 훅
- `utils/`: 유틸리티 함수

## 네이밍 컨벤션

1. 파일명
- 컴포넌트: PascalCase (예: `Button.tsx`, `UserProfile.tsx`)
- 그 외: camelCase (예: `userApi.ts`, `authUtils.ts`)

2. 타입 파일
- `.types.ts` 접미사 사용 (예: `auth.types.ts`)

3. 컴포넌트 네이밍
- 명확한 의미 전달
- 기능-타입 형식 (예: `RoadmapCard`, `ProfileForm`)

## 새로운 기능 추가 가이드

1. 위치 선정
- 독립적인 기능인가? → features/
- 여러 곳에서 재사용되는가? → shared/
- 페이지 컴포넌트인가? → pages/

2. 기능 추가 예시
```bash
# 새로운 기능 추가 시
cd features
mkdir new-feature
cd new-feature

# 필요한 디렉토리 생성
mkdir api components hooks store types utils

# 컴포넌트 생성
touch components/NewFeature.tsx
touch types/new-feature.types.ts
```

3. 파일 구조 예시
```typescript
// features/new-feature/types/new-feature.types.ts
export interface NewFeatureProps {
  // 타입 정의
}

// features/new-feature/components/NewFeature.tsx
import { NewFeatureProps } from '../types/new-feature.types';

export const NewFeature: React.FC<NewFeatureProps> = () => {
  // 컴포넌트 구현
};
```

## 유의사항

1. 의존성 관리
- feature 간 직접적인 의존성 최소화
- 공통 기능은 shared로 분리

2. 타입 관리
- 각 feature의 타입은 해당 feature 내부에 정의
- 공통 타입만 core/types에 정의

3. 컴포넌트 설계
- 단일 책임 원칙 준수
- 재사용성 고려
- Props 인터페이스 명확히 정의

4. 상태 관리
- 로컬 상태는 useState
- 복잡한 상태는 Context 또는 Redux 사용
- 전역 상태는 최소화

## 권장 사항

1. 문서화
- 복잡한 컴포넌트는 주석 추가
- README.md 작성
