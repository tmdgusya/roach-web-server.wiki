## ReturnValueHandler

현재는 Controller 에서 처리 후 ReturnValue 를 Resolve 할때 간단하게 View 만 Resolve 하는 방식임

추후에 다른 Entity 나 MassageConvertor 를 통한 다른 ReturnValue 를 핸들링 할 수있는 핸들러들도 만들어 줄것임.

그렇게 되면 ReturnValueHandler 는 아마 InterFace 로 바뀌게 될것이다.

## Redirect 하는 법 

```java
   @PostMapping(url = "/users")
    public String createUser(HttpRequest httpRequest, HttpResponse httpResponse) {

        final Map<String, String> parameters = httpRequest.getRequestBody();
        log.info("parameters : {}", parameters);

        User user = new User(parameters.get("userId"), parameters.get("password"), parameters.get("name"), parameters.get("email"));
        log.debug("User : {}" , user);

        DataBase.addUser(user);

        DataOutputStream dos = new DataOutputStream(httpResponse.getOut());
        return "redirect:/";
    }
```

위와같이 redirect: + `url` 을 통해서 해당 url 로 redirection 이 가능하다.