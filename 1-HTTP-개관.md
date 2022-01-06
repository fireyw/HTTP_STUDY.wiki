HTTP

- HTTP는 Hypertext Transfer Protocol의 약자로, 전 세계의 웹브라우저, 서버, 웹 애플리케이션이 모두 사용하는 인터넷 공용어
- 신뢰성 있는 데이터 전송 프로토콜
- 거리에 상관없이 데이터 전송 중 손상되거나 꼬이지 않음을 보장

웹 클라이언트와 서버 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/86f592f2-6ac0-4573-bdf2-d318b683d980/Untitled.png)

[https://www.google.com/doodles](https://www.google.com/doodles) 접속 시도

- 웹브라우저 HTTPS 요청을 www.google.com에 보내고 서버는 /doodles를 찾고 성공했다면 그것의 타입, 길이 등의 정보와 함께 HTTP 응답에 실어서 클라이언트에게 전송

URI

- 통합 자원 식별자 (Uniform Resource Identifier)
- 인터넷의 우편물 주소 같은것
    - https://www.google.com/doodles/test.gif
    1. HTTPS 프로토콜을 사용해라
    2. [www.google.com](http://www.google.com) 으로 이동해라
    3. /doodles/test.gif 로 부르는 리소스를 가져와라
- URI에는 URL과 URN 두가지가 있다
    - URL(Uniform Resource Locator): 특정 서버의 리소스에 대한 구체적인 위치 서술
        - 오늘날 대부분의 URI는 URL을 의미한다
    - 유니폼 리소스 이름 (Uniform Resource Name)
        - 리소스의 위치에 영향을 받지 않는 유일무이한 이름 역할

트랜잭션

- 클라이언트의 요청 명령과 서버의 응답 결과로 구성

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/43d626ee-d586-45f8-828b-f2b0156c708a/Untitled.png)

- 메서드
    - 서버에게 어떤 동작을 취해져야하는지 알려줌
    - 모든 HTTP 요청 메시지는 한 개의 메서드를 가짐
    - GET:서버에서 클라이언트로 지정한 리소스를 보내라
    - PUT: 클라이언트에서 서버로 보낸 데이터를 지정한 이름의 리소스로 저장하라(update)
    - POST: 클라이언트 데이터를 서버 게이트웨이 애플리케이션으로 보내라(create)

- 상태 코드
    - 모든 HTTP 응답 메시지는 상태 코드와 함께 반환
    - 클라이언트의 요청의 성공 여부 등을 알려주는 세 자리 숫자
    - 200: 성공. 문서가 바르게 반환됨
    - 404: 리소스를 찾을 수 없음
    - 302: 다시 보내라. 다른 곳에 가서 리소스를 가져가라
    
- TCP 커넥션
    - TCP (Transmission Control Protocol, 전송 제어 프로토콜)
    - 역할
        - 오류 없는 데이터 전송
        - 순서에 맞는 전달 (언제나 보낸 순서대로 도착)
        - 조각나지 않는 데이터 스트림 (언제나 어떤 크기로든 전송 가능)
    - TCP/IP
        - 패킷 교환 네트워크 프로토콜의 집합
        - 일단 TCP 커넥션이 맺어지면, 클라이언트-서버 간의 HTTP 메시지가 없어지거나, 손상되거나, 순서가 바뀌어 수신되는 일은 결코 없다.
- 접속, IP 주소, 포트번호
    - HTTP 메시지를 전송하려면 IP (Internet Protocol, 인터넷 프로토콜) 주소와 포트번호를 사용해 클라이언트와 서버 사이에 TCP/IP 커넥션을 맺어야 함
    - 표현 형식: ‘IP 주소:포트번호’
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a41d12c3-2b66-45af-8e14-799b2a6b5abd/Untitled.png)
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2e192148-3264-4e78-8429-bb06f2b230f4/Untitled.png)