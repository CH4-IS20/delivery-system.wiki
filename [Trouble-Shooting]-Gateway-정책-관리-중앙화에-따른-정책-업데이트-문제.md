- **문제 정의** : 모든 요청의 라우팅을 담당하는 Gateway에서 엔드포인트 별 권한 정책을 직접 담당한다면, 정책이 업데이트 되는 경우 재시동을 해야 하는 문제가 발생할 수 있다.

![image](https://github.com/user-attachments/assets/1744cde6-c6ef-4912-8558-e75fbfbc3aef)

<br>

- **해결 과정** : Redis에 엔드포인트 별 권한을 저장하여, 무중단 정책 반영

![image](https://github.com/user-attachments/assets/0d2385ca-9ee6-429a-bc75-8c741d3e393f)

<br>
