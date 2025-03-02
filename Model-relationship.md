# One to Many or (Many to one) 

장고에서 One to Many 모델을 생성할 때 는 `ForeignKey` 을 사용해서 연결한다.  
재귀적 관계(자기자신을 참조하는것도 가능하다. 그때는 아래와 같이 model 부분에 `'self'`을 넣어주면 된다.)  
(`친구 추가` 기능을 생각해보자)

> To create a recursive relationship an object that has a many-to-one relationship with itself use 
```python
models.ForeignKey('self', on_delete=models.CASCADE).
```

## 예제 
> 장고 공식문서에서 소개하는 `One to Many`  
자동차와 자동차 생산 공장의 관계를 표현한다.   
하나의 공장(`manufacturer`)에서 여러 `car`를 생성한다.

```python
from django.db import models

class Car(models.Model):
    manufacturer = models.ForeignKey(
        'Manufacturer',
        on_delete=models.CASCADE,
    )
    # ...

class Manufacturer(models.Model):
    # ...
    pass
```

<img width="751" alt="pic" src="https://user-images.githubusercontent.com/47386996/160268606-b0e45c30-c404-4031-ae3f-0009977bb084.png">

## 참조 객체 얻어오기
자신을 참조하는 table 의 instance 을 찾고 싶을때는 `<instance이름>_set` 을 사용한다.   
위 아래 예시 에서는 특정 `Manufacture` instance 을 참조하는 모든 `Car` instances 들을 가져온다. 

```python
# 예시 1
m = Manufacturer.objects.first()
cars = m.car_set.all()
```

```python
# 예시 2
q.choice_set.create(choice_text='Not much', votes=0)
q.choice_set.create(choice_text='The sky', votes=0)
c = q.choice_set.create(choice_text='Just hacking again', votes=0)
```


reference 
[official guide](https://docs.djangoproject.com/en/3.2/ref/models/fields/#foreignkey)
[recursive relationship](https://www.tutorialspoint.com/Unary-or-Recursive-Relationship) 





# Many to Many


[recursive relationship](https://show-me-the-money.tistory.com/entry/Django%EC%97%90%EC%84%9C-Many-To-Many-%ED%95%84%EB%93%9C-%EB%8B%A4%EB%A3%A8%EA%B8%B0)

Many to Many field 을 Admin Site 에 등록시 아래와 같은 작업 수행
```python

class ChecklistAdmin(admin.ModelAdmin):
    model = Checklist
    list_display = ["start_date", "end_date", "end_time", "desc", "complete"]
    filter_horizontal = ("assignee",)

```

#### Read 
```python
@csrf_exempt
def show_checklist(request):
    """
    Description:
        checklist instnace 을 생성 한 후 'show_checklist.html' 페이지 하단
        테이블 body 부분에 붙여 넣습니다.
    """
    checklist = Checklist.objects.all()
    assignee = Checklist.objects.first().assignee.all()
    context = {'checklist_assignee': zip(checklist, assignee)}
    content = render(request, template_name='school_management_app/show_checklist.html', context=context).content
    content = content.decode('utf-8')
    data = {'content': content}
    return JsonResponse(data)
```


write
```python
    trgt_publisher = CustomUser.objects.get(username=random_publisher[i][0])
        todo = Todo.objects.create(start_date=rand_start_date[i],
                                   end_date=rand_end_date[i],
                                   publisher=trgt_publisher,
                                   desc=random_desc[i][0],
                                   complete=random_complete[i][0])
        for assignee_name in random_assignee[i]:
            tmp_user = CustomUser.objects.get(username=assignee_name)
            todo.assignee.add(tmp_user)
    
```


# One to One