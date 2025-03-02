

# 목적 

> Django 기본 내장 `login` 및 `logout` 기능을 구현한다.



# 목차

1. login 

2. logout 

   

# 1. Login 

## 1.0 사전 준비 

    1. project 생성
    2. app 생성
    3. project 에 앱 등록
    4. migrate 수행하기
    5. create super user (id : admin , pw : 1234)



## 1.1 auth app 등록 

- `settings.py`  에 아래 코드 추가

```python
# django settings.py 
# 생성한 app 등록
INSTALLED_APPS = [
...
    'django.contrib.auth', 
]

# pre installed app에서 바라보는 templates 위치
TEMPLATES = [
    {
        ...
        'DIRS': [str(BASE_DIR.joinpath('templates'))],
        ... 
```

## 1.2. auth url 등록하기

- 프로젝트 폴더 아래 urls.py 에 아래 코드 추가

```
├── <project name>
		├──urls.py < -- ✔️
├── manage.py

```

- 추가 될 코드 

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
...
    path('accounts/', include('django.contrib.auth.urls')), 
	  path('accounts/', include('account.urls')), # <-- 여러 앱의 urls을 중복 추가 할 수 있다.
]

```

<details><summary> Auth view 목록 </summary> 
```python
accounts/login/ [name='login']  
accounts/logout/ [name='logout']
accounts/password_change/ [name='password_change']
accounts/password_change/done/ [name='password_change_done']
accounts/password_reset/ [name='password_reset']
accounts/password_reset/done/ [name='password_reset_done']
accounts/reset/<uidb64>/<token>/ [name='password_reset_confirm']
accounts/reset/done/ [name='password_reset_complete']```
</details>



## 1.3. 로그인 페이지 생성

/account/login 으로 접속시 보여지는 `Web template` 을 만들어 보자

### 1.3.1 template 위치 변경하기

`LoginView` 로 이동하자. (auth app login view 는 `LoginView` 을 사용한다. 관련 설정이 해당 뷰 클래스에 저장 되어 있다.)

 `LoginView`를 확인해보면 아래와 같은 코드를 확인해 볼 수 있다. 
(※ LoginView 는 `from django.contrib.auth.views import LoginView` 에 정의 되어 있다.)

```python
class LoginView(RedirectURLMixin, FormView):
    """
    Display the login form and handle the login action.
    """

    form_class = AuthenticationForm
    authentication_form = None
    template_name = "registration/login.html"  # <-- ❗️ 여기 부분을 변경한다.
    redirect_authenticated_user = False
    extra_context = None
   ...
```

위 코드를 보면 `template_name = "registration/login.html"`  부분을 `template_name = "account/login.html"`으로 변경한다.

### 1.3.2  templates/account/login.html page 생성 

`templates/account/` page 해당 경로에 `login.html` 을 생성한다.

생성된 `html` 에 아래 코드를 입력한다.

```html
<!-- templates/account/login.html -->
<h2>Log In</h2>
<form method="post">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Log In</button>
</form>
```



## 1.4. Redirect page 설정하기

로그인 후 특정 웹 페이지로 이동하도록 설정한다.

settings.py 에 이동하고자 하는 웹 주소를 등록한다. 

```python
# settings.py
LOGIN_REDIRECT_URL = '/account/index'
```

위 예제에는  account app view 에 index가 등록 되어 있다고 가정했다. )



## 1.5 결과 확인하기

로그인 을 하면 User instance 정보인 `user` 정보가 html 로 들어온다. 
(아래 그림에서 `is_authenticated = True ` 임을 눈 여겨 보자)
<img width="1148" alt="user_info" src="https://user-images.githubusercontent.com/47386996/155455901-8cf16384-cdbe-43be-8272-18b710c200b0.png">



# Logout

`1.1 auth app 등록` 단계를 진행했다면 단순히  `/accounts/logout` url 로 접속하면 된다.



### 2. 로그 아웃시 특정 페이지로 이동하게 하기

로그인 페이지와 같게 `settings.py` 에 logout 성공 시 이동하는 페이지를 정의해 둔다.

```python
LOGOUT_REDIRECT_URL = 'home' # new
```





# Reference

https://wikidocs.net/71259
https://learndjango.com/tutorials/django-login-and-logout-tutorial