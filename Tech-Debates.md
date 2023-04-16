> 기술적으로 토론하거나 고민한 내용들
  
## DB 선택 1차 (ORM관련)
- 다음 세 가지 중에 JPA를 채택했다.
  - JDBCTemplate : 가장 자유롭지만, 인수가 모두 ?로 표기되서 수가 많아지면 헷갈린다.
  - Mybatis : 동적쿼리/복잡한 쿼리를 작성할때 유용하지만, 특정 DB에 종속적이다.
  - JPA : DB에 자유롭지만, 관계형 DB를 사용할 경우 패러다임이 달라 초기 설계공수가 많이 들어간다.
- 테이블 스키마와 업무로직이 복잡하지 않아 어플리케이션 레벨에서 충분히 구현할 수 있다.
- 특정 DB에 종속되지 않는 어플리케이션을 개발해보고 싶다.
  
## 워크플로우
- Issues에서 새 이슈를 딴다.
- 제목은 `karrot-00XX: 개발내용`으로 한다.
- `karrot-00XX`으로 새 브랜치를 따서 개발하고 리모트로 PR을 날린다.
- 커밋 메시지는 `karrot-00XX: 개발내용 #이슈번호`로 한다.
- 한 명 이상의 리뷰를 거쳐 머지한다.
  
## REST API
- URL은 다음 규칙으로 만든다
  - `/api/v1/my-uri-method-to-execute`처럼 맨앞에 api와 버전을 붙인다.
  - 모두 소문자, 대소문자를 구분하지 않는다.
  - 구분이 필요할때는 하이픈`-`을 사용한다(언더바`_`는 폰트나 상황에 따라 안보일 수 있다)
  
## DB선택 2차 (알림관련)



  
## ID값에 관해서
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
  
## 로컬, 운영서버의 yml 설정파일 분리하기
- application.yml에서 spring.profiles를 prod, dev, local로 구분해서 만들 수 있다.
- test루트 아래에 별도 yml을 만들 수도 있다.
- [.yml파일 local,dev,prod 환경 분리하기](https://velog.io/@rnqhstlr2297/.yml%ED%8C%8C%EC%9D%BC-localdevprod-%ED%99%98%EA%B2%BD-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0)