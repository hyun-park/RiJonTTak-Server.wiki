# API 명세서 (ver 20180223)


## User

### 회원 정보 가져오기
> [GET] /api/user/{uuid}  

**Return**
```json
// return [200 ok]
{
    "buyFloor": 30,
    "goalFloor": 40,
    "currentFloor": 11,
    "email": "real@gmail.com",
    "fcmKey": "aj283ha71",
    "oauthKey": "123123",
    "createdAt": "2018-02-22 00:58:41",
    "startedAt": "2018-02-22 00:58:41",
    "updatedAt": "2018-02-22 01:01:53"
}
```

### 회원 가입하기 (최초 이용시) | 로그인 하기 (이후부터)
> [POST] /api/users


**Parameter**

| key      | value           |
|----------|-----------------|
| email    | real2@gmail.com |
| oauthKey | 123123          |
| fcmKey   | 123123          |


**Return**
```json
// 회원 가입하기 return [201 Created] | 로그인 하기 return [200 ok]
{
    "email": "201802130@gmail.com",
    "oauthKey": "12n12191",
    "fcmKey": "12n12191",
    "uuid": "-L6-eWcIq6lo3YYBTpxs",
    "createdAt": "2018-02-23 12:17:08",
    "startedAt": "2018-02-23 12:17:08",
    "updatedAt": "2018-02-23 12:17:08"
}
```

### 회원 정보 업데이트 | 회원 정보 리셋 (다시하기)
> [PUT] /api/user/{uuid}


**회원 정보 업데이트시 Parameter**

| key      | value           |
|----------|-----------------|
| buyFloor | 30              |
| goalFloor | 40             |
| currentFloor | 11          |
| fcmKey | ane8913in         |

안보낼 애들은 key값은 존재하되, value를 빈 값("", empty string)으로 보내면 됨

**회원 정보 리셋시 Parameter**
```
Empty
```

**Return**
```json
// 회원 정보 업데이트 return [200 ok]
{
    "buyFloor": 12,
    "createdAt": "2018-02-23 06:33:40",
    "email": "rockethyun@gmail.com",
    "fcmKey": "only fmcm!!!",
    "oauthKey": "12n8u912",
    "startedAt": "2018-02-23 06:33:40",
    "updatedAt": "2018-02-23 15:55:45",
    "uuid": "-L60MVRgV3gc_Y-_QpST",
    "currentFloor": 10
}
```

## Currency
	
### 실시간 시세 정보

10초 캐싱 설정되어 있음

> [GET] /api/currency

**Return**
```json
//return [200 ok]
{
    "time": "2018-02-22 01:57:42",
    "floor": 11
}
```

## Note
	
### 글 입력
> [POST] /api/notes  

**Parameter**

| key      | value           |
|----------|-----------------|
| msg      | 떡상각이다         |
| userUuid| -L5t4dWM7K79NTk-2gV0 |

**Return**
```json
//return [201 created]
{
    "message": "떡상각이다",
    "userUuid": "-L5t4dWM7K79NTk-2gV0",
    "buyFloor": 30,
    "currentFloor": 11,
    "createdAt": "2018-02-23 06:33:40"
}
```

## Floor
### 모든 층수 정보

5초 캐싱 설정되어 있음

> [GET] /api/floors

**Return**
```json
// return [200 OK]
[
    {
        "floor": 60,
        "lastNotes": [
            {
                "buyFloor": 30,
                "msg": "hi"
            },
            {
                "buyFloor": 30,
                "msg": "plz..."
            },
            {
                "buyFloor": 30,
                "msg": "plz..."
            },
            {
                "buyFloor": 30,
                "msg": "awesome!..."
            },
            {
                "buyFloor": 30,
                "msg": "awesome!..."
            }
        ],
        "population": 0
    },
    {
        "floor": 59,
        "lastNotes": [
            {
                "buyFloor": 25,
                "msg": "가즈아"
            }
        ],
        "population": 0
    },

    ...

    {
        "floor": 1,
        "lastNotes": [
            {
                "buyFloor": 25,
                "msg": "가즈아"
            }
        ],
        "population": 0
    }
]
```


### 특정 층수 정보

5초 캐싱 설정되어 있음

> [GET] /api/floor/{floorLevel} (ex. /api/floor/1 ~ 60)

**Return**
```json
{
    "floor": 60,
    "lastNotes": [
        {
            "buyFloor": 30,
            "msg": "hi"
        },
        {
            "buyFloor": 30,
            "msg": "plz..."
        },
        {
            "buyFloor": 30,
            "msg": "plz..."
        },
        {
            "buyFloor": 30,
            "msg": "awesome!..."
        },
        {
            "buyFloor": 30,
            "msg": "awesome!..."
        }
    ],
    "population": 0
}
```