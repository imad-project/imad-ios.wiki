<h2></h2>
<h3>Model</h3>


struct | property | description
-- | -- | --
Token | accessToken, refreshToken | 토큰
LoginResponse | email, nickname, auth_Provider, gender, age_range, profile_image, role | 로그인정보
RegisterResponse | data(LoginResponse), status, message | 회원가입 응답
GetUserInfo | status, data(LoginResponse), message | 유저정보 응답
Validation | status, data(ValidationResponse), message | 중복검사 응답
ValidationResponse | validation | 중복여부

<h3>View</h3>


struct | description | input
-- | -- | --
LoginAllView | 로그인 화면(일반로그인,소셜로그인) | id, password
RegisterView | 회원가입 화면 | email, password
AuthWebView | redirectURI 반환 뷰(소셜로그인) | url(baseUrl+endPoint+authProvider)


<h3>ViewModel</h3>
<p>Class - AuthViewModel</p>


register | (email:String, password:String, authProvider:String)
-- | --
login | (email:String, password:String)
getUser | -
patchUser | (gender:String?,ageRange:Int?,image:Int, nickname:String, genre:String?)
logout | -
delete | (authProvier:String)
passwordChange | (old:String, new:String)



<h3>MockUp</h3>

<p>LoginAllView</p>
![로그인](https://github.com/QuaRang1225/IMad_Project/assets/31721255/18913a2c-6454-4db5-9e0a-9493f79a60e6)

<p>RegisterView</p>
![회원가입](https://github.com/QuaRang1225/IMad_Project/assets/31721255/89eb690a-6bc9-484c-a0f8-45faeb7fb3ca)

<p>AuthWebView(naver,kakao,google,apple)</p>

![구글로그인](https://github.com/QuaRang1225/IMad_Project/assets/31721255/810e4523-9017-4e1a-ba64-890dc19921d0){: width="100%" height="400%"}


