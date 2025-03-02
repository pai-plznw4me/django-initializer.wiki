## 1. django 프로젝트 만들기

```shell
$ django-admin startproject <project_name>
```

```shell
$ django-admin startproject <project_name> <설치 될 폴더>
```


위 명령어 실행 시, 아래와 같은 파일들이 생성됩니다  

```
<project_name>/ 
    |-manage.py
    |-<project_name> <- 프로젝트 폴더
        |-__init__.py
        |-settings.py
        |-urls.py
        |-asgi.py
        |-wsgi.py
```

- manage.py : Django 프로젝트와 다양한 방법으로 상호작용 하는 커맨드라인 유틸리티.
- <project_name>/ : Python 패키지들이 저장됨. 디렉토리 내의 이름을 이용해 프로젝트의 어디서나 python 패키지들을 임포트할 수 있음.
- settings.py : 현재 Django 프로젝트의 환경 및 구성을 저장.
- urls.py : 현재 Django project 의 URL 선언을 저장. Django 로 작성된 사이트의 목차 개념.



## 2. 개발 서버 구동하기

위에서 만든 프로젝트가 제대로 동작하는지 서버를 직접 구동해 확인해볼 수 있습니다. `managy.py`파일이 있는 디렉토리로 이동하고 아래 명령어를 실행해보세요

```shell
python manage.py runserver
```

정상적으로 구동 되었을시, 커맨드라인에 아래와 같이 출력됩니다.

```
Performing system checks...

System check identified no issues (0 silenced).

You have unapplied migrations; your app may not work properly until they are applied.
Run 'python manage.py migrate' to apply them.

4월 20, 2022 - 15:50:53
Django version 4.0, using settings 'mysite.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

정상적으로 서버가 구동되었는지를 http://127.0.0.1:8000/ 에서 확인해보세요

## 3. 앱 만들기

`managy.py`파일이 있는 프로젝트 디렉토리에서  아래 명령어를 실행해보세요.

```
<project_name>/ <-- 프로젝트 디렉토리
    |-manage.py 
```

```shell
python manage.py startapp <app_name>
```

- <app_name> 디렉토리 내 파일 목록

```
<app_name>/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py
```



## 4. 마이그레이션 

`managy.py`파일이 있는 프로젝트 디렉토리에서  아래 명령어를 실행해보세요.

```shell
python manage.py makemigrations
```

```shell
python manage.py migrate
```

```
python manage.py migrate --run-sync
```

