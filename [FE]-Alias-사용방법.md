# Path Alias 사용 가이드

## 설정된 Alias
```
@/          → src/
@components → src/components
@pages      → src/pages
@hooks      → src/hooks
@utils      → src/utils
@types      → src/types
@styles     → src/styles
@assets     → src/assets
```

## 사용 예시

```ts
// ❌ 상대 경로 사용
import { Button } from '../../../components/common/Button'
import { useAuth } from '../../../../hooks/useAuth'

// ✅ Alias 사용
import { Button } from '@components/common/Button'
import { useAuth } from '@hooks/useAuth'
```

## 경로별 용도

```ts
@/          → 루트 디렉토리 접근
@components → 컴포넌트 임포트
@pages      → 페이지 컴포넌트 임포트
@hooks      → 커스텀 훅 임포트
@utils      → 유틸리티 함수 임포트
@types      → 타입 정의 임포트
@styles     → 스타일 파일 임포트
@assets     → 이미지, 폰트 등 정적 파일 임포트
```

## 권장 사항
- 중첩된 상대 경로 대신 alias 사용
- 프로젝트 전반에 일관된 import 패턴 유지
- 적절한 alias 선택으로 코드 가독성 향상