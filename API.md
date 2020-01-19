## API

> Common Response
>
> ```json
> {
>   "code":"SUCCESS", //ERROR，FAILED
***
`
>   "message":"SUCCESS", //ERROR, FAILED,
>   "data":{}// {}, [], null
> }
> ```

### Administrator

##### 1.login

- Path: /login

- HttpMethod: POST

- RequestBody:

  ```json
  {
    "username":"admin",
    "password":"111111"
  }
  ```

- Response: Common Response

- Cookie: _token

##### 2.logout

- Path: /logout/{id}
- HttpMethod:POST
- Response: Common Response

-----

#### User

##### 1. new user

- Path: /user

- HttpMethod: POST

- RequestBody:

  ```json
  {
    "username":"testusername", //username size between 2-10
    "phone":"", //phone number size must be 11
    //"email":"test@ultron.cn",
    "creditNo":"", //credit no size must be 18
    "verified": true //not null default false
  }
  ```

- Response: Common Response

##### 2. phone exist validate

- Path: /user/phone/{phone}/exist

- HttpMethod: GET

- Response: 

  ```json
  {
  	"code":"SUCCESS",
  	"message":"SUCCESS",
  	"data":{
  		"exist":true //false
  	}
  }
  ```

##### 3. credit number exist

- Path: /user/creidt/{creditNo}/exist

- HttpMethod: GET

- Response: 

  ```json
  {
  	"code":"SUCCESS",
  	"message":"SUCCESS",
  	"data":{
  		"exist":true //false
  	}
  }
  ```

##### 4. Search user

- Path: /users

- HttpMethod: GET

- Request Paramters:

  | name     | type   | requried | length |
  | -------- | ------ | -------- | ----- |
  | username | String | true     | 2-10  |
  | phone    | String | true     | 11    |
  | creditNo | String | true     | 18    |

- Response:

  ```json
  {
    "code":"SUCCESS",
    "message":"SUCCESS",
    "data": [
      {
      	"id":1,
        "username":"username",
        "phone":"13333333",
        "creditNo":"11011111111",
        "area":"北京市市辖区",
        "sex":"female", //male
        "birthday":"1992-02-22",
        "createUser":"username",
        "createTime":"2020-01-02 13:22:12.123",
        "creditVerified":true //false
    	},
      {
  			//another user
      }]
  }
  ```

- Remark:  No Pagination. The max size of search results was 50.

##### 5. update user to verified/ unverified

- Path: /user/{id}/{status}   //status: VERIFIED, UNVERIFIED
- HttpMethod: UPDATE
- Response: Common Response