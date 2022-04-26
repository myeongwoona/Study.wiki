## Spring mvc 구조

<img src = "https://user-images.githubusercontent.com/104343659/165324303-a450d0bf-eb60-4a58-8079-cf6480e74140.PNG" width="50%" height="50%">
<br>
1. Servlet에 요청이 들어오면 HandlerMapping이 Controller에서 들어온 요청을 처리할 수 있는 메서드를 찾는다.<br>
2. Servlet에 알려준 후 Servlet은 그 메서드를 호출한다. <br>
3. ViewResolver에서 응답을 결정 (.jsp 붙여준다)<br>
4. Servlet은 응답을 보낸다. <br>
* web-inf에 있는 파일은 내부에서 밖에 접근이 안된다.<br>
* 이 방식은 개인이 정한 방식이 아니라 정해진 구조대로 동작하는 거다. (검증된 방식, 제어의 역전 : IOC)

## gg


