<br>

### 변수명 표기법 <hr>

* 파일명은 Snake Case를 사용한다.<br>
* 변수명, 함수명은 Camel Case를 사용한다.<br>
* 클래스는 Pascal Case를 사용한다.<br><br>

### 커밋 메시지 명명 <hr>

> ADD : 사용자 등록 정보 더미 파일 추가

* 커밋 메시지는 대문자로 작성한다.<br>

* 각 상황에 따른 커밋 메시지는 아래와 같다. <br>

|메시지 태그|설명|
|-------|---|
|ADD|파일 및 라이브러리 추가 시 사용한다.|
|UPDATE|코드 변경 시 사용한다.|
|DELETE|파일 및 라이브러리 삭제 시 사용한다.|
|REFACTOR|파일 이름 & 경로 변경 시 사용한다.|

* 각 상황이 동시에 발생할 경우 대표 커밋 메시지 태그의 우선순위는 **ADD & DELETE > UPDATE > REFACTOR**이며,      
description에 상세한 내역을 적어야 한다.

### 브랜치 <hr>
* feature->develop->master 순으로 branch를 나눠서 관리한다.<br>
  (사용자에게 보여지는 건 release로 따로 관리한다.)<br><br>

### Pull request <hr>

> [feature/main] UPDATE : 로그인 UI 창 일부 수정

* 어느 브랜치에서 작업했는지 앞에 붙이고 뒤에는 커밋 메시지와 양식을 동일하게 한다.<br>
* 업로드 한 사람 외에 다른 사람 2인 중 1명이 이를 확인한 후, PR을 승인하는 방식으로 한다.<br>

<br>

  
