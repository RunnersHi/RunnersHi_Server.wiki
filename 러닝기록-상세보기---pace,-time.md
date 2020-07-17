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
    "message": "러너의 러닝 기록(pace,time) 조회 성공",
    "result": {
        "distance": 4563,
        "time": "04:30:15",
        "pace_minute": 59,
        "pace_second": 10,
        "result": 1
    }
}

```
👎 fail
```json
{
    "status": 400,
    "success": false,
    "message": "파라미터가 잘못되었습니다.",
    "description": "invalid parameter"
}
```

