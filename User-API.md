## Login API

회원 아이디와 비밀번호로 로그인한다.

### Request

```http
POST /accounts/login
```
| Parameter  | Description  | Type |
| ---------- | ------------ | ---- |
| `username` | 사용자 아이디   | `str` |
| `password` | 사용자 비밀번호 | `str` |
<br>

## Logout API

로그아웃한다.

### Requst

```http
GET /accounts/logout
```
<br>

## SingUp API

새로운 아이디와 비밀번호로 회원가입한다.

### Requst
```http
POST /accounts/signup
```
| Parameter  | Description  | Type |
| ---------- | ------------ | ---- |
| `username` | 사용자 아이디   | `str` |
| `password` | 사용자 비밀번호 | `str` |