# Chapter 03: API 테스트 작성

## 학습 목표

- 🔴 **Red Phase** 실습: 실패하는 테스트 먼저 작성
- 인증(Auth) API 테스트 설계
- Task CRUD API 테스트 설계

## 파일 구조

```
03-API통합테스트/
├── src/
│   └── index.ts          # Hono 앱 (빈 스켈레톤)
└── tests/
    ├── auth.test.ts      # 인증 API 테스트
    └── tasks.test.ts     # Task API 테스트
```

## 핵심 개념: Red Phase

이 단계에서는 **구현 없이 테스트만 작성**합니다.

```bash
$ npm test

 FAIL  tests/auth.test.ts
  POST /api/auth/register
    ✕ 새 사용자를 등록하고 토큰을 반환한다
  POST /api/auth/login
    ✕ 올바른 자격증명으로 로그인하면 토큰을 반환한다
```

> 테스트가 실패해야 정상입니다! (Red Phase)

## 테스트 파일 설명

### auth.test.ts

```typescript
describe('POST /api/auth/register', () => {
  it('새 사용자를 등록하고 토큰을 반환한다', async () => {
    const res = await app.request('/api/auth/register', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        email: 'new@test.com',
        password: 'password123',
      }),
    });

    expect(res.status).toBe(201);
    expect(await res.json()).toHaveProperty('token');
  });
});
```

**테스트하는 것**:
- 회원가입 성공 → 201 + 토큰 반환
- 로그인 성공 → 200 + 토큰 반환

### tasks.test.ts

```typescript
describe('POST /api/tasks', () => {
  it('인증된 사용자가 새 태스크를 생성한다', async () => {
    const res = await app.request('/api/tasks', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${authToken}`,
      },
      body: JSON.stringify({ title: '새 태스크' }),
    });

    expect(res.status).toBe(201);
    expect(task.status).toBe('pending');
  });
});
```

**테스트하는 것**:
- 태스크 생성 → 201 + 기본 상태 'pending'
- 태스크 조회 → 200 + 배열 반환
- 태스크 수정/삭제

## 실습 가이드

### 1. 테스트 실행 (모두 실패해야 함)

```bash
npm test
```

### 2. 테스트 코드 분석

각 테스트가 **무엇을 검증**하는지 파악하세요:
- 어떤 HTTP 메서드와 경로?
- 어떤 요청 데이터?
- 어떤 응답을 기대?

## TDD 포인트

| 질문 | 답변 |
|------|------|
| 왜 실패하는 테스트를 먼저? | 테스트가 실제로 동작하는지 확인 |
| 왜 구현 전에 테스트? | 요구사항을 명확하게 정의 |
| AI에게 어떤 도움? | 테스트가 "무엇을 만들어야 하는지" 명세 |

## 다음 단계

→ [04-Claude-Code활용](../04-Claude-Code활용/)에서 Claude Code로 DB 스키마를 구현합니다.
