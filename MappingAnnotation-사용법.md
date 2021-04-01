### Mapping

- 반드시 `@Controller` 어노테이션이 붙어있는 클래스 밑에서만 사용가능하다.

```java
@GetMapping(url = "/hello")
public String hello() {
    return "hello.html";
        }
        
@PostMapping(url = "/hello")
public String hello() {
        return "hiPost.html";
        }
```

- 위와 같이 사용할 수 있으며 `/hello` 로 요청이 들어오면 `hello.html` 을 리턴해준다.

**리다이렉트 하는 법**
```java
@GetMapping(url = "/hello")
public String hello() {
    return "redirect:/hi";
        }

@PostMapping(url = "/hello")
public String hello() {
        return "redirect:hiPost";
}
```

- hi 라는 url 로 302 Redirect 가 가능하다.

현재 버전까지는 View 만 Resolve 하는것이 가능하며, CSS 도 자동으로 가져온다.