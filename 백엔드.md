## API 명세서
- SwaggerHub: https://app.swaggerhub.com/apis/none-fa9/Todo_List/1.0.0#/

## 백엔드 라우터 구조
| 기능 | Method | 경로 | 설명 |
|------|---------|------|------|
| 회원가입 | POST | `/api/auth/signup` | 새 사용자 등록 |
| 로그인 | POST | `/api/auth/login` | 사용자 인증 |
| 할 일 전체 조회 | GET | `/api/todos` | 모든 할 일 가져오기 |
| 할 일 추가 | POST | `/api/todos` | 새 할 일 생성 |
| 할 일 수정 | PATCH | `/api/todos/:todoId` | 할 일 수정 |
| 완료 상태 변경 | PATCH | `/api/todos/:todoId/complete` | 완료 상태 토글 |
| 삭제 | DELETE | `/api/todos/:todoId` | 할 일 삭제 |