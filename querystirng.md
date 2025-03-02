# Querystring
> 주소창을 통해 데이터를 전송하는 방법

## 1. Querystring 만드는 방법
`url?key=value&key1=value1`


## 2.Template 에서 querystring 만드는 법 
> url tag 뒤에 querystring 을 붙인다.

### 2.1 예시
```django
<form action="{% url 'lec1:postform' pk=3 %}?year=2022" method="post" id="row_search">
    {% csrf_token %}
    검색 column 명 :
    <input type="text" value="값을 입력하세요" name="text_value">
    <input type="submit" value="보내기">
</form>
```


## 3. django 서버에서 querystring 받는 법 
`request` method 가 `POST`, `GET` 와 상관없이 `querystring` 정보는 `GET` 에 담겨온다.

![스크린샷 2023-02-08 오후 1 46 20](https://user-images.githubusercontent.com/47386996/217436009-4ad06d55-d417-4039-84e0-845e8ef9d77d.png)

