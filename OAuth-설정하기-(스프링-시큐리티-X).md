# 스프링 부트 OAuth2 (Github)

## 부제: 스프링 시큐리티 쓰지 않고 OAuth2 설정하기

## 1. Github OAuth 등록하기

[Settings] > [Developer settings] > [OAuth Apps] > [new OAuth App] > 애플리케이션 정보 입력

- OAuth 등록하기

![](https://raw.githubusercontent.com/kses1010/img/master/oauth/oauth-1.png)

- 설정하기

![](https://raw.githubusercontent.com/kses1010/img/master/oauth/oauth-2.png)

- `Client ID` : 우리가 만들고 있는 애플리케이션을 식별하는 식별자 ID → 노출되어도 괜찮다. 확인한 결과 다른 사이틀도 굳이 숨기지는 않음.
- `Client Secret` : Client ID의 비밀번호 → 절대로 외부에 노출되어서는 안됨.
- `Homepage URL`: 해당 홈페이지 URL. 메인페이지로 생각하면 된다.
- `Authorized callback URLs` : Resource Server가 권한을 부여하는 과정에서 `Authorized Code`값을 전달해주게 되는데 그때 이 URL을 통해서 전달 받을 수 있다.
  - Resource Server 는 `Authorized redirect URLs`이 아닌 다른 곳에서 요청이 들어오면 무시하게 된다.
  - 로컬에서 테스트하기위해서 주소를 localhost로 지정하였고, EC2에 올려서 서비스를 할 경우, EC2 주소로 넣어준다. (ex) http://52.79.117.147/api/githublogin // http://localhost:8080/api/githublogin



## 2. Java 코드에서 구현하기 (+롬복)

- Client_id, Client_Secret, Github Token URL을 숨기기 위한 프로퍼티 설정

```java
@Configuration
@PropertySource("classpath:github.properties")
@Getter
public class PropertyConfig {

    @Value("${github.accessTokenUrl}")
    private String url;

    @Value("${github.clientId}")
    private String clientId;

    @Value("${github.clientSecret}")
    private String clientSecret;
}
```

```properties
github.accessTokenUrl=https://github.com/login/oauth/access_token
github.clientId=클라이언트아이디
github.clientSecret=클라이언트시크릿
```



- Access Token 을 담당하는 Dto

```java
@Getter
public class GithubTokenDto {
    @JsonProperty("access_token")
    private String accessToken;
    @JsonProperty("token_type")
    private String tokenType;
    @JsonProperty("scope")
    private String scope;
}

```



- URL 처리하는 로직이 있는 서비스

MultiValueMap은 무슨 이유로 있는지 모르겠습니다. 추가적 공부가 필요할 듯. 그저 header를 붙이려고 하니 에러가 나서 IntelliJ가 시키는데로 적용함.

```java
@Service
@RequiredArgsConstructor
public class LoginService {

    private final PropertyConfig propertyConfig;

    public GithubTokenDto requestAccessToken(String code) {
        MultiValueMap<String, String> headers = new LinkedMultiValueMap<>();
        Map<String, String> header = new HashMap<>();
        header.put("Accept", "application/json");
        headers.setAll(header);

        MultiValueMap<String, String> requestPayloads = new LinkedMultiValueMap<>();
        Map<String, String> requestPayload = new HashMap<>();
        requestPayload.put("client_id", propertyConfig.getClientId());
        requestPayload.put("client_secret", propertyConfig.getClientSecret());
        requestPayload.put("code", code);
        requestPayloads.setAll(requestPayload);

        HttpEntity<?> request = new HttpEntity<>(requestPayloads, headers);
        ResponseEntity<?> response = new RestTemplate().postForEntity(propertyConfig.getUrl(), request, GithubTokenDto.class);
        return (GithubTokenDto) response.getBody();
    }

    public String getAuthorizationValue(GithubTokenDto token) {
        StringBuilder sb = new StringBuilder();
        sb.append(token.getTokenType());
        sb.append(" ");
        sb.append(token.getAccessToken());
        return  sb.toString();
    }
}
```



- URL 처리하는 컨트롤러

response.setHeader는 Access Token이 제대로 들어왔는지 확인하는 용도이며, 확인 후 주석 & 삭제 처리했습니다.

```java
@RequiredArgsConstructor
@RestController
public class LoginController {

    private final Logger logger = LoggerFactory.getLogger(LoginController.class);
    private final LoginService loginService;


    @GetMapping("/githublogin")
    public ResponseEntity<String> githubLogin(@RequestParam("code") String code,
                                              HttpServletResponse response) {
        logger.info("code : '{}'", code);
        GithubTokenDto token = loginService.requestAccessToken(code);
//        response.setHeader("Authorization", loginService.getAuthorizationValue(token));
        return ResponseEntity.ok("login Ok");
    }
}

```

### "Github으로 로그인하기" 버튼을 클릭하여 github 로그인 진행

- 간단한 로그인 페이지

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>login</title>
</head>
<body>
        <h3>Github 로그인</h3>
    <script>
        authUrl = "https://github.com/login/oauth/authorize/?client_id=4946b46078dcaa5adfa6&scope=user%20public_repo";
    </script>
    <button type="button" onclick="location.href=authUrl">Github으로 로그인하기</button>
</body>
</html>
```



```
GET https://github.com/login/oauth/authorize
```

여기서 필수적인 값은 **client_id** 가 추가적으로 붙어야 한다. scope는 공백으로 구분 된 [범위](https://developer.github.com/apps/building-oauth-apps/understanding-scopes-for-oauth-apps/) 목록 . 제공되지 않은 경우 `scope`기본적으로 응용 프로그램에 대한 범위를 인증하지 않은 사용자의 경우 비어있는 목록으로 설정됩니다. 응용 프로그램의 범위를 인증 한 사용자에게는 범위 목록이 포함 된 OAuth 인증 페이지가 표시되지 않습니다. 현재 포함된 범위는
user, public repository에 대해 권한을 부여받음.



⇒ code 발급 받음. (code : 임시 비밀번호이며 1차확인용임)

⇒ Client URL로 Redirect된다.

`Authorization callback URL`에 설정한 url 값에 code값을 파라미터로해서 Request를 전송하게 된다.

```
http://localhost:8080/githublogin?code={발급받은 code값}
```

Resource User 로 부터 전달받은 code 값과 Client(내 서비스)가 사전에 Github에 등록해서 발급받은 Client ID, Client Secret 값들을 Body에 담아서 요청함.



## 3. 확인하기

설정한 로그인 화면에서 누르게 되면 다음 그림처럼 Github에서 로그인 화면을 띄워준다.

![](https://raw.githubusercontent.com/kses1010/img/master/oauth/oauth-3.png)

여기서 로그인을 하거나, 다른 화면이 뜨는데 `Authorize 아이디` 이런식으로 뜬다. 그건 해당 클라이언트(백엔드서버)에게 Access Token 발급 여부를 묻는다. 그땐 유저가 판단해서 줄 것인지 판단함.



발급받은 토큰을 이용한다면 github api 를 통해 Authorize한 유저의 정보를 조회가 가능하다.

![](https://camo.githubusercontent.com/76f27dc1b344205890daff4df110c4bbfae30905/68747470733a2f2f747661312e73696e61696d672e636e2f6c617267652f30303753385a496c6779316765326a3469333832766a333163613075306e33392e6a7067)





### 출처

- Solar 의 Gist https://gist.github.com/blossun/5057cf64f85b809fd76c1c1c750e8cdf
- Github 공식문서
  - [OAuth 승인](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/)
  - [scope 설정](https://developer.github.com/apps/building-oauth-apps/understanding-scopes-for-oauth-apps/#normalized-scopes)
- 스프링 공식문서(스프링 시큐리티) https://spring.io/guides/tutorials/spring-boot-oauth2/