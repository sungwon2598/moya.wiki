# React Router 설정 가이드

## 1. 기본 구조 설정

### App.tsx
```tsx
import React from 'react';
import { RouterProvider } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import { router } from './routes';

const App: React.FC = () => {
    return (
        <AuthProvider>
            <RouterProvider router={router} />
        </AuthProvider>
    );
};

export default App;
```

### routes/index.tsx
```tsx
import { createBrowserRouter } from 'react-router-dom';
import RootLayout from '../layout/RootLayout';
import Main from '../pages/main/Main';
import ErrorBoundary from '../components/ErrorBoundary';

export const router = createBrowserRouter([
    {
        path: '/',
        element: <RootLayout />,
        errorElement: <ErrorBoundary />,
        children: [
            {
                index: true,  // index route (기본 경로)
                element: <Main />,
            },
            {
                path: 'register',
                element: <Register />,
            },
            {
                path: 'login',
                element: <Login />,
            },
        ],
    },
]);
```

## 2. 레이아웃 구성

### layout/RootLayout.tsx
```tsx
import React from 'react';
import { Outlet } from 'react-router-dom';
import Header from './header/Header';
import Footer from './footer/Footer';

const RootLayout: React.FC = () => {
    return (
        <div className="flex min-h-screen flex-col">
            <Header />
            <main className="flex-1">
                <Outlet />
            </main>
            <Footer />
        </div>
    );
};

export default RootLayout;
```

## 3. 고급 라우팅 패턴

### 중첩 라우팅
```tsx
export const router = createBrowserRouter([
    {
        path: '/',
        element: <RootLayout />,
        children: [
            {
                path: 'dashboard',
                element: <DashboardLayout />,
                children: [
                    {
                        path: 'profile',
                        element: <Profile />,
                    },
                    {
                        path: 'settings',
                        element: <Settings />,
                    }
                ]
            }
        ]
    }
]);
```

### 조건부 레이아웃
```tsx
const RootLayout: React.FC = () => {
    const { isLoggedIn } = useAuth();
    
    return (
        <div className="min-h-screen flex flex-col">
            {isLoggedIn ? <AuthHeader /> : <Header />}
            <main className="flex-1">
                <Outlet />
            </main>
            <Footer />
        </div>
    );
};
```

### 동적 라우팅
```tsx
{
    path: 'projects/:projectId',
    element: <ProjectDetail />,
    // URL 파라미터는 useParams 훅으로 접근
    // const { projectId } = useParams();
}
```

## 4. 에러 처리

### components/ErrorBoundary.tsx
```tsx
import { useRouteError, isRouteErrorResponse } from 'react-router-dom';

const ErrorBoundary = () => {
    const error = useRouteError();
    
    if (isRouteErrorResponse(error)) {
        if (error.status === 404) {
            return (
                <div className="min-h-screen flex items-center justify-center">
                    <div className="text-center">
                        <h1 className="text-4xl font-bold text-gray-800 mb-4">
                            페이지를 찾을 수 없습니다
                        </h1>
                        <p className="text-gray-600">
                            요청하신 페이지가 존재하지 않습니다.
                        </p>
                        <a
                            href="/"
                            className="mt-4 inline-block px-6 py-2 bg-blue-600 text-white rounded-lg"
                        >
                            홈으로 돌아가기
                        </a>
                    </div>
                </div>
            );
        }
    }

    return (
        <div className="min-h-screen flex items-center justify-center">
            <div className="text-center">
                <h1 className="text-4xl font-bold text-gray-800 mb-4">
                    오류가 발생했습니다
                </h1>
                <p className="text-gray-600">
                    잠시 후 다시 시도해주세요.
                </p>
                <a
                    href="/"
                    className="mt-4 inline-block px-6 py-2 bg-blue-600 text-white rounded-lg"
                >
                    홈으로 돌아가기
                </a>
            </div>
        </div>
    );
};

export default ErrorBoundary;
```

## 5. 주요 훅(Hook) 사용법

```tsx
// 네비게이션
import { useNavigate } from 'react-router-dom';
const navigate = useNavigate();
navigate('/dashboard');  // 페이지 이동
navigate(-1);           // 뒤로 가기

// URL 파라미터
import { useParams } from 'react-router-dom';
const { id } = useParams();  // /users/:id

// 쿼리 파라미터
import { useSearchParams } from 'react-router-dom';
const [searchParams, setSearchParams] = useSearchParams();
const query = searchParams.get('search');  // ?search=keyword

// 현재 위치
import { useLocation } from 'react-router-dom';
const location = useLocation();  // pathname, search, hash 등
```

## 6. 보안 라우팅 (Protected Routes)

```tsx
const ProtectedRoute: React.FC<{ children: React.ReactNode }> = ({ children }) => {
    const { isLoggedIn } = useAuth();
    const navigate = useNavigate();

    useEffect(() => {
        if (!isLoggedIn) {
            navigate('/login', { replace: true });
        }
    }, [isLoggedIn, navigate]);

    return isLoggedIn ? children : null;
};

// 라우터에서 사용
{
    path: 'dashboard',
    element: (
        <ProtectedRoute>
            <DashboardLayout />
        </ProtectedRoute>
    ),
    children: [...]
}
```

## 7. 라우팅 모범 사례

1. **경로 상수화**
```tsx
export const ROUTES = {
    HOME: '/',
    LOGIN: '/login',
    REGISTER: '/register',
    DASHBOARD: '/dashboard',
    PROFILE: '/dashboard/profile',
} as const;
```

2. **레이아웃 컴포넌트 분리**
- 각 섹션별로 별도의 레이아웃 컴포넌트 생성
- 공통 UI 요소는 상위 레이아웃에서 관리

3. **라우트 그룹화**
- 기능이나 접근 권한별로 라우트 그룹화
- 관련된 라우트들은 동일한 레이아웃 공유

4. **지연 로딩 (Code Splitting)**
```tsx
import { lazy, Suspense } from 'react';

const Dashboard = lazy(() => import('./pages/Dashboard'));

// 라우터에서 사용
{
    path: 'dashboard',
    element: (
        <Suspense fallback={<LoadingSpinner />}>
            <Dashboard />
        </Suspense>
    )
}
```