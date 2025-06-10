[ERD diagram](https://app.diagrams.net/#G1PhX8xGdD6D-YiDv1h5jS-Ip_KD6itk4g#%7B%22pageId%22%3A%22LMwLkJqgxdFpeK5E9XrG%22%7D)

---
**ShareItemId**
| id (int) | name (text) |
|---|---|
| 1 | 바나나 |
| 2 | 당근 |
| 3 | 계란 |
| 4 | 토마토 |
| 5 | 양파 |

---
<br/>

# 20240524 수정 사항

## ~~알림 테이블 구조 개선  → 알림 기능 제거??~~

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

## 나눔 신청자 정보 저장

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