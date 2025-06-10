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

<br/>

## 동네지도
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|

<br />

## 나눔
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
|나눔|등록|`POST`|/api/shares||
||상세 조회|`GET`|/api/shares/{shareId}||
||수정|`PATCH`|/api/shares/{shareId}||
||삭제|`DELETE`|/api/shares/{shareId}||
||수정 폼 데이터 조회|`GET`|/api/shares/{shareId}/edit||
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

<br />

## 리뷰
| 시스템 | 기능 | HTTP 메서드 | endpoint | 설명 |
|:---:|----|---|-----|------|
|리뷰|등록|`POST`|/api/reviews||
||상대 회원 정보 조회|`GET`|/api/reviews/validate?<br/>shareId=${shareId}&writerId=${writerId}||
||한줄평 보기 조회|`GET`|/api/short-review-options||
