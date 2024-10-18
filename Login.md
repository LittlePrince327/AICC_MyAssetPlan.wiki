# 로그인
## Redis 
<table>
  <tr>
    <td style="vertical-align: top; padding-right: 20px;">
      <img src="https://github.com/user-attachments/assets/0a67dda1-1a26-4e16-b728-94736eb6a458" alt="Redis 이미지" width="200"/>
    </td>
    <td style="vertical-align: top;">
      <ul>
        <li>서버에 세션을 저장하면 단일 서버에서만 세션이 유지되기 때문에 <strong>서버 수평 확장</strong>과 <strong>확장성</strong>을 위해 Redis를 사용했습니다.</li>
        <li>Redis를 사용하면 여러 서버가 하나의 <strong>중앙 집중식 세션 저장소</strong>를 공유할 수 있어, 서버 간의 세션 동기화 문제를 해결할 수 있습니다.</li>
        <li>Redis는 <strong>메모리 기반</strong>이기 때문에 매우 빠른 속도로 세션 데이터를 읽고 쓸 수 있으며, 성능 향상에 큰 기여를 합니다.</li>
        <li>서버가 재시작되더라도 Redis에 저장된 세션 데이터를 통해 세션이 유지될 수 있습니다.</li>
      </ul>

      <h3 style="margin-top: 20px;">Redis 설치 및 설정</h3>
      <ul style="background-color: #f5f5f5; padding: 15px; border-radius: 8px;">
        <li><code>npm install ioredis</code>: Redis와 상호작용을 위해 <code>ioredis</code> 패키지를 설치합니다.</li>
        <li><code>express-socket.io-session</code>: Express.js의 세션을 <code>Socket.IO</code>와 통합하여, WebSocket에서도 세션 관리를 할 수 있도록 도와줍니다.</li>
      </ul>
    </td>
  </tr>
</table>


## URL 구조
| app:accounts  | HTTP Method | 설명            | 로그인 권한 필요 | 관리자 권한 필요 |
|---------------|-------------|-----------------|------------------|------------------|
| /api/auth/login        | POST        | 로그인          |                 |                  |
| /api/auth/logout       | POST        | 로그아웃        | ✅                |                  |
| /api/admin/warning-count     | GET         | 경고 횟수 조회     | ✅                |                  |

## 로그인 세부 절차 
### Client Side
1. 사용자가 아이디인 이메일과 비밀번호를 입력합니다. 
2. 로그인 버튼을 통해 입력한 데이터가 POST 요청으로 전달됩니다. 
3. 서버로부터 온 응답에 따라 로그인 성공, 실패로 이어집니다.

### Server Side
1. `/login` 엔드포인트로부터 로그인 요청을 받습니다. 
2. 입력값을 Database에 저장된 정보와 비교합니다. 
3. 일치할 경우 서버는 사용자를 인증하고, 일치하지 않을 경우 로그인 실패로 이어지도록 합니다.
4. 사용자가 인증되면 세션을 생성하고 Redis에 저장합니다. 
5. 서버는 세션ID를 Client에 전달하며, Client는 세션ID를 쿠키에 저장하여 이후 요청 시 인증에 사용합니다. 

