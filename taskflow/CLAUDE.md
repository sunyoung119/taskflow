# TaskFlow 프로젝트 컨텍스트
- TDD 기반

## 기술 스택 (반드시 준수)
- 백엔드: Hono + Drizzle ORM + SQLite + Zod
- 인증: JWT + bcryptjs
- 테스트: Vitest + Supertest 

## 코드 스타일
- TypeScript strict 모드
- 함수형 스타일 선호
- 에러는 { error: string } 형식으로 반환
- 모든 입력은 Zod로 검증

## API 응답 형식
- 성공: { data: T } 또는 { user: T, token: string }
- 에러: { error: string }

## 파일 구조
- src/routes/*.ts: API 라우트
- src/db/schema.ts: Drizzle 스키마
- src/middleware/auth.ts: 인증 미들웨어
- tests/*.test.ts: 테스트 파일

## 중요 규칙
- 비밀번호는 절대 응답에 포함하지 않음
- 인증이 필요한 API는 authMiddleware 적용
- 테스트 파일의 expect 구문을 그대로 충족해야 함
