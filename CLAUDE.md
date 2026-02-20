# CLAUDE.md

이 파일은 이 저장소에서 작업하는 Claude Code (claude.ai/code)에게 제공되는 가이드입니다.

## 명령어

```bash
npm run dev          # 개발 서버 시작
npm run build        # 프로덕션 빌드
npm run start        # 프로덕션 서버 실행
npm run lint         # ESLint 실행
npm run typecheck    # TypeScript 타입 검사 (tsc --noEmit)
npm run format       # Prettier 포맷팅 적용
npm run format:check # Prettier 포맷 검사
```

테스트 프레임워크는 설정되어 있지 않습니다.

## 코드 품질 도구

### Prettier

`.prettierrc`로 설정됨. `prettier-plugin-tailwindcss`가 포함되어 Tailwind 클래스를 자동 정렬합니다.
`cn()`, `cva()`, `clsx()` 함수 내부의 클래스도 정렬 대상입니다.

### ESLint

`eslint.config.mjs` (ESLint 9 Flat Config). `next/core-web-vitals` + `next/typescript` + `eslint-config-prettier` 적용.

### Git Hooks (Husky)

- **pre-commit**: lint-staged 실행 (ESLint --fix + Prettier)
- **commit-msg**: commitlint로 커밋 메시지 형식 검사

### 커밋 메시지 규칙 (Conventional Commits)

`commitlint.config.ts`로 설정됨. 허용 타입:

| 타입       | 용도                       |
| ---------- | -------------------------- |
| `feat`     | 새 기능                    |
| `fix`      | 버그 수정                  |
| `docs`     | 문서 변경                  |
| `style`    | 코드 포맷 (로직 변경 없음) |
| `refactor` | 리팩토링                   |
| `perf`     | 성능 개선                  |
| `test`     | 테스트 추가/수정           |
| `build`    | 빌드 시스템 변경           |
| `ci`       | CI 설정 변경               |
| `chore`    | 기타 유지보수              |
| `revert`   | 커밋 되돌리기              |

예시: `feat: add user profile page`, `fix: resolve session timeout`

## 아키텍처 개요

**Next.js 15 App Router** 기반 스타터 킷으로, **Supabase** 인증을 사용합니다. `@supabase/ssr` 패키지를 통해 서버와 클라이언트 양쪽에서 쿠키 기반 세션을 관리합니다.

### 디렉토리 구조

- `app/` — App Router 페이지 및 레이아웃
  - `app/auth/` — 인증 관련 라우트: login, sign-up, forgot-password, update-password, confirm (OTP 처리), error
  - `app/protected/` — 인증이 필요한 라우트; 네비게이션/푸터가 포함된 별도 레이아웃 사용
  - `app/page.tsx` — 공개 랜딩 페이지
- `components/` — React 컴포넌트
  - `components/ui/` — shadcn/ui 기본 컴포넌트 (Button, Card, Input 등)
  - 인증 폼 컴포넌트: `login-form.tsx`, `sign-up-form.tsx`, `forgot-password-form.tsx`, `update-password-form.tsx`
- `lib/` — 유틸리티 및 설정
  - `lib/supabase/client.ts` — 브라우저용 Supabase 클라이언트 (Client Components에서 사용)
  - `lib/supabase/server.ts` — 서버용 Supabase 클라이언트 (Server Components, Server Actions, Route Handlers에서 사용)
  - `lib/utils.ts` — `cn()` 헬퍼 함수 및 `hasEnvVars` 체크
- `docs/guides/` — 개발 가이드 문서 (아래 참고)

### Supabase 클라이언트 사용법

컨텍스트에 맞는 클라이언트를 반드시 구분해서 사용하세요:

```typescript
// Server Components, Server Actions, Route Handlers에서:
import { createClient } from "@/lib/supabase/server";
const supabase = await createClient(); // 주의: await 필수

// Client Components에서:
import { createClient } from "@/lib/supabase/client";
const supabase = createClient(); // 동기 호출
```

**중요:** 서버 클라이언트를 전역 변수에 저장하지 마세요 — 요청마다 새 인스턴스를 생성해야 합니다 (Fluid compute 호환성 필수 조건).

### 인증 흐름

1. Supabase Auth를 통한 이메일/비밀번호 인증
2. OTP 이메일 인증 — `app/auth/confirm/route.ts`에서 처리 (`supabase.auth.verifyOtp()` 호출하는 GET 라우트)
3. `app/protected/` 라우트는 인증 필요 — Supabase 세션 확인으로 접근 제어
4. `.env.local`에 필요한 환경 변수:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (새로운 publishable 키와 기존 anon 키 모두 사용 가능)

### 주요 패턴

**Server Components 우선** — 상태, 이펙트, 이벤트 핸들러가 필요할 때만 `'use client'`를 추가하세요.

**Next.js 15 async params** — `params`와 `searchParams`는 Promise입니다:

```typescript
export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
}
```

**경로 별칭** — 모든 import에 `@/`를 사용하세요 (프로젝트 루트로 매핑됨):

```typescript
import { Button } from "@/components/ui/button";
import { cn } from "@/lib/utils";
```

**스타일링** — TailwindCSS + shadcn/ui (new-york 스타일). 조건부 클래스 조합에는 `@/lib/utils`의 `cn()`을 사용하세요. 다크모드 지원을 위해 하드코딩된 색상 대신 시맨틱 색상 토큰(`bg-background`, `text-foreground`, `text-muted-foreground`)을 사용하세요.

**파일 네이밍** — 파일명은 kebab-case (`login-form.tsx`), 컴포넌트 export는 PascalCase (`export function LoginForm()`).

## 개발 가이드

`docs/guides/`에 상세 가이드가 있습니다:

- `nextjs-15.md` — Next.js 15 패턴, Server Components, 비동기 API, 캐싱
- `component-patterns.md` — 컴포넌트 설계 패턴 (컴포지션, CVA를 활용한 variants, Server/Client 경계)
- `styling-guide.md` — Tailwind + shadcn/ui 컨벤션, 다크모드, 색상 시스템
- `forms-react-hook-form.md` — React Hook Form + Zod + Server Actions 폼 패턴 (패키지 미설치 상태)
- `project-structure.md` — 파일/폴더 네이밍 컨벤션 및 구조 규칙
