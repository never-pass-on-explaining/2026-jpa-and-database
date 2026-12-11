# 15장. 고급 주제와 성능 최적화

> 자바 ORM 표준 JPA 프로그래밍 (김영한) 15장 요약
> 예외 처리 → 엔티티 비교 → 프록시 심화 → 성능 최적화

**🧭 15장 전체 흐름**
14장까지는 JPA의 기능을 하나씩 배웠다. 15장은 그 기능을 **실무에서 쓸 때 부딪히는 문제**를 다룬다.
- **1~3절: JPA를 "올바르게" 쓰기**
  - 문제가 터지면? (예외 처리)
  - 같은 데이터인데 왜 다른 객체지? (엔티티 비교)
  - 지연 로딩의 프록시가 비교와 타입 확인을 망가뜨린다면? (프록시 심화)
- **4~8절: JPA를 "빠르게" 쓰기**
  - 쿼리 개수 줄이기 (N+1)
  - 조회 데이터 가볍게 하기 (읽기 전용)
  - 대량 데이터 다루기 (배치)
  - DB에 직접 지시하기 (SQL 힌트)
  - JPA 구조가 주는 이점 활용하기 (쓰기 지연)

---

## 1. 예외 처리

> **왜 필요할까?** JPA를 쓰다 문제가 생기면 세 가지가 궁금해진다. ① 어떤 예외가 터지고, 트랜잭션은 어떻게 되나? ② 스프링에서는 그 예외가 어떤 모습으로 올라오나? ③ 롤백되면 내 엔티티 객체는 어떻게 되나? 1.1 → 1.4가 이 순서대로 답한다.

### 1.1 JPA 표준 예외

- JPA 표준 예외는 모두 `javax.persistence.PersistenceException`의 자식이고, 이 예외는 `RuntimeException`을 상속한다. → **모두 언체크 예외**
- 크게 두 종류로 나뉜다.

| 구분 | 특징 | 예외 |
|---|---|---|
| **트랜잭션 롤백을 표시하는 예외** | 심각한 예외. 트랜잭션을 강제로 커밋해도 커밋되지 않고 `RollbackException` 발생 | `EntityExistsException`, `EntityNotFoundException`, `OptimisticLockException`, `PessimisticLockException`, `RollbackException`, `TransactionRequiredException` |
| **트랜잭션 롤백을 표시하지 않는 예외** | 심각하지 않음. 커밋할지 롤백할지 개발자가 판단 | `NoResultException`, `NonUniqueResultException`, `LockTimeoutException`, `QueryTimeoutException` |

### 1.2 스프링 프레임워크의 JPA 예외 변환

1.1에서 본 예외들은 모두 **JPA 전용** 예외다. 서비스 계층에서 이걸 그대로 잡으면 서비스가 JPA라는 기술에 묶여버린다.
서비스 계층이 데이터 접근 계층의 구현 기술(JPA)에 직접 의존하지 않도록, 스프링은 JPA 예외를 **스프링 데이터 접근 예외(`DataAccessException`)** 로 추상화해서 제공한다.

실무에서 자주 보는 것만 추리면 다음과 같다.

| JPA 예외 | 스프링 변환 예외 | 언제 보나 |
|---|---|---|
| `NoResultException` | `EmptyResultDataAccessException` | `getSingleResult()` 결과 0건 |
| `NonUniqueResultException` | `IncorrectResultSizeDataAccessException` | `getSingleResult()` 결과 2건 이상 |
| `EntityNotFoundException` | `JpaObjectRetrievalFailureException` | 프록시 초기화 시 DB에 데이터 없음 |
| `OptimisticLockException` | `ObjectOptimisticLockingFailureException` | `@Version` 충돌 |
| `TransactionRequiredException` | `InvalidDataAccessApiUsageException` | 트랜잭션 없이 저장·수정 |

나머지도 모두 `DataAccessException` 하위 예외로 변환된다.

> 💡 **예외 변환이란?**
> 기술마다 다른 예외(JPA `NoResultException`, JDBC `SQLException` 등)를 스프링 공통 예외(`DataAccessException`)로 바꿔주는 것.
> - **왜?** 서비스에서 `catch (NoResultException e)`처럼 잡으면 서비스가 JPA에 묶인다. 기술을 바꾸면 예외 처리도 전부 고쳐야 한다.
> - **어떻게?** `@Repository`에 AOP 프록시가 씌워져서, 리포지토리에서 터진 예외를 프록시가 잡아 스프링 예외로 바꿔 던진다.
>
> ```
> 서비스 → [AOP 프록시] → 리포지토리
>            ↑ JPA 예외 → DataAccessException 변환
> ```
> - 면접 포인트: `@Repository`는 빈 등록뿐 아니라 **예외 변환 대상 표시** 역할도 한다. (`@Component`와의 차이)

