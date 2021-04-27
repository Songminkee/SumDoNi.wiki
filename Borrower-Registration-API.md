## Borrower Registration Page API

동영상에서 얼굴 인식에 사용할 이미지를 선택한다.

### Request

```http
GET /registration
```
<br>

## Face Recognition API

선택한 이미지에서 얼굴을 인식하고, 등록할 이미지를 선택한다.

### Request

```http
POST /registration/face_recognition
```
| Parameter | Description | Type|
| --------- | ----------- | ----------- |
| `img` | 얼굴 인식에 사용할 이미지 |`str`|
<br>

## Feature Registration API

선택한 외상자 얼굴 이미지를 Feature로 등록하고, 등록 결과를 보여준다.

### Request
```http
GET /registration/save_face
```
| Parameter | Description | Type|
| --------- | ----------- | ----------- |
| `bid` | 외상자의 id |`int`|
| `tid` | 방문 기록 id |`int`|