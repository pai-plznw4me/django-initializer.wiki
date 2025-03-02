- django 에서 string 형식의 변수를 받아 html 에서 parsing 할때는 아래와 같은 tag 을 넣어준다=
```
    var students = {{students | safe }}
    var subjects = {{subjects | safe }}
    var progess = {{progress  | safe }}
```