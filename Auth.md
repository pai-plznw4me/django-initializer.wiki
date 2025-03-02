Django Auth 

## 다루는 주제 
- user accounts
- groups
- permissions
- cookie-based user sessions. 

##  Terms 
Authentication : 로그인  
Authorization : 권한  
Auth = Authentication + Authorization  
(권한 부여는 사용자의 신원이 성공적으로 인증 된 후에 발생합니다.  그럼 인증과 권한 부여, 이 둘에 대해 좀 더 자세히 살펴보겠습니다.)

[Auth에 대해 잘 설명된 블로그](https://baek.dev/post/24/)


## Django Auth 시스템에서 제공하는 기능들 
Users
- `Permissions`: Binary (yes/no) flags designating whether a user may perform a certain task.
- `Groups` : A generic way of applying labels and permissions to more than one user.
- A configurable password hashing system
- Forms and view tools for logging in users, or restricting content
- A pluggable backend system

- Password strength checking
- Throttling of login attempts (로그인 시도가 많아지면 로그인을 못하게 하는 기능)
- Authentication against third-parties (OAuth, for example)
- Object-level permissions


## Auth 기본 개념 
 - Django Auth 도 App 이다. 
   - App 고유의 urlconf, view, model 을 가지고 있다. auth app 도  가지고 있다. 
 - Django auth 의 핵심 적인 기능은 [User](https://docs.djangoproject.com/en/4.0/topics/auth/default/) `Model` 이다.
 

- 유저를 만드는 방법(회원가입)
- 비밀번호 변경 방법

## Reference 

[mozila django tutorial 08](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Authentication)