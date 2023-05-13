> 기술적으로 토론하거나 고민한 내용들
  

## 1주차
### DB선택 1차 (ORM관련)
- 다음 세 가지 중에 JPA를 채택했다.
  - JDBCTemplate : 가장 자유롭지만, 인수가 모두 ?로 표기되서 수가 많아지면 헷갈린다.
  - Mybatis : 동적쿼리/복잡한 쿼리를 작성할때 유용하지만, 특정 DB에 종속적이다.
  - JPA : DB에 자유롭지만, 관계형 DB를 사용할 경우 패러다임이 달라 초기 설계공수가 많이 들어간다.
- 테이블 스키마와 업무로직이 복잡하지 않아 어플리케이션 레벨에서 충분히 구현할 수 있다.
- 특정 DB에 종속되지 않는 어플리케이션을 개발해보고 싶다.
  
### 워크플로우
- Issues에서 새 이슈를 딴다.
- 제목은 `karrot-00XX: 개발내용`으로 한다.
- `karrot-00XX`으로 새 브랜치를 따서 개발하고 리모트로 PR을 날린다.
- 커밋 메시지는 `karrot-00XX: 개발내용 #이슈번호`로 한다.
- 한 명 이상의 리뷰를 거쳐 머지한다.
  
### REST API
- URL은 다음 규칙으로 만든다
  - `/api/v1/my-uri-method-to-execute`처럼 맨앞에 api와 버전을 붙인다.
  - 모두 소문자, 대소문자를 구분하지 않는다.
  - 구분이 필요할때는 하이픈`-`을 사용한다(언더바`_`는 폰트나 상황에 따라 안보일 수 있다)
  
## 2주차
### DB선택, 서버구조 (알림관련)
- 읽기쓰기가 빠른 nosql?
  - 쓰기 속도는 nosql이 빠르다(스키마를 검사하는 로직이 없기 때문) 로깅에 적합
  - 읽기 속도는 sql이 빠르다(인덱싱을 잘 해두면) 대량의 데이터를 읽는 데 적합
  - https://www.sentinelone.com/blog/sql-vs-nosql-performance/
- nosql은 수평(노드추가)/수직확장(장비업그레이드)에 유연함
- 데이터가 어떤 비율로 읽기/쓰기되고, 확장이 필요한지, 데이터 패러다임이 필요한지 등 고려해야할듯
- mongodb 자체가 다른 nosql에 비교해서 성능이 월등히 좋은것은 아닌것 같음
- 다만 커뮤니티도 잘 되어있고 예제나 문서화가 잘되어있으니 진입장벽이 낮은것 같음
  - https://devm.io/databases/evaluating-nosql-performance-which-database-is-right-for-your-data-107481
  - https://velog.io/@park2348190/%EB%85%BC%EB%AC%B8%EB%B2%88%EC%97%AD-SQL-vs-NoSQL-A-Performance-Comparison

    
### ID값에 관해서
- 사용자/상품 아이디 bigint > binary(16) uuid 
  - 유출되더라도 **다음 값을 유추하기 어려움**
  - **여러 시스템에 걸쳐서 유일한 값**을 보장함 (좀더 꼼꼼히 하자면, 날짜값을 시드로 전달할 수도 있음)
  - JPA에서는 아래와 같이 사용
    - 원래 UUID는 하이픈 포함 36글자인데, 용량 고려해서 BINARY(16)으로 변환해서 사용
```java
@Entity
public class User {
    @Id @GeneratedValue(generator = "uuid2")
    @GenericGenerator(name="uuid2", strategy = "uuid2")
    @Column(columnDefinition = "BINARY(16)")
    private UUID userSeq;
    private String userId;
    
    ...
 }
```
  
### 로컬, 운영서버의 yml 설정파일 분리하기
- application.yml에서 spring.profiles를 prod, dev, local로 구분해서 만들 수 있다.
- test루트 아래에 별도 yml을 만들 수도 있다.
- [.yml파일 local,dev,prod 환경 분리하기](https://velog.io/@rnqhstlr2297/.yml%ED%8C%8C%EC%9D%BC-localdevprod-%ED%99%98%EA%B2%BD-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0)

### 테스트코드는 실DB에서 롤백으로? 인메모리 DB로?
- 실DB + 롤백으로 했을 경우 장점
- 인메모리 DB로 했을 경우 장점


# 3주차

### git 워크플로우
- PR은 squash(=여러 커밋을 하나로 rebase)해서 커밋 메시지는 하나만 남기기
- 커밋들의 부모가 하나인 경우, intelliJ에서 커밋들을 일괄로 선택하고 squash
- 커밋들 부모가 여러개인 경우, [이 블로그](https://jjjayyy.tistory.com/56) 참고해서 rebase
- 워크플로우
  - "로컬에서 rebase하고, 원격지에서 merge한다."
  - "로컬에서 `feature > dev > main` 순서를 지켜 rebase한다."
  - "원격지로 push할때는 이슈명으로 새 브랜치를 딴다."
  - main
    - origin과 비교해서 변경사항이 없는 경우
    - 개발한 내역을 commit하고 squash한다. 
    - 이슈명으로 새 브랜치를 딴 후 깃헙에 push한다. 
    - PR생성후 리뷰 받아서 merge
  - dev
    - origin이 변경되었는데, 로컬에도 push하지 않은 변경사항이 있다. 그런데 로컬 변경사항 push 전 새로운걸 개발해야 하는 경우.
    - 먼저 origin에서 새 이슈 브랜치를 따고 개발을 진행한다. 개발이 완료되면 origin에 rebase하고 squash해서 커밋을 정리한다.
    - 이전에 개발하던 dev브랜치는 이어서 origin에 rebase하고 squash해서 커밋을 정리한다.
  
### 파일저장
- DB 대신 NAS스토리지에 저장하고, DB에는 스토리지 경로를 저장해둔다
- 관리하기 용이하게, 파일경로를 파일종류/사용자ID/상품ID로 표준화한다

### 사용자인증
- 토큰을 발급하고 모듈간 공유하는 REDIS에 접근해 인증을 수행한다(?)

# 4주차

### docker와 in-memory DB

# 5주차

### 자바 버전 : 15
로컬 변수 타입 추론