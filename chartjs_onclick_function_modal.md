## Chart.js에 options onClick 설정 방법 

### 사전준비

- views.py 함수 및 urls.py 등

  ```python
  def onclick_plot(request):
      return render(request, template_name='chartjs/onclick_plot.html')
  ```

  

- html

  ```html
  {% load static %}
  <!DOCTYPE html>
  <html lang="en">
  <head>
      <meta charset="UTF-8">
      <title>Title</title>
      <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.3.0/css/bootstrap.min.css">
  </head>
  <body>
  <h1> onclick plot Chart </h1>
  <div style=" border: solid 5px;">
      <canvas id="onclick_plot"></canvas>
  </div>
  {# jquery #}
  <script src="https://code.jquery.com/jquery-3.7.0.js" integrity="sha256-JlqSTELeR4TLqP0OG9dxM7yDPqX1ox/HfgiSLBj8+kM="
          crossorigin="anonymous"></script>
  {# chartjs  #}
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script src='{% static 'chartjs/js/onclick_plot.js' %}'></script>
  <script> onclick_plot("#onclick_plot")</script>
  {# bootstrap  #}
  <script src="https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.3.0/js/bootstrap.bundle.min.js"></script>
  </body>
  </html>
  ```

  

- js

  ```javascript
  function onclick_plot(elementId) {
      var ys = ['Red', 'Blue', 'Yellow', 'Green', 'Purple', 'Orange']
      var xs1 = [12, 19, 3, 5, 10, 3]
      var xs2 = [9, 19, 32, 1, -3, 3]
      const data = {
          labels: ys,
          datasets:
              [{
                  "label": 'My First dataset',
                  "backgroundColor": 'rgb(255, 99, 132)',
                  "borderColor": 'rgb(255, 99, 132)',
                  "data": xs1
              },
  
                  {
                      "label": 'My Second dataset',
                      "backgroundColor": 'rgb(255, 255, 132)',
                      "borderColor": 'rgb(255, 255, 132)',
                      "data": xs2
                  }]
      };
  
      const config = {
          type: 'line',
          data: data,
          options: {}
      };
      //create chart
      return new Chart($(elementId), config)
  }
  ```

  

​	

### onclick options 추가

```javascript
function onclick_plot(elementId) {
  ...
    const config = {
        type: 'line',
        data: data,
        options: {
            onClick: onclickFunction
        }
    };
    //create chart
    var myChart = new Chart($(elementId), config)
    return myChart

    function onclickFunction(event, elements) {
        console.log(`myChart.data:`)
        console.log(myChart.data)
        console.log(`elements:`)
        console.log(elements)
    }
}
```

*>>>* 콘솔 로그 확인

![image](https://github.com/pai-seocho/django-tutorial/assets/88126382/6baa2ab2-1d38-4236-84d6-2d0c15cf97db)

myChart : 생성된 차트의 데이터

elements : 마우스 포인터가 클릭한 요소



### 클릭한 요소의 데이터 가져오기

```javascript
function onclick_plot(elementId) {
  ...
    function onclickFunction(event, elements) {
        if (elements.length > 0) {
            var clickedElement = elements[0];
            var datasetIndex = clickedElement.datasetIndex;
            var index = clickedElement.index;
            var data_x = myChart.data.datasets[datasetIndex].data[index];
            console.log(data_x)
        }
    }
}
```

*>>>* 클릭한 point의 data값



### onClick 함수로 modal 창 띄우기

```javascript
function onclick_plot(elementId) {
  ...
    function onclickFunction(event, elements) {
        if (elements.length > 0) {
            $('#myModal').modal('show');

            // 취소버튼
            $('#closeBtn').click(function () {
                $('#myModal').modal('hide');
            });

            // 다운로드 버튼 클릭시 모델 다운로드
            $('#btn1').click(function () {
                // btn1ClickFunction(elements)
                $('#myModal').modal('hide');
            });

            // 등록 버튼 클릭시 모델 등록
            $('#btn2').click(function () {
                // btn2ClickFunction(elements)
                $('#myModal').modal('hide');
            });

            // modal창에서 동작 후 이후 동작에 영향을 끼치지 않도록 초기화
            $('#myModal').on('hidden.bs.modal', function () {
                $('#closeBtn').off('click');
                $('#btn1').off('click');
                $('#btn2').off('click');
            });
        }
    }
}
```

html에 modal 창 추가

```html
...
<body>
...

<!-- modal -->
<div class="modal" tabindex="-1" role="dialog" id="myModal">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div id="choiceAction" class="modal-header">
                <h4 class="modal-title">Choose an action</h4>
                <h5 class="modal-title"></h5>
                <button id="closeBtn" type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body d-flex justify-content-between">
                <button id="btn1" class="btn btn-primary mr-2">BTN1</button>
                <button id="btn2" class="btn btn-primary">BTN2</button>
            </div>
        </div>
    </div>
</div>

...
</body>
...
```

*>>>* javascript 함수를 통해 html 동작을 제어

<img width="533" alt="image" src="https://github.com/pai-seocho/django-tutorial/assets/88126382/95bf8cbe-8464-45c4-8e5c-e6910491efb9">