### 1.3 스프링에 JPA 예외 변환기 적용

1.2에서 "무엇이 무엇으로 바뀌는지"를 봤다. 그럼 이 변환은 **어떻게 켜지고, 실제로 어떻게 동작할까?**

`PersistenceExceptionTranslationPostProcessor`를 빈으로 등록하면 `@Repository`가 붙은 클래스에 **예외 변환 AOP**가 적용된다. (Spring Boot는 자동 등록)

```java
@Repository
public class NoResultExceptionTestRepository {

    @PersistenceContext
    EntityManager em;

    public Member findMember() {
        // 조회 결과 없음 → NoResultException
        // → AOP가 EmptyResultDataAccessException으로 변환해서 던짐
        return em.createQuery("select m from Member m", Member.class)
                 .getSingleResult();
    }
}
```

> 💡 **이 예제의 의미**
> - `getSingleResult()`는 결과가 정확히 1건이어야 함 → 0건이면 `NoResultException`, 2건 이상이면 `NonUniqueResultException`
> - 흐름: 리포지토리에서 `NoResultException` 발생 → AOP 프록시가 `EmptyResultDataAccessException`으로 변환 → 서비스로 전달
> - 따라서 서비스에서 `catch (NoResultException e)`는 **안 잡힌다.** `EmptyResultDataAccessException`으로 잡아야 한다.
> - 실무에서는 0건이 정상일 수 있다면 `getResultList()`나 Spring Data JPA의 `Optional` 반환을 주로 쓴다.

### 1.4 트랜잭션 롤백 시 주의사항

예외가 터져서 트랜잭션이 롤백됐다. DB는 원래대로 돌아간다. 그런데 **메모리에 있는 엔티티 객체도 같이 돌아갈까?**

- 트랜잭션을 롤백해도 **DB 반영 사항만 롤백**되고, 수정한 **자바 객체(엔티티)는 원상태로 돌아가지 않는다.**
  - 예) 엔티티를 조회해서 수정 → 문제가 생겨 롤백 → DB는 원래대로지만 영속성 컨텍스트의 객체는 수정된 상태 그대로
- 그래서 롤백된 영속성 컨텍스트를 그대로 쓰면 위험하다. → 새 영속성 컨텍스트를 만들거나 `em.clear()`로 초기화해야 한다.
- **스프링의 대처**
  - 기본 전략(트랜잭션당 영속성 컨텍스트): 트랜잭션이 끝나면 영속성 컨텍스트도 종료되므로 문제 없음
  - OSIV처럼 영속성 컨텍스트 범위를 트랜잭션보다 넓게 쓰면 문제가 생길 수 있음 → 스프링은 트랜잭션을 롤백할 때 **영속성 컨텍스트를 초기화(`em.clear()`)** 해서 예방

---

## 2. 엔티티 비교

> **왜 필요할까?** 1.4에서 "롤백되면 영속성 컨텍스트를 새로 만들거나 비운다"고 했다. 영속성 컨텍스트가 바뀌면 **DB의 같은 행이라도 자바에서는 다른 객체**가 된다. 그럼 "이 두 회원이 같은 회원인가?"를 어떻게 판단해야 할까?

영속성 컨텍스트 내부의 1차 캐시는 같은 엔티티에 대해 **같은 인스턴스**를 반환한다. 그래서 비교 결과가 영속성 컨텍스트가 같은지 다른지에 따라 달라진다.

| 비교 방법 | 의미 |
|---|---|
| **동일성 (identical)** | `==` 비교, 같은 인스턴스인지 |
| **동등성 (equivalent)** | `equals()` 비교 |
| **데이터베이스 동등성** | `@Id` 식별자가 같은지 |

### 2.1 영속성 컨텍스트가 같을 때

먼저 **문제가 없는 기준 상황**부터 보자.

```java
@Transactional   // 테스트에 트랜잭션 → 서비스와 같은 영속성 컨텍스트 사용
public class MemberServiceTest {

    @Test
    public void 회원가입() {
        Member member = new Member("kim");
        Long saveId = memberService.join(member);

        Member findMember = memberRepository.findOne(saveId);
        assertTrue(member == findMember);   // 성공: 같은 인스턴스
    }
}
```

- 테스트 클래스에 `@Transactional`이 있으면 서비스·리포지토리 모두 테스트에서 시작한 **같은 트랜잭션 = 같은 영속성 컨텍스트**를 사용
- → 동일성, 동등성, DB 동등성 **모두 보장**
- 참고: 테스트의 `@Transactional`은 테스트가 끝나면 트랜잭션을 **롤백**한다.

