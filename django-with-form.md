# 1. 개요
`form` 이란 html page 에서 서버로 정보들을 서로 교환할때 서로 약속 한 형태로 데이터로 제공하는 것을 의미한다. 

사용 패턴은 크게 2가지가 있는데 
1. 첫번째는 model에 저장되어 있는 정보들을 html page 에 보여주는 것이다. 
2. 두번째는 html page 에 입력된 form 정보들을 db 에 저장하는 것이다. 

# 2. 장고에서 `form` 을 사용 패턴

## 2.1. Model 정보를 가져와 Html page 에 form 형태로 보여주기

아래 3가지 순서로 진행한다. 
1. forms.py(app level) 에 form 등록하기
2. views.py(app level) 에서 생성한 form 사용 하기
3. html page 에서 form 을 받아 rendering 할 수 있도록 하기


### 2.1.1. forms.py(app level) 에 form 등록하기
아래와 같은 skeleton 코드를 사용합니다. 

```python
class {모델이름}Form(forms.ModelForm):
    class Meta:
        model = 모델클래스
        fields = ['사용할 속성 1', '사용할 속성 2']
```
example)
```python
from django import forms
from pybo.models import Question


class QuestionForm(forms.ModelForm):
    class Meta:
        model = Question  # 사용할 모델
        fields = ['subject', 'content']  # QuestionForm에서 사용할 Question 모델의 속성
```

### 2.1.2. views.py(app level) 에서 생성한 form 사용 하기
```python
from .forms import 모델이름Form

def 모델이름_기능(request):
    form = 모델이름Form()
    return render(request, 랜더될 url, {'form': form})
```

```python
def setting(request):
 form = TrainConfigForm()
 context = {'form': form}
 return render(request, 'train_classifier/setting.html', context)

```

### 2.1.3. html page 에서 form 을 받아 rendering 할 수 있도록 하기

```html
<form method="post" action="url">
{{ form.as_p }}
<button type="submit">저장하기</button>
</form>
```

조건에 따라 form 을 보내는 url 이 달라지는 경우에는 아래와 같이 form tag 에 action tag 을 지정하지 않는다.
```html
<form method="post">
{{ form.as_p }}
<button type="submit">저장하기</button>
</form>
```

## 2. html page 에 입력된 form 정보 저장  
### html page 에 `<form>` tag 등록 

```html
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
<button type="submit">저장하기</button>
</form>
```

### view page 에 form 정보 저장 코드 생성

```python

    if request.method == 'POST':
        form = TrainConfigForm(request.POST)
        if form.is_valid():
            config = form.save(commit=False) # 실제 저장이 아니라 버퍼에 저장하는 코드
            config.train_date = timezone.now()
            config.save() # 실제 DB에 저장
            return render(request, 'train_classifier/index.html')
        else:
            return render(request, 'train_classifier/index.html')

```



## Reference 
[official forms](https://docs.djangoproject.com/ko/4.0/topics/forms/)

