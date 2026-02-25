<br>

Refit은 React Router v7의 **Data Mode**를 사용하여 라우팅을 구성했습니다. 이 문서에서는 모드 선택 과정부터 미들웨어, 레이아웃, 에러 처리까지 라우팅 설계 전반을 정리하였습니다.

<br>

## 1. Data Mode 선택 기준 

React Router v7은 세 가지 모드를 제공합니다.

| 모드 | 특징 |
|---|---|
| **Framework Mode** | Vite 플러그인 기반, 파일 시스템 라우팅, SSR 지원 |
| **Data Mode** | `createBrowserRouter` 기반, 미들웨어/loader 등 데이터 API 사용 가능 |
| **Declarative Mode** | `<BrowserRouter>` 기반, 기존 v6 스타일, 데이터 API 미지원 |

### 선택 근거

프로젝트 초기에 TanStack Router도 검토했지만, 팀 학습 비용과 프로젝트 일정을 고려해 React Router를 선택했습니다.  
그 위에서 모드를 결정할 때 핵심 기준은 **미들웨어 지원 여부**였습니다.

1. **Declarative Mode를 선택하지 않은 이유:**  
Refit은 인증 상태와 인터뷰 진행 상태에 따라 접근을 제어해야 하는 라우트가 많습니다. Declarative Mode에서는 데이터 API(미들웨어, loader)를 사용할 수 없어서, 인증 로직을 각 페이지 컴포넌트에 직접 넣거나 별도의 wrapper 컴포넌트를 만들어야 합니다. 이는 인증 로직이 여러 곳에 분산되는 문제를 야기할 수 있다고 판단했습니다.

2. **Framework Mode를 선택하지 않은 이유:**  
Framework Mode는 Vite 플러그인을 통한 파일 시스템 라우팅과 SSR을 제공하지만, Refit은 CSR SPA이고 SSR이 필요하지 않습니다.

3. **Data Mode를 선택한 이유:**  
`createBrowserRouter`로 라우트를 코드로 선언하면서도 미들웨어, loader 등 데이터 API를 사용할 수 있습니다. 기존 v6 사용 경험을 살리면서, 라우트 레벨에서 인증, 권한 로직을 중앙 관리할 수 있다는 점이 가장 좋았습니다.

<br>

## 2. middleware 설계 (Auth, Mobile)

### middleware의 필요성

Refit에는 두 가지 라우팅 조건이 있습니다.

1. **인증 여부**: 로그인하지 않은 사용자는 대부분의 페이지에 접근할 수 없음
2. **디바이스 감지**: 모바일 기기는 데스크톱 전용 페이지에 접근할 수 없음

이 로직을 각 페이지 컴포넌트에 넣으면 중복이 생기고, 누락 위험이 있습니다. React Router v7의 미들웨어를 사용하면 라우트 트리의 상위에서 한 번만 정의하여 모든 하위 라우트에 일괄 적용할 수 있습니다.

```tsx
const router = createBrowserRouter([
  {
    middleware: [handleAuthRouting],
    children: [ /* 모든 라우트 */ ]
  }
])
```

### Auth middleware

모든 라우트의 루트에 적용됩니다. 네비게이션이 발생할 때마다 인증 상태를 체크하고, 미인증 시 로그인 페이지로 리다이렉트합니다.

```tsx
export const handleAuthRouting = async (_args, next) => {
  // signin, signup, auth/callback, mobile 경로는 인증 없이 접근 가능
  if (isPublicRoute(path)) return next()

  const authStatus = await validateAuthOnce()
  if (authStatus !== 'authenticated') throw redirect(ROUTES.SIGNIN)

  return next()
}
```

#### 인증 확인 방법
인증 확인은 reissue를 직접 호출하지 않고, validateAuthOnce()를 통해 수행했습니다.
이 함수는 초기 인증 상태가 unknown일 때만 reissue를 실행하고, 이미 인증 상태가 확정된 경우에는 기존 상태를 즉시 반환합니다.

앱 초기 진입 시에는 라우트 가드, 레이아웃, 사용자 정보 조회 등 여러 지점에서 인증 상태 확인이 동시에 발생할 수 있기 때문에, validateAuthOnce() 내부에서 진행 중인 요청 Promise(in-flight)를 캐싱하여 동일한 reissue 요청을 공유하도록 했습니다.

```tsx
const validateAuthOnce = async (): Promise<AuthSessionStatus> => {
  const sessionStatus = getAuthSessionStatus()

  // 이미 인증 상태가 확정된 경우 재검증하지 않음
  if (sessionStatus !== 'unknown') return sessionStatus

  // 진행 중인 초기 인증 확인 요청이 있으면 재사용 (in-flight 캐시)
  if (initialAuthCheckPromise) return initialAuthCheckPromise

  initialAuthCheckPromise = (async () => {
    try {
      // reissue 및 처리 로직
      return 'authenticated' | 'signup_required' | 'unauthenticated'
    } finally {
      // 요청 완료 후 in-flight 캐시 해제
      initialAuthCheckPromise = null
    }
  })()

  return initialAuthCheckPromise
}
```

### Mobile middleware

데스크톱 전용 라우트(MainLayout, 로그인, 회원가입)에 적용됩니다. userAgent 기반으로 모바일 기기를 감지하여 /mobile로 리다이렉트합니다.