### 2.2 영속성 컨텍스트가 다를 때

그런데 실제 서비스에서는 요청마다 트랜잭션이 따로 열린다. 즉 **영속성 컨텍스트가 매번 다르다.** 테스트에서 `@Transactional`을 빼면 이 상황을 재현할 수 있다.

```java
// 테스트에 @Transactional 없음
@Test
public void 회원가입() {
    Member member = new Member("kim");
    Long saveId = memberService.join(member);          // 트랜잭션 끝 → member는 준영속

    Member findMember = memberRepository.findOne(saveId); // 새 트랜잭션, 새 영속성 컨텍스트
    assertTrue(member == findMember);                   // 실패: 다른 인스턴스
}
```

| 비교 | 결과 |
|---|---|
| 동일성 (`==`) | **실패** |
| 동등성 (`equals()`) | `equals()`를 직접 구현해야 성공 |
| DB 동등성 (`getId()`) | 성공 (단, 식별자가 생성된 이후에만) |

- DB 동등성 비교는 엔티티를 **영속화해야 식별자를 얻을 수 있다**는 한계가 있다.
- 그래서 `equals()`는 **비즈니스 키**(주민등록번호, 이메일처럼 잘 바뀌지 않고 중복되지 않는 값)로 구현하는 걸 권장한다.

> 💡 **왜 비즈니스 키일까?** `equals()`의 기준값은 객체가 생긴 순간부터 **변하지 않고 유일**해야 한다. 기준값이 바뀌면 `hashCode()`도 바뀌어서, `HashSet`에 넣어둔 객체를 다시 못 찾는다.
>
> | 기준 | 문제 |
> |---|---|
> | `id` | 저장 전엔 `null` → 다른 회원끼리 같다고 나옴. 저장 순간 값이 바뀜 → Set에서 못 찾음 |
> | 바뀌는 필드 (`name`) | 개명하면 hashCode 변경 → Set에서 못 찾음. 동명이인 구분 불가 |
> | 비즈니스 키 (`email`) | 생성 시점부터 존재, 유일, 불변 → 문제 없음 ✅ |
>
> ```java
> Set<Member> set = new HashSet<>();
> set.add(kim);           // id 기준이면: hashCode(null) 칸에 저장
> em.persist(kim);        // id = 1 → hashCode 변경
> set.contains(kim);      // false 😱 넣었는데 못 찾음
> ```
> `equals()`를 오버라이딩하면 `hashCode()`도 같은 기준으로 반드시 함께 오버라이딩한다.

### 2.3 정리

- **동일성 비교는 같은 영속성 컨텍스트가 관리하는 영속 상태 엔티티끼리만** 의미가 있다.
- 그 외에는 **동등성 비교(`equals()`)** 를 사용해야 한다.

---

## 3. 프록시 심화 주제

> **왜 필요할까?** 2장에서 "다른 영속성 컨텍스트면 `equals()`로 비교하라"고 했다. 그런데 지연 로딩을 쓰면 비교 대상이 **원본이 아니라 프록시**일 수 있다. 2장의 비교 방법이 프록시에서도 통할까? 3장은 프록시가 끼었을 때 **동일성(3.1) → 타입 비교(3.2) → 동등성(3.3) → 상속(3.4)** 순서로 하나씩 확인한다.

프록시는 원본 엔티티를 상속받아 만들어지므로, 클라이언트는 프록시인지 원본인지 모르고 쓸 수 있다. 하지만 몇 가지 상황에서 문제가 생긴다.

### 3.1 영속성 컨텍스트와 프록시

**왜 필요할까?** 같은 회원을 한 번은 `getReference()`(프록시)로, 한 번은 `find()`(원본)로 가져오면 객체가 두 개가 되어 `==` 비교가 깨질 것 같다. 2.1에서 "같은 영속성 컨텍스트면 `==`가 보장된다"고 했는데, 프록시가 끼어도 정말 그럴까?

영속성 컨텍스트는 **동일성을 보장**하기 위해, 처음 반환한 타입을 계속 반환한다.

```java
Member refMember  = em.getReference(Member.class, "member1"); // 프록시
Member findMember = em.find(Member.class, "member1");         // 프록시 반환!
assertTrue(refMember == findMember);   // 성공
```

```java
Member findMember = em.find(Member.class, "member1");         // 원본
Member refMember  = em.getReference(Member.class, "member1"); // 원본 반환!
assertTrue(refMember == findMember);   // 성공
```

- **프록시가 먼저** 조회되면 → 이후 `em.find()`도 **프록시** 반환
- **원본이 먼저** 조회되면 → 이후 `em.getReference()`도 **원본** 반환 (프록시를 쓸 이유가 없음)

### 3.2 프록시 타입 비교

