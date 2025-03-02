# Django job scheduler 
 - 일정 주기로 정해진 python 함수를 작동 시키는 작업을 `job` 이라고 한다. 

## 주기
 > 주기는 크게 2가지로 나뉘어 진다.
 1. 일정 주기로 에 실행하는 것 
 2. 일정 시간에 실행 하는 것.


## 일정 주기 생성하기
 ### 1. django application 등록
> AppConfig.ready 함수를 오버라이드 해 스케쥴링 작업을 추가한다. 

- 1.1 app이 시작하면 ready 함수가 작동한다.
- 1.2 ready 함수내 start 함수가 시작된다.
- 1.3 BackgroundScheduler 생성 
- 1.4 job 추가
- 1.5 scheduler 시작



```python
# migrations/apps.py
from django.apps import AppConfig
from apscheduler.schedulers.background import BackgroundScheduler
from datetime import datetime


class MainAppConfig(AppConfig):
    name = 'interval'

    def ready(self):
        print("this is Django-apps.py ready function()")
        self.start()

    def start(self):
        def schedule_api():
            timeZone = datetime.now()
            print(" Every 10 seconds this executed")
            print(" Now : %s" % timeZone.second)
            print("This is SCHEDULER APPS PROCESSING")

        print("jobs.updater.jobs")
        # 1. 스케쥴러를 추가합니다.
        scheduler = BackgroundScheduler()
        # 2. 스케쥴러가 수행할 잡(job) 을 추가합니다.
        scheduler.add_job(schedule_api, 'cron', second=10)
        # scheduler.add_job(schedule_api, 'interval', seconds=10) <-- interval 실행시 아래 코드 수행 
        # 3. 스케쥴러를 실행합니다.
        scheduler.start()

```



## 주의 할점
 - job scheduler 는 한 프로세스에서만 작동 하도록 해야 한다.
 - django 는 기본적으로 여러 프로세스를 띄어서 수행한다. 그렇기 때문에 하나의 프로세스만 띄어서 작동하도록 설정 해야 한다.  
가능하면 job scheduler 서버는 기존 서버와 분리해 구성하도록 하는게 좋다.