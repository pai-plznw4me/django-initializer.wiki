User Model 과 Form, Model 에 대한 기본지식이 있어야 한다.  
3가지 Type 으로 나뉘어진다. 자신이 적용하고 싶은 파트가 어디있는지 아래 표로 확인하길 바란다.  

|                          | id, pw 이외에 user field attribute 사용 | user field 추가 |
|--------------------------|-----------------------------------------|-----------------|
| Signup Basic             | X                                       | X               |
| Signup Custom            | O                                       | X               |
| Signup Custom with Model | O                                       | O               |

## Signup Basic
django 에서 제공해주는 UserCreationForm 을 사용하면 user, pw 을 통해 등록할 수 있다.   
[django User model fields(official)](https://docs.djangoproject.com/en/4.0/ref/contrib/auth/#fields)

```python
def signup(request):
    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        result = form.is_valid()
        if form.is_valid():
            user = form.save()
            auth.login(request, user)
            return redirect('home')

    elif request.method == 'GET':
        form = UserCreationForm()
        return render(request, template_name='accounts/signup.html', context={'form': form})

    else:
        raise NotImplementedError

```


## Signup Custom 
User attribute 에는 있지만 UserCreateForm 에는 존재하지 않는 field 을 회원가입시 보여주고 싶을때
```python
class CustomUserCreationForm(UserCreationForm):
    email = forms.EmailField(max_length=200)

    class Meta:
        model = User
        fields = ('username', 'email', "password1", "password2")

```

```python
def signup(request):
    if request.method == 'POST':
        form = CustomUserCreationForm(request.POST) # <-바뀐 부분
        result = form.is_valid()
        if form.is_valid():
            user = form.save()
            auth.login(request, user)
            return redirect('home')
        else:
            return render(request, template_name='accounts/signup.html', context={'errors': form.errors})

    elif request.method == 'GET':
        form = CustomUserCreationForm() # <-바뀐 부분
        return render(request, template_name='accounts/signup.html', context={'form': form})

    else:
        raise NotImplementedError
```
[reference](https://dev.to/thepylot/create-advanced-user-sign-up-view-in-django-step-by-step-k9m)


## Signup Custom with Model
User attribute 에는 없는field 을 회원가입시 보여받고 싶을때
`AbstractUser`을 상속 받아 사용한다. 
`AbstractUser`은 `AbstractBaseUser`을 상속받은 클래스인데 필요한 기능들을 어느정도 구현해 놓았다.


`User` Model 의 field 을 확장할려면 `User`의 기능들을 다 가져와야 한다. 즉 상속 받아야 한다. 

목표 : User Field 에 사는 지역하고 Phone number 을 추가한다고 해보자. 

### Step 1. User 모델 상속받아 새로운 field 추가하기 

``` python
# accounts/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models


# Create your models here.

class CustomUser(AbstractUser):
    region = models.CharField()
    phone_number = models.IntegerField()

    def __str__(self):
        return self.username
```

### Step 2. 기존 유저 새로운 ModelForm 생성하기
```python
# accounts/forms.py
from django.contrib.auth.forms import UserChangeForm

class CustomUserCreationForm(UserCreationForm):
    class Meta:
        model = CustomUser
        fields = ('username', 'email', 'password1', 'password2') #<- User 생성시 보여줄 field 을 정의한다. 
```


### Step 3. Django 에서 기존 User 을 바라보지 않고 CustomUser 을 기본 User 로 바라보게 한다. 
```python
# settings.py
...
AUTH_USER_MODEL = 'accounts.CustomUser'
```

<img width="800" alt="admin_result" src="https://user-images.githubusercontent.com/47386996/155817828-724ea384-4762-49ea-8073-124a4d0c18f4.png">



- [reference](https://learndjango.com/tutorials/django-custom-user-model)
- [reference 1 ](https://simpleisbetterthancomplex.com/tutorial/2017/02/18/how-to-create-user-sign-up-view.html)
