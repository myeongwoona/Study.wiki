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
  => spring에서 이타입으로 생성할 수 있는 객체를 찾는다. (bean중에서)<br>
  &emsp;bean중에서 타입이 다수가 있으면 변수이름(id)로 구분.<br>
  &emsp;xml, @component 에서 id 설정 가능. <br>
=> 스프링에서 DI(Dependency Injection) 의존성 주입 특징 때문에 프레임워크중에서 경쟁력 있다.<br>

