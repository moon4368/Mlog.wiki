<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      table,
      tr,
      th {
        border: 1px solid black;
      }
    </style>
  </head>
  <body>
    <table>
      <tr>
        <th>구분</th>
        <th>대분류</th>
        <th>소분류</th>
        <th>요구사항</th>
      </tr>
      <tr>
        <th rowspan="9">공통</th>
        <th rowspan="5">회원기능</th>
        <th>회원가입</th>
        <th>회원가입을 할 수 있어야 한다.</th>
      </tr>
      <tr>
        <th>회원로그인</th>
        <th>회원 로그인을 할 수 있어야 한다.</th>
      </tr>
      <tr>
        <th>작성자정보페이지</th>
        <th>작성자 정보를 볼 수 있어야 한다.</th>
      </tr>
      <tr>
        <th>회원의카테고리목록조회</th>
        <th>작성자 정보에서 해당 작성자의 카테고리목록을 볼 수 있어야한다.</th>
      </tr>
      <tr>
        <th>회원의포스트목록조회</th>
        <th>작성자 정보에서 해당 작성자의 포스트목록을 볼 수 있어야한다.</th>
      </tr>
      <tr>
        <th rowspan="3">포스트</th>
        <th>포스트조회</th>
        <th>포스트를 클릭하면 해당 포스트의 내용을 볼 수 있어야한다.</th>
      </tr>
      <tr>
        <th>포스트목록조회</th>
        <th>포스트의 목록을 볼 수 있어야한다.</th>
      </tr>
      <tr>
        <th>포스트검색</th>
        <th>원하는 포스트의 제목을 검색할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>댓글</th>
        <th>댓글조회</th>
        <th>포스트 조회 시 그 포스트에 달린 댓글을 볼 수 있어야한다.</th>
      </tr>
      <tr>
        <th rowspan="19">회원</th>
        <th rowspan="3">회원</th>
        <th>회원정보수정</th>
        <th>회원 정보를 수정 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>회원탈퇴</th>
        <th>회원탈퇴를 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>회원소개편집</th>
        <th>회원의 소개를 편집할 수 있어야한다.</th>
      </tr>
      <tr>
        <th rowspan="7">포스트</th>
        <th>포스트작성</th>
        <th>포스트를 작성 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>포스트 수정</th>
        <th>포스트를 수정 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>포스트삭제</th>
        <th>포스트를 삭제 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>포스트임시저장</th>
        <th>포스트를 임시저장 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>포스트임시저장불러오기</th>
        <th>임시저장한 포스트를 불러올 수 있어야한다.</th>
      </tr>
      <tr>
        <th>좋아요 추가</th>
        <th>포스트당 1회 좋아요를 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>좋아요 뺴기</th>
        <th>좋아요 한 포스트의 좋아요를 취소할 수 있어야한다.</th>
      </tr>
      <tr>
        <th rowspan="6">댓글</th>
        <th>댓글작성</th>
        <th>포스트에 댓글을 작성 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>댓글수정</th>
        <th>자기자신이 단 댓글을 수정을 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>댓글삭제</th>
        <th>자기자신이 단 댓글을 삭제 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>대댓글작성</th>
        <th>댓글에 댓글을 작성할 수 있어야한다</th>
      </tr>
      <tr>
        <th>대댓글수정</th>
        <th>자기자신이 단 댓글을 수정을 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th>대댓글삭제</th>
        <th>자기자신이 단 댓글을 삭제 할 수 있어야한다.</th>
      </tr>
      <tr>
        <th rowspan="3">카테고리</th>
        <th>카테고리조회</th>
        <th>자기자신의 카테고리를 조회할수 있어야한다</th>
      </tr>
      <tr>
        <th>카테고리등록</th>
        <th>자기자신의 카테고리를 작성할 수 있어야한다</th>
      </tr>
      <tr>
        <th>카테고리삭제</th>
        <th>자기자신의 카테고리를 삭제할 수 있어야한다.</th>
      </tr>
    </table>
  </body>
</html>
