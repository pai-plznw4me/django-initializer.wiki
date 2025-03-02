# Model CRUD 

 - Django Model Create / Read / Update / Delete 에 대해 배워 봅니다. 

## Model 구조

```python
class Question(models.Model):
    question_text = models.CharField(max_length=200, primary_key=True)
    pub_date = models.DateTimeField(verbose_name='date published')

    def __str__(self):
        return self.question_text

    @admin.display(
        boolean=True,
        ordering='pub_date',
        description='Published recently?',
    )
    def was_published_recently(self):
        now = timezone.now()
        return now - datetime.timedelta(days=1) <= self.pub_date <= now
```

(⚠️Warning⚠️ 아래 튜토리얼을 진행하기전 Migrate 가 이미 수행되어야 합니다.)
(⚠️Warning⚠️ primary_key 을 지정하지 않으면 자동으로 pk 란 field 을 만들어 primary key 로 지정합니다. 1부터 순차적으로 만들어진 순서대로 자동으로 pk을 부여합니다. )

# Create 

```python
# Model constructor 을 활용한 instance 생성하기
Question(question_text=question, pub_date=timezone.now()).save()
```

```python
# objects.create 을 활용한 생성하기
Question.objects.create(question_text=question, pub_date=timezone.now())
```



# Read

## 모든 객체(QuerySet) 가져오기

```python
Question.objects.all()
```

```python
for q in Question.objects.all():
  print(q.id, q.question_text, q.pub_date)
```

## Table 내 field 이름 가져오기

```python
fields = Question._meta.get_fields()
```

## 특정 column 가져오기

```python
Question.objects.values("가져올 column name")
```

## 특정 row 가져오기
Question db 의 column 내용이 pk, id, pub_date, question_text 라고 할 때 하나의 instance 만 가져옴

`get` 은 하나의 객체만 가져오고 만약 가져와야 할 객체가 2개 이상이면 에러를 출력한다.  
`filter` 는 여러개의 객체를 가져올수 있다. `filter` 는 [chaining](https://docs.djangoproject.com/en/4.0/ref/models/querysets) 이 가능하다.  
```python
Question.objects.get(pk=1)
Question.objects.filter(pk=1)
Question.objects.get(**{"pk":1})

Question.objects.get(id=1)
Question.objects.filter(id=1)
Question.objects.get(**{"id":1})

Question.objects.get(pub_date=timezone.now())
Question.objects.filter(pub_date=timezone.now())
Question.objects.get(**{pub_date:timezone.now()})

Question.objects.get(question_text='hello')
Question.objects.filter(question_text='hello')
Question.objects.get(**{question_text:hello})
```

## Reference 

1. [official guide ](https://docs.djangoproject.com/en/4.0/topics/db/queries/)



# Update 

>

# Delete 

>