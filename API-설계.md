|종류|url|method|기능|설명|
|--|-----|--|----|----|
|뷰|/|GET|루트 페이지|게시판 페이지로 이동|
||/error|GET|에러 페이지||
||/login|GET|로그인 페이지||
||/sign-up|회원 가입 페이지||
||/articles|GET|게시판 페이지||
||/articles/{article-id}|GET|게시글 페이지||
||/articles/search|GET|게시판 검색 전용 페이지||
||/articles/search-hashtag|GET|게시판 해시태그 검색 전용 페이지
|api|/api/sign-up|POST|회원가입||
||/api/login|GET|로그인 요청||
||/api/articles|GET||
||/api/articles|GET|게시글 리스트 조회||
||/api/articles/{article-id}|GET|게시글 단일 조회||
||/api/articles|POST|게시글 추가|
||/api/articles/{article-id}|PUT,PATCH|게시글 수정|
||/api/articles/{article-id}|DELETE|게시글 삭제|
||/api/articleComments|GET|댓글 리스트 조회
||/api/articleComments/{article-comment-id}|GET|댓글 단일 조회
||/api/article/{article-id}/articleComments|GET|게시글에 연관된 댓글 리스트 조회
||/api/article/{article-id}/articleComments/{articleComments-id}|GET|게시글에 연관된 댓글 단건 조회
||/api/article/{article-id}/articleComments/{articleComments-id}|PUT,PATCH|게시글에 연관된 댓글 수정
||/api/article/{article-id}/articleComments/{articleComments-id}|DELETE|게시글에 연관된 댓글 삭제