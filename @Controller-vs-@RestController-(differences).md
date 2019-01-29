# Response에 주목( 뿌려주는 방식이 다르다)
**@Controller** (View Page 이름을 리턴해주어 사용자에게 뷰페이지를 출력하게 해준다. )  
![](https://t1.daumcdn.net/cfile/tistory/99D992395B65C17A13) 

**@RestController** (View Page를 통해 출력되는 것이 아니라 HTTP ResponseBody에 직접 쓰여지게 된다.)   
- 사용자의 요청이 오면 MessageConverter를 통해서 application/json, text/plain 등 알맞는 형태로 리턴되게 된다.  
![](https://t1.daumcdn.net/cfile/tistory/9981ED475B65C2C930)    

그래서 url: localhost:8080/get 에 이런식으로 뿌려졌던 것.
> {"washerId":1,"state":"사용중","time":"5","amountElectric":15}  


@RestController 는 @Controller 어노테이션과 @ResponseBody 어노테이션을 합쳐놓은 어노테이션이다.  
고로, **클래스 상단에 @RestController 어노테이션을 선언하면 Method마다 @ResponseBody를 붙여 주지 않아도 된다.**(밑 그림 참고)
![](https://t1.daumcdn.net/cfile/tistory/995174405B65C05A32)

> https://wondongho.tistory.com/76