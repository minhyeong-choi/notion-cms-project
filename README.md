# 개인 개발 블로그

Notion을 CMS로 활용한 개인 기술 블로그입니다. Notion에서 글을 작성하면 자동으로 블로그에 반영됩니다.

## 기술 스택

- **Framework**: Next.js 15.5.3 (App Router + Turbopack)
- **Language**: TypeScript 5
- **CMS**: Notion API (`@notionhq/client`)
- **Styling**: Tailwind CSS v4 + shadcn/ui
- **Icons**: Lucide React
- **Deployment**: Vercel

## 주요 기능

- Notion 데이터베이스 기반 블로그 글 관리
- 글 목록 및 상세 페이지
- 카테고리별 필터링
- 키워드 검색
- 반응형 디자인

## 시작하기

### 사전 준비

1. [Notion Integration](https://www.notion.so/my-integrations) 생성 후 API 키 발급
2. Notion 데이터베이스 생성 및 Integration 연결

### 환경 변수 설정

`.env.local` 파일을 생성하고 아래 값을 설정합니다.

```env
NOTION_API_KEY=your_notion_api_key
NOTION_DATABASE_ID=your_notion_database_id
```

### Notion 데이터베이스 구조

| 필드 | 타입 | 설명 |
|------|------|------|
| Title | title | 글 제목 |
| Category | select | 카테고리 |
| Tags | multi_select | 태그 |
| Published | date | 발행일 |
| Status | select | 초안 / 발행됨 |

### 설치 및 실행

```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 확인합니다.

### 빌드

```bash
npm run build
npm run start
```

## 개발 명령어

```bash
npm run dev        # 개발 서버 실행 (Turbopack)
npm run build      # 프로덕션 빌드
npm run check-all  # 타입 체크 + 린트 + 포맷 검사
```

## 문서

- [PRD (프로젝트 요구사항)](./docs/PRD.md)

## 배포

Vercel에 연결하고 환경 변수를 설정하면 자동 배포됩니다.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)
