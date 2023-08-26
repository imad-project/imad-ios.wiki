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


<h3>MockUp</h3>
<p>LoginAllView</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81fbb673-7042-4e2e-9225-51ada2bf390c/Untitled.png" alt="Untitled"></p>
<p>RegisterView</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/465bc9f4-13b5-4804-b84e-b5c7f9700f3b/Untitled.png" alt="Untitled"></p>
<p>AuthWebView(naver,kakao,google,apple)</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c1018138-4003-4944-a7b6-6f3581752279/Untitled.png" alt="Untitled"></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/152cc7e2-ab12-41ff-9b44-fc90edb2b53b/Untitled.png" alt="Untitled"></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5557de36-b199-42b1-ad32-f2077fe66546/Untitled.png" alt="Untitled"></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/39beb5b1-1a61-4a04-a993-f02c988829c8/Untitled.png" alt="Untitled"></p>

