## 기초 패턴
1. `<form>` 생성 및 어디에 form 정보를 보내야 할지 결정 한다. 
2. `<input>` 을 생성한다. 
3. form tag 안 `crsf` `template tag` 을 추가한다. 
4. select box (option)
5. `<input>` submit button 생성 

## 1. form tag 생성 및 어디에 form 정보를 보내야 할지 결정 한다. 
```html
<form action="{% url 'polls:search_questions' %}" method="post" id="row_search"></html>
```
(※ 간혹 하나의  html page 에서 여러 url 로 form 을 보내는걸 설계할 때는 url 을 비워두기도 한다.   
action 을 기제 하지 않으면 request 가 들어온 곳으로 보냅니다. )
## 2. input tag 을 생성한다. 
```html
<input type='text' value="" name="text_value" >
```
⚠️ input tag 안에 name 을 적지 않으면 `django` `request` 에서 확인할 수 없다. 
```python
def view_sample(request):
request['POST']['text_value']
```
(※ input type은 굉장히 많다. 해당 사이트에서 [input tag](https://developer.mozilla.org/ko/docs/Web/HTML/Element/Input) 종류를 한번씩 확인하자)

##  3. form tag 안 `crsf` `template tag` 을 추가한다. 
(`template tag` 는 `django` 만 사용 가능하다. )

```html
<form>
    {% csrf_token %}
</form>
```

## 4. select box (option) 
select box 정보를 `form` 에 넣어서 송신할려면 `form attribute` 을 `form tag` 의 `id` 와 동을하게 맞춰야 한다. 

### usage 1
```html
<form action="{% url 'polls:search_questions' %}" method="post" id="row_search">
    <select name="field" form="row_search">
        {% for field in valid_fields %}
        <option>{{field}}</option>
        {% endfor %}
    </select>
</form>

```



### usage 2
```html
<form action="{% url 'polls:search_questions' %}" method="post" id="column_search">
  ... 
</form>
<select name="select_query" form="column_search">
  ... 
</select>
```
usage 1, usage 2 에서 보이는것과 같이 `<select>` 은 `<form>` 안에 있든 밖에 있든 상관 없다 


## 5. submit 을 생성한다. 
```html
<input type="submit" value="search">
```



---------------
---------------
# 전체 코드 샘플
```html
<form action="{% url 'polls:search_questions' %}" method="post" id="row_search">
    {% csrf_token %}
    검색 column 명 :

    <select name="field" form="row_search">
        {% for field in valid_fields %}
        <option>{{field}}</option>
        {% endfor %}
    </select>

    <input type="text" value="값을 입력하세요" name="text_value">
    <input type="submit" value="search">
</form>

```