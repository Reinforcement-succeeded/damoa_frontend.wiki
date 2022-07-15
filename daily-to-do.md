[프로젝트 기간 내 한 일 업데이트 목록]
***

### 0713 - 가현

**템플릿 제작**<br>
* 자유게시판<br>
<img width="800" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/dfd9848d-9c2b-4cd5-adc1-1149b182c760/image.png"><br>

* 게시판 내 글 하나 자세히 보기<br>
<img width="800" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/98f95b5b-251b-41bb-a840-d8f8f899157e/image.png"><br>

* 모달 제작<br>
<img width="500" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/c7cef5c8-ef38-450e-a2f9-7ad848dd2740/image.png"><br>

***

### 0714 - 가현
**아침 회의 후 깃허브 이슈 작성 및 해결**<br>
**템플릿 보강**<br>
<br>
* 자유게시판 **사이드바, 메뉴바 합치기**<br>
<img width="800" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/98f95b5b-251b-41bb-a840-d8f8f899157e/image.png"><br>
<br>
* 게시판 내 글 하나 자세히 보기 **사이드바, 메뉴바 합치기**<br>
<img width="800" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/bd51ad88-177d-4623-8e57-8a26f29cca72/image.png"><br>
<br>
* css, js 파일 분리<br>
<img width="400" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/b4cb242b-15c0-4f13-bf67-e350ad53d398/image.png"><br>
<img width="400" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/2edf91cb-114c-41b8-a0f0-f6a09fca3132/image.png"><br>
<br>
<img width="400" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/f492b6ac-07eb-4be0-8a40-bdc74f51586b/image.png"><br>
<img width="400" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/5a903c6d-a234-4db9-9397-58afde62db27/image.png"><br>
<br>
* MySQL 데이터베이스 적용시 에러 해결<br>
<img width="400" alt="image" src="https://velog.velcdn.com/images/soyoyun/post/4bd42539-2446-4661-9501-81097e82b7c1/image.png"><br>
settings.py, cutom+settings.py 생성 후<br>
mysql database 생성 -> migrate 에러발생 (db 테이블 생성 안됨!)<br>
<br>
-> 해결<br>
django 모든 앱 내에 migrations 폴더 없었음 (팀원 한 분이 만들고 공유해주실 때 이 폴더를 .gitignore에 두어서 문제 발생)<br>
article/migrations community/migrations noticeboard/migrations user/migrations 폴더 다시 생성하고<br>
<br>
migrations 폴더 내 __init__.py 파일 추가까지 하니 에러 해결!<br>
처음에는 migrations 폴더 내 각자 테스트한 데이터베이스 내용(0001_initial.py 등)이 섞일까봐 ignore 해두었지만<br>
.gitignore에 둔 migrations 폴더 내 __init__.py 파일 까지는 모든 팀원이 pull 받은 이후에 .gitignore 해야한다는 것을 알게되었음.<br>

