API 명세

-일정(Schedule) API-

1. 일정 생성
URL : POST / schedules
Request Body : title, content, author, password
Response Body : id, title, content, author, createdAt, ModifiedAt
Status code : 200 OK

2. 일정 목록 조회(전체)
URL : GET / schedules
Query Parameter : author
Response Body : 일정 배열 (id, title, content, author, createdAt, ModifiedAt)
Status code : 200 OK

3.일정 선택 조회
URL : GET / schedules/{scheduleID}
Path Variable : scheduleID
Response Body : id, title, content, author, createdAt, ModifiedAt
Status code : 200 OK

4.일정 수정(선택한 일정)
URL : PATCH / schedules/{scheduleID}
Path Variable : scheduleID
Request Body : title, content, author, password
Response Body : id, title, content, author, createdAt, ModifiedAt
Status code : 200 OK

5.일정 삭제
URL : DELETE / schedules/{scheduleID}
Path Variable : scheduleID
Query Parameter : password
Status code : 200 OK

