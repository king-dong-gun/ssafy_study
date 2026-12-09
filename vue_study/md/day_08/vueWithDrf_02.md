### 1. 게시글과 작성자 연결

> 인증을 적용하기 전에 게시글(Article)마다 작성자(User)를 연결하는 작업이다.
>
- 지금까지는 누가 작성했는지 상관없이 게시글을 만들었다.
- 인증을 붙이려면 게시글마다 **작성자(user)** 정보가 있어야 한다.

#### 연결 방법

1. **Article 모델에 User ForeignKey 필드 추가**
    - 게시글이 어떤 사용자의 글인지 1:N 관계로 연결한다.
2. **Serializer에 `read_only_fields` 지정**
    - `read_only_fields`는 사용자가 수정하면 안 되는 필드를 지정한다.
    - 작성자는 요청 데이터로 받는 값이 아니라 서버가 직접 채우는 값이다.
3. **게시글 생성 시 `serializer.save(user=request.user)`로 저장**
    - 현재 요청을 보낸 사용자를 작성자로 저장한다.

```python
# articles/models.py
class Article(models.Model):
    # 작성자 연결
    user = models.ForeignKey(
        settings.AUTH_USER_MODEL, on_delete=models.CASCADE
    )
    title = models.CharField(max_length=100)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

```python
# articles/serializers.py
class ArticleSerializer(serializers.ModelSerializer):
    class Meta:
        model = Article
        fields = '__all__'
        read_only_fields = ('user',)  # user는 유효성 검사 대상에서 제외, 응답에는 포함
```

```python
# articles/views.py
elif request.method == 'POST':
    serializer = ArticleSerializer(data=request.data)
    if serializer.is_valid(raise_exception=True):
        # serializer.save()                # 작성자 정보 없음
        serializer.save(user=request.user)  # 현재 사용자를 작성자로 저장
        return Response(serializer.data, status=status.HTTP_201_CREATED)
