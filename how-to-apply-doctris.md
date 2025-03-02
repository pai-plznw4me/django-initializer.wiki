# Doctris 적용하기 
※ helper function 이 프로젝트 폴더에 저장되어 있어야함

```python
from helper import add_content

ctnt = render(request, template_name='project/detail.html', context={'form': form}).content
# doctris 을 적용합니다.
ret_html = add_content(request, 'doctris', ctnt)
```

