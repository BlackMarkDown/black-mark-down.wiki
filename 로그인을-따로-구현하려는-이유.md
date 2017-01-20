### facebook으로 회원가입하기
1. facebook으로 로그인을 먼저 함
2. username을 만들라고 함.
3. uuid로 random password를 만들고 dynamodb에 저장
4. username + random password 으로 UserPool 회원가입
5. 실패하면 2번부터 다시 시작

### facebook으로 로그인하기
1. facebook으로 로그인 함
2. fb 토큰으로 dynamodb에 'facebook to userpool' 테이블에 접근
3. 거기에 저장된 username과 password를 가져옴
4. 그걸로 facebook에 로그인함
5. 실패하면 [facebook으로 회원가입하기](#facebook으로 회원가입하기)의 2번째로 돌아감