3.1에서 **인스턴스 비교**(`==`)는 영속성 컨텍스트가 지켜준다는 걸 봤다. 하지만 **타입 비교**까지 지켜주지는 않는다.

프록시는 원본 엔티티를 상속한 **다른 클래스**라서 `==`로 타입을 비교하면 실패한다.

```java
Member refMember = em.getReference(Member.class, "member1");

assertFalse(Member.class == refMember.getClass());  // Member_$$_jvst843_0
assertTrue(refMember instanceof Member);             // 성공
```

→ 프록시일 수 있는 엔티티의 타입 비교는 **`instanceof`** 를 사용한다.

### 3.3 프록시 동등성 비교

3.2의 타입 비교 문제가 실제로 터지는 곳이 바로 **2장에서 구현하라고 한 `equals()` 안**이다. 영속성 컨텍스트가 다를 때는 `equals()`로 비교해야 하는데, 그 `equals()`가 프록시를 만나면 틀린 답을 낸다.

IDE가 자동 생성하는 `equals()`는 프록시에서 두 가지 문제가 있다.

```java
// ❌ 문제 있는 equals
@Override
public boolean equals(Object obj) {
    if (this == obj) return true;
    if (obj == null) return false;
    if (this.getClass() != obj.getClass()) return false;  // ① 프록시면 클래스가 달라서 false

    Member member = (Member) obj;
    if (name != null ? !name.equals(member.name)           // ② 프록시의 필드는 null
                     : member.name != null) return false;
    return true;
}
```

1. **타입 비교를 `==`로 함** → 프록시는 다른 클래스이므로 실패
2. **필드에 직접 접근(`member.name`)** → 프록시는 실제 데이터가 없어 필드 값이 `null`

```java
// ✅ 수정한 equals
@Override
public boolean equals(Object obj) {
    if (this == obj) return true;
    if (obj == null) return false;
    if (!(obj instanceof Member)) return false;             // ① instanceof 사용

    Member member = (Member) obj;
    if (name != null ? !name.equals(member.getName())        // ② getter 사용
                     : member.getName() != null) return false;
    return true;
}
```

> 💡 프록시의 동등성 비교: **타입은 `instanceof`, 값은 getter**로 접근한다.

### 3.4 상속관계와 프록시

지금까지는 `Member`처럼 상속이 없는 엔티티였다. **상속 구조**에서는 프록시 문제가 한층 까다로워진다.

`Item`을 상속한 `Book`, `Album`, `Movie`가 있을 때, **부모 타입으로 조회한 프록시는 자식 타입으로 다운캐스팅할 수 없다.**

```java
Item proxyItem = em.getReference(Item.class, saveBook.getId());

assertFalse(proxyItem instanceof Book);   // Item을 상속한 프록시라 Book이 아님
Book book = (Book) proxyItem;             // ClassCastException
```

- **왜?** 프록시를 만드는 시점에는 DB를 조회하지 않아서, 실제 데이터가 `Book`인지 `Album`인지 **JPA도 모른다.** 그래서 요청받은 타입(`Item`)을 상속해서 프록시를 만든다.

```
            Item
      /    |     \       \
   Book  Album  Movie   Item$Proxy  ← 내부에 진짜 Book을 들고 있음
```

- `Item$Proxy`와 `Book`은 **형제 관계**다. 그래서 `instanceof Book`은 false, `(Book)` 캐스팅은 실패한다.
- 연관관계를 지연 로딩으로 설정해 다형성을 쓰는 경우에 자주 생긴다.

```java
OrderItem orderItem = em.find(OrderItem.class, id);
Item item = orderItem.getItem();   // LAZY → Item 프록시
if (item instanceof Book) { ... }  // false
```

#### 해결 방법

①에서 ④로 갈수록 **다형성을 더 잘 활용**하는 방식이다. ①·②는 문제를 피해가는 방법이고, ③·④는 설계로 해결하는 방법이다.

**① JPQL로 대상 직접 조회**

```java
Book book = em.createQuery("select b from Book b where b.id = :id", Book.class)
              .setParameter("id", item.getId())
              .getSingleResult();
```

- 처음부터 자식 타입으로 조회 → 단, **다형성을 활용할 수 없다.**

**② 프록시 벗기기**

```java
Item item = orderItem.getItem();
Item unProxyItem = Hibernate.unproxy(item);   // Hibernate 5.2.10+
// 책: ((HibernateProxy) item).getHibernateLazyInitializer().getImplementation()

if (unProxyItem instanceof Book) {
    Book book = (Book) unProxyItem;
}
```

- ⚠️ 원본 엔티티를 직접 꺼내므로 **영속성 컨텍스트의 동일성이 깨진다.** (`item != unProxyItem`)
- 원본이 꼭 필요한 곳에서만 잠깐 쓰고, 원본과 프록시를 `==`로 비교하지 않도록 주의

