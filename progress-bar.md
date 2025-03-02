# Progress bar(html, bootstrap)
> 프로그래스 바를 표기함.
width: 25% 부분과 text 부분을 변경해야 함
(변경 코드은 아래 pooling 함수 부분을 참조)
```html
<div class="progress">
    <div id="progress-bar" class="progress-bar" role="progressbar" style="width: 25%;" aria-valuenow="25" aria-valuemin="0"
         aria-valuemax="100">25%
    </div>
</div>


{# jquery #}
<script src="https://code.jquery.com/jquery-3.6.0.min.js"
        integrity="sha256-/xUj+3OJU5yExlq6GSYGSHk7tPXikynS7ogEvDej/m4=" crossorigin="anonymous"></script>
{# bootstrap #}
<script >src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-A3rJD856KowSb7dwlZdYEkO39Gagi7vIsF0jrRAoQmDKKtQBHUuLZ9AsSv4jD4Xa" crossorigin="anonymous"></script>

<script src={% static '/interval.js' %}>


```

# Pooling 함수
- 일정 시간 동안 지속적으로 신호를 보내는 polling 함수
- 서버에서 몇 percent 인지 지속적으로 물어봄
```javascript
// interval.js
setInterval(function () {

    $.ajax({
        url: "http://localhost:8000/check_progress",
        data: {name: "이름", value: "홍길동"},
        method: "POST",
        dataType: "json",
    })
        .done(function (response) {
            // 프로그래스 바 style width 변경
            let prog_bar = $('#progress-bar')
            prog_bar.width(percent+'%')
            // 프로그래스 내 텍스트 변경
            let percent = response['percent']
            prog_bar.text(percent+'%')
        })
        .fail(function () {
        })
        .always(function () {
        });
}, 1000); //10000 milliseconds = 1 seconds

```

#  view 
```python
@csrf_exempt
def check_progress(request):
    global FILE_COUNTER

    FILE_COUNTER = FILE_COUNTER + 1
    FILE_COUNTER = FILE_COUNTER % 100
    data = {'percent': FILE_COUNTER}
    return JsonResponse(data)

```