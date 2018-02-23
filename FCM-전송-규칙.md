# FCM 전송 규칙 (ver 20180224)

## 층수가 올라갔을시

> 매 1분 마다 실시간 리플 시세를 가져와서 층수가 올라갔으면 해당 층에 있는 모든 유저들에게 푸시 메세지를 전송

**Topic**

```
my_level_{currentFloor}

// 예) my_level_1, my_level_8, my_level_10, my_level_25 
```

**Push Message**

```
{
    "type": "floor-update",
    "lastFloor": "1",
    "updatedFloor": "2"
}
```

## 해당 층에 누군가의 글이 등록 됐을시

> 누군가가 글을 작성하면 해당 층에 있는 모든 유저들에게 푸시 메세지를 전송

**Topic**

```
visiting_level_{currentFloor}

// 예) visiting_level_1, visiting_level_8, visiting_level_10, visiting_level_25 
```

**Push Message**

```
{
    "type": "note-added",
    "currentFloor": "11",
    "buyFloor": "15",
    "note": "쩔었다...."
}
```