```

> Django에서 게시글과 User를 1:N으로 연결할 때와 같은 흐름이다.
>

차이는 Django는 `form.save(commit=False)` 후 `article.user = request.user`를 넣었다면, DRF는 `serializer.save(user=request.user)` 한 줄로 추가 데이터를 넘긴다는 점이다.

---

### 2. 인증 (Authentication)

> 인증은 요청을 보낸 사용자가 누구인지 식별하는 과정이다.
>
- 클라이언트와 서버 간의 상태 정보를 유지하기 위해 쿠키와 세션을 사용한다.
- 하지만 그것만으로는 클라이언트와 서버가 사용자를 식별하지 못한다.
- 사용자를 식별하기 위해 필요한 과정이 바로 **인증(Authentication)** 이다.
- Django는 사용자 인증과 관련된 가장 중요하고 기본적인 뼈대를 제공한다. (Django Authentication System)

#### 다양한 인증 방식

- 아이디와 비밀번호
- 소셜 로그인(OAuth)
- 생체인증

#### DRF에서의 인증

1. **인증은 항상 view 함수 시작 시, 다른 코드의 진행이 허용되기 전에 실행된다.**
    - 수신 요청을 해당 요청의 사용자와 연결한다.
    - 또는 해당 요청이 서명된 토큰(token)과 같은 자격 증명 자료와 연결한다.
2. **이후 인증이 완료된 자격 증명을 사용하여 권한 및 제한 정책을 확인하고, 요청을 허용할지 결정한다.**
    - 권한(permissions)은 요청에 대한 접근 허용 또는 거부 여부를 결정한다.

> 인증 자체로는 들어오는 요청을 허용하거나 거부할 수 없다. 단순히 요청에 사용된 자격 증명만 식별한다.
>

#### 인증 vs. 권한

| 구분 | 인증 (Authentication) | 권한 (Permission) |
| --- | --- | --- |
| 역할 | 누구인지 식별 | 해도 되는지 결정 |
| 실패 시 | 401 Unauthorized | 403 Forbidden |
| 순서 | 먼저 실행 | 인증 이후 실행 |

> 회사 출입에 비유하면 **인증**은 출입증을 찍어 "이 사람이 누구인지" 확인하는 단계이고, **권한**은 확인된 그 사람이 "서버실에 들어갈 자격이 있는지" 따지는 단계다. 출입증을 찍는 것만으로는 어느 방에 들어갈 수 있는지 정해지지 않는다.
>

---

### 3. 401 Unauthorized vs. 403 Forbidden

> 인증되지 않은 요청이 권한을 거부당할 때 응답하는 두 가지 오류 코드다.
>

#### HTTP 401 Unauthorized

- 요청에 유효한 인증 자격 증명(Authentication Credentials)이 없어 사용자를 식별할 수 없음을 의미한다.
- 누구인지를 증명할 자료가 없는 상태다.

#### HTTP 403 Forbidden (Permission Denied)

- 서버에 요청이 전달되었지만, 권한 때문에 거절되었다는 것을 의미한다.
- 401과 다른 점은 **서버가 클라이언트가 누구인지 알고 있다**는 것이다.

#### 판단 흐름

- 요청은 **인증 → 권한 → view** 순서로 검사한다.
- 토큰이 없으면 거부하지 않고 익명 사용자로 통과시키고, 거부는 권한 단계에서 일어난다.

| 요청 | 인증 단계 (누구인가) | 권한 단계 (해도 되는가) | 결과 |
| --- | --- | --- | --- |
| Authorization 헤더 없음 | 거부하지 않고 익명 사용자로 통과 | `IsAuthenticated` → 로그인 안 함, 거부 | **401** Unauthorized |
| 잘못된 토큰 | 토큰 검증 실패, 그 자리에서 거부 | 권한 단계까지 가지 않음 | **401** Invalid token |
| 올바른 토큰 (일반 사용자) | `request.user` = 토큰 주인 | `IsAdminUser` → 관리자가 아님, 거부 | **403** Forbidden |
| 올바른 토큰 (일반 사용자) | `request.user` = 토큰 주인 | `IsAuthenticated` → 로그인 함, 통과 | **view 실행** 200 / 201 |

> • **401** = 출입증이 없거나 위조 → "누구신지 확인이 안 됩니다" → 출입증(토큰)부터 다시
• **403** = 출입증은 확인, 서버실 권한 없음 → "누구신지는 알지만 들어갈 수 없습니다"
>

#### 인증 방식에 따른 차이

- 이 수업은 Token 인증이므로 로그인하지 않은 요청은 **401**이다.
- Session 인증만 쓰는 프로젝트는 로그인하지 않은 요청도 **403**으로 응답한다.

---

### 4. 인증 정책 설정

> DRF에서 어떤 방식으로 사용자를 인증할지 정하는 설정이다.
>
- 설정 방법은 **전역 설정**과 **View 함수 별 설정** 두 가지다.

#### 전역 설정

- 프로젝트 전체에 적용되는 기본 인증 방식을 정의한다.
- `DEFAULT_AUTHENTICATION_CLASSES`를 사용한다.
- 기본 값은 `SessionAuthentication`과 `BasicAuthentication`이다.

```python
# settings.py (DRF 공식 문서 예시)
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.BasicAuthentication',
        'rest_framework.authentication.TokenAuthentication',
    ],
}
```

#### View 함수 별 설정

- `authentication_classes` 데코레이터를 사용한다.
- 개별 view에 지정하여 전역 설정을 재정의한다.
- 데코레이터는 기존 함수를 감싸 특별한 기능을 추가하는 함수다.

```python
from rest_framework.decorators import authentication_classes
from rest_framework.authentication import TokenAuthentication, BasicAuthentication

@api_view(['GET', 'POST'])
@authentication_classes([TokenAuthentication, BasicAuthentication])  # 이 view만 재정의
def article_list(request):
    pass
