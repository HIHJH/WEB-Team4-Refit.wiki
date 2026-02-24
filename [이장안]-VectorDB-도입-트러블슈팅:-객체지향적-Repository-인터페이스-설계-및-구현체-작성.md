# VectorDB 도입 트러블슈팅: 객체지향적 Repository 인터페이스 설계 및 구현체 작성

## 1. 배경
Refit 프로젝트에서는 사용자 질문 임베딩과 각 질문의 카테고리 임베딩을 저장하고 유사도를 검색하기 위해 **Qdrant**라는 벡터 데이터베이스(Vector DB)를 도입했습니다. 

처음 Qdrant를 연동할 때 직면한 문제는 다음과 같았습니다.
- **Qdrant의 고유한 PK 정책 대응**: 우리 프로젝트의 관계형 DB 엔티티는 모두 `Long` 형태의 PK를 사용합니다. 하지만 Qdrant는 `Unsigned Integer`와 `UUID` 두 가지 타입의 키(PointId)만 지원하며, 각 타입마다 인터페이스와 주입 방식이 달랐습니다. 현재는 UUID 기반 엔티티가 없더라도, 향후 확장성이나 Qdrant의 스펙 변경을 고려해 이 두 가지 PK 타입을 깔끔하게 추상화해 둘 필요가 있었습니다.
- **RDB 형태의 편리한 사용 경험 요구**: 기존의 Spring Data JPA `Repository` 인터페이스처럼 백엔드 개발자들이 익숙하게 사용할 수 있는 공통적인 인터페이스 구조가 필요했습니다. 매번 Qdrant의 복잡한 gRPC 클라이언트를 직접 다루는 것은 비즈니스 로직에 집중하는 것을 방해합니다.
- **유지보수와 확장이 쉬운 구조 (그리고 한계점 식별)**: Qdrant 통신 규약을 각 서비스 단에서 매번 짜지 않도록 공통된 처리를 뽑아내고자 했습니다. 다만 이 과정에서 "향후 여러 벡터를 가진 `MultiVectorDocument`가 들어왔을 때 현재의 설계가 유연하게 버틸 수 있을까?"에 대한 고민을 남기게 되었습니다.

---

## 2. 문제 해결 전략: 추상화와 다형성 적용
이러한 문제를 해결하기 위해, 객체지향의 다형성 메커니즘을 적극적으로 활용한 **계층형 Repository 아키텍처**를 설계했습니다.

### 2.1. 도메인 모델 추상화 (VectorDocumentBase)
가장 먼저 벡터에 저장될 도메인들의 공통점을 추출하여 `VectorDocumentBase<K>` 인터페이스를 정의했습니다. 여기서 `K`는 엔티티의 ID 타입을 의미하는 제네릭입니다.

이후, 단일 벡터값을 가지는 도메인들을 위해 이를 상속받는 `SingleVectorDocument<K>` 인터페이스를 정의하고, 필요한 페이로드와 벡터값을 반환하는 규약을 통일했습니다.

### 2.2. 최상위 인터페이스 정의 (VectorRepository)
Spring Data JPA와 유사하게 동작하도록 CRUD 및 유사도 검색 메서드를 모아놓은 `VectorRepository<K, V>` 최상위 인터페이스를 설계했습니다. (예: `save()`, `deleteById()`, `searchSimilar()` 등)

### 2.3. 공통 구현체 (QdrantSingleVectorRepository)
`QdrantClient`를 주입받아 직접 통신하는 계층입니다. 여기에는 다음과 같은 공통 로직이 선언되었습니다.
- **컬렉션 초기화 로직**: 존재 여부 확인 후 `CreateCollection` 호출
- **공통 쿼리 매핑**: 도메인 엔티티(`V`)를 Qdrant 통신 규약인 `PointStruct`로 변환하여 API 호출
- **Payload 변환**: `Map<String, Object>` 형태의 데이터를 Qdrant의 `JsonWithInt` 구조로 변환하는 유틸리티 메서드 도입

