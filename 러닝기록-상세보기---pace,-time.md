메소드 | 경로 | 설명
------------| ------------ |  ------------
GET |/record/run/:run_idx| 러닝기록 상세보기 - pace, time

* run_idx : 러닝 idx

<img width="246" alt="running detail" src="https://github.com/RunnersHi/RunnersHi_Server/blob/master/runners_server/readmeimg/RecDetailActivity_win.png">
<img width="246" alt="running detail" src="https://github.com/RunnersHi/RunnersHi_Server/blob/master/runners_server/readmeimg/RecDetailActivity_fail.png">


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
    "message": "러너의 해당 기록 조회 성공",
    "result": {
        "distance": 235,
        "time": 30,
        "pace": 127.6596,
        "result": 5
    }
}

```
👎 fail
```json
{
    "status": 200,
    "success": true,
    "message": "조회 성공 BUT 데이터는 없습니다.",
    "result": {}
}
```

