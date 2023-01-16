## HTTP 프로토콜

![w301](https://user-images.githubusercontent.com/33480561/212643049-a33212ad-02f9-400c-a834-c143fd74b61d.png)

웹에서 통용되는 데이터 교환의 근간이 되는 **클라이언트** - **서버** 프로토콜이다.

### HTTP Request / Response

![w3-1](https://user-images.githubusercontent.com/33480561/212643050-c494f80b-5cd7-49b5-b6a8-2855d11de9a1.gif)

클라이언트로부터 웹 서버로 전달된 메시지는 Request, 웹 서버에서 클라이언트의 요구를 처리해 다시 클라이언트로 반환하는 메시지는 Response로 불린다.

![w302](https://user-images.githubusercontent.com/33480561/212643043-ae5d1b29-03f5-4636-9867-a6d63358288b.png)

HTTP 프로토콜을 이용한 원활한 데이터 교환을 위해 각 HTTP request / response 메시지를 이용해 요청 자원의 기술과 반환할 자원, 및 결과의 상태 코드를 반환한다.

### HTTP Request

![w303](https://user-images.githubusercontent.com/33480561/212643040-7d2aecd6-b58a-4a72-b2fa-577b519d396a.png)

HTTP 요청의 첫 줄은 Request Line으로, 

Request Line : **HTTP 메서드**, **path**, **HTTP 버전**

으로 구성된다.
* **HTTP 메서드** : 클라이언트가 `원하는 동작`을 기술 (e.g., 자원의 요청, 데이터 전송 등)
* **path** : 원하는 `자원으로의 위치`를 지정
* **HTTP 버전** : 사용하는 프로토콜의 버전

### HTTP Response

<img width="836" alt="w304" src="https://user-images.githubusercontent.com/33480561/212643023-3006fe9c-3aa7-4607-9d16-0f98ba4ea34a.png">

Content-Type 헤더: 리스폰스 body가 데이터의 타입
* Request의 Accept 헤더에 대응되며 Http Response body 내용의 타입을 설명하는 헤더