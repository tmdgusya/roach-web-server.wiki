## 전제조건

@Controller 어노테이션이 붙은 클래스 에서만 사용이 가능하다.

### Mapping Annotation

@GetMapping(url = "path")
public void method();

해당 URL 에 대한 Get 요청이 들어올시 해당 method 를 자동으로 invoke 시킵니다.

@PostMapping(url = "path")
public void method();

해당 URL 에 대한 Post 요청이 들어올시 해당 method 를 자동으로 invoke 시킵니다.

### 후에 만들어야 할 기능들..

return "path"

이렇게 할시 해당 path 의 자원을 넘겨주는 기능.. 이는 ViewResolver 나 ViewResolveHandler 등을 만들어 구현해야 할듯함.