```

#### DRF가 제공하는 인증 체계

| 인증 클래스 | 방식 |
| --- | --- |
| BasicAuthentication | 요청마다 사용자 이름과 비밀번호를 Base64로 인코딩하여 Authorization 헤더에 담아 보낸다. |
| **TokenAuthentication** | 로그인 시 발급받은 고유한 토큰을 Authorization 헤더에 담아 요청함으로써 사용자를 인증한다. |
| SessionAuthentication | Django의 기본 세션 시스템을 활용하여, 브라우저가 보내는 `sessionid` 쿠키로 사용자를 인증한다. |
| RemoteUserAuthentication | 웹 서버 등 외부 시스템이 이미 처리한 인증 결과를 신뢰하고, 전달받은 사용자 이름으로 인증한다. |

#### Session vs. Token

| 구분 | Session (기본 값) | Token (이 수업) |
| --- | --- | --- |
| 전달 방법 | 브라우저 쿠키(`sessionid`) | 헤더에 직접 담아 보냄 |
| CSRF | POST 등에는 CSRF 토큰도 함께 보내야 함 | 쿠키·CSRF 처리 불필요 |
| 적합한 환경 | Django 템플릿처럼 같은 출처 | Vue(5173)와 Django(8000)처럼 출처가 서로 다른 프로젝트 |

> Django에서 배운 로그인은 Session 방식이었다. 템플릿을 Django가 직접 그려 주니 쿠키와 CSRF 토큰을 자연스럽게 주고받을 수 있었다. 이제는 화면(Vue)과 서버(Django)가 분리되어 있으므로 헤더에 토큰을 실어 보내는 방식으로 바꾼다.
>

---

### 5. TokenAuthentication

> 토큰(token) 기반의 HTTP 인증 체계다.
>
- token은 인증 후 발급되는, 사용자의 신원이나 권한을 증명하는 문자열이다.
- 로그인 시 발급받은 고유한 토큰을 Authorization 헤더에 담아 요청함으로써 사용자를 인증한다.
- 기본 데스크톱 및 모바일 클라이언트와 같은 클라이언트-서버 설정에 적합하다.
- 서버가 인증된 사용자에게 토큰을 발급하고, 사용자는 매 요청마다 발급받은 토큰을 요청과 함께 보내 인증 과정을 거친다.

> 놀이공원 자유이용권 손목밴드와 같다. 입구에서 한 번 신분을 확인받고 손목밴드(토큰)를 받으면, 이후 놀이기구마다 신분증을 다시 꺼낼 필요 없이 손목밴드만 보여 주면 된다.
>

#### 적용 과정

1. **인증 클래스 설정**
2. **INSTALLED_APPS 추가**
3. **Migrate 진행**

```python
# my_api/settings.py
REST_FRAMEWORK = {
    # 전역 인증 정책을 Token 방식으로 설정
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
    ],
}

INSTALLED_APPS = [
    'articles',
    'accounts',
    'rest_framework',
    'rest_framework.authtoken',  # 토큰 저장용 앱
    ...,
]
```

```bash
# 토큰 테이블 생성
python manage.py migrate
```

- migrate하면 발급한 토큰을 저장하는 `authtoken_token` 테이블이 생성된다.

#### 토큰 인증 방식 과정

![](https://velog.velcdn.com/images/king-dong-gun/post/16f404d9-04d8-4115-8d40-3c048cb20e74/image.png)


1. **사용자 로그인** (클라이언트 → Django)
2. **사용자 확인** (Django ↔ DB)
3. **Token 발급**
4. **응답 (+ Token)** (Django → 클라이언트)
5. **데이터 요청 (+ Token)** (클라이언트 → Django)
6. **Token 검증**
7. **응답 (+ 요청 데이터)** (Django → 클라이언트)

로그인 → 사용자 확인 → 토큰 발급 → 토큰과 함께 요청 → 토큰 검증 → 데이터 응답

---

### 6. Dj-Rest-Auth 라이브러리

> 회원가입, 로그인/로그아웃, 비밀번호 재설정, 소셜 로그인 등 다양한 인증 관련 기능을 API 엔드포인트로 제공하는 라이브러리다.
>
- dj-rest-auth는 `django.contrib.auth`를 대체하는 것이 아니라, 그 위에 만들어져 기능을 확장한다.
- 인증 기능을 RESTful API로 제공한다.

> Django의 인증 시스템이 건물 뼈대라면, dj-rest-auth는 그 뼈대 위에 API용 출입구를 달아 주는 리모델링이다. 내부 구조(User, 비밀번호 검증)는 그대로 두고, 바깥에서 JSON으로 드나들 수 있는 문만 새로 만든다.
>

#### 설치 및 적용

1. **설치**
2. **INSTALLED_APPS 추가**
3. **URL 등록**

```bash
pip install dj-rest-auth
```

```python
# my_api/settings.py
INSTALLED_APPS = [
    'articles',
    'accounts',
    'rest_framework',
    'rest_framework.authtoken',
    'dj_rest_auth',
    ...
]
```

```python
# my_api/urls.py
urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/v1/', include('articles.urls')),
    path('accounts/', include('dj_rest_auth.urls')),
]
```

#### Registration(등록) 기능 추가 설정

- 앞서 설치한 dj-rest-auth는 **API 인터페이스를 제공**하는 역할을 담당한다.
- 회원가입의 **실제 로직 실행**을 담당할 라이브러리(allauth)를 추가로 설치한다.
1. **패키지 추가 설치**

```bash
pip install 'dj-rest-auth[with-social]'
```

2. **INSTALLED_APPS 추가 + `SITE_ID` 설정**

```python
# my_api/settings.py
INSTALLED_APPS = [
    ...,
    'django.contrib.sites',
    'allauth',
    'allauth.account',
    'allauth.socialaccount',
    'dj_rest_auth.registration',
    ...
]