**③ 기능을 위한 별도 인터페이스 제공**

```java
public interface TitleView {
    String getTitle();
}

@Entity @Inheritance(strategy = InheritanceType.SINGLE_TABLE)
public abstract class Item implements TitleView { ... }

@Entity
public class Book extends Item {
    @Override
    public String getTitle() {
        return "[제목:" + getName() + " 저자:" + author + "]";
    }
}
```

```java
// 프록시든 원본이든 상관없이 다형성으로 동작
orderItem.getItem().getTitle();
```

- 타입 확인이나 다운캐스팅 없이 **다형성**을 활용
- 새로운 자식 타입이 추가돼도 클라이언트 코드를 바꿀 필요 없음
- 인터페이스는 **프록시의 대상이 되는 타입(부모)** 에 적용해야 한다. `Book`에만 붙이면 `Item$Proxy`에는 `getTitle()`이 없다.

> 💡 **왜 프록시인데도 동작할까?** 캐스팅은 **프록시 자신의 타입**을 보기 때문에 실패한다. 반면 메서드 호출은 프록시가 **진짜 객체에 위임**하므로 `Book.getTitle()`이 실행된다. → "너 무슨 타입이야?"라고 묻지 말고 "네가 알아서 해"라고 시키는 방식이다.
>
> ```
> item.getTitle() → Item$Proxy → 진짜 Book에 위임 → Book.getTitle() 실행
> ```

**④ 비지터 패턴 (Visitor Pattern)**

```java
public interface Visitor {
    void visit(Book book);
    void visit(Album album);
    void visit(Movie movie);
}

public abstract class Item {
    public abstract void accept(Visitor visitor);
}

public class Book extends Item {
    @Override
    public void accept(Visitor visitor) {
        visitor.visit(this);   // this = 프록시가 아닌 원본 Book
    }
}
```

```java
Item item = orderItem.getItem();     // 프록시
item.accept(new PrintVisitor());     // 프록시 → 원본 accept() 위임 → visit(Book) 호출
```

> 💡 **왜 프록시인데도 동작할까?**
> ```
> ① item.accept(visitor)     → item은 Item$Proxy, 진짜 Book에 위임
> ② Book.accept(visitor)     → 안에서 visitor.visit(this)
> ③ this는 진짜 Book          → 컴파일러가 visit(Book) 오버로딩 선택
> ④ TitleVisitor.visit(Book) 실행
> ```
> 프록시를 거쳐 진짜 객체 **안으로 들어간 뒤** `this`를 넘기므로 캐스팅 없이 정확한 타입을 얻는다. 호출이 두 번(`accept` → `visit`) 튕기며 타입이 정해져서 **더블 디스패치**라고 부른다.

**③ 인터페이스와 비교**

| | ③ 인터페이스 | ④ 비지터 |
|---|---|---|
| 기능 위치 | 엔티티 안 | 별도 Visitor 클래스 |
| 새 **기능** 추가 | 모든 엔티티 수정 | Visitor 하나 추가 |
| 새 **자식 타입** 추가 | 그 자식만 구현 | 모든 Visitor에 `visit()` 추가 |
| 난이도 | 쉬움 | 복잡함 |

→ 실무에서는 대부분 ③을 쓰고, 비지터 패턴은 개념으로 알아두는 정도면 충분하다.

---

## 4. N+1 문제

> **여기부터는 성능 이야기다.** 1~3장이 JPA를 "올바르게" 쓰는 법이었다면, 4~8장은 "빠르게" 쓰는 법이다. 그 첫 번째는 실무에서 가장 흔하고 치명적인 성능 문제인 **N+1**이다.

### 4.1 N+1 문제란?

> 쿼리 **1번**으로 엔티티 N개를 조회했는데, 연관 엔티티를 가져오려고 **추가 쿼리가 N번** 더 나가는 문제

```java
@Entity
public class Member {
    @Id @GeneratedValue
    private Long id;

    @OneToMany(mappedBy = "member")
    private List<Order> orders = new ArrayList<>();
}
```

```java
List<Member> members = em.createQuery("select m from Member m", Member.class)
                         .getResultList();   // 1번: 회원 N명 조회

for (Member member : members) {
    member.getOrders().size();               // N번: 회원마다 주문 조회
}
```

```sql
SELECT * FROM MEMBER;                  -- 1번
SELECT * FROM ORDERS WHERE MEMBER_ID=1; -- N번
SELECT * FROM ORDERS WHERE MEMBER_ID=2;
...
```

### 4.2 즉시 로딩과 지연 로딩 모두 발생한다

