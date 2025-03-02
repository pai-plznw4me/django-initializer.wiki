
## 1. redis docker (broker, Message Queue)
### 1.1 install redis docker 
```shell
docker pull redis
```

### 1.2 run redis docker 
```shell
docker run --name some-redis -d -p 6379:6379 redis
```


### 1.3 redis 작동 확인하기
```shell
brew install redis
```
```shell
redis-cli ping
>>> PONG
```
[reference](https://redis.io/docs/getting-started/installation/install-redis-on-mac-os/)  
[redis official installation guide](https://jistol.github.io/docker/2017/09/01/docker-redis/)  

## 2. django setting


### 2.1 django_celery_results app 추가
```shell
pip install celery
pip install django-celery-results
```

```python
INSTALLED_APPS = [
 ...
'django_celery_results',
]
```

### 2.2 celery.py 추가
```
|-project
   |-project
       |- celery.py <- 여기에다가 추가하기
   |- app 
   |- manage.py
```

```python
from __future__ import absolute_import, unicode_literals
import os
from celery import Celery

os.environ.setdefault('DJANGO_SETTINGS_MODULE', '⚠️프로젝트이름.settings')
app = Celery('⚠️프로젝트이름')
app.config_from_object('django.conf:settings', namespace='CELERY')
app.autodiscover_tasks()


@app.task(bind=True)
def debug_task(self):
    print('Request: {0!r}'.format(self.request))
```

### 2.3 celery-django setting
```python
# CELERY setting
CELERY_BROKER_URL = 'redis://localhost:6379'
CELERY_RESULT_BACKEND = 'redis://localhost:6379'
CELERY_CACHE_BACKEND = 'django-cache'
CELERY_TIMEZONE = 'Asia/Seoul'
CELERY_TASK_TIME_LIMIT = 30 * 60

# pickle serialize
CELERY_ACCEPT_CONTENT = ['pickle', 'json']
CELERY_TASK_SERIALIZER = 'pickle'
```

### 2.4 __init__.py 에 celery 시작 코드 등록 
```
|-project
   |-project
       |- celery.py
       |- __init__.py <- 여기에다가 추가하기
   |- app 
   |- manage.py
```

```python
from .celery import app as celery_app

__all__ = ('celery_app', )

```


## 3. `tasks.py` 생성 및 `celery task` 생성
> 해당 예제에서는 celery task 을 수행해 hello world 을 찍어본다. 
```
- project
 |-app
   |-tasks.py <- 여기에다가 celery task 등록 
```

### 3.1 tasks.py 
```python
@shared_task(bind=True)
def hello_celery(self, username):
    print("hello" + username)
    return 'done'

```

### 3.2 views.py 
- view 을 실행하기 위한 기본적인 setting은 생략한다. 
```python
def celery_test(requestNone):
    username = 'song kim'
    celery_id = hello_celery.delay(username)
    print(celery_id)
    return HttpResponse(200)
```



## 4. celery 실행
```
|-project
   |-project
       |- celery.py
       |- __init__.py <- 여기에다가 추가하기
   |- app 
   |- manage.py

```
```shell
celery -A MARP worker -c 2 -l info 
```

## 5. Result 

- postman request
<img width="620" alt="스크린샷 2022-06-26 오후 3 55 17" src="https://user-images.githubusercontent.com/47386996/175803164-107d4d09-11db-49c5-89bf-1ad702c62a02.png">

- django server 에서 얻은 console 로그
<img width="480" alt="스크린샷 2022-06-26 오후 3 56 35" src="https://user-images.githubusercontent.com/47386996/175803208-919aa6e9-5a7a-4160-9397-3c11f8a06214.png">


## Reference 
[official guide](https://docs.celeryq.dev/en/stable/django/first-steps-with-django.html)
