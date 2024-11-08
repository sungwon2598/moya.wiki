```markdown
# MOYA 모달 시스템 가이드

## 목차
1. [개요](#1-개요)
2. [설치 및 설정](#2-설치-및-설정)
3. [기본 사용법](#3-기본-사용법)
4. [모달 속성](#4-모달-속성)
5. [고급 사용법](#5-고급-사용법)
6. [사용 시 주의사항](#6-사용-시-주의사항)
7. [예제](#7-예제)

## 1. 개요

### 1.1 특징
- Context API를 활용한 전역 상태 관리
- React Portal을 통한 렌더링
- TypeScript 지원
- 접근성(a11y) 고려
- 중첩 모달 지원
- 반응형 디자인

### 1.2 구조
```bash
src/
  ├── components/
  │   └── Modal/
  │       ├── Modal.tsx        # 기본 모달 컴포넌트
  │       └── ModalRoot.tsx    # 모달 루트 컴포넌트
  ├── context/
  │   └── ModalContext.tsx    # 모달 상태 관리
  ├── hooks/
  │   └── useModal.ts         # 모달 커스텀 훅
  └── types/
      └── modal.ts            # 모달 관련 타입 정의
```

## 2. 설치 및 설정

### 2.1 Provider 설정
```typescript
// App.tsx
import { ModalProvider } from './context/ModalContext';
import { ModalRoot } from './components/Modal/ModalRoot';

const App = () => {
  return (
    <ModalProvider>
      {/* 다른 컴포넌트들 */}
      <ModalRoot />
    </ModalProvider>
  );
};
```

### 2.2 타입 정의
```typescript
// types/modal.ts
interface ModalProps {
  title?: string;            // 모달 제목
  showCloseButton?: boolean; // 닫기 버튼 표시 여부
  size?: 'sm' | 'md' | 'lg'; // 모달 크기
  hideOverlay?: boolean;     // 오버레이 숨김 여부
  className?: string;        // 추가 스타일 클래스
}
```

## 3. 기본 사용법

### 3.1 Hook 임포트
```typescript
import { useModal } from '../../hooks/useModal';
```

### 3.2 기본 모달 표시
```typescript
const Component = () => {
  const { showModal } = useModal();

  const handleShowModal = () => {
    showModal(
      <div>모달 내용</div>,
      {
        title: '모달 제목',
        size: 'md'
      }
    );
  };

  return <button onClick={handleShowModal}>모달 열기</button>;
};
```

## 4. 모달 속성

### 4.1 크기 옵션
```typescript
size?: 'sm' | 'md' | 'lg';

// 실제 크기
sm: 'max-w-sm'  // 384px
md: 'max-w-md'  // 448px
lg: 'max-w-lg'  // 512px
```

### 4.2 스타일링
```typescript
// 기본 스타일 클래스
className?: string;

// 사용 예시
showModal(
  <div>내용</div>,
  {
    className: "bg-gray-50 rounded-xl shadow-lg"
  }
);
```

## 5. 고급 사용법

### 5.1 중첩 모달
```typescript
const { showModal } = useModal();

const handleNestedModal = () => {
  showModal(
    <div>
      <h3>첫 번째 모달</h3>
      <button
        onClick={() => {
          showModal(
            <div>두 번째 모달</div>,
            { title: '중첩 모달' }
          );
        }}
      >
        중첩 모달 열기
      </button>
    </div>,
    { title: '첫 번째 모달' }
  );
};
```

### 5.2 모달 닫기 제어
```typescript
const { showModal, hideModal } = useModal();

showModal(
  <div>
    <button onClick={hideModal}>닫기</button>
    <button 
      onClick={() => {
        // 작업 수행 후 모달 닫기
        saveData().then(hideModal);
      }}
    >
      저장 후 닫기
    </button>
  </div>
);
```

### 5.3 커스텀 액션
```typescript
const { showModal } = useModal();

const handleConfirmModal = () => {
  showModal(
    <div className="space-y-4">
      <p>정말 삭제하시겠습니까?</p>
      <div className="flex justify-end space-x-2">
        <button
          onClick={hideModal}
          className="px-4 py-2 text-gray-600 hover:bg-gray-100 rounded-md"
        >
          취소
        </button>
        <button
          onClick={() => {
            deleteItem();
            hideModal();
          }}
          className="px-4 py-2 bg-red-600 text-white rounded-md"
        >
          삭제
        </button>
      </div>
    </div>,
    {
      title: '삭제 확인',
      size: 'sm',
      showCloseButton: false
    }
  );
};
```

## 6. 사용 시 주의사항

### 6.1 Provider 위치
- 모달을 사용하는 모든 컴포넌트는 `ModalProvider` 내부에 위치해야 합니다.
- `ModalRoot`는 반드시 앱의 최상위 레벨에 위치해야 합니다.

### 6.2 메모리 관리
- 모달 내부에서 상태를 관리할 때는 cleanup 함수를 적절히 사용하세요.
- 불필요한 리렌더링을 피하기 위해 메모이제이션을 고려하세요.

### 6.3 접근성
- 모달 내용에 적절한 aria-* 속성을 추가하세요.
- 키보드 네비게이션을 고려하세요.
