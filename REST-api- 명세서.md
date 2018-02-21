# API 명세서 (ver 20180221)


## User

### 회원 정보 가져오기
> [GET] /api/user/{uuid}  
```json
// return [200 ok]
{
  “email”: “”,
  “uuid”: “”,
  “buy_floor”: 1,
  “goal_floor”: 1,
  “current_floor”: 1,
  “started_at”: ”2018-02-18 19:44:30”,
  “created_at”: ”2018-02-18 19:44:30”,
  “updated_at”: ”2018-02-18 19:44:30”
}
```

### 회원 가입하기 (최초 이용시) | 로그인 하기 (이후부터)
> [POST] /api/users
```json
// parameter
{
  “email”:””,
  “oauth_key”: “”
}

// 회원 가입하기 return 
only result code [201 Created]

// 로그인 하기 return
{
  "email":"",
  "uuid":""
}
```

### 회원 정보 업데이트
> [PUT] /api/user/{uuid}
```json
// parameter
{
  “buy_floor”: “”,
  “goal_floor”: “”,
  “current_floor”: “”
}

//return
only result code [204 No Content]
```

## Currency
	
### 실시간 시세 정보
> [GET] /api/currency
```json
//return [200 ok]
{
  “time”: ”2018-02-18 19:44:30”,
  “floor”: ”13”
}
```

## Note
	
### 글 입력 [URL 미정]
> [POST] /api/notes  
or  
[POST] /api/floors/{floor_level}/notes
```json
// parameter
{
  “uuid”: “”,
  “note”: “”
}

// return
only result code
```

## Floor
### 모든 층수 정보 (ver 20180221 return형태 수정)
> [GET] /api/floors
```json
// return 수정 버전
{
  "level60": {
    "population": 123,
    "last_notes": [{
		    “buy_floor”:1,
		    “note”:””
                  },{
		    “buy_floor”:1,
		    “note”:””
                  },{
		    “buy_floor”:1,
	  	    “note”:””
                  },{
	  	    “buy_floor”:1,
	  	    “note”:””
                  },{
	  	    “buy_floor”:1,
	  	    “note”:””
                  }]
  },
  ...
   
  "level01": {
    "population": 123,
    "last_notes": [{
		    “buy_floor”:1,
		    “note”:””
                  },{
		    “buy_floor”:1,
		    “note”:””
                  },{
		    “buy_floor”:1,
	  	    “note”:””
                  },{
	  	    “buy_floor”:1,
	  	    “note”:””
                  },{
	  	    “buy_floor”:1,
	  	    “note”:””
                  }]
}



// return 수정 이전 버전
[{
  “floor”: 60,
  “population”: 123,
  “last_notes”: [{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                }]
  },{
  “floor”: 59,
  “population”: 121,
  “last_notes”: [{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                }]
  },

  ...

  }, {
  “floor”: 1,
  “population”: 12381,
  “last_notes”: [{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                }]
  }]
```


### 특정 층수 정보
> [GET] /api/floor/{floor_level}
```json
// return 수정 버전
{
  “population”: 12381,
  “last_notes”: [{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                }]
}

// return 수정 이전 버전
{
  "floor": 60,
  “population”: 12381,
  “last_notes”: [{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                },{
		  “buy_floor”:1,
		  “note”:””
                }]
}
```