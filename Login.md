# 로그인

- `npm install ioredis` : Redis와 상호작용을 위해 server 폴더 경로에 설치합니다. 
- `express-socket.io-session` : Express.js 세션을 Socket.IO와 통합합니다. 관리하는 세션을 Socket.IO에서도 사용할 수 있게 해주며, WebSocket 연결에서도 인증과 세션관리를 할 수 있게 합니다. 

## URL 구조
| app:accounts  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|-------------|-----------------|------------------|------------------|
| /api/auth/login        | POST        | 로그인          |                 |                  |
| /api/auth/logout       | POST        | 로그아웃        | ✅                |                  |
| /api/admin/warning-count     | GET         | 경고 횟수 조회     | ✅                |                  |
| status/       | GET         | 로그인 상태 확인|                  |                  |