```tsx
export async function HandleMobileRouting(_args: { request: Request }, next: () => Promise<unknown>) {
  if (isMobileDevice()) {
    throw redirect(ROUTES.MOBILE)
  }
  return next()
}
```

<br>

## 3. 라우트 보호: 잘못된 인터뷰 상태로 접근했을 때

### 문제 상황

Refit의 면접 복기 플로우는 "기록 → 기록 확인 → 회고 작성"의 순차적인 단계로 구성되며, 이전 단계로 되돌아갈 수 없도록 설계되어 있습니다. 따라서 사용자가 URL을 직접 입력하더라도, 현재 진행 상태에 맞지 않는 단계의 페이지에는 접근할 수 없어야 합니다.

### 해결 방식

인터뷰의 `reviewStatus`에 따라 허용되는 라우트를 매핑하고, 현재 상태와 맞지 않는 페이지에 접근하면 올바른 페이지로 리다이렉트합니다.

| 상태 | 허용 라우트 |
|---|---|
| `NOT_LOGGED` / `LOG_DRAFT` | `/record/:id`  (녹음 페이지) |
| `QNA_SET_DRAFT` | `/record/:id/confirm` (확인 페이지) |
| `SELF_REVIEW_DRAFT` | `/retro/:id` (회고 작성) |
| `DEBRIEF_COMPLETED` | `/retro/:id/details` (회고 상세) |

각 페이지에서는 현재 인터뷰 상태가 해당 페이지와 맞는지 확인하고, 맞지 않으면 `<Navigate to={blockedRecordPath} replace />`로 리다이렉트합니다.

```tsx
function getBlockedRecordPath(
  interviewId: string | undefined,
  interviewReviewStatus: InterviewDtoInterviewReviewStatus,
): string | null {
  if (!interviewId) return null
  if (
    interviewReviewStatus === InterviewDtoInterviewReviewStatus.NOT_LOGGED ||
    interviewReviewStatus === InterviewDtoInterviewReviewStatus.LOG_DRAFT
  )
    return null

  return getInterviewNavigationPath(interviewId, interviewReviewStatus)
}
```

리다이렉트 시에는 replace를 사용하여 잘못 접근한 URL이 브라우저 히스토리에 남지 않도록 했습니다. 이를 통해 사용자가 뒤로가기를 눌렀을 때 차단된 경로로 다시 이동했다가 재리다이렉트되는 흐름을 방지할 수 있습니다. 또한 기록 회고 단계 전환 시에도 replace를 사용해 순차적인 플로우를 유지할 수 있었습니다.

### 왜 미들웨어가 아닌 컴포넌트 레벨에서 처리했는가

인터뷰 상태 기반 접근 제어를 미들웨어에서 처리하는 방법도 고려했지만, 다음과 같은 이유로 컴포넌트 레벨을 선택했습니다.
- 인터뷰 상태는 React Query로 관리되고 있어, 미들웨어에서 별도로 fetch하면 캐시와의 일관성 문제가 생깁니다.
- 미들웨어에서 처리하면 라우트 정의가 복잡해지고, 인터뷰 상태 로직이 라우터 설정과 강하게 결합됩니다.
- 각 페이지 컴포넌트에서 이미 인터뷰 데이터를 조회하고 있으므로, 그 시점에 접근 가능 여부를 판단하는 것이 자연스럽다고 판단했습니다.

<br>

## 4. 에러 바운더리 처리: 잘못된 인터뷰 ID로 접근했을 때

API 호출 시 발생하는 에러를 라우트 레벨에서 일괄 처리하였습니다.

인터뷰 관련 라우트(`/record`, `/retro`)에 `ErrorBoundary`를 설정하여, 하위 컴포넌트에서 throw된 에러를 잡아 적절한 에러 페이지로 리다이렉트합니다.

- 존재하지 않는 면접에 접근한 경우: "인터뷰가 존재하지 않습니다." 404 페이지로 이동
- 다른 사람의 면접에 접근한 경우: "접근 권한이 없습니다." 403 페이지로 이동

```tsx
{
  path: ROUTES.RECORD,
  ErrorBoundary: InterviewRouteErrorBoundary,
  children: [ /* ... */ ],
},
{
  path: ROUTES.RETRO,
  ErrorBoundary: InterviewRouteErrorBoundary,
  children: [ /* ... */ ],
},
```

```tsx
export default function InterviewRouteErrorBoundary() {
  const error = useRouteError()

  if (isForbiddenError(error)) {
    return <Navigate to={ROUTES.FORBIDDEN} replace />
  }

  if (isInterviewNotFoundError(error)) {
    return <Navigate to={ROUTES.INTERVIEW_NOT_FOUND} replace />
  }

  return <Navigate to={ROUTES.DASHBOARD} replace />
}
```

### React Query의 Suspense와 throwOnError를 이용한 에러 전파

React Query의 useSuspenseQuery는 에러를 렌더링 단계에서 ErrorBoundary로 전파하는 동작을 기본으로 가집니다.

그래서 Suspense를 사용하지 않는 쿼리에 대해서만 throwOnError를 적용하여, 라우트 레벨에서 처리할 에러(403, 404)만 선택적으로 전파하도록 구성했습니다.

```tsx
throwOnError: shouldThrowInterviewRouteError
```