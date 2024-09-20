- **문제** : MSA 특성 상 다른 도메인의 데이터를 같은 서버 db 에서 가져와 매핑할 수 없다. 따라서 Request 객체에 많은 필드를 넣을 수 밖에 없는데, 요청 시에 Request 객체 값과 관련한 에러를 자세히 알 수가 없어, 디버깅이 힘들다.
<br>

- **해결**:
  1. spring validation 을 이용하여 Request 객체의 필드마다 데이터 검증 
  2. 커스텀 ErrorResponse 클래스에  `Map<String, String> validation` 필드 생성
  3. 요청 검증 에러 발생 시의 타입인 `MethodArgumentNotValidException` 을 핸들링 하는 메소드를 GlobalExceptionHandler 에 지정해 에러 결과를 바인딩해 에러가 난 필드를 validation에 저장함
<br>

- **결과:** 각각의 서비스를 api 테스트를 할 때, 모호했던 request 값을 요구에 맞게 정확한 값을 넣는데 도움이 됐고, 잘못된 요청 시의 에러를 빠르게 발견하고 정확한 테스트 진행이 가능하게 되었음.