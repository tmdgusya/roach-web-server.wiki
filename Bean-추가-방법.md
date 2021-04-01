## Bean 추가 방법

- 아래와 같이 @Component Annotation 을 붙여주면, 빈으로 인식하고 RoachCat 이 자동으로 BeanFactory 에 추가해줍니다.

이후 @Service 와 @Bean 어노테이션으로도 가능하도록 제작 예정입니다.

~~또한 @AutoWired 를 통한 자동주입도 후에 개발될 예정입니다.~~

```java
@Component
public class TestBean {
    
}
```

## AutoWired 를 통한 자동 주입

- 현재는 Field Injection 만 가능한 상태입니다.

생성자 인젝션, 수정자 인젝션은 후에 도입할 예정입니다.(수정자는 사실 잘 모르겠습니다..)

- 빈에 등록되어 있다면 자동으로 빈을 등록해줍니다.

```java
@AutoWired
public Bean1 bean1;
```