4.1은 지연 로딩 때문에 루프에서 쿼리가 나갔다. 그럼 **즉시 로딩으로 바꾸면 해결될까?**

| 로딩 전략 | N+1이 생기는 시점 |
|---|---|
| **즉시 로딩 (EAGER)** | **JPQL 실행 직후**. JPQL은 글로벌 페치 전략을 무시하고 SQL을 그대로 만들기 때문에, 먼저 회원만 조회한 뒤 즉시 로딩 설정을 보고 주문을 회원마다 추가 조회 |
| **지연 로딩 (LAZY)** | **연관 엔티티를 실제로 사용할 때**. 루프에서 `getOrders()`를 호출하는 순간마다 쿼리 발생 |

→ 즉시 로딩으로 바꾼다고 해결되지 않는다. 오히려 **예상하지 못한 SQL**이 나가므로 더 위험하다.

### 4.3 해결 방법

로딩 전략(EAGER/LAZY)으로는 못 푼다. 결국 **연관 데이터를 필요한 시점에 한꺼번에 가져오는 방법**이 필요하다.

#### ① 페치 조인 (가장 일반적)

```java
select m from Member m join fetch m.orders
```

```sql
SELECT M.*, O.* FROM MEMBER M
INNER JOIN ORDERS O ON M.ID = O.MEMBER_ID
```

- SQL 한 번으로 연관 엔티티까지 함께 조회
- 일대다 페치 조인은 결과가 늘어나므로 중복 제거 필요 (책: `distinct` 사용)
  - Hibernate 6부터는 엔티티 중복을 자동으로 제거해서 `distinct`가 필요 없음
- ⚠️ **컬렉션 페치 조인 + 페이징 금지**: 하이버네이트가 경고를 남기고 **전체 데이터를 메모리로 불러와 페이징** → 메모리 위험

#### ② 하이버네이트 @BatchSize

```java
@BatchSize(size = 5)
@OneToMany(mappedBy = "member")
private List<Order> orders = new ArrayList<>();
```

```sql
SELECT * FROM ORDERS WHERE MEMBER_ID IN (?, ?, ?, ?, ?)
```

- 연관 엔티티를 조회할 때 지정한 size만큼 **IN 절**로 묶어서 조회
- N번 쿼리가 **N / size번**으로 줄어든다
- 전역 설정: `hibernate.default_batch_fetch_size`
  - Spring Boot: `spring.jpa.properties.hibernate.default_batch_fetch_size: 100`
- 페치 조인을 쓸 수 없는 **컬렉션 + 페이징** 상황의 대안

#### ③ 하이버네이트 @Fetch(FetchMode.SUBSELECT)

```java
@Fetch(FetchMode.SUBSELECT)
@OneToMany(mappedBy = "member")
private List<Order> orders = new ArrayList<>();
```

```sql
SELECT O FROM ORDERS O
WHERE O.MEMBER_ID IN (
    SELECT M.ID FROM MEMBER M WHERE M.ID > 10
)
```

- 처음 조회한 쿼리를 **서브 쿼리**로 사용해서 연관 데이터를 한 번에 조회

### 4.4 정리: 추천 전략

> **모든 연관관계는 지연 로딩(LAZY)으로 설정**하고, 성능 최적화가 필요한 곳에만 **페치 조인**을 사용한다.

- `@OneToOne`, `@ManyToOne`은 **기본값이 즉시 로딩**이므로 반드시 `fetch = FetchType.LAZY`로 바꿔줘야 한다.
- 컬렉션을 페이징해야 하면 페치 조인 대신 `default_batch_fetch_size`를 쓴다.

---

## 5. 읽기 전용 쿼리의 성능 최적화

> **왜 필요할까?** 4장은 **쿼리 개수**를 줄였다. 하지만 쿼리가 적어도 많은 엔티티를 조회하면 영속성 컨텍스트가 그만큼 무거워진다. 화면에 보여주기만 할 데이터라면 **영속성 컨텍스트의 관리 비용 자체를 줄일 수 있다.**

영속성 컨텍스트는 변경 감지를 위해 엔티티의 **스냅샷**을 보관한다. 조회만 하고 수정하지 않을 데이터라면 이 스냅샷은 메모리 낭비다.

| 방법 | 효과 | 예시 |
|---|---|---|
| **스칼라 타입으로 조회** | 엔티티가 아니므로 영속성 컨텍스트가 관리하지 않음 | `select o.id, o.name, o.price from Order o` |
| **읽기 전용 쿼리 힌트** | 스냅샷을 보관하지 않음 → **메모리 최적화** | `query.setHint("org.hibernate.readOnly", true)` |
| **읽기 전용 트랜잭션** | 플러시 모드를 MANUAL로 설정 → 플러시를 하지 않음 → **속도 최적화** | `@Transactional(readOnly = true)` |
| **트랜잭션 밖에서 읽기** | 트랜잭션 커밋이 없으니 플러시도 없음 | `@Transactional(propagation = Propagation.NOT_SUPPORTED)` |

