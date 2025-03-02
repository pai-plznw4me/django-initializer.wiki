# Django concept
## Django 란?

- high-level Python web framework 

## Django 특징

- `ORM` (Object-Relational Mapping)
- `자동화된 관리자 인터페이스`: Django는 개발자가 데이터베이스를 관리하기 위한 강력한 관리자 인터페이스를 자동으로 생성
- `URL 패턴 매핑 및 라우팅`: URL 패턴을 정의하여 뷰와 연결하는 기능을 제공하여 웹 애플리케이션의 URL을 관리하기 용이합니다.
- `템플릿 엔진`: Django는 템플릿 시스템을 제공하여 동적으로 생성된 HTML을 쉽게 작성할 수 있게 합니다.
- `보안 기능`: Django는 여러 가지 보안 기능을 내장하고 있어, 개발자가 일반적인 보안 문제에 대응하기 쉽습니다.
- `다양한 내장 애플리케이션`: Django는 이미 다양한 기능을 제공하는 내장 애플리케이션들을 포함하고 있어, 개발자가 필요한 기능을 쉽게 추가할 수 있습니다.
- `커뮤니티와 문서화`: Django는 활발한 개발자 커뮤니티와 풍부한 문서화를 가지고 있어, 개발자들이 도움을 받고 지식을 나눌 수 있습니다.

## Django project structure 

 - Django 의 큰 구조는 `Project`와 `App`구조로 이루어져 있음
   ![image](https://github.com/pai-seocho/django-tutorial/assets/47386996/68f7cbe9-6a21-4176-84a7-af8d9367d0e9)

- **프로젝트(Project):** Django에서 프로젝트는 전체 웹 애플리케이션의 뼈대를 형성, 보통 하나의 Django 프로젝트 안에는 여러 개의 앱이 포함 됨
  - 설정(Settings)
  -  URL 패턴 매핑
  -  데이터베이스 설정 등 전반적인 애플리케이션의 설정을 담당합니다. 
- **앱(App):** 앱은 Django 프로젝트의 구성 요소 중 하나로, 특정 기능 또는 업무 단위를 담당합니다. 