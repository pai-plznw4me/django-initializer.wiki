# 개요 
Django 에서 Model을 다룰때 사용되는 기본적인 패턴을 기록한 Page.

## 기본적인 지식
Django Model 이란 Django 에서 Database table 접근해서 제어하기 위해 정의해 놓은 class 라고 생각하면 된다.   
Django 는 이 Model class 을 통해 DB 내 table 을 생성하고 접근하고 변경할수 있다.(CRUD)  
Django 모델의 설계 아이디어는 해당 페이지를 참고하자.  
해당 페이지에서는 단순하게 Hands-On 으로 Django 에서 단순하게 모델을 생성한 후 DB을 만들고 접근하는 것 까지의 패턴을 다룬다. 

## 기본적인 DB 용어:
1. Table 
2. feature, entry, field, column
3. instance, record, row
4. db  : db 는 여러 table 정보를 가질수 있는 자료구조를 담고 있는 파일이다.  
잘 모르겠다면 텍스트 파일은 텍스트 데이터를 담고 있는 파일이지 않는가?   
db도 같은 개념이다 여러 테이블을 담고 있는 파일이다.  


<img width="593" alt="db 설명" src="https://user-images.githubusercontent.com/47386996/154825566-79c3f7f8-2a17-44da-8cd6-0f9dbb68e65e.png">

5. entity, attributes
엔티티 `entity` 는 현실 세계에 존재하는 것을 데이터베이스 상에서 표현하기 위해 사용하는 추상적인 개념입니다.  
엔티티를 설명하는 특성을 `Attribute`라고 합니다. 이러한 특성들은 각각의 엔티티마다 다를 수 있고, 이를 통해 엔티티를 구별할 수 있습니다.   

- 추상적 개념이 뭐냐면 아래 그림을 보면 이해가 쉽다. 
사람이 있다. 사람의 특징(attribute) 중에 눈 코 입 개수를 기록하길 원한다고 치자. 
<img width="1282" alt="pic" src="https://user-images.githubusercontent.com/47386996/155057358-1a2881ca-9640-4f24-a332-c67e6a390080.png">

우리가 관찰할 대상 자체를 entity 라고 한다. 
entity 가 가지고 있는 특성들을 attribute 라고 한다. 

관찰한 특징들을 db 화 했다면 우리는 그것들을 record, instance 등으로 부른다. 

## Model 생성 기본 패턴
1. DB Table 클래스 생성하기.
2. migrations & migrate 
3. instance 생성하기(row 추가하기)
4. db 에 접근해서 정보 가져오기
5. admin 에 추가 하기

------------------

### 1. DB Table 클래스 생성하기
#### 1.1 Skelton code
```python
from django.db import models

# Create your models here.
class 모델이름(models.Model):
    # 1. django 에서 제공하는 models.field 에서 알맞은 필드 추가하기 및 column 이름 지정하기
    실제column이름1 = models.필드()
    실제column이름2 = models.필드()
    
    # 2. 함수 형태의 column 지정 생성하기
    def 실제column이름3(self):
        return value

    # 3. db instance 출력 구문 지정하기 
    def __str__(self):
        return self.question_text

```
(⚠️ 모든 Database Table 에는 `Primary Key` 가 생성된다. 특정 field 에 Primary Key 을 지정하지 않으며
자동으로 Primary Key 을 생성한다. Primary Key 는 pk 라는 명령어로 접속 가능하다. 

example)
```python
# Create your models here.
class Question(models.Model):
    # 1. django 에서 제공하는 models.field 에서 알맞은 필드 추가하기 및 column 이름 지정하기
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField(verbose_name='date published')

    # 2. 함수 형태의 column 지정 생성하기
    def was_published_recently(self):
        now = timezone.now()
        return now - datetime.timedelta(days=1) <= self.pub_date <= now

    # 3. db instance 출력 구문 지정하기 
    def __str__(self):
        return self.question_text

```


### 2. migrations & migrate
```shell
python manage.py makemigrations
python manage.py migrate
```


### 3. instance 생성하기(row 추가하기)
```python
def __name__ == '__main__':
 Question.objects.create(question_text='hello')
```

### 4. admin 에 추가 하기
```python
# ./mysite/polls/admin.py
admin.site.register(Choice)
```


## Reference
1. [custom field 생성 방법(django)(official)](https://docs.djangoproject.com/en/4.0/howto/custom-model-fields/)
2. [model fields(official)](https://docs.djangoproject.com/en/4.0/ref/models/fields/#module-django.db.models.fields)