SITE_ID = 1
```

- `SITE_ID`는 사이트의 주소 정보를 찾는 데 사용하며, DB의 Site 테이블에서 설정한 ID 값에 매치되는 주소를 사용한다.
- INSTALLED_APPS의 `django.contrib.sites`가 `django_site` 테이블을 자동으로 생성한다.
3. **미들웨어 추가**

```python
# my_api/settings.py
MIDDLEWARE = [
    ...,
    'allauth.account.middleware.AccountMiddleware',
]
```

4. **URL 등록 후 Migrate 진행**

```python
# my_api/urls.py
urlpatterns = [
    ...,
    path('accounts/signup/', include('dj_rest_auth.registration.urls')),
]
```

```bash
python manage.py migrate
```

- migrate하면 회원가입에 필요한 `account`, `sites`, `socialaccount` 관련 테이블이 생성된다.

#### dj-rest-auth vs. allauth

| 구분 | dj-rest-auth | allauth |
| --- | --- | --- |
| 역할 | API 인터페이스 제공 | 실제 회원가입 로직 실행 |
| 비유 | 식당의 주문 키오스크 | 주방 |

> 손님(Vue)은 키오스크(dj-rest-auth)에 주문을 넣을 뿐이고, 실제 요리(회원 생성, 이메일 처리)는 주방(allauth)이 한다. 키오스크만 있고 주방이 없으면 주문은 받아도 음식이 나오지 않는다.
>

---

### 7. Token 발급 및 활용

> 회원가입과 로그인으로 토큰을 발급받고, 그 토큰을 요청 헤더에 담아 인증받는 과정이다.
>

#### Token 발급

1. **라이브러리 설치로 추가된 URL 목록 확인**
    - `http://127.0.0.1:8000/accounts/` 접속 시 404 페이지에서 추가된 URL 목록을 확인할 수 있다.

