# Chartjs 내 chart 에서 event 발생시 tooltip 제어

## Chartjs click event 등록 하는 법 
> 아래 기능 설명 : `point` 을 click 하면 `graphClickEvent` function 이 작동한다. 


### 1. 
```javascript
const myChart = new Chart($(elementId), {
    type: 'line',
    data: data,
    options: {
        onClick : graphClickEvent
    }
});
```


### 2.
```javascript
function graphClickEvent(event){

    // 마우스가 point 근처에 있을 때, point 객체를 반환합니다. 
    var activePoints = myChart.getElementsAtEventForMode(event, 'nearest', { intersect: true }, true);

    // 데이터가 중복되어 있을때 첫번째 데이터를 가져옵니다. 
    var firstPoint = activePoints[0];

};
```

## Example) 

클릭시 console 에 객체 정보 띄우기