commmit : [529294c19e7233cf0828d593bf37d627a1199094](https://github.com/pai-seocho/django-tutorial/tree/8b6b1de3508f64ab9021518aff45c42bc78d29ad) 으로 들어가서 확인해보자

요약하자면 아래와 같다.
async.html
 -  ajax 통신을 한다. 
 - chartjs script 을 로드한다. 
 - ajax 통신을 통해 성공적으로 값을 받으면 `ajax always()` 에서 `chartjs javascript 을 작동 시킨다. `

ajax 통신은 django view ajax_test 로 들어간다. view 에서는 아래 2가지 작동을 한다. 
- chartjs_sample.html 을  render 한다. chartjs_sample 에는 canvas tag 을 작동시키는 javascript 코드가 들어가 있다. 
⚠️ render 시 django 에서 y 값을 제공한다. 
```python
content = render(request, template_name='chartjs_app/chartjs_sample.html', context={"sample": [12, 19, 3, 5, 10, 3]}).content

```
### async.html

```html
<!DOCTYPE html>
<!--ajax_app/templates/simple_page.html-->
<html lang="ko">
<head>
    <meta charset="UTF-8"/>
    <title>jQuery Ajax Method</title>
    <script src="https://code.jquery.com/jquery-1.12.4.min.js" id="a"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@3.7.1/dist/chart.min.js"></script>

</head>

<body>
<h1>$.ajax() 메소드</h1>
<button id="requestBtn">$.ajax() 메소드 실행</button>
<div id="reply"></div>
>
<p id="text"></p>
</body>
<!-- 특정 Dom(Button 등)에 대한 콜백 메소드를 등록 할 때는, 해당 Dom이 선언 된 이후에 실행되어야 정상적으로 연결됩니다. -->
<!-- 따라서 대부분의 콜백메소드를 등록하는 스크립트는 Dom이 그려진 이후에 실행하도록 하는 것이 바람직합니다. -->
<script>
    $("#requestBtn").on("click", function () {
        $.ajax({
            url: "{% url 'chartjs_app:ajax_test'%}",
            data: {name: "홍길동"},
            method: "POST",
            dataType: "json",
        })
            .done(function (response) {
                alert("요청 성공");
                $("#reply").html(response["hello"]);
                console.log('hello')
            })
            .fail(function () {
                alert("요청 실패");
            })
            .always(function () {
                alert("요청 완료");
                var chart = document.getElementById('myChart').innerText
                console.log(chart)
            });
    });
    $(document).ready(function (){
        console.log('$(document).ready는 document가 로딩 완료되었을 때 실행되는 콜백입니다.')
    });
</script>
```

## chartjs_sample.html

```python
<div style="height: 150px; width: 150px; border: solid 5px blue;">
    <canvas id="myChart" width="500" height="300" style="border: solid 5px red;"></canvas>
</div>

<script id='b'>
const ctx = document.getElementById('myChart').getContext('2d');
const myChart = new Chart(ctx, {
    type: 'bar',
    data: {
        labels: ['Red', 'Blue', 'Yellow', 'Green', 'Purple', 'Orange'],
        datasets: [{
            label: '# of Votes',
            data: {{sample}},
            backgroundColor: [
                'rgba(255, 99, 132, 0.2)',
                'rgba(54, 162, 235, 0.2)',
                'rgba(255, 206, 86, 0.2)',
                'rgba(75, 192, 192, 0.2)',
                'rgba(153, 102, 255, 0.2)',
                'rgba(255, 159, 64, 0.2)'
            ],
            borderColor: [
                'rgba(255, 99, 132, 1)',
                'rgba(54, 162, 235, 1)',
                'rgba(255, 206, 86, 1)',
                'rgba(75, 192, 192, 1)',
                'rgba(153, 102, 255, 1)',
                'rgba(255, 159, 64, 1)'
            ],
            borderWidth: 1
        }]
    },
    options: {
        responsive: false,
        scales: {
            y: {
                beginAtZero: true
            }
        }
    }
});
</script>
```

## views.py
```python
@csrf_exempt
def ajax_test(request):
    content = render(request, template_name='chartjs_app/chartjs_sample.html',
                     context={"sample": [12, 19, 3, 5, 10, 3]}).content
    content = content.decode('utf-8')
    data = {'hello': content}
    return JsonResponse(data)
```

