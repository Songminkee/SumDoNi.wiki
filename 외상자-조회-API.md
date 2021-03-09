## 외상자 목록 API

저장된 전체 외상자의 리스트를 반환한다.

### Request

```http
GET /history
```
<br>

## 외상자 방문기록 API

해당 외상자의 아이디를 입력으로 받아 방문 기록을 반환한다.

### Requst

```http
GET /history/{bid}
```
| Parameter | Description | Type|
| --------- | ----------- | ----------- |
| `bid` | 외상자의 id |`int`|
<br>

## 동영상 반환 API

해당 외상자 및 시간 기록에 대한 아이디를 입력으로 받아 영상을 반환한다.

### Requst
```http
GET /history/{bid}/{tid}
```
| Parameter | Description | Type|
| --------- | ----------- | ----------- |
| `bid` | 외상자의 id |`int`|
| `tid` | 방문 기록 id |`int`|