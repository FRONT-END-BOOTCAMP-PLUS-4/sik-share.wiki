## 회원/인증

| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
| 인증 | 로그인 |`POST`| /api/auth/[…nextauth] | next auth 사용, 소셜 로그인 |
| 회원 | 회원가입 |`POST`| /api/users/singup | |
| | 회원가입 여부 확인 |`POST`| /api/users/exist | |

<br/>

## 나의 식샤 (마이페이지)
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
| 회원 | 회원 정보 조회 |`GET`| /api/users?id={publicId} | `publicId` : 6자리 숫자, string |
| | 회원 정보 수정 |`POST`| /api/users/update | |
| | 회원 동네 정보 수정 |`POST`| /api/users/update/address | |
| 내역 | 참여 내역 조회 | `POST`| /api/users/participations?<br/>publicId=${publicId}&status=${currentTab}&<br/>page=${page}&itemsPerPage=${itemsPerPage}| `publicId` : 6자리 숫자, string <br/> `currentTab` : `share` or `group-buy` <br/> `page`,`itemsPerPage` : number |

<br/>

## 채팅
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
| 채팅 | 채팅방 목록 조회 | `GET` | /api/chat/list | |
|     | 나눔 채팅방 메세지 불러오기 | `GET` | /api/chat/[chatId]/shares | `chatId`는 채팅방 번호 입니다 |
|     | 나눔 예약 | `PATCH` | /api/chat/[chatId]/shares/confirm | |
|     | 나눔 완료 | `PATCH` | /api/chat/[chatId]/shares/complete | |
|     | 같이 장보기 채팅방 메세지 불러오기 | `GET` | /api/chat/[chatId]/together | `chatId`는 채팅방 번호 입니다 |
|     | 같이 장보기 완료 | `PATCH` | /api/chat/[chatId]/together/complete | |

<br/>

## 동네지도
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
|동네 지도|클러스터 조회|`GET`|/api/map||
||나눔 리스트 조회|`GET`|/api/map/share||
||같이 장보기 리스트 조회|`GET`|/api/map/group-buy||

<br />

## 나눔
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
|나눔|등록|`POST`|/api/shares||
||상세 조회|`GET`|/api/shares/{shareId}||
||수정|`PATCH`|/api/shares/{shareId}||
||삭제|`DELETE`|/api/shares/{shareId}||
||수정 폼 데이터 조회|`GET`|/api/shares/{shareId}/edit||
||전체 조회|`GET`|/api/shares/count||
||참여하기|`POST`|/api/join||
||나눔 항목 조회|`GET`|/api/share-items||


<br />

## 같이 장보기
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
|같이 장보기|등록|`POST`|/api/group-buys||
||상세 조회|`GET`|/api/group-buys/{groupBuyId}||
||수정|`PATCH`|/api/group-buys/{groupBuyId}||
||삭제|`DELETE`|/api/group-buys/{groupBuyId}||
||수정 폼 데이터 조회|`GET`|/api/group-buys/{groupBuyId}/edit||
||전체 조회|`GET`|/api/shares/count||
||참여하기|`POST`|/api/join||

<br />

## 리뷰
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
|리뷰|등록|`POST`|/api/reviews||
||상대 회원 정보 조회|`GET`|/api/reviews/validate?<br/>shareId=${shareId}&writerId=${writerId}||
||한줄평 보기 조회|`GET`|/api/short-review-options||

<br />

## 나눔함
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
| 나눔함 | 내 나눔 목록 가져오기 | `GET` | /api/share-box/[publicId] | `publicId` : 6자리 숫자 입니다.
|      | 나눔 품목 상세 조회 | `GET` | /api/share-box/[publicId]/info | 바텀시트에 보여줄 데이터를 위한 엔드포인트 입니다. |
