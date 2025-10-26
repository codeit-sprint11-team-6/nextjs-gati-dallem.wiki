# Git Wiki: 접근제한 설정

Next.js App Router를 사용하여 사용자 권한에 따른 페이지 접근을 제어합니다. 로그인해야 접근 가능한 페이지와 로그인하지 않은 경우 접근 가능한 페이지를 구분하기 위해 **미들웨어**, **라우트 그룹**, **API 클라이언트**를 활용한 다층 접근제한 시스템을 구축했습니다.

## 1. 미들웨어 기반 접근제한

### `src/middleware.ts`

```typescript
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const isLoggedIn = request.cookies.has("loggedIn");

  // 비로그인 상태에서 마이페이지 접근 막음
  return request.nextUrl.pathname.startsWith("/my") && !isLoggedIn
    ? NextResponse.redirect(new URL("/signin", request.url))
    : NextResponse.next();
}

export const config = {
  matcher: ["/signin", "/signup", "/profile", "/meetings", "/favorite/", "/my"],
};
```

**특징:**
- **서버 사이드**에서 쿠키 기반으로 로그인 상태 확인
- **비로그인 시** `/my` 경로 접근 시 `/signin`으로 리다이렉트
- **성능 최적화**를 위해 특정 경로만 매칭

## 2. 라우트 그룹 기반 구조

### 폴더 구조
```
src/app/
├── (auth)/          # 인증 관련 페이지 (로그인, 회원가입)
│   ├── layout.tsx
│   ├── signin/
│   └── signup/
├── (app)/           # 인증된 사용자 전용 페이지
│   ├── my/          # 마이페이지 (로그인 필수)
│   ├── meetings/    # 모임 관련 페이지
│   └── reviews/     # 리뷰 페이지
└── layout.tsx       # 루트 레이아웃
```

### `src/app/(auth)/layout.tsx`

```typescript
export default function AuthLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="box-border min-h-[calc(100dvh-49px)] bg-[#F6F7F9] px-6 py-12">
      <div className="mx-auto flex min-h-full max-w-[1200px] items-center px-6 py-12">
        <div className="w-full">{children}</div>
      </div>
    </div>
  );
}
```

## 3. API 클라이언트 기반 접근제한

### `src/apis/_client.ts`

```typescript
export class ApiClient {
  private async _request<T>(path: string, options: ReqOptionsType<T> = {}): Promise<T> {
    // ... 요청 처리 로직

    if (resp.status === 401 && !/\/auths\/(signin|signup)/.test(path)) {
      try {
        await authActions.clear();
      } catch {}
      if (typeof window !== "undefined") {
        const redirect = encodeURIComponent(
          window.location.pathname + window.location.search + window.location.hash,
        );
        window.location.replace(`/signin?redirect=${redirect}`);
      }
      return Promise.reject(new HttpApiError(401, uiMsg, code, parameter));
    }
    // ... 나머지 에러 처리
  }
}
```

**특징:**
- **401 응답 시** 자동으로 로그아웃 처리
- **현재 페이지 URL**을 쿼리 파라미터로 저장하여 로그인 후 복귀
- **인증 관련 API**는 401 리다이렉트 제외

## 4. 토큰 기반 인증 시스템

### `src/utils/auth/token.store.ts`

```typescript
export const tokenStore = {
  get: () => (typeof window === "undefined" ? null : localStorage.getItem(ACCESS_TOKEN_KEY)),
  set(token?: string | null) {
    if (typeof window === "undefined") return;
    const prev = localStorage.getItem(ACCESS_TOKEN_KEY);
    if (!token) localStorage.removeItem(ACCESS_TOKEN_KEY);
    else localStorage.setItem(ACCESS_TOKEN_KEY, token);
    if ((prev ?? null) !== (token ?? null)) notify();
  },
  clear() {
    if (typeof window === "undefined") return;
    const had = localStorage.getItem(ACCESS_TOKEN_KEY);
    localStorage.removeItem(ACCESS_TOKEN_KEY);
    if (had !== null) notify();
  },
};
```

### `src/hooks/auths/useAuthToken.ts`

