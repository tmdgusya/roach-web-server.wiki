# 서론

- 지금 내 Server 의 MappingHandler 의 경우 Client 의 Request 요청마다, Client 의 요청을 분석한뒤 알맞은 Annotation 의 메소드를 찾은뒤 invoke 해주는 방식을 택하고 있다. 
여기까지는 정상적인 Client 의 Request 를 처리하는 흐름 중 하나이다. 하지만 여기서 고민할 점이 하나 생긴다.

## Client 의 요청에 맞는 메소드를 어떻게 실행시킬 것인가?

- 나의 경우 아래와 같은 로직으로 설계하였다.

	1. Client Root Package 의 @Controller 를 **@Controller 클래스**를 취득한다.
	2. 해당 클래스의 메소드 중 사용자의 **HTTP METHOD 와 맞는 요청 처리 프로세스 method 를 취득**한다.
	3. 그 메소드 들의 집합 중 **동일한 URL 을 메소드를 invoke 시킨다.**

- 위의 로직을 **아주 원초적인 시간 복잡도로 계산**해보면 1 번과정에서는 최대 N 번 수행될 수 있으며, 그중 M 개의 메소드를 가져올수 있다. 
그리고 M 개의 메소드중 알맞은 메소드를 찾기위해 최대 M번 수행될 수 있다. **즉 크게는 O(N^3) 만큼을 가진다는 생각이 들었다.**
만약 위의 과정이 **Client 의 Http Request 가 들어올때마다 수행**된다면, 이는 **정상적인 로직 수행을 보장할 수 있는가? 라는 생각을 했을때 아니라는 생각이 들었다.**

(**추신 : 알고리즘 초짜라 복잡도 계산이 틀렸을 수도 있다는 생각이 든다.. 다들 틀린 부분에 대한 조언 주시면 감사할듯 합니다**)

그래서 해당 로직을 바꿔야 겠다는 생각이 들었다. 그 중 번뜩 든 생각은 `BeanFactory` 처럼 요청 프로세스 메소드들을 관리해보자는 생각이였다.
그래서 아래와 같이 구성하기로 했다.

## Annotation Managing Architecture

- 일단 하는 김에 좀 제대로 해보고자, 좀 더 유연한 Annotation 확장을 위한 `@AliasFor` 도입을 위해서 **Annotation 을 Managing 해주는 하나의 컨테이너**를 만들고,
Annotation 들이 그 **Container 안에서 총괄적으로 관리되는 구조로 설계**되는 것이 좋겠다 라는 생각이 들었다.

- 대략적으로 추상적인 구조는 아래와 같다.

![](https://github.com/tmdgusya/imageStore/blob/master/annotationManager.png)

- 어노테이션을 AnnotationManager 에서 관리하고, Annotation 형태는 key-value 의 Map 으로 관리된다.

- 그래서 Merge 된 경우, 해당 Annotation 에 get 을 하면 merge 된 결과가 나오거나 혹은 자신이 나오게 하면되는것이다.
