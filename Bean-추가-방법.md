## Bean 추가 방법

- 아래와 같이 @Component Annotation 을 붙여주면, 빈으로 인식하고 RoachCat 이 자동으로 BeanFactory 에 추가해줍니다.

이후 @Service 와 @Bean 어노테이션으로도 가능하도록 제작 예정입니다.

~~또한 @AutoWired 를 통한 자동주입도 후에 개발될 예정입니다.~~

```java
@Component
public class TestBean {
    
}
```