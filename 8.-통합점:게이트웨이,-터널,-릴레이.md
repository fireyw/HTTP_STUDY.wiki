## 8.1 게이트웨이 : 

 

### 큰 역할 두 가지.

### 1)리소스와 어플리케이션을 연결하는 역할.

#### 2)HTTP 트래픽을 다른 프로토콜로 자동변환하여,
      HTTP 클라이언트가 바로 서버접속 가능하게 해줌.

 


***
### 종류 

### * 클라이언트 게이트웨이

      : 클라이언트와 외래 프로토콜(영어로 아시는분..)로 통신. 
        서버와는 http로 통신

 

 

### * 서버 게이트웨이

      : 클라이언트와 HTTP로 통신, 
        서버와는 외래프로토콜로 통신.

 

### * 8.2.2HTTP/*: 서버 측 웹 게이트웨이

      : 클라이언트로부터 받은 HTTP 요청을 다른 프로토콜로 전환

 
![](https://jeuxdeau.gitbook.io/~/files/v0/b/gitbook-28427.appspot.com/o/assets%2F-M2sVIqL1jLZHEcbDW41%2F-M2sVS0EyNvuclZo64jT%2F-M2sVT4JMu4AZSZizo0I%2Fchapter_8_2.png?generation=1584717266838707&alt=media)


 
### 8.3 리소스 게이트웨이

 
### 게이트웨이의 가장 일반적형태인 
### 애플리케이션 서버는 목적지서버+게이트웨이를 하나로 결합함.

### 클라이언트는 어플리케이션 서버와 통신하고, 어플리케이션 서버는 게이트웨이를 통해 어플리케이션 프로그램과 통신한다

      Ex)1)클라이언트 <-> 어플리케이션 서버 <-> 어플리케이션 프로그램

![](https://jeuxdeau.gitbook.io/~/files/v0/b/gitbook-28427.appspot.com/o/assets%2F-M2sVIqL1jLZHEcbDW41%2F-M2sVS0EyNvuclZo64jT%2F-M2sVT4LexwNkjyEnLrx%2Fchapter_8_3.png?generation=1584717265685498&alt=media)

      2)어플리케이션 서버 <-> 게이트웨이 <-> 어플리케이션 프로그램

![](https://jeuxdeau.gitbook.io/~/files/v0/b/gitbook-28427.appspot.com/o/assets%2F-M2sVIqL1jLZHEcbDW41%2F-M2sVS0EyNvuclZo64jT%2F-M2sVT4NOCL8TuFR1tqe%2Fchapter_8_4.png?generation=1584717264530434&alt=media)

 

### 8.5 터널

### ①HTTP 를 지원하지 않는 어플리케이션에 
### HTTP 어플리케이션을 사용해 접근하는 방법을 제공

 

### 보통 터널을 사용하는 이유: HTTP 커넥션을 사용해 
### 다른종류의 프로토콜 트래픽과 통신 가능하게 하기위해。

 

### 웹터널이 커넥션을 맺는 메소드 :CONNECTION

### 특징: 터널게이트웨이가 목적서버와 포트에 TCP커넥션을 맺고 클라이언트<->서버 간의 데이터를 무조건 전달을 요청함.

![](https://jeuxdeau.gitbook.io/~/files/v0/b/gitbook-28427.appspot.com/o/assets%2F-M2sVIqL1jLZHEcbDW41%2F-M2sVS0EyNvuclZo64jT%2F-M2sVT4PmwTD9RHlDlqC%2Fchapter_8_5.png?generation=1584717266145279&alt=media)

***예시는** SSL**터널** & SSL**트래픽임. CONNECT메소드는 모든 서버/프로토콜에** TCP**커넥션사용이 가능하다.**

### (e) HTTP터널연결된 시점부터,  터널통해 전송되는 클라이언트의 모든 데이터는 TCP커넥션(443포트로연결된거) 으로 양방향으로 전달됨.

 

### CONNECT의 REQUEST 메시지

--------------------------------------------------

      CONNECT home.netscape.com:443 HTTP/1.0
      User-agent: Mozilla/4.0

--------------------------------------------------