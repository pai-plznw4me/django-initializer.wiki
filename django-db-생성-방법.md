# django db 생성 

1. models.py 에서 table 생성 및 field 생성

   ```python
   # application/models.py
   from django.db import models
   
   class SaveDB(models.Model):
       count = models.IntegerField()
   
       def __str__(self):
           return self.count
   
   ```

   - saveDB 란 table 생성 
   - field 는 count 생성 

2. admin 에 등록하기
   (⚠ admin superuser 을 한명 이상 생성해야  admin 사이트 접근 가능)

   ```shell
   python manage.py createsuperuser
   python manage.py runserver 
   # (url localhost:8000/admin) 으로 접근 
   ```

   ```python
   # application/admin.py
   from django.contrib import admin
   
   # Register your models here.
   from eval.models import Accuracy, SaveDB
   
   admin.site.register(Accuracy)
   admin.site.register(SaveDB)
   ```

   

3. makemigrations & migrates 진행하기

   ```shell
   python manage.py makemigrations 
   python manage.py migrates
   ```