- 읽기 전용 쿼리 힌트를 써도 엔티티를 수정할 수는 있다. 다만 스냅샷이 없어서 **DB에 반영되지 않는다.**
- 플러시를 막아도 트랜잭션 시작·커밋 같은 DB 트랜잭션 비용은 여전히 든다.

**가장 효과적인 조합: 메모리 + 속도 최적화**

```java
@Transactional(readOnly = true)       // 속도: 플러시 안 함
public List<Order> findOrders() {
    return em.createQuery("select o from Order o", Order.class)
             .setHint("org.hibernate.readOnly", true)  // 메모리: 스냅샷 X
             .getResultList();
}
```

---

## 6. 배치 처리

> **왜 필요할까?** 5장의 최적화는 조회 데이터를 "가볍게" 만드는 방법이다. 하지만 데이터가 수십만~수백만 건이면 가볍게 만들어도 결국 메모리가 버티지 못한다. 이때는 **나눠서 처리하고, 처리한 건 메모리에서 비우는** 방식이 필요하다.

수백만 건을 처리할 때 일반적인 방식으로 엔티티를 계속 조회하면 영속성 컨텍스트에 엔티티가 계속 쌓여 **OutOfMemoryError**가 발생한다.

### 6.1 등록 배치

일정 단위마다 영속성 컨텍스트를 **플러시하고 초기화**한다.

```java
for (int i = 0; i < 100000; i++) {
    em.persist(new Product("item" + i, 10000));

    if (i % 100 == 0) {    // 100건마다
        em.flush();        // DB에 반영
        em.clear();        // 영속성 컨텍스트 비우기
    }
}
tx.commit();
```

### 6.2 수정 배치

등록은 새로 만들어 넣기만 하면 되지만, 수정은 **먼저 조회해야** 한다. 수백만 건을 한 번에 조회할 수는 없으니 조회 자체도 나눠야 한다.

대량 데이터를 한 번에 메모리에 올릴 수 없으므로 아래 방법을 쓴다.

#### ① 페이징 처리

```java
int pageSize = 100;
for (int i = 0; i < 10; i++) {
    List<Product> result = em.createQuery("select p from Product p", Product.class)
            .setFirstResult(i * pageSize)
            .setMaxResults(pageSize)
            .getResultList();

    for (Product product : result) {
        product.setPrice(product.getPrice() + 100);
    }
    em.flush();
    em.clear();
}
```

#### ② 하이버네이트 scroll / 무상태 세션

| 방법 | 특징 |
|---|---|
| **scroll** | JDBC 커서로 한 건씩 가져옴. 페이징보다 효율적. 일정 단위마다 `flush()` + `clear()` 필요 |
| **StatelessSession** | 영속성 컨텍스트·2차 캐시 없음. 변경 감지가 없어 `update()` 직접 호출. `flush()`/`clear()` 불필요 |

둘 다 JPA 표준이 아니라 하이버네이트 `Session`을 꺼내서 써야 한다.

> 💡 실무에서는 대량 처리에 **Spring Batch**나 **벌크 연산**(`update ... set ... where ...`)을 주로 쓴다.

---

## 7. SQL 쿼리 힌트

> **왜 필요할까?** 4~6장은 JPA 쪽에서 할 수 있는 최적화였다. 그래도 DB가 비효율적인 실행 계획을 고르면 소용없다. 이때는 DB에 "이렇게 실행해"라고 **직접 지시**해야 한다.

- JPA 표준에는 DB 힌트 기능이 없다. → 하이버네이트 `Session.addQueryHint()`를 써야 한다.
- 책 기준(Hibernate 4.3)으로는 **오라클 방언에서만** 동작한다.
- 실무에서 힌트가 꼭 필요한 복잡한 쿼리는 보통 **네이티브 쿼리**로 작성한다.

---

## 8. 트랜잭션을 지원하는 쓰기 지연과 성능 최적화

> **왜 필요할까?** 마지막은 따로 무언가를 추가하는 게 아니라, **JPA 구조(쓰기 지연) 자체가 주는 성능 이점**을 제대로 활용하는 이야기다. 6장에서 `flush()`로 모아서 보낸 SQL이 실제로 DB에 **한 번에** 가도록 만드는 게 8.1이고, 쓰기 지연이 **락 시간**까지 줄여준다는 게 8.2다.

### 8.1 쓰기 지연과 JDBC 배치