```typescript
export function useAuthToken() {
  const [token, setToken] = useState<string | null>(
    typeof window !== "undefined" ? localStorage.getItem(ACCESS_TOKEN_KEY) : null,
  );

  useEffect(() => {
    if (typeof window === "undefined") return;

    const read = () => {
      const next = localStorage.getItem(ACCESS_TOKEN_KEY);
      setToken((prev) => (prev === next ? prev : next));
    };

    const onChanged = () => read();
    const onStorage = (e: StorageEvent) => {
      if (e.key === ACCESS_TOKEN_KEY) read();
    };

    window.addEventListener(AUTH_TOKEN_CHANGED, onChanged as EventListener);
    window.addEventListener("storage", onStorage);

    read();

    return () => {
      window.removeEventListener(AUTH_TOKEN_CHANGED, onChanged as EventListener);
      window.removeEventListener("storage", onStorage);
    };
  }, []);

  return token;
}
```

## 5. 컴포넌트 레벨 접근제한

### Header 컴포넌트

```typescript
export default function Header({ favoriteCount = 0, logoAltText }: HeaderProps) {
  const token = useAuthToken();
  const isAuthed = !!token;

  const q = useAuthUser<UserProfile | null>({
    enabled: isAuthed,
    retry: 0,
    refetchOnWindowFocus: false,
    refetchOnMount: "always",
    staleTime: 0,
    queryKey: [...authQueryKeys.me(), token ?? "no-token"],
  });

  const { data: me, isLoading, isFetching, isSuccess, isError, isStale } = q;

  const navigationItems: NavigationItem[] = [
    { label: "모임 찾기", href: "/meetings", isActive: pathname === "/meetings" },
    ...(isAuthed
      ? [{ label: "찜한 모임", href: "/favorites", isActive: pathname === "/favorites" }]
      : []),
    { label: "모든 리뷰", href: "/reviews", isActive: pathname === "/reviews" },
  ];

  // ... 나머지 렌더링 로직
}
```

### ProfileCard 컴포넌트

```typescript
export default function ProfileCard() {
  const user = useAuthStore(selectUser);
  const { overlay } = useOverlay();

  function handleClickEdit() {
    overlay(<ProfileUpdateModal />);
  }

  if (!user) return <ProfileCardSkeleton />;
  
  return (
    <section className="bg-gradient-purple-pink-100 rounded-3xl">
      {/* 프로필 UI */}
    </section>
  );
}
```

## 6. 전역 인증 하이드레이션

### `src/app/GlobalAuthHydrator.tsx`

```typescript
export default function GlobalAuthHydrator() {
  const user = useAuthStore(selectUser);

  useEffect(() => {
    const hydrateOnce = async () => {
      const token = tokenStore.get();

      if (!token) {
        await authActions.clear();
        return;
      }

      if (user) return;

      await authActions.hydrateUser(getAuthUser);
    };

    hydrateOnce();
    const dispose = onTokenChange(hydrateOnce);
    return dispose;
  }, [user]);

  return null;
}
```

## 7. 주요 특징

### 🔐 **다층 보안**
- **미들웨어**: 서버 사이드 접근제한
- **라우트 그룹**: 폴더 구조 기반 권한 분리
- **API 클라이언트**: 401 응답 시 자동 리다이렉트
- **컴포넌트**: UI 레벨 접근제한

### ⚡ **성능 최적화**
- **토큰 기반** 즉시 인증 상태 판단
- **선택적 구독**으로 불필요한 리렌더링 방지
- **캐시 전략**으로 중복 API 호출 방지

### 🔄 **상태 동기화**
- **다중 탭** 토큰 변경 감지
- **커스텀 이벤트**로 실시간 상태 동기화
- **자동 하이드레이션**으로 사용자 정보 복원

### 🛡️ **에러 처리**
- **401 응답** 시 자동 로그아웃
- **토큰 만료** 시 안전한 상태 정리
- **네트워크 에러** 시 fallback 처리

이 구조를 통해 **React Router**의 PrivateRoutes 대신 **Next.js App Router**의 강력한 접근제한 시스템을 구축했습니다!