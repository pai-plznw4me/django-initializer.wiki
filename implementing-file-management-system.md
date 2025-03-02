# 파일 관리 시스템 적용하기

# 목차

0. [들어가기전](#0-들어가기전)
1. [파일 관리 적용하기](#1-파일-관리-적용하기)
2. [Result](#2-result)

# 0. 들어가기전

- 적용할 [프로젝트가 생성](https://github.com/pai-seocho/django-tutorial/wiki/start-django)이 되어 있어야함.
  (본 포스팅에서는`계정관리시스템`을 적용할 프로젝트를 `myproject` 라고 지칭함)

- ⚠️ ❗️❗️❗️❗️ 본 포스팅에서 실행하는 Terminal 경로는 모두 `Project`  내 위치임(manage.py 가 있는 경로) ❗️❗️❗️❗️ 

  ```
  myproject 
  |- myproject
  |- manage.py   <--- 
  	... 
  ```

- git clone (terminal)

  ```
  git clone https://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@github.com/pai-seocho/django-tutorial
  ```

- 환경 구성 (terminal)

  ```	python
  cp django-tutorial/fms/requirements.txt ./
  pip install -r requirements.txt
  ```

- app 폴더 이동 (terminal)

  ```
  mv django-tutorial/fms/file ./
  mv django-tutorial/fms/templates ./
  mv django-tutorial/fms/helper.py ./
  rm -rf  django-tutorial 
  ```

 

# 1. 파일 관리 적용하기

## 1.1 App 등록 및 Setting 설정 추가

- `추가된 코드` 부분만 기존 코드에 추가하면 됩니다(`python`)

  ```python
  # myproject/settings.py
  INSTALLED_APPS = [
  		...
      'file',  # <-- 추가된 코드
  ]

  TEMPLATES = [
    { ...
    'DIRS': [os.path.join(BASE_DIR, 'templates')], # <-- 추가된 코드
    ...}]

  MEDIA_ROOT = BASE_DIR / 'media'  # <-- 추가된 코드
  MEDIA_URL = '/media/' # <-- 추가된 코드
  
  ```

- Migrations (`terminal`)

  ```shell
  python manage.py makemigrations
  python manage.py migrate --run-sync
  ```

- URLConf 등록 (`python`)

  ```python
  # myproject/urls.py
  from django.urls import path, include  # <-- 변경된 코드
  from django.conf.urls.static import static # <-- 추가된 코드
  from myproject import settings # <-- 추가된 코드
  
  # myproject/urls.py
  urlpatterns = [
      path('admin/', admin.site.urls),
  		path('file/', include('file.urls'), name='file'), # <-- 추가된 코드
  ]
  urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)  # <-- 추가된 코드
  ```



# 2. Result

## 2.1 Create 

- http://127.0.0.1:8000/file/create/
  
![create](https://github.com/pai-seocho/django-tutorial/assets/47386996/5d2cb1fb-6679-42cb-9ed0-096b836cfc3e)

  

## 2.2 Read

- http://127.0.0.1:8000/file/index/

![read](https://github.com/pai-seocho/django-tutorial/assets/47386996/5c2a553a-b632-4f8e-93bb-a9fd5c26297b)
