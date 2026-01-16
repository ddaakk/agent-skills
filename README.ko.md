# Agent Skills

[English](README.md) | **한국어** | [中文](README.zh.md) | [日本語](README.ja.md)

---

AI 코딩 에이전트를 위한 스킬 모음입니다. 스킬은 에이전트의 기능을 확장하는 패키지화된 지침과 스크립트입니다.

스킬은 [Agent Skills](https://agentskills.io/) 형식을 따릅니다.

> **참고:** 이 저장소는 [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)에서 fork하여 React.js 전용 프로젝트에 맞게 커스터마이징했습니다.

## 원본 대비 변경 사항

이 fork는 react-best-practices 스킬에서 Next.js 관련 내용을 제거했습니다. Next.js 없이 순수 React.js만 사용하는 팀의 경우, 프레임워크 패턴이 혼재되어 있으면 AI 에이전트가 일관성 없는 코드를 생성할 수 있습니다.

| 원본 패턴 | 변환 후 |
|----------|--------|
| `next/dynamic` | `React.lazy()` + `Suspense` |
| Next.js `optimizePackageImports` | Vite 플러그인 (`vite-plugin-optimize-barrel-imports`) |
| Next.js `after()` API | `on-finished` 패키지 / Express 이벤트 패턴 |

**LLM 관점에서 이점:**
- 불필요한 프레임워크 패턴 없이 깔끔한 컨텍스트
- 더 일관된 코드 생성
- "Next.js 사용하지 마세요" 같은 조건부 지시 불필요

## 사용 가능한 스킬

### react-best-practices

Vercel 엔지니어링팀의 React 성능 최적화 가이드라인입니다. 8개 카테고리에 걸쳐 40개 이상의 규칙이 영향도별로 우선순위가 지정되어 있습니다.

**사용 시점:**
- 새로운 React 컴포넌트 작성 시
- 데이터 페칭 구현 시 (클라이언트 또는 서버 사이드)
- 성능 이슈 코드 리뷰 시
- 번들 크기 또는 로드 시간 최적화 시

**포함된 카테고리:**
- 워터폴 제거 (Critical)
- 번들 크기 최적화 (Critical)
- 서버 사이드 성능 (High)
- 클라이언트 사이드 데이터 페칭 (Medium-High)
- 리렌더 최적화 (Medium)
- 렌더링 성능 (Medium)
- JavaScript 마이크로 최적화 (Low-Medium)

### web-design-guidelines

웹 인터페이스 모범 사례 준수 여부를 확인하는 UI 코드 리뷰 도구입니다. 접근성, 성능, UX를 다루는 100개 이상의 규칙으로 코드를 검사합니다.

**사용 시점:**
- "내 UI 검토해줘"
- "접근성 확인해줘"
- "디자인 감사해줘"
- "UX 검토해줘"
- "모범 사례에 맞는지 사이트 확인해줘"

**포함된 카테고리:**
- 접근성 (aria-labels, 시맨틱 HTML, 키보드 핸들러)
- 포커스 상태 (가시적 포커스, focus-visible 패턴)
- 폼 (자동완성, 유효성 검사, 오류 처리)
- 애니메이션 (prefers-reduced-motion, compositor 친화적 변환)
- 타이포그래피 (스마트 따옴표, 말줄임표, tabular-nums)
- 이미지 (크기 지정, 지연 로딩, alt 텍스트)
- 성능 (가상화, 레이아웃 스래싱, preconnect)
- 내비게이션 및 상태 (URL이 상태 반영, 딥링킹)
- 다크 모드 및 테마 (color-scheme, theme-color meta)
- 터치 및 인터랙션 (touch-action, tap-highlight)
- 로케일 및 i18n (Intl.DateTimeFormat, Intl.NumberFormat)

### vercel-deploy-claimable

애플리케이션과 웹사이트를 Vercel에 즉시 배포합니다. claude.ai 및 Claude Desktop에서 대화를 통해 직접 배포할 수 있도록 설계되었습니다. 배포는 "클레임 가능" - 사용자가 자신의 Vercel 계정으로 소유권을 이전할 수 있습니다.

**사용 시점:**
- "내 앱 배포해줘"
- "프로덕션에 배포해줘"
- "라이브로 올려줘"
- "배포하고 링크 줘"

**기능:**
- `package.json`에서 40개 이상의 프레임워크 자동 감지
- 미리보기 URL(라이브 사이트)과 클레임 URL(소유권 이전) 반환
- 정적 HTML 프로젝트 자동 처리
- 업로드에서 `node_modules` 및 `.git` 제외

**작동 방식:**
1. 프로젝트를 tarball로 패키징
2. 프레임워크 감지 (Vite, Astro 등)
3. 배포 서비스에 업로드
4. 미리보기 URL과 클레임 URL 반환

**출력:**
```
배포 성공!

Preview URL: https://skill-deploy-abc123.vercel.app
Claim URL:   https://vercel.com/claim-deployment?code=...
```

## 설치

```bash
npx add-skill ddaakk/agent-skills
```

## 사용법

설치 후 스킬이 자동으로 사용 가능해집니다. 에이전트가 관련 작업을 감지하면 해당 스킬을 사용합니다.

**예시:**
```
내 앱 배포해줘
```
```
이 React 컴포넌트 성능 이슈 검토해줘
```

## 스킬 구조

각 스킬에는 다음이 포함됩니다:
- `SKILL.md` - 에이전트를 위한 지침
- `scripts/` - 자동화를 위한 헬퍼 스크립트 (선택사항)
- `references/` - 지원 문서 (선택사항)

## 라이선스

MIT
