
# 1. Overview 
Tomo IDV 서비스는 User의 신분증 인증을 수행하기 위한 절차(IDV Service)를 제공합니다. IDV Service는 IDV Server, IDV App으로 구성돼있으며, Client는 IDV Server를 통해 인증을 수행 한 후, User를 IDV App으로 연결시켜 신분증 인증을 수행할 수 있습니다. 

# 2. Sequence diagram 
* Client Server는 가장먼저 Tomo console을 통하여 Client ID, Secret key를 발급 받습니다. 이 정보를 이용하여 IDV Server로부터 Tomo 자원에 접근할 수 있는 Access token을 발급(과정 [1])받을 수 있습니다. 
* 발급받은 Access Token을 이용하여 Client Assertion을 만든 후, 헤더에 추가하여 신분증 인증을 위한 `init`작업(과정 [2])을 수행합니다. 다른 모든 API에서 이러한 ClientAssertion 헤더를 요구합니다.
* `init`의 결과로 `idv_start_uri`를 응답합니다. User는 이 `uri`를 통해 IDV App에 접속하여 인증 화면을 볼 수 있고, 이 화면에서 신분증 인증을 수행(과정 [3])합니다. 
* User가 인증을 마치면, IDV App 에서 자동적으로 `callback_url`을 통해 Client App으로 복귀(과정 [4]) 합니다. 
```mermaid
sequenceDiagram
participant ClientApp as Client App
participant ClientServer as Client Server
participant IDVServer as IDV Server
participant IDVApp as IDV App

ClientServer->>+IDVServer: [1] Get Access Token (POST /v1/oauth2/token)
IDVServer-->>-ClientServer: 200 OK  

ClientApp->>+ClientServer: Request IDV link url
ClientServer->>+IDVServer: [2] Get IDV URL (POST /v1/idv/<country_code>/start)
IDVServer-->>-ClientServer: 200 OK
ClientServer-->>-ClientApp: 200 OK

ClientApp->>IDVApp: [3] Start IDV

IDVApp-->>ClientApp: [4] Return to App
```

# 3. Specification 
## [1] Get Access Token 

> POST /v1/oauth2/token

TomoIDV API에 접근할 수 있는 Access Token을 발급 받기 위해, console로부터 발급 받은 Secret key를 이용하여 `client_assertion`을 만들어야합니다. `client_assertion`을 포함한 Client 요청에 대해 Access token을 발급합니다. `client_assertion`을 생성하는 방법은 [[Creating Client Assertion]] 문서를 참고하십시오. 

### Request

#### Header
`Content-Type`을 `x-www-form-urlencoded` 으로 사용한다는 점에 유의해주십시오. `DDoP` 헤더를 반드시 추가해야 IDV Server의 헤더 검증을 통과 할 수 있습니다. 
```json
{
	"Content-Type": "application/x-www-form-urlencoded",
	"DPoP": "dpop-proof"
}
```

#### Body
`Body`에서 `resource`field에는 API의 `base_url`을 넣어줍니다. `base_url`은  Test mode의 경우 `test.tomopayment.com`, Production mode의 경우 `api.tomopayment.com`으로 넣어줍니다. `client_assertion`은 [[Creating Client Assertion]] 를 통해 얻어진 ClientAssertion을 넣어줍니다. 
```
grant_type=client_credentials
&scope=div.read
&resource=<base_url>
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<client_assertion>
```
`base_url`: test.tomopayment.com | api.tomopayment.com 
`client_assertion`: 클라이언트 인증에 사용되는 JWT


### Response

#### 200 OK
Access token이 성공적으로 발급된 경우, `client_id`와 `access_token`을 응답합니다. 이후 해당 `access_token`을 헤더에 삽입하여 TomoIDV 자원에 접근 할 수 있습니다. 
```json
{
	"clientId": "<client_id>",
	"accessToken": "<access_token>",
	"tokenType": "Bearer",
	"expiresIn": 600,
	"scope": "idv.read"
}
```
`client_id`: console에서 발급받은 client id
`access_token`: Client 인증을 통해 IDV Server로부터 발급된 JWT 토큰


## [2] Get IDV URL 

> POST /v1/idv/<country_code>/init

이 API를 통해  `Client Server`에서 `start_idv_uri` 를 요청 할 수 있습니다. User는 이 URI로 접속하여 IDV 인증을 수행하기 때문에 User IDV 인증을 하기 위해 반드시 필요합니다. 

### Request 
#### Header 
IDV 인증을 시작하기 위해서는 발급받은 `access_token`을 헤더에 삽입해줘야합니다. IDV Server는 `Authorization` 헤더를 통해 정상적인 접근을 검증합니다. 
```json
{
	"Content-Type": "application/json",
	"Authorization": "Bearer <access_token>"
}
```
`access_token`: [1]로부터 얻은 access token 

#### Body
Client Side에서 관리하고 있는 User 식별자인 `user_id`와 `email` 주소를 포함시킵니다. User의 IDV 인증이 완료된 후 되돌아갈 App scheme 또는 Web url을 넣어줍니다. 이 때 `user_id`가 다를 경우 다른 User로 취급하여 인증을 진행합니다. 
```json
{
	"user_id": "generated_by_client",
	"email": "email_of_end_user",
	"callback_url": "url_to_return"
}
```

### Response
#### 200 OK
요청 성공 시, 아래 format을 가지는 `start_idv_uri`를 받을 수 있습니다. 

```json
{
	"start_idv_uri": "<start_url>?token=<token>&user_id=<user_id>&callback_url=<app_scheme>"
}
```


## [3] Start IDV

> GET \<start_url\>?token=\<token\>&user_id=\<user_id\>&callback_url=\<app_scheme\>

User의 mobile 환경에서 해당 링크 접속 시(Browser 환경) IDV 인증이 시작됩니다. [[IDV Test]] 문서를 참고하여 User IDV Test하는 방법을 확인 할 수 있습니다. 

#### Params
`start_url`: IDV 서비스 시작 url
`token`: IDV 인증 세션 토큰 
`user_id`: client 에서 정의한 user id
`app_scheme:` App 복귀 url


## [4] Return to App

> <callback_url>?token=\<token\>&key=\<key\>

인증 완료 시 IDV App에서 자동적으로 호출되며, Session token과 key가 함께 전달됩니다. Session token에 대한 설명은 [[Session token]] 문서를 참고하십시오.

#### Params
`app_scheme`: 앱 복귀 url. 사용자 인증 완료 시 IDV APP은 `app_scheme`으로 복귀.
`token`: 검증 토큰으로 해당 사용자가 인증이 돼있는 상태인지 검증 할 수 있는 signed token
`key`: verified_token 검증(서명 검증)시 필요한 public key
