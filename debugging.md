# Django debugging

> 디버깅은 매우 중요하다. 이유는 에러 발생시 경험과 직관에 의존하지 않고 
에러가 발생한 원인을 변수 속성 또는 로직을 하나하나 파악해 가면서 정확히 파악할수 있기 때문이다.
> 해당 포스트에서는 어떻게 django 에서 디버깅을 하는지 설명한다.

## 1. Pycharm 

`file` app 에 views.py 을 실행한다고 가정해보자. 

```python
def index(request):
	files = File.objects.all()  
  return HttpResponse(200)
```

위에서 정의한 `files`변수에 있는 정보를 디버깅을 통해 알고 싶다고 하자.

아래 3가지 방식을 통해 디버깅을 할 수 있다.

- 서버 미실행 디버깅 

- 서버 실행 동안 디버깅
- 테스트를 활용한 디버깅



## 1.1 서버 미실행 디버깅

- 일반 shell 에서는 django db 및 django library 에 접근이 불가능하다. 
  접근 시 `django.core.exceptions.ImproperlyConfigured` 해당 에러가 발생한다.
  접근 하고 싶다면 아래 쉘을 실행해야한다. 

```python
python manage.py shell
```

- 해당 쉘에 접속해 python 코드를 입력하는것이 아니라 바로 python 코드를 입력하고자 한다면 아래 옵션을 주면 된다. 

```shell
python manage.py shell -c "print("helloworld")"
```

- 위 지식을 응용하면 디버깅을 효율적으로 할 수 있다.

views.py `내 index()` 을 실행한다고 가정해보자. (대부분의 실행 코드는 views.py 에 정의되어 있다.)



## Step1. 

`main()` 에 실행하고자 하는 함수 등록하기

```python
...
if __name__ == '__main__':
    index() # <-- 실행하고자 하는 함수
```



## Step 2. Pycharm Config

- pycharm 설정하기

![그림](/Users/kimseongjung/Desktop/그림.png)

- 해당 디버그의 단점은 브라우져에서 제공하는 request 을 확인 할 수 없다는 점이 있다. 
- 간단하게 pilot test 을 디버깅시 사용하면 좋다



## 1.2 server debugging

- 실제로 서버를 실행하여 디버깅한다. 
- url 에 request 을 보낸다. 작동하는 함수에 breakpoint 가 걸려있다면 debugging 이 되는걸 확인 할 수 있다.

![server-debugging](/Users/kimseongjung/Desktop/server-debugging.png)