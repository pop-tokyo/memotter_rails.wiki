1. Routerを入れる
2. memotter/siginup と signinを分ける(見た目は同じ)
3. sign upは 名前、画像(とりあえず仮で自動で入れる)、mail、passを入力できるようにする
4. memotter/popmac に飛ばす


React
```
constructor {
  this.state = {
    current_page: ""
  }
}

render {
 token = localStorage.getItem('access_token');
 if token.nil?
    get api/v1/login
  else 
   go_to_page(token)
}

after_login(new_token) ={
  localStorage.setItem('access_token', new_token);
  setState{
  current_page: "world"
}
  go_to_page(new_token)
}


go_to_page() = {
if current_page == "mypage"
  get api/v1/mypage
elseif current_page == "world"
  get api/v1/world
else
 get api/v1/home
}
```


Rails API
```
class ApplicationController
  before_action: authenticate_user!
end

```