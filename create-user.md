### method 1 : User Model 을 직접적으로 사용 하는 방법

```python
from django.contrib.auth.models import User
user = User(username='kim', email='tmp@publicai.co.kr', passwor='asdf')
user.save()
```

### method 2 : `User.objects.create_user`

```python
from django.contrib.auth.models import User
User.objects.create_user('john', 'lennon@thebeatles.com', 'johnpassword')
user.save()
```


### method 3 : `UserCreationForm` 사용
```python

if request.method == 'get':
 form = UserCreationForm()
```
