## NewsTalk 개요

MAP 프로젝트는 NewsTalk(통합채팅방)페이지를 포함하고 있으며,   
사용자가 실시간으로 익명 채팅을 할 수 있는 기능을 제공합니다.   
클라이언트와 서버로 구분되어 있으며,   
Redis를 이용한 세션 관리 및 Socket.IO를 통한 실시간 통신을 지원합니다.

### 주요 기능
- 실시간 익명 채팅
  - 사용자가 채팅방에 접속할 때 익명 번호 할당
  - 메시지 전송 및 수신 Socket.IO를 통해 서버와 실시간 메시지 통
  - 메시지 자동 삭제 타이머 (24시간 후 모든 메시지 삭제)
  - 세션 기반 로그인 및 로그아웃 처리
  - 메시지 로컬 저장 로컬 스토리지에 메시지를 저장하여 새로고침해도 유지
  - Redis Pub/Sub을 통한 메시지 브로드캐스트

### API 엔드포인트
  | app  | HTTP Method | 설명            |
  |---------------|-------------|-----------------|
  | /api/user      | GET        | 로그인된 유저 정보 조회   | 
  | /api/auth/login       | POST        | 로그인 처리       |
  | /api/auth/logout     | POST         | 로그아웃 처리    |

## 클라이언트(Client)
**`NewsTalk.jsx`**: 익명 채팅 UI를 제공하는 React 컴포넌트입니다. 
사용자는 실시간 메시지를 주고받을 수 있으며, 서버로부터 익명 번호를 할당받습니다.  
**`NewsTalk.css`**: 채팅 UI를 위한 스타일이 정의되어 있습니다.

### 클라이언트 설정 (React)
#### 1. NPM 통합 설치
```
npm install socket.io-client
npm install uuid
```
#### 2. Socket.IO 클라이언트 초기화
```
import io from 'socket.io-client';
const socket = io(`${process.env.REACT_APP_API_URL}`, {
  withCredentials: true,
});
```

## 서버(Server)
**`app.js`**: 서버의 메인 파일로, Express 기반의 서버 설정을 포함하고 있으며,  
Socket.IO와 Redis Pub/Sub을 이용하여 실시간 채팅 기능을 구현합니다.  
**`socket.io`**: 클라이언트와 서버 간의 실시간 통신을 관리하며,  
사용자가 채팅방에 접속할 때 익명 번호를 할당하고 메시지를 주고받습니다.  
ioredis: Redis를 사용하여 세션을 관리하고 Pub/Sub을 통한 메시지 브로드캐스트를 처리합니다.

### 서버 설정 (Express + Redis + Socket.IO)
#### 1. NPM 통합 설치
```
npm install express
npm install ioredis
npm install socket.io
npm install express-session
```
#### 2. Redis 설정
```
const redisClient = new Redis({
  host: process.env.REDIS_HOST,
  port: process.env.REDIS_PORT,
});
```
