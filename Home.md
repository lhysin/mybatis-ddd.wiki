Mybatis 를 사용함에 있어 반복 패턴을 최소화 하고자 Domain Driven Design 패턴으로 구현된 기능 및 기타 기능을 제공하는 라이브러리.

---

https://cjics.cj.net/confluence/plugins/servlet/confluence/placeholder/macro?definition=e3RvY30&locale=ko_KR&version=2

dialect 기능을 추후에 지원할 예정이며, 현재 Oracle DB 만 호환 가능.

# 목차

1. [Mybatis Domain Driven Design](#1-mybatis-domain-driven-design)
2. [Spec](#2-spec)
3. [Interface](#3-interface)
4. [CodeTypeHandler](#4-codetypehandler)
5. [ETC](#5-etc)


# 1. Mybatis Domain Driven Design

MyBatis의 의 dynamic 쿼리 수행 기능을 활용하여 JPA 인터페이스와 유사한 구현체를 제공

아래와 같은 provider 를 사용.

org.apache.ibatis.annotations.SelectProvider

org.apache.ibatis.annotations.InsertProvider

org.apache.ibatis.annotations.UpdateProvider

org.apache.ibatis.annotations.DeleteProvider

# 2. Spec

provider를 사용하는 인터페이스의 구현체를 동작시키기 위해서는 아래와 같은 spec 정의가 필요.

- @Table.name : 테이블 명
- @Table.schema : 스키마 명
- @Id : 테이블의 PK
- @Column.name : 컬럼 명
- @Column.insertable : 컬럼 insert 여부
- @Column.updatable : 컬럼 update 여부

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface Table {
    String name();
    String schema() default "";
}

@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface Id {
}

@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface Column {
    String name();
    boolean insertable() default true;
    boolean updatable() default true;
}
```


예제

```java
@Getter
@Table(name = "ITEM", schema = "ADM")
@Builder
@AllArgsConstructor(access = AccessLevel.PACKAGE)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Item {

    @Id
    @Column(name = "ITEM_SEQ")
    private Long itemSeq;

    @Column(name = "ITEM_NAME")
    private String itemName;
}

```


# 3. Interface


아래 정의된 인터페이스에 대한 구현체를 제공한다.

### 3-1 CrudMapper

CRUD를 지원하는 인터페이스

- ~~save : 지원하지 않음.~~
- findById : 테이블의 PK를 통해 단일 객체를 조회.
- findAllById : 테이블의 PK 목록을 통해 여러 객체를 조회.
- count : 테이블의 전체 갯수를 조회.
- deleteById : 테이블의 PK를 통해 삭제 처리.
- delete : 테이블 entity를 통해 삭제 처리.
- deleteAllById : 테이블의 PK 목록을 통해 삭제 처리.
- create : 테이블 entity를 통해 생성 처리.
- update : 테이블 entity를 통해 수정 처리. (모든 필드 update)
- dynamicUIpdate : 테이블 entity를 통해 수정 처리. (value가 null이 아닌 필드만 update)
- createAll : 테이블 entity 목록을 통해 대량 생성 처리.

```java
public interface CrudMapper<T, ID extends Serializable> {

    @InsertProvider(type = CrudSqlProvider.class)
    int save(T entity);

    @SelectProvider(type = CrudSqlProvider.class)
    Optional<T> findById(ID id);

    @SelectProvider(type = CrudSqlProvider.class)
    List<T> findAllById(@Param("ids") Iterable<ID> ids);

    @SelectProvider(type = CrudSqlProvider.class)
    long count();

    @DeleteProvider(type = CrudSqlProvider.class)
    int deleteById(ID id);

    @DeleteProvider(type = CrudSqlProvider.class)
    int delete(T entity);

    @DeleteProvider(type = CrudSqlProvider.class)
    int deleteAllById(@Param("ids") Iterable<ID> ids);

    @InsertProvider(type = CrudSqlProvider.class)
    int create(T entity);

    @UpdateProvider(type = CrudSqlProvider.class)
    int update(T entity);

    @UpdateProvider(type = CrudSqlProvider.class)
    int dynamicUpdate(T entity);

    @InsertProvider(type = CrudSqlProvider.class)
    int createAll(@Param("entities") Iterable<T> entities);

}
```

예제

```java
// 데이터 생성
Customer freshCustomer = Customer.builder()
    .custNo("FRESH_CUSTOMER")
    .firstName("FIRST_N")
    .lastName("LAST_N_")
    .age(10)
    .createdAt(LocalDateTime.now())
    .updatedAt(LocalDateTime.now())
    .build();
customerMapper.create(freshCustomer);

// 데이터 수정
Customer updatableCstomer = Customer.builder()
    .custNo("20220101")
    .firstName("FIRST_N")
    .lastName("LAST_N_")
    .age(20)
    .createdAt(LocalDateTime.now())
    .updatedAt(LocalDateTime.now())
    .build();

customerMapper.update(updatableCstomer);

// 데이터 대량 등록
List<Customer> customers = IntStream.range(0, 1000)
    .mapToObj(i -> Customer.builder()
        .custNo("2022_BULK_".concat(String.valueOf(i)))
        .firstName("FIRST_N_".concat(String.valueOf(i)))
        .lastName("LAST_N_".concat(String.valueOf(i)))
        .age(i)
        .build())
    .toList();

customerMapper.createAll(customers);

// 데이터 삭제
Customer customer = customerMapper.findById("20220108")
    .orElseThrow(NoSuchElementException::new);

customerMapper.delete(customer);

// 데이터 조회
Customer customer = customerMapper.findById("20220101")
    .orElseThrow(NoSuchElementException::new);

// 대량 데이터 조회
List<String> customerIds = new ArrayList<>();
customerIds.add("20220101");
customerIds.add("20220102");
customerIds.add("20220103");
List<Customer> customers = customerMapper.findAllById(customerIds);

```

### 3-2 PagingAndSortingMapper

Paging이 필요한 select를 지원한다.

- Pageable 인터페이스를 통해 요청을 하시 페이징 처리된 테이블 데이터를 조회.
- join 테이블이 아닌 단일 테이블만 지원.

```java
public interface Pageable {
    long getOffset();
    int getLimit();
    Sort getSort();
}

public interface PagingAndSortingMapper<T, ID extends Serializable> {

    @SelectProvider(type = PagingAndSortingSqlProvider.class)
    List<T> findAll(Pageable pageable);

}
```


예제

```java
// 페이징 데이터 조회
Sort sort = Sort.by("age")
    .and(Sort.Direction.DESC, "firstName");
Pageable req = PageRequest.of(2, 3, sort);
List<Customer> customers = customerMapper.findAll(req);
```


- Sort

```java
public class Sort {
    private final List<Order> orders;
    private Sort(Order order) {
        this.orders = new ArrayList<>();
        this.orders.add(order);
    }

    private Sort(List<Order> orders) {
        this.orders = orders;
    }

    public static Sort by(Direction direction, String property) {
        return new Sort(new Order(direction, property));
    }

    public static Sort by(String property) {
        return Sort.by(Direction.ASC, property);
    }

    public Sort and(Direction direction, String property) {
        this.getOrders().add(new Order(direction, property));
        return new Sort(this.getOrders());
    }

    public Sort and(String property) {
        this.getOrders().add(new Order(Direction.ASC, property));
        return new Sort(this.getOrders());
    }

    public List<Order> getOrders() {
        return this.orders;
    }

    public enum Direction {
        ASC,
        DESC
    }

    public static class Order {
        private final Direction direction;
        private final String property;

        public Order(Direction direction, String property) {
            this.direction = direction;
            this.property = property;
        }

        public Direction getDirection() {
            return this.direction;
        }

        public String getProperty() {
            return this.property;
        }
    }

}
```
    

### 3-3 QueryByCriteriaMapper

Criteria 객체를 활용한 Dynamic select 를 지원한다.

- WhereClause 가 정의된 클래스의 필드가 존재하는 경우 조건에 맞추어 dynamic 한 조회를 지원.

@WhereClause.comparison : 연산자

```java
public enum Comparison {

    /**
     * ADN field = value
     */
    EQUAL("="),

    /**
     * ADN field != value
     */
    NOT_EQUAL("!="),

    /**
     * ADN field > value
     */
    GREATER_THAN(">"),

    /**
     * ADN field >= value
     */
    GREATER_THAN_EQUAL(">="),

    /**
     * ADN field < value
     */
    LESS_THAN("<"),
    /**
     * ADN field <= value
     */
    LESS_THAN_EQUAL("<="),

    /**
     * ADN field LIKE value || '%'
     */
    START_WITH_LIKE("LIKE"),

    /**
     * ADN field LIKE '%' || value
     */
    END_WITH_LIKE("LIKE"),

    /**
     * ADN field LIKE '%' || value || '%'
     */
    ANY_LIKE("LIKE"),

    /**
     * ADN field IN (value)
     * <br>
     * ADN field IN (value1, value2, value3 ...)
     */
    IN("IN"),

    /**
     * ADN field NOT_IN (value)
     * <br>
     * ADN field NOT_IN (value1, value2, value3 ...)
     */
    NOT_IN("NOT IN")
}
```
    

@WhereClause.Column : @Column 컬럼 정보

@WhereClause.optional : 조건 필수 여부

- Criteria
```java
public interface Criteria<T> {

    /**
     * @param <T> probe type
     * @param probe probe
     * @return {@link Criteria}
     */
    static <T> Criteria<T> of(T probe) {
        return new TypedCriteria<>(probe);
    }

    /**
     * @param <T> probe type
     * @param probe probe
     * @param pageable {@link Pageable}
     * @return {@link Criteria}
     */
    static <T> Criteria<T> of(T probe, Pageable pageable) {
        return new TypedCriteria<>(probe, pageable);
    }

    /**
     * @param <T> probe type
     * @param probe probe
     * @param sort {@link Sort}
     * @return {@link Criteria}
     */
    static <T> Criteria<T> of(T probe, Sort sort) {
        return new TypedCriteria<>(probe, sort);
    }

    /**
     * @return the probe
     */
    T getProbe();

    /**
     * nullable pageable.
     *
     * @return {@link Pageable}
     */
    Pageable getPageable();

    /**
     * nullable sort.
     *
     * @return {@link Sort}
     */
    Sort getSort();

    /**
     * Create where clause list.
     *
     * @param column the column
     * @return the list
     */
    List<String> createWhereClause(Column column);

    /**
     * Gets probe type.
     *
     * @return the probe type
     */
    default Class<?> getProbeType() {
        return getProbe().getClass();
    }
}
 
```
    

```java
public interface QueryByCriteriaMapper<T, ID extends Serializable> {

    @SelectProvider(type = QueryByCriteriaProvider.class)
    Optional<T> findOne(Criteria<?> criteria);

    @SelectProvider(type = QueryByCriteriaProvider.class)
    List<T> findBy(Criteria<?> criteria);

    @SelectProvider(type = QueryByCriteriaProvider.class)
    long countBy(Criteria<?> criteria);

}
```

예제

```java
// findOne
Order order = orderMapper.findOne(
        Criteria.of(
                OrderCriteria.builder()
                        .name("x")
                        .build()
        )
).orElseThrow();

// findBy
List<Order> orderList = orderMapper.findBy(
    Criteria.of(
        OrderCriteria.builder()
            .name("x")
            .build()
        , Sort.by(Sort.Direction.DESC, "ordNo")
    )
);

// countBy
long count = orderMapper.countBy(
    Criteria.of(
        OrderCriteria.builder()
            .name("x")
            .build()
    )
);
```

# 4. CodeTypeHandler

테이블 데이터 중 코드값을 java enum 으로 변환 시 등록하는 TypeHandler 단순화 하여 제공.

```java
// Config
@Configuration
@RequiredArgsConstructor
public class AppendixConfig {

    private final SqlSessionFactory sqlSessionFactory;

    /**
     * Dynamic Register type handler.
     */
    @PostConstruct
    public void registerTypeHandler() {
        TypeHandlerRegistry typeHandlerRegistry = sqlSessionFactory.getConfiguration()
            .getTypeHandlerRegistry();

        typeHandlerRegistry.register(new CodeTypeHandler<>(Grade.class));

    }

}

public interface Code {
  String getCode();
}

public class CodeTypeHandler<E extends Enum<E>> extends BaseTypeHandler<Code> {
  private final Class<E> type;
  ...
  private Code getCode(String str) {
        return Arrays.stream(type.getEnumConstants())
            .filter(Code.class::isInstance)
            .map(Code.class::cast)
            .filter(code -> code.getCode().equals(str))
            .findFirst()
            .orElse(null);
    }
}

public enum Grade implements Code {
    ONE("1"), TWO("2"), //...
    SIX("6")
}
```


# 5. ETC


- PK가 Auto Increment 인 경우
```java
@Repository
public interface ItemRepository extends CrudMapper<ItemEntity, Long> {
    @Override
    @InsertProvider(type = CrudSqlProvider.class, method = "create")
    @Options(useGeneratedKeys = true, keyProperty = "itemCd")
    int create(ItemEntity entity);
}
// create 를 재정의 하고, useGeneratedKeys 설정을 사용.
```
    
- PK가 Sequence 인 경우
```java
@Repository
public interface ItemRepository extends CrudMapper<ItemEntity, Long> {
    @Override
    @InsertProvider(type = CrudSqlProvider.class, method = "create")
    @SelectKey(keyColumn = "ITEM_SEQ", keyProperty = "itemSeq", resultType = Integer.class, before = true, statement = "SELECT ITEM_SEQUENCE.nextval FROM DUAL")
    int create(ItemEntity entity);
}

// create 를 재정의 하고, @SelectKey 사용.
```
    

### 참조

- https://mybatis.org/mybatis-dynamic-sql/docs/mybatis3.html
- https://medium.com/cj-onstyle/jpa%EA%B0%80-%EB%B6%80%EB%9F%AC%EC%9A%B4-mybatis-e0cfb2f216fb