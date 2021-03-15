## Tracking API

Tracking 활성화 여부를 결정하는 화면을 불러온다.

### Request

```http
GET /tracking
```
<br>

## Tracking On API

로그인된 User의 Tracking을 활성화하고, 상태를 DB에 저장한다.

### Requst

```http
GET /tracking/on
```
<br>

## Tracking Off API

해당 외상자 및 시간 기록에 대한 아이디를 입력으로 받아 영상을 반환한다.

### Requst
```http
GET /tracking/off
```