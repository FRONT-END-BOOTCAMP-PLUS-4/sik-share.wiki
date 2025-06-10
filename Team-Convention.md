## 코드 컨벤션

종류 | 표기법 | 조합 | 예시 |  
-- | -- | -- | -- | --
컴포넌트 | PascalCase | 명사 | LoginPage |  
함수 | camelCase | handle/get + 동사 + 명사 | handleUpdateName |  
변수 | camelCase |   | userId |  
boolean 변수 | camelCase | is + (동사 or 명사) | isClicked |  
상수 | SNAKE_CASE |   |   |  

<br/>

## 함수 작성 규칙 
* 한줄 : 중괄호 생략
* 여러줄 : { return … }

구분 | 사용 방식 | 예제
-- | -- | --
파싱 함수 | 일반 함수 | `function parseData(data) {}`
유틸 함수 | 일반 함수 | `function formatDate(date) {}`
기타 함수 | 화살표 함수 | `const handleClick = () => {}`

항목 | 규칙 설명 | 예제
-- | -- | --
상태 업데이트 방식 | 상태 변경 시 이전 상태를 기반으로 업데이트를 수행 | `setState((prev) => !prev)`
불변성 유지 | 상태는 항상 새로운 값을 생성하여 업데이트해야 함 | `setState((prev) => [...prev, newItem])`

<br/>

## 기타 정의

* 페이지 정의 방식 : 함수형
<pre><code class="language-tsx">export default function Home() {
  return() 
}
</code></pre>

* **상태 업데이트 방식**
  * 잘못된 예시 : `setCount(count + 1);`
  * 올바른 예시 : `setCount((prev) =&gt; prev + 1 );`

* **불변성 유지**
  * spread operator를 사용하자

* **타입 정의**
  * Interface로 하자

* **Import 시 순서**
  1. **Built-in API**
     * `next/image`
     * `next/link`
     * ...
  2. **모듈**
     * Usecase, Repository 등..
     * 라이브러리
     * 기타 기능구현
  3. **assets(images …)**

<br/>

## 네이밍 컨벤션
* 직관적인 dto,usecase 네이밍 컨벤션 필요
  * Create : 생성, 저장
  * Get : 조회
  * Delete : 삭제
  * Update : 수정
> ex 1. 검색 버튼을 눌러서 리스트를 조회할 때 → GetAnswerQueryDto (Query추가) <br/>
ex 2. 조회 dto = GetAnswerDto <br/>
ex 3. 조회 usecase = GetAnswerUsecase