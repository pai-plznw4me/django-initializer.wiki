# 결제 시스템(Approval system) 적용하기
⚠️ 작성중 !!! (24.2.4)

> 결제 시스템이란? 
> 일반 사용자가 결제를 올리면 승인 권한이 있는 자가 결제를 승인하는 시스템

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

- ❗️❗️결제 시스템을 적용하기 전에 반드시 account app이 설치되어 있어야 합니다. 
  wiki 내 ❗️**account  적용하기** 을 참조해 주세요. 

  

# 1. 결제 시스템 적용하기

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
  그 이외에 파일은 필요 없으니 삭제한다.

  ```shell 
  mv django-tutorial/approval-system/approval ./
  ```

  

- `APP` 등록 및 `커스터마이징 유저` 모델

  ```python
  # myproject/settings.py
  INSTALLED_APPS = [
      'django.contrib.admin',
  		...
      'approval',  # <-- 추가된 코드
  ]
  
  MEDIA_ROOT = BASE_DIR / 'media'  # <-- 추가된 코드
  MEDIA_URL = '/media/' # <-- 추가된 코드
 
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
  from myproject import settings
  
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

- 기본 템플릿 다운로드

  ```
  mv django-tutorial/templates .
  ```

- 기본 템플릿 파일  경로 등록 

  ```django
  TEMPLATES = [
      {
          ...
          'DIRS': [os.path.join(BASE_DIR, 'templates')], # <-- 추가된 코드
  				...
      },
  ]
  ```

- 기본 템플릿태그 다운로그

  ```shell
  mv django-tutorial/templatetags .
  ```

- 기본 템플릿태그 파일  경로 등록 

  ```pyhton
  TEMPLATES = [
      {
  				'OPTIONS': {
              'libraries': {'index': 'templatetags.index'},
              },
  ]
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

- 파일 업로드 제한

  ```
  DATA_UPLOAD_MAX_MEMORY_SIZE = 1024 * 1024 * 50
  FILE_UPLOAD_MAX_MEMORY_SIZE = 1024 * 1024 * 50
  ```

- django-tutorial 파일 삭제 

  ```python
  rm -rf  django-tutorial 
  ```

- 기본 helper 파일 다운로드

  ```
  mv django-tutorial/helper.py .
  ```

  

# 2. Result 

[0. 들어가기전](#0-들어가기전) | [1. 계정 관리 적용하기](#1-계정-관리-적용하기) | [2.Result](#2-result)

## 2.1 결제 목록
- http://localhost:8000/approval/index/
<img width="785" alt="스크린샷 2024-02-04 오전 11 09 39" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/a7bb5810-78d0-4c1a-a940-62071efe9398">

## 2.2 결제 생성
- http://localhost:8000/approval/create/
<img width="411" alt="스크린샷 2024-02-04 오후 3 32 56" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/36f3bdcd-45a9-4ce9-9684-291fa1977e96">

## 2.3 결제 업데이트
- http://localhost:8000/approval/update
  (⚠️ login 이 먼저 되어야 한다.)
<img width="460" alt="스크린샷 2024-02-04 오후 3 33 00" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/3e96147f-25f6-46f2-ba29-dc0c3651fb5b">


## 2.4 결제 지우기
- http://localhost:8000/approval/delete/

## 2.5 결제 승락
- http://localhost:8000/approval/
- 결제 권한 보유 시
<img width="1184" alt="스크린샷 2024-02-04 오후 3 31 23" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/46876083-a699-4440-abe3-4bbf16b74225">
- 결제 권한 없을 시 
<img width="1184" alt="스크린샷 2024-02-04 오후 3 34 35" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/4bb198ad-a8c3-4883-82a4-9d4b0aa7c188">

