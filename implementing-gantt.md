# Gantt chart 

## Install

- 적용할 [[프로젝트가 생성](https://github.com/pai-seocho/django-tutorial/wiki/start-django)](https://github.com/pai-seocho/django-tutorial/wiki/start-django)이 되어 있어야함. (본 포스팅에서는`계정관리시스템`을 적용할 프로젝트를 `myproject` 라고 지칭함)

- ⚠️ ❗️❗️❗️❗️ 본 포스팅에서 실행하는 Terminal 경로는 모두 `Project` 내 위치임(manage.py 가 있는 경로) ❗️❗️❗️❗️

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

  ```
  cp django-tutorial/gantt/requirements.txt ./
  pip install -r requirements.txt
  ```

  

- app 폴더 이동 (terminal)

  ```
  mv django-tutorial/gantt/twproject ./
  rm -rf  django-tutorial 
  ```



## 1. Gantt  적용하기

## 1.1 App 등록 및 Setting 설정 추가

- `추가된 코드` 부분만 기존 코드에 추가하면 됩니다(`python`)

  ```
  # myproject/settings.py
  INSTALLED_APPS = [
  		...
      'twproject',  # <-- 추가된 코드
  ]
  MEDIA_ROOT = BASE_DIR / 'media'  # <-- 추가된 코드
  MEDIA_URL = '/media/' # <-- 추가된 코드
  ```

  

- Migrations (`terminal`)

  ```
  python manage.py makemigrations
  python manage.py migrate --run-sync
  ```

  

- URLConf 등록 (`python`)

  ```
  # myproject/urls.py
  from django.urls import path, include  # <-- 변경된 코드
  from django.conf.urls.static import static # <-- 추가된 코드
  from myproject import settings # <-- 추가된 코드
  
  # myproject/urls.py
  urlpatterns = [
      path('admin/', admin.site.urls),
  		path('twproject/', include('v.urls'), name='twproject'), # <-- 추가된 코드
  ]
  urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)  # <-- 추가된 코드
  ```



# 2. Result

## 2.1 Create

http://127.0.0.1:8000/twproject/create/