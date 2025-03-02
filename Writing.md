WEB 개발 표준

- Django DateField

  - Form 내 Meta class 에 아래 widget 추가

  - ```python
    widgets = {
        '{{fieldname}}': forms.widgets.DateInput(attrs={'type': 'date'})
    }
    ```

  - ```python
    # 문서 업로드 시간
    # 파일 업로드시 아래와 같은 필드 추가
    upload_date = models.DateField(auto_now_add=True)
    ```

Django ImageField

- Django Graph
- Django table
  - https://datatables.net/ 을 회사 표준 table 로 지정한다.
- Django BI





- File management system 

  - 파일을 여러개 만들어야 한다고 하자 어떻게 관리 할 것인가?
  - 파일 관리 DB을 만들어서 관리해야 한다.

- CharField

  - choice

  - 포맷 강제하기

    ```python
    from django.db import models
    from django.core.exceptions import ValidationError
    from django.core.validators import RegexValidator
    
    def validate_version_format(value):
        version_regex = r'^v\d+\.\d+\.\d+$'
        if not re.match(version_regex, value):
            raise ValidationError('Invalid version format. Use the format "vX.X.X".')
    
    class YourModel(models.Model):
        version = models.CharField(max_length=10, validators=[validate_version_format])
        # 다른 필드들...
    ```





- pms 을 만든다고 하자 
  - 나는 개발할때 여러 비정형의 정보들을 지속적으로 추가해야 했다.
  - pms db 안에 넣을려고 했지만 결국 file db 을 따로 만들었다.



- 코드 자체를 변경 하는 방법 

  - shell 

  - ast 

    ```python
    import ast
    
    file_path = "a.py"
    app_name = "helloworld"
    
    # 파일 읽기
    with open(file_path, "r") as file:
        code = file.read()
    
    # 코드 파싱
    tree = ast.parse(code)
    
    # INSTALLED_APPS를 찾아서 노드에 'helloworld' 추가
    for node in ast.walk(tree):
        if isinstance(node, ast.Assign):
            for target in node.targets:
                if isinstance(target, ast.Name) and target.id == 'INSTALLED_APPS':
                    if isinstance(node.value, ast.List):
                        node.value.elts.append(ast.Str(s=app_name))
    
    # 수정된 코드 생성
    modified_code = compile(tree, filename=file_path, mode='exec')
    
    # 파일에 수정된 코드 저장
    with open(file_path, "w") as file:
        file.write(modified_code)
    
    print(f"App '{app_name}' added to INSTALLED_APPS in {file_path}.")
    ```

- Model - form - view - template 개발

  - Model

    ```python
    from django.db import models
    
    # Create your models here.
    class File(models.Model):
        # 파일 이름
        name = models.CharField(max_length=100)
        # 문서 업로드 시간
        upload_date = models.DateField()
        # 문서 생성 시간
        creation_date = models.DateField()
        # 문서 버전
        name = models.CharField(max_length=100)
        # Project
        PROJECT_CHOICES = [
            ('A', 'AAA'),
            ('B', 'BBB'),
            ('C', 'CCC'),
        ]
        project = models.CharField(max_length=10, choices=PROJECT_CHOICES)
        # file content
        filecontent = models.FileField()
        # image content
        imagecontent= models.ImageField()
    ```

  - Form

    ```python
    class CreateFileForm(forms.ModelForm):
        class Meta:
            model = File
            fields = ['name',
                      'upload_date',
                      'creation_date',
                      'name',
                      'project',
                      'filecontent',
                      'imagecontent']
    ```

  - View

    ```python
    
    ```

  - Templates

    ```django
    <!-- templates/registration/login.html -->
    <h2>Signup</h2>
    <form action="" method="post" enctype="multipart/form-data">
      {% csrf_token %}
      {{ form.as_p }}
      <button type="submit">Signup</button>
    </form>
    {{ errors }}
    ```

# Convention

- FileCreationForm
  {모델명}{목적명}Form