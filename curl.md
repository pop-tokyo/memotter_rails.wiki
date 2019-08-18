ユーザ作成

```
curl -X POST http://localhost:3001/api/v1/auth -d '[email]=test1@example.com&[password]=hogehoge&[password_confirmation]=hogehoge&[username]=test1'
```

ログイン

```
curl -X POST http://localhost:3001/api/v1/auth/sign_in -d '[email]=test1@example.com&[password]=hogehoge'
```