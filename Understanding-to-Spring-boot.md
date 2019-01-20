# Spring-boot란
Spring-boot는 Spring Framework를 더 쉽게 사용하기 위해서 사용하는 또다른 Framework입니다.
파일구조를 자동으로 셋팅해주고 이용자가 해야하는 초기 설정을 간단하게 만들어준다.
즉, Spring은 JAVA의 Framework이고 Spring-boot는 Spring의 Framework라고 생각할 수 있다.

## Spring-boot의 구성
Spring-boot로 REST API를 구성하기 위해서는 몇 가지 기능을 필요로 한다.

> https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html // REST API에 대한 설명

필요한 기능

* Controller
* Repository
* Service
* Model

### Controller 

Controller는 **요청을 받고** 요청에 대한 **서비스를 제공**해준다.

`
/* QuestionsController.java */
@Controller
public class QuestionsController {

    @Autowired
    private QuestionService questionService;

    @GetMapping("/questions/add")
    public String getForm(Model model) {
        model.addAttribute("quizquestion", new Question());
        return "new_question";
    }

    @PostMapping("/questions/add")
    public String submitQuestion(Question question) throws IOException {
        questionService.createQuestion(question);
        return "redirect:/";
    }
}`

위의 코드에서 Get 방식과 Post 방식으로 **요청을 받고** return을 통해서 new_question이라는 HTML파일을 반환함으로서 **서비스를 제공**한다.

### Repository
Controller에서 요청이 들어오면 Repository는 저장소에 접근한다. **저장소에 접근해서 데이터를 저장하거나 데이터를 가져온다.** Spring-boot에서는 주로 JPA라는 것을 사용한다고 한다.

### Service
Repository에서 가져온 데이터를 유저에게 서비스한다. 이번 실습에서는 Create Read Update Delete 중 Create(Post,생성) Read(Get,조회)만 구현했다.

### Model
Repository에서 가져온 자료들을 형상화 시킨다. Model의 코드들은 대부분 자료형과 변수 선언과 생성자들이 주를 이룬다.
이번 실습에서는 Domain 디렉토리 하위의 파일들이 Model에 해당된다.

### 이번 주 스터디에서 어려웠던 점
이번 스터디에서 가장 어려웠던 점은 자바 소스 코드들에 대한 이해도 부족도 있지만 자바 소스 코드가 어떻게 HTML 파일을 로드해서 출력해주는지가 가장 의문이었는데 위의 QuestionController.java에 해당하는 코드에서 getForm 메소드가 HTML을 return 한다는 것을 알았고 그로인해서 의문이 풀렸다. 