# MFV(Model Form View) PAI 표준 가이드
⚠️ 작성중, 실제 적용 금지
# Model

모델을 지정할때는 verbose 이름을 지정하자
standard_index table 을 생성하거나 
standard_detail 에서 항목을 표기할때 사용된다.

```python
class Approval(models.Model):
    requester = models.ForeignKey(to=CustomUser, on_delete=models.SET_NULL, null=True, verbose_name='요청자')
    name = models.CharField(max_length=100, verbose_name='제목')
    desc = models.TextField(verbose_name='설명')
    request_datetime = models.DateTimeField(verbose_name='요청 시간')
    approval_date = models.DateField('승인 시간')
    CHOICES = [('REQ', 'REQUEST'), ('UDR', 'Under review'), ('EUR', 'Emergency under Review'), ('CPL', 'COMPLETE')]
    status = models.CharField(max_length=3, choices=CHOICES, default='UDR', verbose_name='승인 상태')

    class Meta:
        permissions = [('can_approval',  # 기록될 권한 이름
                        'Can approval')]  # 사용자에게 보여질 권한 이름
```

모델 작성 시 규칙
1. verbose_name 을 모두 지정한다.
2. field 의 순서는 c, r, u, d 에서 실제 보여질 필드의 기본 순서이다. (물론 추가적으로 변경할수 있다.)
3. choice 의 순서도 사용된다. form 에서 아래와 같이 사용될수 있기 때문에 순서도 잘 작성해 두자
```
 def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # 생성시에 field 을 2개로 제한함. ('REQ', 'REQUEST'), ('EUR', 'Emergency under Review')
        self.fields['status'].choices = Approval.CHOICES[:2] #<-- 
```





# Form 

1. HTML 에 보여지는 폼 정보는 Form class 에서 관리한다. 
2. 입력된 폼 정보를 처리하는것도 Form class 에서 관리한다. (유효성 검사, 등)
3. 입력된 폼 정보를 저장하는것도 Form class 에서 관리한다.

3. 폼 정보를 비지니스 로직에서 처리하는것들은 View 에서 처리한다. 비지니스 로직 전에는 폼에서 처리한다.

```python
class ApprovalUpdateForm(forms.ModelForm):
    class Meta:
        model = Approval
        fields, verbose_names, types = get_all_field_info(model, with_id=False)
        field_names = verbose_names
        widgets = apply_widget_by_field(model,
                                        fields,
                                        DateTime=forms.widgets.DateInput(attrs={'type': 'datetime-local'}),
                                        Date=forms.widgets.DateInput(attrs={'type': 'date'}))
        widgets['requester'] = forms.widgets.DateInput(attrs={'readonly': 'readonly'})

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # 생성시에 field 을 2개로 제한함. ('REQ', 'REQUEST'), ('EUR', 'Emergency under Review')
        self.fields['status'].choices = Approval.CHOICES[:2]

```



