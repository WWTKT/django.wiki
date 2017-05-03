# 5 기존 앱 개선하기 - Bookmark 앱, Blog 앱

Tony@kakao**bank**
Kenny@kakao**bank**
Jerome@kakao**bank**

---

## 5.1 기존 앱 개선 설계하기

### 5.1.1 화면 UI 설계
 - base.html 템플릿을 상속받아 각 애플리케이션 페이지에 적용
### 5.1.2 테이블 설계
 - skip
### 5.1.3 URL 설계
 - skip
### 5.1.4 작업/코딩 순서

---

## 5.2 개발 코딩하기

### 5.2.1 뼈대 만들기
 - skip
### 5.2.2 모델 코딩하기
 - skip
### 5.2.3 URLconf 코딩하기
 - skip
### 5.2.4 뷰 코딩하기
 - skip 
---

### 5.2.5 템플릿 코딩하기
##### 메뉴 링크 변경사항
메뉴 버튼명|URL패턴명|{% url %}반환값
---|---|---|---
Home|'home'|/
Bookmark|'bookmark:index'|/bookmark/
Blog|'blog:index'|/blog/
Archive|'blog:post_archive'|/blog/archive/
Admin|'admin:index'|/admin/

##### 수정대상 페이지
 - base.html 수정
 - home.html 수정

---

##### base.html 상속받도록 수정

```html
{% extends "base.html" %}

{% block title %}페이지별 타이틀{% endblock %}

{% block content %}
<div id="content">
 ...
 기존내용
 ...
</div>
{% endblock %}
```
##### 수정대상 페이지
 - bookmark_list.html 수정
 - bookmark_detail.html 수정
 - post_all.html 수정
 - post_detail.html 수정
 - post_archive_year/month/day 수정

---

## 5.3 지금까지의 작업 확인하기
http://localhost:8000/