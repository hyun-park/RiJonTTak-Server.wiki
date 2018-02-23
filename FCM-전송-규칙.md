# FCM 전송 규칙 (ver 20180224)

## 층수가 올라갔을시

> 매 1분 마다 실시간 리플 시세를 가져와서 층수가 올라갔으면 해당 층에 있는 모든 유저들에게 푸시 메세지를 전송

**Topic**

```
level{currentFloor}

// 예) level1, level8, level10, level25 
```

**Push Message**

```
{
    "type": "floor-update",
    "lastFloor": 1,
    "updatedFloor": 2
}
```

## 해당 층에 누군가의 글이 등록 됐을시

> 누군가가 글을 작성하면 해당 층에 있는 모든 유저들에게 푸시 메세지를 전송

**Topic**

```
level{currentFloor}

// 예) level1, level8, level10, level25 
```

**Push Message**

```
{
    "type": "note-added",
    "floor": 11
}
```

