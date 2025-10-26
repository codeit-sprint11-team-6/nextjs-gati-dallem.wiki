현재 프로젝트의 Zustand 상태관리 부분을 확인해서 Git Wiki에 작성해보겠습니다!


[5 tools called]

이제 Git Wiki에 작성할 Zustand 상태관리 부분을 작성해보겠습니다!

# Git Wiki: Zustand를 통한 상태관리 및 유지

새로고침 시에도 로그인 상태를 유지하기 위해 **Zustand**와 **persist 미들웨어**를 사용해 로컬 스토리지에 저장하고 받아오는 방식을 채택했습니다.

## 1. AuthStore 구조

### `src/store/authStore.ts`

```typescript
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";
import type { AuthUser } from "@/types/auth";
import { deleteCookie, setCookie } from "@/utils/next-cookie";
import { tokenStore } from "@/utils/auth/token.store";

type AuthState = {
  user: AuthUser | null;
  isAuthenticated: boolean;
  actions: {
    setToken: (token?: string | null) => void;
    setUser: (user: AuthUser | null) => void;
    clear: () => Promise<void>;
    hydrateUser: (fetcher: () => Promise<AuthUser | null>) => Promise<void>;
  };
};

const STORAGE_KEY = "auth-store";

export const useAuthStore = create<AuthState>()(
  persist(
    (set, get) => ({
      user: null,
      isAuthenticated: false,
      actions: {
        setToken: (token) => {
          if (token) tokenStore.set(token);
          else tokenStore.clear();
          const has = !!tokenStore.get();
          set((s) => ({ ...s, isAuthenticated: has }));
        },
        setUser: (user) => {
          set((s) => ({ ...s, user, isAuthenticated: !!tokenStore.get() }));
        },
        clear: async () => {
          await deleteCookie("loggedIn");
          tokenStore.clear();
          set({ user: null, isAuthenticated: false });
        },
        hydrateUser: async (fetcher) => {
          const token = tokenStore.get();
          if (!token) return;
          try {
            const me = await fetcher();
            if (!me) {
              await get().actions.clear();
              return;
            }
            set((s) => ({ ...s, user: me, isAuthenticated: true }));
            await setCookie("loggedIn", new Date().getTime().toString());
          } catch (e) {
            await get().actions.clear();
          }
        },
      },
    }),
    {
      name: STORAGE_KEY,
      version: 2,
      storage: createJSONStorage(() => localStorage),
      partialize: (s) => ({ user: s.user }) as Partial<AuthState>,
    },
  ),
);
```

## 2. 토큰 관리 시스템

### `src/utils/auth/token.store.ts`

```typescript
export const ACCESS_TOKEN_KEY = "access_token" as const;
export const AUTH_TOKEN_CHANGED = "auth:token_changed" as const;

const notify = () => {
  if (typeof window !== "undefined") {
    window.dispatchEvent(new Event(AUTH_TOKEN_CHANGED));
  }
};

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

## 3. 토큰 변경 감지 훅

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

## 4. 전역 인증 하이드레이션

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

## 5. 컴포넌트에서 사용 예시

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
  // ... 나머지 로직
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

## 6. 주요 특징

### 🔄 **상태 지속성**
- **Zustand persist** 미들웨어로 새로고침 시에도 로그인 상태 유지
- **user 정보만** 로컬스토리지에 저장 (토큰은 별도 관리)
- **버전 관리**로 스키마 변경 시 안전한 마이그레이션

### 🔐 **토큰 관리**
- **토큰과 사용자 정보 분리** 관리
- **커스텀 이벤트**로 토큰 변경 감지
- **다중 탭 동기화** 지원

### ⚡ **성능 최적화**
- **선택적 구독**으로 불필요한 리렌더링 방지
- **토큰 기반 인증**으로 즉시 로그인 상태 판단
- **하이드레이션 최적화**로 중복 API 호출 방지

### 🛡️ **에러 처리**
- **401 응답 시 자동 로그아웃**
- **토큰 만료 시 상태 정리**
- **네트워크 에러 시 안전한 fallback**

이 구조를 통해 **Recoil** 대신 **Zustand**를 사용하여 더 가벼우면서도 강력한 상태관리 시스템을 구축했습니다!