Django templates 등록 패턴
- django 에서는 app 으로 templates 관리 하는것을 추천한다. 여기 tutorial 에서도 그렇게 한다.

### 1. django app 등록 확인
> django 는 기본적으로 app 하위 폴더의 `templates` 폴더를 찾는다. 

```python
# settings.py
INSTALLED_APPS = [
     ...
    '앱 이름' # <- 앱 등록
]
```

### 2. project level url conf 작성
```python
urlpatterns = [
    path('admin/', admin.site.urls),
    path('ajax/', include('ajax_app.urls')),
]

```
### 3. app level url conf 작성
```python

app_name = 'ajax_app'
urlpatterns = [
    path('echo/', echo),
    path('ajax_test/', ajax_test, name='ajax_test'),
    path('simple_page/', simple_page, name='simple_page'),
]

```

### 4. view 작성
```python 

def example(request):
  render(request, 'app이름/html페이지이름.html')
```