![](https://velog.velcdn.com/images/king-dong-gun/post/907212d0-ff8b-4e53-abd4-929548f6c720/image.png)


| URL | name |
| --- | --- |
| `accounts/password/reset/` | rest_password_reset |
| `accounts/password/reset/confirm/` | rest_password_reset_confirm |
| `accounts/login/` | rest_login |
| `accounts/logout/` | rest_logout |
| `accounts/user/` | rest_user_details |
| `accounts/password/change/` | rest_password_change |
| `accounts/signup/` | - |

2. **회원 가입 진행** (DRF 페이지 하단 회원 가입 form 사용)
    - `http://127.0.0.1:8000/accounts/signup/`
    - username, email, password1, password2를 POST로 보낸다.

![](https://velog.velcdn.com/images/king-dong-gun/post/8337f2a2-a552-4cd0-ba7f-9eadd6e3ae17/image.png)


3. **로그인 진행** (DRF 페이지 하단 로그인 form 사용)
    - `http://127.0.0.1:8000/accounts/login/`

![](https://velog.velcdn.com/images/king-dong-gun/post/2f5f2fc5-e2ac-48d8-8092-830f67e344e6/image.png)


4. **로그인 성공 후 DRF로부터 발급받은 Token 확인**
    - 응답 JSON의 `key` 값이 토큰이다.
    - **이제 이 Token을 Vue에서 별도로 저장하여 매 요청마다 함께 보내야 한다.**

![](https://velog.velcdn.com/images/king-dong-gun/post/3f8ad490-4ba4-4956-a87d-99f81089177c/image.png)


#### 발급된 Token의 특징

- DRF 기본 Token은 만료 기간이 없어 로그아웃 전까지 계속 유효하다.
- 로그아웃(`accounts/logout/`)하면 DB에서 Token이 삭제되므로, 같은 토큰으로 요청하면 401(Invalid token)이 된다.
- 토큰은 비밀번호와 같으므로 실제 서비스는 HTTPS로만 전송한다.

#### Token 활용

- 게시글 작성 과정을 통해 Token 사용 방법을 익힌다.
1. **Postman으로 게시글 작성 요청**
    - `POST http://127.0.0.1:8000/api/v1/articles/`
    - Body → form-data에 title, content 입력

![](https://velog.velcdn.com/images/king-dong-gun/post/8581cfe2-cb70-4be7-9d95-23e09dad04e6/image.png)


- Headers 없이 먼저 보내면 **500 에러**가 난다.
    - 익명 사용자는 작성자(user)로 저장할 수 없기 때문이다. (`Cannot assign "AnonymousUser": "Article.user" ...`)
    - 이런 요청을 로그인한 사용자만 작성하도록 막는 것이 권한 설정이다. (8번 섹션)

![](https://velog.velcdn.com/images/king-dong-gun/post/d64edc1a-b697-4507-a09f-f524980f29c1/image.png)


2. **Headers에 발급받은 Token 작성 후 요청 성공 확인**
    - Key: `Authorization`
    - Value: `Token 토큰값`

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/c83c30fb-e449-4dba-a892-d7e43f2c0d72/image.png)


#### 클라이언트가 Token으로 인증받는 방법

- Token을 `Authorization` HTTP Header에 포함한다.
- 키 앞에는 문자열 `Token`이 와야 하며, **공백**으로 두 문자열을 구분해야 한다.
- 아래 DRF 공식 문서를 참고하여 작성한다.

![](https://velog.velcdn.com/images/king-dong-gun/post/96265d78-1451-4ab0-a89f-af03cd42e96f/image.png)


- 공백이 없으면 토큰으로 인식하지 못해 토큰 없는 요청(익명 사용자)으로 처리된다.
- 권한 설정 후에는 401 `"Authentication credentials were not provided."`가 뜬다. 토큰을 넣었는데 이 메시지가 보이면 공백부터 확인한다.

#### Token 데이터 확인

- Django DB → `authtoken_token` 테이블에서 key, created, user_id를 확인할 수 있다.
- **발급받은 Token을 인증이 필요한 요청마다 함께 보내야 한다.**

![](https://velog.velcdn.com/images/king-dong-gun/post/9b822467-f566-43fd-8afd-2bb1868c936f/image.png)


회원가입 → 로그인 → 토큰 발급(`key`) → 헤더에 `Token 키` 작성 → 인증된 요청

---

### 8. 권한 정책 설정

> 인증된 사용자가 특정 요청을 보낼 자격이 있는지 결정하는 설정이다.
>
- 인증 정책과 마찬가지로 **전역 설정**과 **View 함수 별 설정** 두 가지가 있다.

#### 전역 설정

- 프로젝트 전체에 적용되는 기본 권한 방식을 정의한다.
- `DEFAULT_PERMISSION_CLASSES`를 사용한다.
- 기본 값은 `rest_framework.permissions.AllowAny`이다.

```python
# settings.py (DRF 공식 문서 예시)
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
}
```

#### View 함수 별 설정

- `permission_classes` 데코레이터를 사용한다.
- 개별 view에 지정하여 재정의한다.

```python
from rest_framework.decorators import permission_classes
from rest_framework.permissions import IsAuthenticated

@api_view(['GET', 'POST'])
@permission_classes([IsAuthenticated])  # 이 view는 로그인한 사용자만
def article_list(request):
    pass
```

#### 인증 정책 vs. 권한 정책 설정 위치

| 위치 | 인증 정책 | 권한 정책 |
| --- | --- | --- |
| 전역 (settings.py) | `DEFAULT_AUTHENTICATION_CLASSES` | `DEFAULT_PERMISSION_CLASSES` |
| View 함수 별 | `@authentication_classes` | `@permission_classes` |
| 기본 값 | Session + Basic | AllowAny |

> Django에서 `@login_required`를 view에 붙여 로그인한 사용자만 들여보냈던 것과 같은 역할이다. DRF에서는 그 자리를 `@permission_classes([IsAuthenticated])`가 맡는다.
>

#### DRF가 제공하는 권한 정책

| 권한 클래스 | 허용 대상 | 작동 방식 | 사용 예 |
| --- | --- | --- | --- |
| `IsAuthenticated` | 인증된(로그인한) 사용자만 | `request.user`가 존재하고 인증된 상태인지 확인 | 회원 전용 페이지, 결제, 프로필 수정 |
| `IsAdminUser` | 스태프 권한(`is_staff=True`)을 가진 관리자만 | `request.user.is_staff`가 True인지 확인 | 회원 목록 조회, 데이터 통계 등 관리자 전용 API |
| `IsAuthenticatedOrReadOnly` | 인증된 사용자는 읽기/쓰기, 비인증 사용자는 읽기만 | GET, HEAD, OPTIONS는 무조건 허용, POST, PUT 등은 인증 여부 확인 | 누구나 볼 수 있지만 작성·수정은 회원만 가능한 게시글 |
| `AllowAny` | 모든 사용자 | 권한 검사 로직을 전혀 수행하지 않음 | 회원가입, 로그인, 공개 게시글 조회 |

#### IsAuthenticated

- **인증된 사용자만 접근을 허용**하는 권한 클래스다.
- 인증되지 않은 사용자의 모든 요청을 거부한다.
- 보호해야 할 중요한 데이터나 리소스에 적합하다.

#### IsAdminUser

- **관리자(`is_staff=True`) 권한을 가진 사용자만 접근을 허용**하는 권한 클래스다.
- 일반 사용자와 비인증 사용자의 모든 요청을 거부한다.

#### IsAuthenticatedOrReadOnly

- **비인증 사용자는 읽기만 허용**하고, **인증된 사용자는 모든 요청(읽기/쓰기)을 허용**하는 권한 클래스다.
- 요청 메서드가 GET, HEAD, OPTIONS 같은 안전한 메서드면 무조건 허용한다.

> 도서관 열람실과 같다. 누구나 들어와서 책을 읽을 수는 있지만(읽기), 책을 대출하거나 반납하려면(쓰기) 회원증이 있어야 한다.
>

#### AllowAny

- **모든 요청을 무조건 허용**하는 권한 클래스다.
- 인증 여부와 상관없이 모두에게 접근을 허용한다.
- 보안이 필요한 리소스에는 부적합하다.

---

### 9. IsAuthenticated 설정

> 전역은 AllowAny로 열어 두고, 필요한 view에만 IsAuthenticated를 걸어 보호하는 실습이다.
>

#### 전역 권한 설정

- `DEFAULT_PERMISSION_CLASSES`를 설정한다.
- 기본적으로 모든 View 함수에 대한 접근을 허용(`AllowAny`)한다.

```python
# my_api/settings.py
REST_FRAMEWORK = {
    # Authentication
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
    ],
    # permission
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.AllowAny',
    ],
}
```

#### 권한 활용하기

1. **관리자만 전체 게시글 조회가 가능할 때, 인증된 일반 사용자가 조회하면 어떻게 되는지 확인**
    - 테스트를 위해 임시로 `IsAdminUser`를 적용한다.

```python
# articles/views.py
from rest_framework.decorators import permission_classes
from rest_framework.permissions import IsAuthenticated, IsAdminUser

@api_view(['GET', 'POST'])
@permission_classes([IsAdminUser])  # 임시로 관리자 전용
def article_list(request):
    pass
```

2. **Postman으로 전체 게시글 조회 요청**
    - `GET http://127.0.0.1:8000/api/v1/articles/`
    - 토큰을 넣은 일반 사용자 → **403 Forbidden** (`"You do not have permission to perform this action."`)
    - Headers의 Authorization 체크 해제 → **401 Unauthorized** (`"Authentication credentials were not provided."`)

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/70929d8b-e774-4371-a575-f300183e5161/image.png)


![](https://velog.velcdn.com/images/king-dong-gun/post/1b267657-5def-4bc5-9a0e-81b61a2e07f1/image.png)


| 요청 상태 | 결과 | 이유 |
| --- | --- | --- |
| 토큰 있음 (일반 사용자) | 403 | 누구인지는 알지만 관리자가 아님 |
| 토큰 없음 | 401 | 누구인지 식별할 수 없음 |

3. **`IsAdminUser` 삭제 후 `IsAuthenticated` 권한으로 복구**

```python
# articles/views.py
@api_view(['GET', 'POST'])
@permission_classes([IsAuthenticated])  # 로그인한 사용자만
def article_list(request):
    pass
```

4. **Vue 서버를 켜서 메인 페이지 확인** (`http://localhost:5173`)
    - 정상 작동하던 게시글 전체 조회가 작동하지 않는다.
    - 콘솔에서 401 status code를 확인할 수 있다.
    - 게시글 조회 요청 시 인증에 필요한 수단(token)을 보내지 않고 있으므로 조회가 불가능해진 것이다.

#### 출력

![업로드중..](blob:https://velog.io/f2a3745c-8766-4b7a-9d81-0f0f1a885624)


전역 AllowAny 설정 → view에 IsAuthenticated 적용 → 토큰 없는 요청은 401 → Vue에서 토큰을 헤더에 담아 요청