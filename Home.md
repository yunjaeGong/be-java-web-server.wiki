Welcome to the be-java-web-server wiki!
----
## 프로젝트 구조
```
./src/main/java
├── controller
│   └── RequestController.java
├── db
│   └── Database.java
├── dto
│   ├── HttpRequest.java
│   └── HttpResponse.java
├── model
│   └── User.java
├── service
│   └── UserService.java
├── utility
│   ├── HttpRequestUtils.java
│   └── HttpStatusCode.java
└── webserver
    ├── RequestHandler.java
    └── WebServer.java
```

## 실행 흐름
1. `WebServer::main` 메서드 호출
2. Runnable Interface 구현하는 `RequestHandler` 클래스의 run 메서드가 사용자의 요청 처리
3. 사용자의 요청 `RequestController` 클래스로 위임
3. `HttpResponse` 객체 생성 및 반환