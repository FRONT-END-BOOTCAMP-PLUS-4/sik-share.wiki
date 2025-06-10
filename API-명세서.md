## 회원/인증

| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|---|----|---|-----|------|
| 인증 | 로그인 |`POST`| /api/auth/[…nextauth] | next auth 사용, 소셜 로그인 |
| 회원 | 회원가입 |`POST`| /api/users/singup | |
| | 회원가입 여부 확인 |`POST`| /api/users/exist | |
| | 회원 정보 조회 |`GET`| /api/users?id={publicId} | `publicId` : 6자리 숫자, string |
| | 회원 정보 수정 |`POST`| /api/users/update | |
| | 회원 동네 정보 수정 |`POST`| /api/users/update/address | |
| | 참여 내역 조회 | `POST`| /api/users/participations?<br/>publicId=${publicId}&status=${currentTab}&<br/>page=${page}&itemsPerPage=${itemsPerPage}| `publicId` : 6자리 숫자, string <br/> `currentTab` : `share` or `group-buy` <br/> `page`,`itemsPerPage` : number |
