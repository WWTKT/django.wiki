# 2 실전 프로그램 개발 - Bookmark 앱

Tony@kakao**bank**
Kenny@kakao**bank**
Jerome@kakao**bank**

---

## 2.1 애플리케이션 설계하기
### 2.1.1 화면 UI 설계
화면설계는 주로 템플릿 코딩에 반영되고, __*templates/*__ 디렉토리 하위의 *.html 파일에 코딩
- 리스트 - bookmark_list.html
- 상세페이지 - bookmark_detail.html

---

### 2.1.2 테이블 설계
테이블설계 내용은 모델 코딩에 반영되고, **models.py** 파일에 코딩

필드명|타입|제약 조건|설명
-----|-----|-----|-----
id|integer|PK, Auto Increment|Primary key
title|CharField(100)|Blank,Null|북마크제목
url|URLField|Unique|북마크 URL

---

### 2.1.3 로직 설계
- 로직 설계는 처리 흐름을 설계하는 것
- 웹 프로그래밍에서는 URL을 받아서 최종 HTML템플릿 파일을 만드는 과정이 하나의 로직
- 리다이렉션이나 템플릿 파일에서 URL요청이 발생하는 일련의 과정을 모두 고려하여 표현하는 것

URL|View|Template
-----|-----|-----
/bookmark/|BookmarkLV.as_view()|bookmark_list.html
/bookmark/99/|BookmarkDV.as_view()|bookmark_detail.html
*Bookmark앱 URL-뷰-템플릿 간의 처리흐름*

---

### 2.1.4 URL 설계
- URL설계 내용은 URLconf 코딩에 반영
- urls.py파일에 코딩
- URL패턴, 뷰 이름, 템플릿 파일 이름 정의
- 뷰에서 어떤 제네릭 뷰를 사용할 것인지 정의

URL패턴|뷰 이름|템플릿 파일 이름
-----|-----|-----
/bookmark/|BookmarkLV(ListView)|bookmark_list.html
/bookmark/??/*|BookmarkLV(DetailView)|bookmark_detail.html
/admin/|(Django 제공기능)|
**DetailView의 ??자리에는 PK인 id가 전달되어 들어간다

---

### 2.1.5 작업/코딩 순서
작업순서|관련 명령/파일|필요한 작업 내용
-----|-----|-----
뼈대만들기|startproject|mysite 프로젝트 생성
뼈대만들기|settings.py|프로젝트 설정 항목 변경
뼈대만들기|migrate|User/Group 테이블 생성
뼈대만들기|createsuperiser|프로젝트 관리자인 슈퍼유저를 만든다
뼈대만들기|startapp|북마크 앱 생성
뼈대만들기|settings.py|북마크 앱 등록
모델코딩하기|models.py|모델(테이블) 정의
모델코딩하기|admin.py|Admin 사이트에 모델 등록
모델코딩하기|makemigrations|모델을 데이터베이스에 반영
모델코딩하기|migrate|

---

### 2.1.5 작업/코딩 순서
작업순서|관련 명령/파일|필요한 작업 내용
-----|-----|-----
URLconf 코딩하기|urls.py|URL 정의
뷰 코딩하기|views.py|뷰 로직 작성
템플릿 코딩하기|templates 디렉토리|템플릿 파일 작성
그 외 코딩하기|-|(없음)

---

## 2.2 개발 코딩하기 - 뼈대
- 프로젝트에 필요한 디렉토리 및 파일 구성
- 설정 파일 셋팅
- 기본 테이블 생성, 관리자 계정(슈퍼유저) 생성

### 2.2.1 프로젝트 생성

```bash
$cd /home/shkim/pyDjango/
$django-admin.py startproject mysite
```
- 생성되는 프로젝트 구조
```
/mysite (예제에서 ch2로 변경)
  /manage.py
  /mysite
    /__init__.py
    /settings.py
    /urls.py
    /wsgi.py
```

---

### 2.2.2 프로젝트 설정 파일 변경
setting.py 설정
1. 데이터베이스 설정
2. 템플릿 설정
3. 정적파일(static url, staticfiles_dirs)
4. 타임존 지정 (UTC->Asia/Seoul)
5. 미디어 관련사항 설정(파일 업로드 기능 개발시 필요)
6. 애플리케이션 등록(setting.py)
7. 기타 설정 - 언어 등등

---

### 2.2.3 기본 테이블 생성

```bash
$ cd /home/shkim/pyDjango/ch2
$ python manage.py migrate
```

### 2.2.4 슈퍼유저 생성
```bash
$ cd /home/shkim/pyDjango/ch2
$ python manage.py createsuperuser
```

---

### 2.2.5 애플리케이션 생성

```bash
$ cd /home/shkim/pyDjango/ch2
$ python manage.py startapp bookmark
```

- 생성되는 프로젝트 구조
```
/mysite (예제에서 ch2로 변경)
  /manage.py
  /mysite
    /__init__.py
    /settings.py
    /urls.py
    /wsgi.py
  /bookmark
    /__init__.py
    /admin.py
    /apps.py
    /migrations
    /models.py
    /tests.py
    /views.py
```

---

### 2.2.6 애플리케이션 등록
- 프로젝트에 포함되는 애플리케이션들을 모두 설정 파일에 지정되어야 함
- settings.py에 모듈명 또는 설정클래스 등록

```
INSTALLED_APPS = [
    'bookmark.apps.BookmarkConfig',
]
```
---

## 2.3 개발 코딩하기 - 모델
- 모델 작업 : 데이터베이스에 테이블을 생성하는 작업

### 2.3.1 테이블 정의
```python
from django.db import models

class Bookmark(models.Model):
    title = models.CharField(max_length=100, blank=True, null=True)
    url = models.URLField('url', unique=True)

    def __str__(self):
        return self.title
```
> django.db.models.Model 클래스를 상속받아 정의
> CharField / URLField : Django 정의 타입

---

### 2.3.2 Admin 사이트에 테이블 반영
```python
from django.contrib import admin
from bookmark.models import Bookmark

class BookmarkAdmin(admin.ModelAdmin):
    list_display = ('title','url')

admin.site.register(Bookmark, BookmarkAdmin)
```

---

### 2.3.3 데이터베이스 변경 사항 반영
```bash
cd /home/shkim/pyDjango/ch2/
python manage.py makemigrations
python manage.py migrate
```

### 2.3.4 테이블 모습 확인하기
```bash
cd /home/shkim/pyDjango/ch2/
python manage.py runserver 0.0.0.0:8000 &
```
- Admin 사이트 확인하기 - http://localhost:8000/admin
---

## 2.4 개발 코딩하기 - URLconf
```python
from django.conf.urls import url
from django.contrib import admin

# from bookmark.views import *
from bookmark.views import BookmarkLV, BookmarkDV

urlpatterns = [
    url(r'^admin/', admin.site.urls),

    #Class-based views for Bookmark app
    url(r'^bookmark/$', BookmarkLV.as_view(), name='index'),
    url(r'^bookmark/(?P<pk>\d+)/$$', BookmarkDV.as_view(), name='detail'),
]
```
---

## 2.5 개발 코딩하기 - 뷰
```python
from django.shortcuts import render
from django.views.generic import ListView, DetailView
from bookmark.models import Bookmark

# Create your views here.

#--- ListView
#템플릿파일 : 모델명소문자_list.html
class BookmarkLV(ListView):
    model = Bookmark

#--- DetailView
#템플릿파일 : 모델명소문자_detail.html
class BookmarkDV(DetailView):
    model = Bookmark

```
---

## 2.6 개발 코딩하기 - 템플릿

### 2.6.1 bookmark_list.html 템플릿 작성하기
```html
<div id="content">
    <h1>Bookmark List</h1>
    <ul>
        {% for bookmark in object_list %}
        <li><a href="{% url 'detail' bookmark.id %}">
		{{ bookmark }}</a><li>
	{% endfor %}
    </ul>
</div>
```

---

### 2.6.2 bookmark_detail.html 템플릿 작성하기
```html
<div id="content">
    <h1>{{ object.title }}</h1>

    <ul>
        <li>URL: <a href="{{ object.url }}">
        {{ object.url }} </a></li>
    </ul>
</div>
```
---

## 2.7 지금까지의 작업 확인하기
### 2.7.1 Admin에서 데이터 입력하기
#### Admin 기능을 이용하여 Bookmark 테이블에 입력
title|url
---|---
Naver Homepage|http://www.naver.com
Daum Homepage|http://www.daum.com
Google Homepage|http://www.google.com
### 2.7.2 브라우저로 확인하기
#### http://localhost:8000/bookmark