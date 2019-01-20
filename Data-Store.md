[Data Store App](https://www.qwiklabs.com/focuses/1063?parent=catalog)

Spring Boot로 질문을 만들고 DB에 저장하는 내용


## Http Mapping
``` java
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
}
```
[QuestionsController ](https://github.com/llHGCPll/ApplicationDevelopment/blob/master/datastore/end-google/src/main/java/com/google/training/appdev/web/QuestionsController.java#L29)

질문을 만들고 불러올때 호출하는 메소드이다

@GetMapping, @PostMapping 부분으로 URL과 HTTP METHOD를 구분한다

질문을 만들때는 submitQuestion 메소드가 호출된다
``` java
    public String submitQuestion(Question question) throws IOException {
        questionService.createQuestion(question);
        return "redirect:/";
    }
```
[submitQuestion](https://github.com/llHGCPll/ApplicationDevelopment/blob/master/datastore/end-google/src/main/java/com/google/training/appdev/web/QuestionsController.java#L41)

웹에서 질문을 만들고 save 버튼을 누르면 Question이 만들어져서 메소드의 입력으로 들어온다 
``questionService.createQuestion(question);`` 이부분이 question을 저장하는 부분일 것이다 

## Data Save

``` java
@Service
public class QuestionService {
  
    private Datastore datastore = DatastoreOptions.getDefaultInstance().getService();
    private static final String ENTITY_KIND = "Question";
    private final KeyFactory keyFactory = datastore.newKeyFactory().setKind(ENTITY_KIND);

    public Key createQuestion(Question question){
        Key key = datastore.allocateId(keyFactory.newKey());
        Entity questionEntity = Entity.newBuilder(key)
                .set(Question.QUIZ, question.getQuiz())
                .set(Question.AUTHOR, question.getAuthor())
                .set(Question.TITLE, question.getTitle())
                .set(Question.ANSWER_ONE,question.getAnswerOne())
                .set(Question.ANSWER_TWO, question.getAnswerTwo())
                .set(Question.ANSWER_THREE,question.getAnswerThree())
                .set(Question.ANSWER_FOUR, question.getAnswerFour())
                .set(Question.CORRECT_ANSWER, question.getCorrectAnswer())
                .build();
        datastore.put(questionEntity);
        return key;
    }

    public List<Question> getAllQuestions(String quiz){

 // TODO: Create the query
 // The Query class has a static newEntityQueryBuilder() 
 // method that allows you to specify the kind(s) of 
 // entities to be retrieved.
 // The query can be customized to filter the Question 
 // entities for one quiz.
        return null;
    }
}
```
[QuestionService ](https://github.com/llHGCPll/ApplicationDevelopment/blob/master/datastore/end-google/src/main/java/com/google/training/appdev/services/gcp/datastore/QuestionService.java#L28)

Question을 입력으로 받아서 GCP DataStore에 저장하기 위해서 ``createQuestion`` 메소드를 실행한다
DataStore에 저장하기 위해서는 ``Entity`` 형식으로 만들어야한다 

로컬에서는 DataStore를 쓸 수 없으므로 이부분을 수정한다

``` java
    private ArrayList<Question> questionArrayList = new ArrayList<>();

    public void createQuestion(Question question) {
        questionArrayList.add(question);

    }
```
[QuestionService  local](https://github.com/llHGCPll/ApplicationDevelopment/blob/master/datastore/end-local/src/main/java/com/google/training/appdev/services/gcp/datastore/QuestionService.java#L32)

Question 정보들은 ArrayList에 저장하자
`` java
questionArrayList.add(question);
`` question을 ArrayList 넣어주면 로컬에서 저장과 불러오기에 사용할 수 있다

## Data Query

``` java
    public List<Question> getAllQuestions(String quiz){

 // TODO: Create the query
 // The Query class has a static newEntityQueryBuilder() 
 // method that allows you to specify the kind(s) of 
 // entities to be retrieved.
 // The query can be customized to filter the Question 
 // entities for one quiz.


 // END TODO

 // TODO: Execute the query
 // The datastore.run(query) method returns an iterator
 // for entities


 // END TODO

 // TODO: Return the transformed results
 // Use the buildQuestions(entities) method to convert
 // from Datastore entities to domain objects

        return null;

 // END TODO

    }
```
[getAllQuestions](https://github.com/llHGCPll/ApplicationDevelopment/blob/master/datastore/end-google/src/main/java/com/google/training/appdev/services/gcp/datastore/QuestionService.java#L51)

DataStore에 있는 Entity 중에서 quiz 변수와 같은 값을 가진 Question만 배열로 돌려주는 메소드이다   


``` java
    public List<Question> getAllQuestions(String quiz) {

        List<Question> array = questionArrayList
                .stream()
                .filter(question -> Objects.equals(question.getQuiz(), quiz))
                .collect(Collectors.toList());


        return array;
    }
```
[getAllQuestions](https://github.com/llHGCPll/ApplicationDevelopment/blob/master/datastore/end-local/src/main/java/com/google/training/appdev/services/gcp/datastore/QuestionService.java#L39)
로컬에서는 ArrayList에 저장된 정보를 가져오는 방식으로 변경한다   

***
