# 로그인
## Redis 
| ![Redis 이미지](https://github.com/user-attachments/assets/0a67dda1-1a26-4e16-b728-94736eb6a458) | 
- 서버에 세션을 저장하면 단일 서버에서만 세션이 유지되기 때문에 **서버 수평 확장**과 **확장성**을 위해 Redis를 사용했습니다. 
- Redis를 사용함으로 여러 서버가 하나의 **중앙 집중식 세션 저장소**를 공유할 수 있습니다. 
- 서버가 재시작되더라도 세션 데이터가 유지될 수 있습니다. |
|------------------|------------------|

- `npm install ioredis` : Redis와 상호작용을 위해 server 폴더 경로에 설치합니다. 
- `express-socket.io-session` : Express.js 세션을 Socket.IO와 통합합니다. 관리하는 세션을 Socket.IO에서도 사용할 수 있게 해주며, WebSocket 연결에서도 인증과 세션관리를 할 수 있게 합니다. 

## URL 구조
| app:accounts  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|-------------|-----------------|------------------|------------------|
| /api/auth/login        | POST        | 로그인          |                 |                  |
| /api/auth/logout       | POST        | 로그아웃        | ✅                |                  |
| /api/admin/warning-count     | GET         | 경고 횟수 조회     | ✅                |                  |
| status/       | GET         | 로그인 상태 확인|                  |                  |