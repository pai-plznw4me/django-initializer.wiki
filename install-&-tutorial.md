django 에서 debug 서버에서 외부 아이피로 접근시 변경해야 할 것들


# install 

## 1. IDE 설치(Pycharm)

- Pycharm pro 설치를 권장함
  (pro version 이 되어야 javascript, djagno html template 지원)


## 2. anaconda 설치

- anaconda 최신 버전을 설치 


## 3. Pycharm 설정 

- git repository 에서 repository 다운로드
  - token issue 생길시 [[아래 링크 참조](https://github.com/pai-seocho/django-tutorial/wiki/install-%26-tutorial/_edit)]()
- anaconda interpreter setting
- django 설치

```
pip install django
```

- edit configuration 셋팅

```
Run -> Edit Configurations
```

<img width="1031" alt="스크린샷 2023-05-31 오후 4 45 04" src="https://github.com/pai-seocho/django-tutorial/assets/47386996/dc757121-7ac8-4354-bf08-93d35890ec9d">


## 4. 프로젝트 생성 및 셋팅

`{프로젝트폴더}/settings.py` 에서 아래 변경하기

1. 외부 아이피 접근 허용

```python
DEBUG = False
ALLOWED_HOSTS = ['*']
```

2. 서버 실행

```
python manage.py runserver 0.0.0.0:8000
```

### reference 

1. https://www.askcompany.kr/vod/django/
2. https://wikidocs.net/71806