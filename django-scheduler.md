# Reference 

[Advanced Python Scheduler (APScheduler)](https://github.com/agronholm/apscheduler) 을 django 에 사용할수 있도록 wrapping 함. 
django ORM 을 사용해 Scheduler job 을 디비에 저장할수 있도록 해준다. APscheduler 는 해당 DB에서 Job 을 꺼내 일정시간 , 일정 주기로 Job을 실행한느것. 

단점 :
이 제한은 현재 APS 스케줄러에 작업이 추가, 수정 또는 작업 저장소에서 제거되었을 때 스케줄러에 알림을 보낼 수 있는 프로세스 간 동기화 및 신호 전달 체계가 없기 때문에 발생합니다(즉, 다른 스케줄러는 작업이 다른 스케줄에 의해 이미 실행되었는지 여부를 알 수 없습니다).또한 스케줄러를 재시작하지 않는 한 데이터베이스에서 작업의 예약된 실행 시간을 직접 변경할 수 없습니다.
 


- [offidical site](https://pypi.org/project/django-apscheduler/)