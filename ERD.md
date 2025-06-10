[ERD diagram](https://drive.google.com/file/d/1PhX8xGdD6D-YiDv1h5jS-Ip_KD6itk4g/view?usp=sharing)

## 나눔/같이장보기

**ShareItemId**
| id (int) | name (text) |
|---|---|
| 1 | 바나나 |
| 2 | 당근 |
| 3 | 계란 |
| 4 | 토마토 |
| 5 | 양파 |

<br/>

**status**

- 나눔

| 상태값 (int) | 상태 |
|---|---|
| 0 | 진행 중 |
| 1 | 예약 중 |
| 2 | 완료 |

- 같이 장보기

| 상태값 (int) | 상태 |
|---|---|
| 0 | 진행 중 |
| 1 | 완료 |

<br/>

## 후기

**grade**

| 상태값 (int) | 평가 |
|---|---|
| 0 | 별로 |
| 1 | 좋아요 |
| 2 | 최고 |

<br/>

**shortReviewOption**

| 상태값 (int) | 상세 내용 |
|---|---|
| 1 | 나눔 재료가 신선해요 |
| 2 | 시간 약속을 잘 지켜요 |
| 3 | 친절하고 매너가 좋아요 |
| 4 | 응답이 빨라요 |
| 5 | 소통이 원활헤요 |

<br/>

- 후기 평점에 따른 나눔지수(`User.ShareScore`) 변화
    - 최저 : -100 & 최고 : 100
    - 별로 :  - 2
    - 좋음 : + 1
    - 최고 : + 2

<br/>

## 20240524 수정 사항

### ~~[알림 테이블 구조 개선  → 알림 기능 제거??]~~

1. ~~필드 추가~~
    - ~~기존 알림 테이블 내 필드~~
        - `~~userId` : 알림 수신자 id~~
        - `~~content` : 알림 내용~~
        - `~~isRead` : 읽음 여부~~
    - ~~추가될 필드~~
        - `~~type` : 알림 타입~~
            - **~~APPLIED** : 신청 알림~~
            - **~~REVIEW_WRITTEN** : 리뷰 작성 알림~~
            - **~~EXPIRING_SOON** : 마감 임박 알림~~
        - `~~senderId` : 알람 발신자 id (nullable)~~
2. ~~출처 저장 (테이블 분리)~~
    - ~~Notification을 다음과 같이 분리~~
        - **~~ShareNotification~~**
        - **~~GroupBuyNotification~~**
    - ~~type enum도 각각 정의~~
<br/>

### [나눔 신청자 정보 저장]

중복 신청 방지를 위해 간단한 **ShareApplication** 테이블 추가.

- **목적**
    - UI에서 보여주는 데이터는 아니지만 백엔드 흐름상 필요한 구조
    - 나눔이 성사되지 않더라도 누가 어떤 나눔에 신청했는지 기록함으로써 같은 회원이 동일한 나눔에 중복 신청하는 것을 방지할 수 있음.

- **흐름**
    1. 회원이 나눔 신청
    2. 1:1 채팅방(**ShareChat**) 생성
    3. **ShareApplication**에 신청 정보 저장

- **필드**
    
    📍`@@unique([userId, shareId])` 제약 조건으로 중복 신청 방지
    
    - `id` : PK
    - `userId` :  신청한 회원
    - `shareId` : 신청한 나눔
    - `createdAt` : 신청 시각