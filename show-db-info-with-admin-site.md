# admin site 제어
- 1. Custom한 User 정보를 admin site 에서 db model 정보를 어떻게 보여줄지 결정한다. 
- 2. Model 정보를 admin site 에서 db model 정보를 어떻게 보여줄지 결정한다. 

## 1. Custom한 User 정보를 admin site 에서 db model 정보를 어떻게 보여줄지 결정한다. 

```python
# school_management_app/models.py
class StudentUser(AbstractUser):
    real_name = models.CharField(max_length=50)
    region = models.CharField(max_length=50)
    phone_number = models.IntegerField(blank=True, null=True, default='-1')

    def __str__(self):
        return self.username

```


```python
# school_management_app/admin.py

class CustomUserAdmin(UserAdmin):
    model = StudentUser
    # admin site 에서 보여줄 StudentUser 의 정보 순서 
    list_display = ['email', 'username', 'region', 'phone_number']

admin.site.register(StudentUser, CustomUserAdmin)
```

<img width="500" alt="스크린샷 2022-03-27 오후 12 17 20" src="https://user-images.githubusercontent.com/47386996/160265158-c135bfb7-3403-4867-ae44-a1675223fd15.png">


만약 아래와 같이 admin 을 추가하지 않으면 DB 내 상세 정보는 보여지지 않는다.
```
admin.site.register(StudentUser)
```
<img width="500" alt="스크린샷 2022-03-27 오후 12 18 41" src="https://user-images.githubusercontent.com/47386996/160265192-dd31d8db-c2f6-4369-973c-f24a56be9ef0.png">

## 2. Model 정보를 admin site 에서 db model 정보를 어떻게 보여줄지 결정한다. 

`admin.ModelAdmin` 을 상속 받으면 django admin page 에서 해당 db에 무엇을, 어떻게 보여줄지 지정 할 수 있다.
대표적인 패턴은 아래와 같다. 

```python
# app/admin.py
class AttendanceAdmin(admin.ModelAdmin):
    list_display = ('student', 'datetime', 'class_type', 'attend')


admin.site.register(Attendance, AttendanceAdmin)
```

