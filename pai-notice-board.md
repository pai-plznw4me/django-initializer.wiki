# 표준 게시판 
- `표준 게시판` : Index, Create, Detail, Update, Delete 기능이 모두 포함되어 있는 
  게시판을 의미함.

<img width="813" alt="스크린샷 2024-01-12 오후 12 43 04" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/b924a00c-1996-4f8a-a70b-390067cdb988">

- `Index page` : 인덱스 페이지는 아래 페이지에 접근 가능함.

1. Create: 화면을 생성함 
2. 모든 record 을 보여줌
3. Update: 테이블 record 의 상세 정보를 보여주고, 정보를 변경할수 있도록 합니다.
4. Delete: record 을 삭제하고 index 페이지로 돌아옴
5. Detail: 테이블 record 의 상세 정보를 보여줍니다., 정보를 변경할수 없습니다.


# 목차
- [표준 게시판](#표준-게시판)
- [개요](#개요)
  - [INDEX](#index)
  - [Create: 화면을 생성함](#create-화면을-생성함)
  - [모든 record 을 보여줌](#모든-record-을-보여줌)
  - [Update: 테이블 record 의 상세 정보를 보여주고, 정보를 변경할수 있도록 합니다.](#update-테이블-record-의-상세-정보를-보여주고-정보를-변경할수-있도록-합니다)
  - [Delete: record 을 삭제하고 index 페이지로 돌아옴](#delete-record-을-삭제하고-index-페이지로-돌아옴)
  - [Detail: 테이블 record 의 상세 정보를 보여줍니다., 정보를 변경할수 없습니다.](#detail-테이블-record-의-상세-정보를-보여줍니다-정보를-변경할수-없습니다)
- [CODE](#code)
  - [Model](#model)
  - [Form](#form)
  - [View](#view)
  - [URL](#url)
  - [Helper](#helper)
  - [Templates](#templates)
    - [create](#create)
    - [detail](#detail)
    - [update](#update)



# CODE
## 적용 방법
```python
from helper import  generate_crud_table
table_html = generate_crud_table(base_url, projects, ProjectCreateForm._meta.fields, 'project')
```
## 예시
```python
def index(request):
    projects = Project.objects.all()

    # url
    full_url = request.build_absolute_uri()
    base_url = get_base_url(full_url)

    # crud standard table
    table_html = generate_crud_table(base_url, projects, ProjectCreateForm._meta.fields, 'project')

    # create button tag
    url = generate_url(base_url, 'project', 'create')
    button_tag = create_button(url, 'create')

    # render
    ret_html = add_content(request, 'doctris', button_tag, table_html)
    return HttpResponse(ret_html)

```
## Model


```python
from django.db import models

# Create your models here.

from django.db import models


class Project(models.Model):
    # 프로젝트 이름
    name = models.CharField(max_length=100)
    # 프로젝트 별명
    alias = models.CharField(max_length=100)
    # 프로젝트 아이디(고유)
    id = models.CharField(max_length=20, primary_key=True)
    # 프로젝트 시작 기간
    start_date = models.DateField()
    # 프로젝트 종료 기간
    end_date = models.DateField()
    # 진척율
    progress_rate = models.FloatField(null=True, default=0)


    def __str__(self):
        return self.title


```



# Form

```python
from django import forms
from project.models import Project


class ProjectCreateForm(forms.ModelForm):
    class Meta:
        model = Project
        # 모델의 일부 필드만 가져올시 아래 코드 해제
        # fields = ['id',
        #           'name',
        #           'alias',
        #           'start_date',
        #           'end_date']

        # 모델의 모든 필드 가져옴
        fields = [field.attname for field in model._meta.fields]
        widgets = {
            'start_date': forms.widgets.DateInput(attrs={'type': 'date'}),
            'end_date': forms.widgets.DateInput(attrs={'type': 'date'})
        }

        def __init__(self, *args, **kwargs):
            super().__init__(*args, **kwargs)


class ProjectUpdateForm(forms.ModelForm):
    class Meta:
        model = Project
        # 모델의 일부 필드만 가져올시 아래 코드 해제
        # fields = ['id',
        #           'name',
        #           'alias',
        #           'start_date',
        #           'end_date']

        fields = [field.attname for field in model._meta.fields]
        widgets = {
            'id': forms.widgets.DateInput(attrs={'readonly': 'readonly'}),
            'start_date': forms.widgets.DateInput(attrs={'type': 'date'}),
            'end_date': forms.widgets.DateInput(attrs={'type': 'date'})
        }

        def __init__(self, *args, **kwargs):
            super().__init__(*args, **kwargs)


class ProjectDetailForm(forms.ModelForm):
    class Meta:
        model = Project
        # 모델의 일부 필드만 가져올시 아래 코드 해제
        # fields = ['id',
        #           'name',
        #           'alias',
        #           'start_date',
        #           'end_date']

        # 모델의 모든 필드 가져옴
        fields = [field.attname for field in model._meta.fields]
        # 모든 필드를 readonly 로 함
        widgets = { field:forms.widgets.TextInput(attrs={'readonly': 'readonly'}) for field in fields}
        # widgets = {
        #     'start_date': forms.widgets.DateInput(attrs={'type': 'date'}),
        #     'end_date': forms.widgets.DateInput(attrs={'type': 'date'})
        # }

        def __init__(self, *args, **kwargs):
            super().__init__(*args, **kwargs)
```



# View

```python
from bs4 import BeautifulSoup
from django.http import HttpResponse
from django.shortcuts import render, redirect
import pandas as pd
from project.forms import ProjectCreateForm, ProjectUpdateForm, ProjectDetailForm
from project.helper import create_button, get_base_url, generate_url, append_onclick_button
from project.models import Project
from urllib.parse import urlparse
import os


# Create your views here.

def create(request):
    if request.method == 'POST':
        form = ProjectCreateForm(request.POST, request.FILES)  # <-- FILES 와 같이 입력이 되어야 한다.
        if form.is_valid():
            inst = form.save(commit=False)
            inst.save()
            return redirect(to='project:index')
        else:
            return render(request, template_name='project/create.html', context={'form': form})
    elif request.method == 'GET':
        form = ProjectCreateForm()  # <-- FILES 와 같이 입력이 되어야 한다.
        return render(request, template_name='project/create.html', context={'form': form})


def index(request):
    projects = Project.objects.all()

    # get url
    full_url = request.build_absolute_uri()
    base_url = get_base_url(full_url)

    if projects:  # 테이블 내 instance 존재 시 아래 코드 수행
        project_df = pd.DataFrame.from_records(projects.values())

        # generate update urls,
        append_onclick_button('update', base_url, project_df, 'project')

        # delete button
        append_onclick_button('delete', base_url, project_df, 'project')

        # delete button
        append_onclick_button('detail', base_url, project_df, 'project')

    else:  # 테이블이 하나도 존재하지 않으면 아래 코드 수행
        # db -> dataframe -> html table
        project_df = pd.DataFrame(columns=ProjectCreateForm._meta.fields +
                                          ['update', 'delete', 'detail'])

    # df -> html
    table_html = project_df.to_html(escape=False)

    # html table -> bs4
    base_html = render(request, template_name='doctris_base/base.html').content
    base_soup = BeautifulSoup(base_html, 'html.parser')

    # create button tag
    url = generate_url(base_url, 'project', 'create')
    button_tag = create_button(url, 'create')

    # doctris content 에 table 삽입
    target_tag = base_soup.find('div', class_='container-fluid')
    target_tag.append(button_tag)
    target_tag.append(table_html)

    # render
    return HttpResponse(base_soup.prettify(formatter=None))


def update(request, id):
    project = Project.objects.get(id=id)
    if request.method == 'GET':
        form = ProjectUpdateForm(instance=project)
        return render(request, template_name='project/update.html', context={'form': form})

    elif request.method == 'POST':
        form = ProjectUpdateForm(request.POST, instance=project)
        if form.is_valid():
            inst = form.save(commit=False)
            # 필요한 코드를 추가
            inst.save()
            return redirect(to='project:index')
    else:
        raise NotImplementedError


def delete(request, id):
    Project.objects.get(id=id).delete()
    return redirect(to='project:index')


def detail(request, id):
    project = Project.objects.get(id=id)
    if request.method == 'GET':
        form = ProjectDetailForm(instance=project)
        return render(request, template_name='project/detail.html', context={'form': form})

    elif request.method == 'POST':
        raise NotImplementedError
    else:
        raise NotImplementedError

```



# URL

```python
from django.urls import path

from project.views import index, create, update, delete, detail

app_name='project'
urlpatterns=[
    path('create/', create, name='create'),
    path('index/', index, name='index'),
    path('update/<str:id>', update, name='update'),
    path('delete/<str:id>', delete, name='delete'),
    path('detail/<str:id>', detail, name='detail'),
]
```



# Helper

```python
import os
from urllib.parse import urlparse


def create_button(url, str_):
    """
    :param url:
    :param path:
    :return:
    """
    button_tag = '<button onclick="location.href=\'{}\'">{}</button>'.format(url, str_)
    return button_tag


def get_base_url(full_url):
    parsed_url = urlparse(full_url)
    base_url = parsed_url.scheme + "://" + parsed_url.netloc
    return base_url


def generate_url(base_url, *paths):
    return os.path.join(base_url, *paths)


def append_onclick_button(btn_name, base_url, df, *paths):
    """
    DataFrame append <button> tag with onclick

    :param btn_name:
    :param base_url:
    :param df:
    :param paths:
    :return:
    """
    url = generate_url(base_url, *paths, btn_name)
    # dataframe update column 에 button tag 삽입, project/delete/{id} 를 삽입
    df[btn_name] = df.id.map(
        lambda x: '<button onclick="location.href=\'{}/{}\'">{}</button>'.format(url, x, btn_name))

```



# Templates

## create

```django
<!-- templates/registration/login.html -->
<h2>Project System</h2>
<form action="" method="post" enctype="multipart/form-data">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">전송</button>
</form>
<!--{{ errors }}-->
```



## detail

```django
<!-- templates/registration/login.html -->
<h2>Project System</h2>
<form action="" method="post" enctype="multipart/form-data">
  {% csrf_token %}
  {{ form.as_p }}
</form>
<!--{{ errors }}-->
```



## update

```django
<!-- templates/registration/login.html -->
<h2>Project System</h2>
<form action="" method="post" enctype="multipart/form-data">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">전송</button>
</form>
<!--{{ errors }}-->
```

# Reference

[표준게시판_그림.pptx](https://github.com/pai-seocho/django-tutorial/files/13911275/_.pptx)
