메소드 | 경로 | 설명
------------| ------------ |  ------------
GET |/ranking/winner|명예의 전당

<img width="246" alt="ranking" src="https://github.com/RunnersHi/RunnersHi_Server/blob/master/runners_server/readmeimg/runnerRanking.PNG">


# Request Header
```json
{
    "Content-Type" : "application/json",
    "token" : "발급받은 token"
}
```

# Response Body

👍 success
```json
{
    "status": 200,
    "success": true,
    "message": "명예의 전당 조회 성공",
    "result": [
        {
            "nickname": "test6",
            "image": 2,
            "user_idx": 71,
            "win": 4,
            "lose": 0
        },
        {
            "nickname": "test16",
            "image": 2,
            "user_idx": 81,
            "win": 4,
            "lose": 0
        },
        {
            "nickname": "test11",
            "image": 2,
            "user_idx": 76,
            "win": 4,
            "lose": 0
        },
        {
            "nickname": "test2",
            "image": 2,
            "user_idx": 67,
            "win": 1,
            "lose": 3
        },
        {
            "nickname": "test7",
            "image": 2,
            "user_idx": 72,
            "win": 0,
            "lose": 4
        }
    ]
}
```

