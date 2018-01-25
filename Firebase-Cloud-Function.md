### 함수의 수명 주기
1. 개발자가 실시간 데이터베이스와 같은 이벤트 공급자를 선택하고 함수를 실행할 조건을 정의하여 새 함수의 코드를 작성합니다.
2. 개발자가 함수를 배포하고 Firebase에서 선택한 이벤트 공급자에 함수를 연결합니다.
3. 이벤트 공급자가 함수의 조건과 일치하는 이벤트를 생성하면 코드가 호출됩니다.
4. 함수가 다수의 이벤트를 처리 중인 경우 Google에서 작업을 신속하게 처리하기 위해 인스턴스를 더 만듭니다. 함수가 유휴 상태면 인스턴스가 정리됩니다.
5. 개발자가 업데이트된 코드를 배포하여 함수를 업데이트하면 이전 버전의 모든 인스턴스가 정리되고 새 인스턴스로 교체됩니다.
6. 개발자가 함수를 삭제하면 모든 인스턴스가 정리되고 함수와 이벤트 공급자 간의 연결이 삭제됩니다.

### Firebase cloud function 구현 단계
1. Cloud 함수 설정 : Firebase CLI를 설치하고 Firebase 프로젝트의 Cloud 함수를 초기화합니다.
2. 함수 작성 : Firebase 서비스, Google Cloud 서비스 또는 기타 이벤트 공급자의 이벤트를 처리하기 위해 자바스크립트 코드를 작성합니다.
3. 배포 및 모니터링 : Firebase CLI를 사용하여 함수를 배포합니다. Firebase 콘솔을 사용하면 로그를 확인하고 검색할 수 있습니다.

### firebase cloud function 개발 환경 구축

firebase init function 수행
다음과 같이 수행


[firebase cloud function](https://firebase.google.com/docs/functions/?hl=ko)

[firebase cloud function 구현](https://firebase.google.com/docs/functions/get-started?hl=ko)

[cloud function reference](https://firebase.google.com/docs/reference/functions/?hl=ko)