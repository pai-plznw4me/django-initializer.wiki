# 계정 관리 시스템 적용하기

# 목차
0. [들어가기전](#0-들어가기전)
1. [계정 관리 적용하기](#1-계정-관리-적용하기)
   1. [Git clone](#11-git-clone)
   2. [환경 구성](#12-환경-구성)
   3. [App 등록 및 Setting 설정 추가](#13-app-등록-및-setting-설정-추가)
2. [Result](#2-result)
   1. [Signup](#21-signup)
   2. [Login](#22-login)
   3. [Profile](#23-profile)
   4. [admin](#24-admin)

# 0. 들어가기전 
[0. 들어가기전](#0-들어가기전) | [1. 계정 관리 적용하기](#1-계정-관리-적용하기) | [2.Result](#2-result)

- 적용할 프로젝트 생성
  (본 포스팅에서는`계정관리시스템`을 적용할 프로젝트를 `myproject` 라고 지칭함)

  

# 1. 계정 관리 적용하기
[0. 들어가기전](#0-들어가기전) | [1. 계정 관리 적용하기](#1-계정-관리-적용하기) | [2.Result](#2-result)
- 본 포스팅에서는`계정관리시스템`을 적용할 프로젝트를 `myproject` 라고 지칭함

- ⚠️ ❗️ 본 포스팅에서 실행하는 Shell 경로는 모두 `Project`  내 위치임

- Anaconda 가 설치되어야 함

  

## 1.1 Git clone

```shell
git clone https://{token}@github.com/pai-seocho/django-tutorial
```

✅ checkpoint

- git clone 후 폴더구조 아래와 같아야 함 

  ```
  myproject
  |- django-tutorial
  	|-ams
  	... 
  ```

  

## 1.2 환경 구성

```shell
cp django-tutorial/ams/requirements.txt ./
```

```shell
conda create --name {myenv} python=3.8 -y
```

```
conda activate {myenv}
```



## 1.3 App 등록 및 Setting 설정 추가

- `myproject/django-tutorial/ams/account` 해당 폴더에 있는 App 을 my_project 폴더로 이동한다. 
- `myproject/django-tutorial/helper.py` 파일을 my_project 폴더로 이동한다.
  그 이외에 파일은 필요 없으니 삭제한다.

  ```shell 
  mv django-tutorial/ams/account ./
  mv django-tutorial/helper.py ./
  ```

  ```shell
  rm -rf  django-tutorial 
  ```

- `APP` 등록 및 `커스터마이징 유저` 모델

  ```python
  # myproject/settings.py
  INSTALLED_APPS = [
      'django.contrib.admin',
  		...
      'account',  # <-- 추가된 코드
  ]
  
  
  AUTH_USER_MODEL = 'account.CustomUser'  # <-- 추가된 코드
  
  MEDIA_ROOT = BASE_DIR / 'media'  # <-- 추가된 코드
  MEDIA_URL = '/media/' # <-- 추가된 코드
  
  LOGIN_REDIRECT_URL = '/account/profile' # <-- 추가된 코드
  ```

- Migrations

  ```shell
  python manage.py makemigrations
  python manage.py migrate --run-sync
  ```

- URLConf 등록 

  ```python
  from django.urls import path, include  # <-- 추가된 코드
  from django.conf.urls.static import static # <-- 추가된 코드
  from myproject import settings # <-- 추가된 코드
  
  # myproject/urls.py
  urlpatterns = [
      path('admin/', admin.site.urls),
      path('account/', include('account.urls'), name='account'),  # <-- 추가된 코드
      path('account/', include('django.contrib.auth.urls')),  # <-- 추가된 코드
  ]
  urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)  # <-- 추가된 코드
  ```

- LoginView 변경

  ```python
  # from django.contrib.auth.views import LoginView
  class LoginView(RedirectURLMixin, FormView):
      """
      Display the login form and handle the login action.
      """
  		... 
      template_name = "account/login.html" #<-- 변경된 부분 
  
  ```

- create admin(superuser) user

  ```shell
  python manage.py shell	
  ```

  ```python
  from account.helper import createsuperuser
  createsuperuser()
  exit()
  ```

  ✅ Checkpoint : `'Create Superuser : admin '`



# 2. Result 
[0. 들어가기전](#0-들어가기전) | [1. 계정 관리 적용하기](#1-계정-관리-적용하기) | [2.Result](#2-result)
## 2.1 Signup 

- http://localhost:8000/account/signup/

<img width="600" alt="스크린샷 2023-12-30 오후 8 33 14" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/7efce82e-c4ec-41fa-b4a5-9361ef894e6d">


## 2.2 Login
- http://localhost:8000/account/login/
<img width="615" alt="login" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/eb53fa7c-ad97-4ce1-b9fe-47706cf36d0e">



## 2.3 Profile

- http://localhost:8000/account/profile/
  (⚠️ login 이 먼저 되어야 한다.)
<img width="600" alt="profile" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/8a676ab7-e782-4d56-8837-226e7ad83239">



## 2.4 admin
- http://localhost:8000/admin/
<img width="600" alt="admin" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/2de13e6e-a218-460e-9c9f-edf07414df99">
