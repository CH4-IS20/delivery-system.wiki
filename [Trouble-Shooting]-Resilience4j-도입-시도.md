- **문제** : MSA 를 kafka 등의 메시징, 큐 기반으로 통신하는 것이 아닌 feignClient 로 통신하기 때문에 통신 실패를 대비한 롤백( Order 생성 시 상품재고감소 복구)이 필요했음.
<br>

- **해결( X → 시도 후 코드 rolback )**
    1. Resilience4j 를 Order create 메소드에 지정하고, client 통신 에러가 아닌 비즈니스 로직의 실패에 대해,  상품 재고 복구 메소드를 `fallback` 메소드로 지정하였음.
    2. 이는 Resilience4j 의 개념과는 약간 결이 다르고, 비즈니스 로직 전반에 대한 에러를 따로 처리하기 힘들었음
        1. 커스텀 예외클래스는 RuntimeException 을 상속하는데, Exception 에 대한 추가적인 처리를 따로 해야함
        2. `@Transactional` 은 기본적으로 RuntimeException 에 대해 롤백을 하는데, 설정으로 Exception 타입에 대해 동작하도록 수정까지 해야 함. 
        3. **Mocking 기반의 테스트에서 fallback 메소드로 만든 재고 복구 로직을 테스트 하기 힘듦**.

<br>

- **결과 :**
    - Resilience4j 적용을 되돌리고, try-catch 로 직접 비즈니스 로직에서 발생할 수 있는 에러를 catch 해 상품 재고 복구 로직(feignClient)을 실행하였음.
    - **리팩토링 가능성 :** Resilience4j 를 비즈니스 로직이 아닌 각 FeignClient 의 요청과 관련된 메소드에 적용하여, 실패 처리에 대해 기본 데이터를 넘겨줌으로써 서버 에러를 어느정도 해결할 수 있을 것 같음