하지만, 이 계층만으로는 Qdrant가 고유하게 요구하는 `PointId`(UUID 혹은 Unsigned Integer만 지원)와 우리 도메인의 ID(`K`) 간의 변환 정책을 강제할 수 없었습니다. 따라서 이를 하위 클래스에 위임하는 **템플릿 메서드 패턴(Template Method Pattern)**을 사용했습니다.

```java
// 하위 클래스에 타입 변환 책임을 위임하는 추상 메서드
protected abstract Common.PointId convertIdToPointId(K id);
protected abstract K convertPointIdToId(Common.PointId pointId);
```

### 2.4. ID 타입에 따른 구체 클래스 분리
마지막으로 상단에서 정의한 템플릿 메서드를 구현하여, 각각의 ID 타입을 명시적으로 처리하는 클래스를 각각 분리하여 작성했습니다.

- `QdrantLongSingleVectorRepository`: ID 타입을 `Long`으로 고정. Qdrant의 `PointIdFactory.id(id)` 정수형을 사용.
- `QdrantUuidSingleVectorRepository`: ID 타입을 `UUID`로 고정. Qdrant의 `PointIdFactory.id(UUID)`를 사용.

결과적으로, 새로운 벡터 엔티티를 추가할 때, 엔티티의 Id 타입에 맞는 상위 클래스를 상속받기만 하면 복잡한 Qdrant Client 제어 코드 없이도 저장소의 기능을 모두 상속받아 사용할 수 있게 되었습니다.

---

## 3. 발생했던 문제와 해결 (비동기 및 예외 처리)
Qdrant의 공식 자바 클라이언트는 비동기(Asynchronous) 방식의 `ListenableFuture`를 기본으로 제공했습니다. 하지만 현재 우리 서버 아키텍처의 서비스 계층은 동기 방식(MVC, Transactional)으로 작성되어 있었습니다.

이를 우회하기 위해 `Blocker`라는 함수형 인터페이스를 만들고 `block()` 이라는 도우미 메서드를 두어, 비동기 호출을 블로킹하고 내부에서 발생한 `ExecutionException`등을 런타임 예외로 잡아 올려주는 처리를 추가했습니다. 
이 덕분에 상위 계층인 비즈니스 서비스 로직에서는 벡터 DB가 비동기로 동작하는지 여부를 몰라도 안전하게 코드를 짤 수 있었고, 트랜잭션 흐름도 훨씬 직관적으로 제어할 수 있게 되었습니다.

---

## 4. 로직의 확장성과 향후 도전 과제

현재의 `VectorRepository`와 `QdrantSingleVectorRepository` 계층 설계는 초기 목표였던 **`SingleVectorDocument` 형태의 다양한 엔티티 저장**을 훌륭하게 완수했습니다. 
새로운 단일 임베딩 도메인을 추가할 때 기존 공통 코드를 건드리지 않고, 최상위 클래스만 상속받아 유연하게 확장(OCP 준수)할 수 있다는 객체지향적 설계의 이점을 누릴 수 있었습니다.

하지만 기능 개발을 마치고 코드를 돌아보았을 때, **다중 벡터(Multi-Vector) 환경에 대한 새로운 도전 과제**를 마주하게 되었습니다.
만약 추후에 카테고리나 질문 데이터가 복잡해지면서 하나의 도메인 안에 여러 개의 임베딩 벡터가 들어가는 `MultiVectorDocument`를 지원하게 된다면 어떻게 될까요? 

현재 구조에서는 `QdrantSingleVectorRepository` 내부에 `createSingleVectorDocument`와 같은 팩토리 메서드나, 벡터 규약 단위를 1개로 한정 짓는 로직들이 결합되어 있어 `MultiVectorDocument`를 그대로 수용하기 어렵습니다. 

결국 다중 벡터를 도입하기 위해서는 이 SingleVector 전용 Repository를 단순히 복제하는 것이 아니라, "Entity 객체를 Qdrant의 Payload와 Vector 규약으로 직렬화/역직렬화하는 **매퍼(Mapper)** 역할을 인터페이스로 분리"하여 저장 로직과 페이로드 매핑의 책임을 완전히 끊어내는 더 높은 수준의 객체지향적 재추상화를 고민해야 함을 깨달았습니다. 