INSERT 쿼리 5번 = DB와 네트워크 통신 5번. JDBC SQL 배치를 쓰면 SQL을 모아서 **한 번에** 보낼 수 있다.

JPA는 영속성 컨텍스트가 SQL을 모아뒀다가 플러시 시점에 보내는 **쓰기 지연** 구조라서, 설정 하나로 SQL 배치를 적용할 수 있다.

```xml
<property name="hibernate.jdbc.batch_size" value="50"/>
```

```yaml
# Spring Boot
spring.jpa.properties.hibernate.jdbc.batch_size: 50
```

- 최대 50건씩 모아서 SQL 배치 실행
- ⚠️ **같은 SQL일 때만 배치**가 된다. 중간에 다른 처리(다른 엔티티 INSERT 등)가 끼면 배치가 끊긴다.

```java
em.persist(new Member());  // 1
em.persist(new Member());  // 2
em.persist(new Member());  // 3
em.persist(new Child());   // 4 → 여기서 1~3 배치 끊김
em.persist(new Member());  // 5
// → SQL 배치 3번 실행
```

- 엔티티가 섞여도 묶고 싶으면 `hibernate.order_inserts`, `hibernate.order_updates`를 `true`로 설정한다. (책에는 없는 내용)
- ⚠️ **`IDENTITY` 전략은 쓰기 지연 불가** → `persist()` 시점에 INSERT를 바로 실행해야 식별자를 알 수 있기 때문. 따라서 **JDBC 배치도 적용되지 않는다.**
  - MySQL의 `AUTO_INCREMENT`를 쓰면 대량 INSERT 시 JDBC 배치 효과를 볼 수 없다.

### 8.2 쓰기 지연이 성능을 높이는 또 다른 이유: 락 시간 단축

8.1이 **네트워크 통신 횟수**를 줄이는 이야기였다면, 8.2는 DB 락을 **잡고 있는 시간**을 줄이는 이야기다.

```java
update(memberA);  // UPDATE SQL A
비즈니스로직A();   // 오래 걸림
비즈니스로직B();   // 오래 걸림
commit();
```

| 방식 | DB 락 보유 시간 |
|---|---|
| JPA 미사용 | UPDATE 즉시 실행 → **비즈니스 로직 내내 로우 락 보유** |
| JPA 쓰기 지연 | 커밋 직전 플러시 때 UPDATE 실행 → **락 시간 최소화** |

→ 쓰기 지연 덕분에 DB 락이 걸리는 시간이 짧아져서 **동시에 더 많은 트랜잭션을 처리**할 수 있다.

> 💡 업데이트 내역을 메모리에 모아두고 커밋 직전에 한 번에 반영하는 방식이다. 업데이트가 몰려 락이 오래 걸리는 상황에서도 쓰기 지연이 유리하다.

---

## 9. 정리

**흐름 한 줄 요약**
예외가 나면 어떻게 되나(1) → 그 결과 영속성 컨텍스트가 달라지면 비교는 어떻게 하나(2) → 프록시가 끼면 비교가 또 어떻게 깨지나(3) → 이제 빠르게: 쿼리 수(4) → 조회 무게(5) → 대량 처리(6) → DB 직접 지시(7) → 쓰기 지연 활용(8)

| 주제 | 핵심 |
|---|---|
| **예외 처리** | JPA 예외는 모두 언체크. 롤백 표시 예외 vs 미표시 예외. 스프링은 `@Repository`에서 `DataAccessException`으로 변환. 롤백해도 엔티티 객체는 원복되지 않음 |
| **엔티티 비교** | 같은 영속성 컨텍스트면 `==` 보장. 다르면 `equals()`(비즈니스 키)로 비교 |
| **프록시 심화** | 프록시 먼저 조회 시 `find()`도 프록시 반환. 타입은 `instanceof`, 값은 getter. 부모 프록시는 자식으로 캐스팅 불가 → 인터페이스·비지터 패턴으로 해결 |
| **N+1 문제** | 즉시·지연 로딩 모두 발생. **전부 LAZY + 필요한 곳만 페치 조인**. 컬렉션 페이징은 `default_batch_fetch_size` |
| **읽기 전용 최적화** | 스칼라 조회 / `readOnly` 힌트(메모리) / `@Transactional(readOnly = true)`(속도) |
| **배치 처리** | 등록: 일정 단위마다 `flush()` + `clear()`. 수정: 페이징 / scroll / StatelessSession |
| **SQL 쿼리 힌트** | JPA 미지원 → 하이버네이트 `addQueryHint()` |
| **쓰기 지연** | `hibernate.jdbc.batch_size`로 JDBC 배치. **IDENTITY 전략은 배치 불가**. 커밋 직전에 SQL을 보내 **락 시간 단축** |
