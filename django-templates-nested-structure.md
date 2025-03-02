# django templates nested 설계

django 에서 neseted block 형식의 templates 을 어떻게 다루는지 보여주는 post 

<img width="953" alt="nested_structure" src="https://user-images.githubusercontent.com/47386996/167063249-4e124c42-096c-4909-8db3-95021ad386d6.png">



```
layout 
 |- templates
    |- layout 
       |- base.html
```

### layout/base.html
```django 
# layout/base.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
{% block contents %}
{% endblock %}

</body>
</html>
```


```
nested
 |- templates
    |- nested 
       |- base.html
       |- index.html
       |- search.html
       |- show.html
```

### nested/base.html
```django
{% extends 'layout/base.html' %}

{% block contents %}
    {% block search %}
    {% endblock %}
    {% block show %}
    {% endblock %}
{% endblock %}
```

### nested/index.html
```django
{% extends 'nested/base.html' %}

{% block search %}
    {% include 'nested/search.html' %}
{% endblock %}

{% block show %}
    {% include 'nested/show.html' %}
{% endblock %}
```

