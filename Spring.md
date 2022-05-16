## Spring mvc 구조

<img src = "https://user-images.githubusercontent.com/104343659/165324303-a450d0bf-eb60-4a58-8079-cf6480e74140.PNG" width="50%" height="50%">
<br>
1. Servlet에 요청이 들어오면 HandlerMapping이 Controller에서 들어온 요청을 처리할 수 있는 메서드를 찾는다.<br>
2. Servlet에 알려준 후 Servlet은 그 메서드를 호출한다. <br>
3. ViewResolver에서 응답을 결정 (.jsp 붙여준다)<br>
4. Servlet은 응답을 보낸다. <br>
* web-inf에 있는 파일은 내부에서 밖에 접근이 안된다.<br>
* 이 방식은 개인이 정한 방식이 아니라 정해진 구조대로 동작하는 거다. (검증된 방식, 제어의 역전 : IOC)

## Spring bean

<img src = "https://user-images.githubusercontent.com/104343659/165337555-0bcb0921-187e-4dc4-b2b5-a299ec45bc76.PNG" width="50%" height="50%"><br>
1. bean 등록<br>
- bean이란 Spring이 관리하고 있는 자바 파일을 bean이라고 한다.<br>
- bean은 Annotation 또는 xml 을 사용해서 인지하게 만든다.<br>
- 주로 변경권한이 있을 때 (Anotation, 내가 만든 클래스), 소스 변경권한이 없을 때 (xml, 외부클래스)<br>

2. Anotation<br>
- @Component: bean으로 등록<br>
- @Controller: bean으로 등록 및 controlelr 역활을 한다. 서비스 객체연결 응답 결정.<br>
- @RequestMapping: 어떻게 control 할건지 처리한다.<br>
- @Repository: Dao에게 붙인다.<br>
- @Autowired:<br> 
  =>  spring에서 이타입으로 생성할 수 있는 객체를 찾는다. (bean중에서)<br>
  &emsp;&emsp;bean중에서 타입이 다수가 있으면 변수이름(id)로 구분.<br>
  &emsp;&emsp;xml, @component 에서 id 설정 가능. <br>
  => 스프링에서 DI(Dependency Injection) 의존성 주입 특징 때문에 프레임워크중에서 경쟁력 있다.<br>
## DI란

- 스프링이 다른 프레임워크와 차별화 되어 제공하는 의존관계 주입 기능<br> 
- 객체를 직접 생성하는게 아니라 외부에서 생성한 후 주입 시켜주는 방식이다.<br>
<br>
1. 사용하는 이유<br> 
- 종속성이 감소 하기 때문에 변경에 민감하지 않는다.<br>
- 재사용성을 높여준다.<br>
- 테스트에 용이하다.<br>
- 코드를 단순화 시켜준다.<br>
- 결합도는 낮추면서 유연성, 확장성 향상<br>

## Spring 설정 정보

1. pom.xml <br>

2. web.xml <br>
=>web.xml 웹 어플리케이션 실행시킬 때 DispatcherServlet, ContextLoaderListener, Filter 등을 설정한다.<br>
=>클라이언트 요청을 처리하는 DisPatcherServlet 정의및, 해당 Servlet이 어떤 URL에 매핑되는지<br><br>
=>프로그램 규모가 커지면 클라이언트 요청 또한 다양해질 것이고, 이를 처리할 Dispatcher Servlet도 늘어난다.<br>
&emsp;그래서 모든 Servlet이 공통으로 가져야할 설정들도 있다<br>
&emsp;즉 Servlet Context 단위가 아닌 Application Context 단위 설정 필요하다<br>
&emsp;이를 ContextLoaderListener 객체가 처리한다.<br>
&emsp;이객체는 Application Context 단위의 설정을 생성한다.<br><br>
=>클라이언트에서 온 요청을 Dispatcher Servlet이 받기전 거치는 부분이 있다. 바로 Filter 객체이다<br>
&emsp;스프링 시큐리티 필터, 인코딩 필터 등 적용되어있다면 먼저 처리한 후<br> 
&emsp;Dispatcher Servlet에게 필터링 된 데이터가 전달된다.
3. servelet.context.xml<br>
=><br>
4. rootcontext.xml<br>
=><br>
