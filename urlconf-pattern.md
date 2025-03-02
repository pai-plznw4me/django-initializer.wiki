# UrlConf 

## 1. 기본 패턴
url 과 view 을 연결하는 기능을 UrlConf 기능이라고 한다. 

1. views.py 안에 있는 function 을 연결 할 수 있다. 
2. html page 에 있는 html 을 연결 할 수 있다. 
```python
# ./project/urls.py
path('', TemplateView.as_view(template_name='home.html'), name='home'),
```

## 2. APP 별 독립적인 urlConf 관리 패턴
url conf는 app 별로 따로 관리된다. 

- project level url 관리
- app level url 관리

```
├── db.sqlite3
├── app
│   └── urls.py <- app urlconf
├── project
│   ├── ...
│   └── urls.py <- project urlconf
├── manage.py
```

### project level url 작성 방법
-  app url 을 등록한다.


```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('file_manage_app.urls')),
]

```
### app level url 작성 방법
- app name 
- urlpatterns 을 등록한다
```python
from django.contrib import admin
from django.urls import path, include

app_name = 'file_manage_app'
urlpatterns = [
    path('upload', upload, name='upload')
]
```

## 3. url 에 parameter 을 넣어서 인자 전달
```python
### 1. urls.py
urlpatterns = [
    path('articles/<int:year>/', views.year_archive),
    path('articles/<int:year>/<int:month>/', views.month_archive),
]
```

### 2. views.py
```python
def year_archive(request, int):
   ... 
```

### 3. html 
```html
<a href="{% url 'articles' year=2022 %}"></a>
```


