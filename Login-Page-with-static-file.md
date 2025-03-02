
# 외부 파일과 연계된 Login Page 만들기
- prev: [login logout](https://github.com/pai-seocho/django-tutorial/wiki/login-logout) 을 알아야 합니다 
## 1. 외부 static file 지정 하기

```python
# settings.py 
...
STATICFILES_DIRS = [
    str(BASE_DIR.joinpath('static'))
]

STATIC_URL = '/static/'

```
위 코드 작성시 project level의 static file 을 project level 에서 찾음

```
|-manage.py
|-static # <- 여기를 기본 경로로 인지함
    |-registration
```

## 2. login html 작성하기
- 중점적으로 보아야 할 점은 `static tag` 사용시 경로 지정 방법에 대한 부분입니다. 
```
|-manage.py
|-static 
    |-registration # <- 여기 예제에서는 registration 폴더를 하나더 만들어 사용 
```


<details><summary> 코드 </summary>

```html
<!doctype html>
<html class="no-js" lang="">

<head>

    {% load static %}
    <meta charset="utf-8">
    <meta http-equiv="x-ua-compatible" content="ie=edge">
    <title>AKKHOR | Login</title>
    <meta name="description" content="">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- Favicon -->
    <link rel="shortcut icon" type="image/x-icon" href="{% static 'registration/img/favicon.png' %}">
    <!-- Normalize CSS -->
    <link rel="stylesheet" href="{% static 'registration/css/normalize.css' %}">
    <!-- Main CSS -->
    <link rel="stylesheet" href="{% static 'registration/css/main.css' %}">
    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="{% static 'registration/css/bootstrap.min.css' %}">
    <!-- Fontawesome CSS -->
    <link rel="stylesheet" href="{% static 'registration/css/all.min.css' %}">
    <!-- Flaticon CSS -->
    <link rel="stylesheet" href="{% static 'registration/fonts/flaticon.css' %}">
    <!-- Animate CSS -->
    <link rel="stylesheet" href="{% static 'registration/css/animate.min.css' %}">
    <!-- Custom CSS -->
    <link rel="stylesheet" href="{% static 'registration/css/style.css' %}">
    <!-- Modernize js -->
    <script src="{% static 'registration/js/modernizr-3.6.0.min.js' %}"></script>
</head>

<body>
    <!-- Preloader Start Here -->
    <div id="preloader"></div>
    <!-- Preloader End Here -->
    <!-- Login Page Start Here -->
    <div class="login-page-wrap">
        <div class="login-page-content">
            <div class="login-box">
                <div class="item-logo">
                    <img src="{% static 'registration/img/logo2.png' %}" alt="logo">
                </div>

                <form action="{% url 'login' %}" class="login-form" method="post">
                    {% csrf_token %}
                    <div class="form-group">
                        <label>Username</label>
                        <input type="text" placeholder="Enter username" class="form-control" name="username">
                        <i class="far fa-envelope"></i>
                    </div>
                    <div class="form-group">
                        <label>Password</label>
                        <input type="text" placeholder="Enter password" class="form-control" name="password">
                        <i class="fas fa-lock"></i>
                    </div>
                    <div class="form-group d-flex align-items-center justify-content-between">
                        <div class="form-check">
                            <input type="checkbox" class="form-check-input" id="remember-me">
                            <label for="remember-me" class="form-check-label">Remember Me</label>
                        </div>
                        <a href="#" class="forgot-btn">Forgot Password?</a>
                    </div>
                    <div class="form-group">
                        <button type="submit" class="login-btn">Login</button>
                    </div>
                </form>
                <div class="login-social">
                    <p>or sign in with</p>
                    <ul>
                        <li><a href="#" class="bg-fb"><i class="fab fa-facebook-f"></i></a></li>
                        <li><a href="#" class="bg-twitter"><i class="fab fa-twitter"></i></a></li>
                        <li><a href="#" class="bg-gplus"><i class="fab fa-google-plus-g"></i></a></li>
                        <li><a href="#" class="bg-git"><i class="fab fa-github"></i></a></li>
                    </ul>
                </div>
            </div>
{#            <div class="sign-up">Don't have an account ? <a href="{% url 'signup' %}">Signup now!</a></div>#}
        </div>
    </div>
    <!-- Login Page End Here -->
    <!-- jquery-->
    <script src="{% static 'registration/js/jquery-3.3.1.min.js' %}"></script>
    <!-- Plugins js -->
    <script src="{% static 'registration/js/plugins.js' %}"></script>
    <!-- Popper js -->
    <script src="{% static 'registration/js/popper.min.js' %}"></script>
    <!-- Bootstrap js -->
    <script src="{% static 'registration/js/bootstrap.min.js' %}"></script>
    <!-- Scroll Up Js -->
    <script src="{% static 'registration/js/scrollUp.min.js' %}"></script>
    <!-- Custom Js -->
    <script src="{% static 'registration/js/main.js' %}"></script>

</body>

</html>
```

</details>

## 3.  필요 static file 넣기 

```
|-manage.py
|-static # <- 여기를 기본 경로로 인지함
   |-registration
      |-css
      |-js 
      ... 

```