# 🏃 유저
기능  | 뷰 | URL | method
------------- | ------------- | ------------- | ------------- 
[로그인](https://github.com/RunnersHi/RunnersHi_Server/wiki/로그인)| 로그인 | /user/login | POST
[회원가입](https://github.com/RunnersHi/RunnersHi_Server/wiki/회원가입)| 회원가입 | /user/register| POST
[중복확인](https://github.com/RunnersHi/RunnersHi_Server/wiki/중복확인)| 중복확인 버튼 | /user/duplicates | POST
[마이페이지](https://github.com/RunnersHi/RunnersHi_Server/wiki/마이페이지)| 마이페이지 | /user/myProfile | GET
[프로필 수정](https://github.com/RunnersHi/RunnersHi_Server/wiki/프로필-수정) | 프로필 수정 | /user/modify | POST
[다른 유저 프로필 조회](https://github.com/RunnersHi/RunnersHi_Server/wiki/다른-유저-프로필-조회) | 다른 유저 프로필 조회 | /user/profile/:id | GET


# 📝 기록
기능  | 뷰 | URL | method
---------------- | ------------- | ------------- | ------------- 
[모든 기록 조회](https://github.com/RunnersHi/RunnersHi_Server/wiki/%EB%AA%A8%EB%93%A0-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C)| 모든 기록 조회 | /record/all | GET
[러닝기록 상세보기 - 좌표, 날짜](https://github.com/RunnersHi/RunnersHi_Server/wiki/러닝기록-상세보기)| 러닝기록 상세보기 | /record/detail/:run_idx | GET
[러닝기록 상세보기 - pace, time ](https://github.com/RunnersHi/RunnersHi_Server/wiki/%EB%9F%AC%EB%8B%9D%EA%B8%B0%EB%A1%9D-%EC%83%81%EC%84%B8%EB%B3%B4%EA%B8%B0---pace,-time) | 러닝기록 상세보기 - 러닝기록 |  /record/run/:run_idx | GET
[러닝기록 상세보기 - 상대방 기록](https://github.com/RunnersHi/RunnersHi_Server/wiki/%EB%9F%AC%EB%8B%9D%EA%B8%B0%EB%A1%9D%EC%83%81%EC%84%B8---%EC%83%81%EB%8C%80%EB%B0%A9-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C)| 상대방 USER 기록 조회 | /record/opponent/:game_idx| GET 
[최근 기록 조회](https://github.com/RunnersHi/RunnersHi_Server/wiki/%EC%B5%9C%EA%B7%BC%EA%B8%B0%EB%A1%9D%EC%A1%B0%ED%9A%8C)| 최근 기록 조회 | /record/recent| GET 
[매칭 상대방 데이터](https://github.com/RunnersHi/RunnersHi_Server/wiki/%EB%A7%A4%EC%B9%AD-%EC%83%81%EB%8C%80%EB%B0%A9-%EB%8D%B0%EC%9D%B4%ED%84%B0)| 매칭 상대방 데이터 | /record/match/opponent| POST 
[배지 조회](https://github.com/RunnersHi/RunnersHi_Server/wiki/%EB%B0%B0%EC%A7%80-%EC%A1%B0%ED%9A%8C)| 배지 조회 | /record/badge | GET
[배지 상세보기](https://github.com/RunnersHi/RunnersHi_Server/wiki/배지-상세-조회)| 배지 상세보기 | /record/badge/detail/:flag | GET
[나의 기록과 러닝](https://github.com/RunnersHi/RunnersHi_Server/wiki/나의-기록과-러닝)| 나의 기록과 러닝 | /record/run/withme| POST 
[러닝기록 결과전송](https://github.com/RunnersHi/RunnersHi_Server/wiki/러닝기록-결과전송)| 러닝기록 결과전송 | /record/run/post| POST 


# 🥇 랭킹
기능  | 뷰 | URL | method
------------- | ------------- | ------------- | ------------- 
[이달의 러너 조회](https://github.com/RunnersHi/RunnersHi_Server/wiki/이달의-러너)| 유저 랭킹 | /ranking/runner| GET
[졌.잘.싸 조회](https://github.com/RunnersHi/RunnersHi_Server/wiki/졌.잘.싸)| 유저 랭킹 | /ranking/loser | GET
[명예의 전당 조회](https://github.com/RunnersHi/RunnersHi_Server/wiki/명예의-전당)| 유저 랭킹 | /ranking/winner | GET
[랭킹에 오른 러너 조회](https://github.com/RunnersHi/RunnersHi_Server/wiki/%EB%9E%AD%ED%82%B9%EC%97%90-%EC%98%A4%EB%A5%B8-%EB%9F%AC%EB%84%88-%EC%A1%B0%ED%9A%8C)| 랭킹 러너 detail 조회 | /ranking/detail/:user_idx | GET


# 🤼 매칭 (소켓 통신)

* [매칭 상대 찾기](https://github.com/RunnersHi/RunnersHi_Server/wiki/매칭-상대-찾기)
* [매칭 중단하기](https://github.com/RunnersHi/RunnersHi_Server/wiki/매칭-중단하기)
* [러닝 대기 화면](https://github.com/RunnersHi/RunnersHi_Server/wiki/러닝-대기-화면)
* [러닝 중 정보 전달](https://github.com/RunnersHi/RunnersHi_Server/wiki/러닝-중-정보-전달)
* [러닝 중단](https://github.com/RunnersHi/RunnersHi_Server/wiki/러닝-중단)
* [러닝 종료 후 결과 비교](https://github.com/RunnersHi/RunnersHi_Server/wiki/러닝-종료-후-결과-비교)


# ❌ [Error Message](https://github.com/RunnersHi/RunnersHi_Server/wiki/Error-Message)



