# File Management system (vanilla)

> 퍼블릭에이아이 표준 파일 관리 시스템
> 해당 시스템을 기반으로 여러 기능을 추가 할 수 있다.  
> 다른 시스템과 연동이 가능하다.  
> 현재 문서에서 다루는 버전은 `Vanilla` 버전이다.

- Ohter version 
  - File Management system (with ams)
  - File Management system (with ams, project)



## 문서 목적 및 대상 독자



 `대상 독자` : 개발자  
 `문서 목적` : 해당 문서의 목적은 `파일 관리 시스템`의 기능을 처음부터 구현해 본다.  
 이를 통해 개발자는 `파일 관리 시스템`의 구조를 이해하고   
 추가 기능 확장 및 다른 시스템과의 연동 할수 있는 능력을 배양한다.  



## FMS 특징

- 중복 파일 업로드 가능 
- 파일 업로드 기능 / 파일 다운로드 기능
- 파일 관리를 위해 필요한 메타 정보 추출 및 저장
- 다중 권한, 권한 여부에 따른 다운로드 기능(account management system 연동 필요)
- CRUD 구현

<img width="851" alt="intro" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/67c862e9-dac9-460c-9a16-3a9dbeae6663">



# 0. 들어가기 전에

1. Project 생성 ( 해당 포스팅에서는 `fms` )
2. app 생성( 해당 포스팅에서는 `file`)
3. `project` `URLConf` 에 `app url` 등록
4. package install



# 1. Create

## 1.1  Model 생성 및 migration

- `Model` - `Form` -`Template`- View 패턴으로 개발 됨.

### 1.1.1 Model

```python
from django.db import models

from file.validators import validate_version_format

# Create your models here.
class File(models.Model):
    # file content
    filecontent = models.FileField()
    # 파일 이름
    name = models.CharField(max_length=100)
    # 파일 설명
    desc = models.TextField(null=True, blank=True)
    # 파일 확장자
    ext = models.CharField(max_length=10, null=True)
    # 파일 용량
    size = models.IntegerField()
    # 문서 업로드 시간
    upload_datetime = models.DateTimeField(auto_now_add=True)
    # 문서 생성 시간, creation_date 는 문서를 실제 생성한 시간
    creation_date = models.DateField(null=True, blank=True)
    # 문서 버전
    version = models.CharField(max_length=100, validators=[validate_version_format], null=True, blank=True)


```
- validator 개발 : **모델 수준**에서의 유효성을 검증한다
```python
# file/validators.py
import re
from django.core.exceptions import ValidationError

def validate_version_format(value):
    # "v.x.x.x"와 같은 형식인지 검사
    pattern = re.compile(r'^v\.\d+\.\d+\.\d+$')
    if not pattern.match(value):
        raise ValidationError('Invalid version format. Use "v.x.x.x" format.')

```

### 1.1.2 Migration

```shell
python manage.py makemigrations
python manage.py migrates
```



### 1.1.3 Form 생성

```python
# fms/file/forms.py
from django import forms
from .models import File

class FileCreationForm(forms.ModelForm):
    class Meta:
        model = File
        fields = ['filecontent',
                  'desc',
                  'creation_date',
                  'version']

        widgets = {
            'creation_date': forms.widgets.DateInput(attrs={'type': 'date'})
        }

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

```

### 1.1.4 View

```python
# Create your views here.
def create(request):
    if request.method == 'POST':
        form = FileCreationForm(request.POST, request.FILES)  # <-- FILES 와 같이 입력이 되어야 한다.
        if form.is_valid():
            inst = form.save(commit=False)
            # 파일 속성 추출 및 생성
            file = form.cleaned_data['filecontent']
            file_ext = os.path.splitext(file.name)[1]

            # 속성 정보 저장
            inst.name = file.name
            inst.size = file.size
            inst.ext = file_ext
            inst = form.save(commit=False)

            # file field 파일 저장
            inst.filecontent.save(file.name, file)

            # 일반 form data 저장
            inst.save()
            return redirect(to='file:index')
        else:

            print('Errors:', form.errors)
            return render(request, template_name='file/create.html', context={'form': form, 'errors': form.errors})

    elif request.method == 'GET':
        form = FileCreationForm()  # <-- FILES 와 같이 입력이 되어야 한다.
        return render(request, template_name='file/create.html', context={'form': form})

    else:
        raise NotImplementedError
    return HttpResponse('200')

```

### 1.1.5 HTML Templates

```django
<h2>File System</h2>
<form action="" method="post" enctype="multipart/form-data">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">전송</button>
</form>
```

### 1.1.6 URLConf

```python
# fms/file/urls.py
from django.urls import path
from file.views import index, create

app_name='file'
urlpatterns = [
    path('create/', create, name='create'),
]
```



# 2. Read

### 2.2.4 View

- HTML 생성 코드를 오직 Python 을 활용하여 생산 합니다. 따로 HTML template 가 필요하지 않습니다.
- 이 코드의 핵심은 ❗️DB을 DataFrame 으로 변경 한 후 DataFrame 형태에서 테이블 전처리를 수행하는 것 입니다. 
  - Cell 내 `<a>` tag 추가
  - datetime field 포맷을 DataFrame 에서 제어합니다.

```python
def index(request):
	 # 데이터베이스에서 모든 File 객체를 가져옴
    files = File.objects.all()

    # 데이터베이스로부터 DataFrame 생성
    files_df = pd.DataFrame.from_records(files.values())

    # 필요한 column 순서로 DataFrame 열을 선택
    column_order = ['id', 'name', 'filecontent', 'desc', 'ext', 'size', 'upload_datetime', 'creation_date',
                    'version']
    files_df = files_df.loc[:, column_order]

    # 파일 다운로드를 위한 URL 리스트 생성
    urls = [file.filecontent.url for file in files]

    # 파일 이름을 클릭하면 해당 파일을 다운로드할 수 있는 링크로 변환
    target_colname = 'name'
    target_series = files_df.loc[:, target_colname]
    url_tags = [wrap_with_tag(str(ele), tag_name='a', href=url) for ele, url in zip(target_series, urls)]
    files_df.loc[:, target_colname] = url_tags

    # 업로드 시간을 원하는 형식으로 변환
    target_colname = 'upload_datetime'
    files_df[target_colname] = files_df[target_colname].dt.strftime('%y:%m:%d %H:%M:%S')

    # DataFrame을 HTML로 변환
    table_html = files_df.to_html(escape=False)

    # HTML 템플릿 파일의 절대 경로 가져오기
    abspath = get_template_path('file/bootstrap.html')  # {app_name}/{templates 이름}을 입력하면 절대 경로로 반환
    # BeautifulSoup로 HTML 템플릿 파일을 읽어오기
    base_soup = bs4_load(abspath)

    # 템플릿에 DataFrame을 삽입
    soup = insert_html_to_body(soup=base_soup, target=table_html)

    # BeautifulSoup 객체를 HttpResponse로 반환
    return HttpResponse(soup.prettify(formatter=None))


```

