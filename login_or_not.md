
login 여부에 따라 다르게 page 을 보여주고 싶을때 

1. views 
2. html

2가지 관점에서 아래와 같이 코딩할수 있다. 
skeleton 코드를 아래에 적어 둔다.

## Skeleton

login 이 되면 `authenticate` 에서 user 정보를 준다. 
### views.py
```python
from django.contrib.auth import authenticate
user = authenticate(username='john', password='secret')
if user is not None:
    # A backend authenticated the credentials
else:
    # No backend authenticated the credentials
```

### templates
```html
<!-- templates/home.html-->
{% if user.is_authenticated %}
  Hi {{ user.username }}!
{% else %}
  <p>You are not logged in</p>
{% endif %}
```

## 로그인 여부 checking 하기 

### skeleton code 1 : `if 구문`, `is_authenticated` 사용
- 로그인 한 후에 해당 function 에 접근하면 로그인 여부에 따라서 다르게 실행됨을 알수 있다.  [reference](https://docs.djangoproject.com/en/4.0/topics/auth/default/#limiting-access-to-logged-in-users)
```python
def only_login(request):
    if request.user.is_authenticated:
        return HttpResponse('Login user')
    elif request.user.is_authenticated is None:
        return HttpResponse('Not login user')
```


### skeleton code : `@login_required` 사용
- 로그인 한 후에 해당 function 에 접근하면 로그인 여부에 따라서 다르게 실행됨을 알수 있다. 
```python
@login_required
def only_login(request):
    return HttpResponse('Login success!')
```


