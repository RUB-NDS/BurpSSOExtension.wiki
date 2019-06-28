This page describes how the following supported protocols are determined by EsPReSSO, as [defined](https://www.nds.ruhr-uni-bochum.de/media/nds/veroeffentlichungen/2015/10/30/OIDS-EsPReSSO.pdf).

## OAuth-Family Protocols
### OAuth
Figures for OAuth were taken from [Chris­toph Ni­ckel - Si­cher­heits­ana­ly­se von OAuth 2.0 mit­tels Web An­grif­fen auf be­ste­hen­de Im­ple­men­tie­run­gen](https://www.nds.ruhr-uni-bochum.de/media/ei/arbeiten/2014/12/04/OAuth_Security.pdf).

The message is checked at the beginning of the OAuth detection for the parameters `redirect_uri`, `scope`, `client_id`, `client_secret` and `response_type`. If one or more of the parameters is present the algorithm proceeds. The checks are then divided into three parts:
1. Authorization Code Flow: If the parameters `grant_type` or `response_type` are present, the algorithm proceeds. If the previous message has status-code 302 and the current message contains the parameter `response_type` with the value `code`, the message is marked as OAuth ACG Request. If the parameter `code` exists, the message is classified as **_OAuth ACG Code_**. If the parameter `grant_type` exists with the value `authorization_code`, the message is marked as **_OAuth ACG Token Request_**.


![code-grant-flow](https://cloud.githubusercontent.com/assets/1998723/9345425/0605dcfc-4611-11e5-8534-b90b5a8db4a0.png)

2. Implicit Flow: If the parameters `access_token` or `response_type` are present, the algorithm proceeds. If the previous message had the status-code 302 and the current message contains the parameter `response_type` with the value `token`, the message is marked as **_OAuth Implicit Grant Request_**. If the response of the message matches the regular expression `Location:.*?#.*?access_token=.*?&?`, the message is marked as **_OAuth Implicit Token_**, otherwise it is marked as **_OAuth (IF)_**.

A depiction of the Implicit Flow is seen in the diagram below.
![implicit](https://cloud.githubusercontent.com/assets/1998723/9345435/2f241d06-4611-11e5-9804-60b71a18cffa.png)

3. Other Flows:
The parameter `grant_type` is evaluated for the following values and marked as:
   * **_OAuth Access Token Request_** with the value `authorization_code`.
   * **_OAuth Refresh Token Request_** with the value `refresh_token`.
   * **_OAuth Resource Owner Password Credentials Grant_** with the value `password`.
   * **_OAuth Client Credentials Grant_** with the value `client_credentials`.
   * **_OAuth Extension JWT Grant_** with the value `urn:ietf:params:oauth:grant-type:jwtbearer`.
   * **_OAuth Extension SAML Grant_** with the value `urn:oasis:names:tc:SAML:2.0:cm:bearer`.

### OpenID Connect
Figures were taken from [Julian Krautwald's Master's Thesis _Single Sign-On – OpenID Connect(ing) people_](https://www.nds.ruhr-uni-bochum.de/media/ei/arbeiten/2016/07/26/MasterThesis_2.pdf)

The method for checking OpenID Connect is divided into two parts, which divides up the HTTP 302 and 200 messages, and looks for a number of parameters.

#### **OpenID Connect Authorization Code Flow**
![oidc_code_flow](https://cloud.githubusercontent.com/assets/1998723/9382579/827069e2-4742-11e5-8b67-e81707d00cf5.png)

The messages are split up as follows:

* If the parameter `response_type` contains the value `code` and the value `id_token` or `token`, the message is marked as **_OpenID Connect Hybrid Flow_**.

* If the message has the HTTP status code 302 and the response location matches the regular expressions `^Location:.*?response_type=code.*?$` and `^Location:.*?&?scope=[a-zA-Z+]*?openid[a-zA-Z+]*?&?.*?$`, the message is marked as **_OpenID Connect ACF Request_**. If the next message contains the parameter `response_type=code` and `scope=openid`, the message is also marked as **_OpenID Connect ACF Request_**.

#### **OpenID Connect Implicit Flow**
![oidc_implicit](https://cloud.githubusercontent.com/assets/1998723/9345659/7de09c56-4613-11e5-84bc-22f504d8b0b9.png)

* If the parameter `response_type=id_token` exists in a message with a 302 status-code, the message is marked as an **_OpenID Connect Implicit Flow Request_**. If the subsequent message has a parameter named `id_token`, it is marked as **_OpenID Connect Implicit Flow Response_**. If the following message contains the parameter access_token, the message
is marked as the **_OpenID Connect Implicit Flow Access Token_**.

The other parameters are split and classified as follows:

* If the regular expression `"\\/\\.well-known\\/openid-configuration|\\/\\.well-known\\/webfinger"` is found, the message is classified as an **_OpenID Connect Discovery Flow_**.

* If the parameters `code` and/or `state` are present along with the parameter `scope`, the message is marked as **_OpenID 
 Connect / OAuth_**. Additionally, if `scope` is set to `openid`, the message is only marked as **_OpenID Connect_**.

#### **OpenID Connect Hybrid Flow**

![oidc_hybrid_flow](https://cloud.githubusercontent.com/assets/1998723/9382592/a23e237c-4742-11e5-80dd-3f9aa42a89c8.png)

* Hybrid Flow is comparable to the flows before, but its hybrid (OAuth + OIDC).
  * `response_type=code id_token token`
  * `response_type=code token`
  * `response_type=code id_token`
  * Maybe the order of the values can vary.
* Identify _OpenID Connect Hybrid Flow_:
  * `response_type` must contain `code` *AND* (either `id_token` or `token` or both).

#### **OpenID Connect Discovery Flow**

![oidc_discovery](https://cloud.githubusercontent.com/assets/1998723/9382737/a6cdf56a-4743-11e5-8378-b67a3bb1c67e.png)


### Facebook Connect
The message host **must** contain `facebook.com` and if found, the URL is then checked for `/ping?`. If both of these elements are found, the message is marked as a **_Facebook Connect Ping Request_**.

To determine additional information regarding the message, the message is then checked for the following parameters: `app_id`, `domain`, `origin`, and/or `sdk`.  If one of these parameters is found, the message will be marked as **_Facebook Connect_**.

If the `signed_request` parameters is found, the message is marked as a **_Facebook Connect Authentication Response_**.

If the parameter `response_type` contains the value `signed request`, the message is marked as a **_Facebook Connect Authentication Request_**.

Below is an depiction of the protocol taken from _Jacek Rzeniewicz - Log Me In with Facebook: Security Analysis of Facebook Connect_.
![fb1](https://cloud.githubusercontent.com/assets/1998723/9345825/629e51b6-4615-11e5-89b3-a97e36babe67.png)
![fb2](https://cloud.githubusercontent.com/assets/1998723/9345824/62989a6e-4615-11e5-9ed9-5302aad898cd.png)
![fb3](https://cloud.githubusercontent.com/assets/1998723/9345826/62a09d9a-4615-11e5-9185-5ead81ae3208.png)


### Microsoft Account
The message must contain `live.com`, `live.net`, or `contoso.com`.  

If the `scope` parameter is present in the message and contains the values `wl.basic`, `wl.offline_access`, or `wl.signin`, the message is identified as **_Microsoft Account with OAuth_**.  If the `scope` contains the `openid` and is assigned with a value, the message is marked as a **_Microsoft Account_**.

If any of the previous elements have not yet allowed the EsPReSSO scanner to identify the message, the parameter `wa` is looked for by the scanner. If it present and set to `wsignin1.0`, the message is marked as **_Microsoft Account WS-Federation_**.


***

## Non-OAuth Protocols
### SAML
To determine SAML messages, the messages must contain the parameter `SAMLRequest` for the request and `SAMLResponse` for the responses.  EsPReSSO decodes the messages in reverse order of the standard SAML Encoding.  

The [DTD-Attacker](../wiki/Using-EsPReSSO#saml-based-dtd-attacker) sends the SAMLRequests using the encoding shown below. If the tester makes any changes to the ´SAMLRequest´, the standard encoding needs to be taken into consideration.

**SAMLRequest**

  Encoding:
  * `GET`  : `SAMLRequest=URL-Encoding(Base64-Encode(deflate((XML)))`
  * `POST` : `SAMLRequest=Base64-Encoding(deflate((XML))`

  Decoding:
  * `GET`  : `SAMLRequest=URL-Decode(Base64-Decode(inflate(XML)))`
  * `POST` : `SAMLRequest=Base64-Decode(inflate(XML))`


### OpenID
If the parameter `openid.mode` contains the values `checkid_setup` for the **_OpenID Request_** or `id_res`, it is classified as an OpenID message.  

If the `openid.mode` parameter contains the value `associate`, the message is assigned as an **_OpenID Association_** message.

The **_OpenID 2.0 Token_** is determined by the parameters `openid.sig` and `openid.claimed_id`.  If `openid.claimed_id` is not present, the message is marked as an **_OpenID 1.0 Token_**.

### BrowserID
Figures for BrowserID were taken from [Hen­ning Thiel - Prak­ti­sche Si­cher­heits­ana­ly­se des Mo­zil­la Sin­gle Sign-on Pro­to­kolls Brow­ser­ID](https://www.nds.ruhr-uni-bochum.de/media/ei/arbeiten/2014/12/04/BrowerID.pdf).

![persona1](https://cloud.githubusercontent.com/assets/1998723/9345788/f18a119a-4614-11e5-9170-eb3e286ff6b4.png)
![persona2](https://cloud.githubusercontent.com/assets/1998723/9345789/f1af6f6c-4614-11e5-8e58-25249a61af9b.png)
![persona3](https://cloud.githubusercontent.com/assets/1998723/9345790/f1b6c2da-4614-11e5-874a-c11c32db30fb.png)

For BrowserID to be recognized, the following attributes must be met:
  * The message must contain persona.org.  
  * `Cookie` with value `browserid_state` is set.

OR
  * `GET` or `POST` parameter with name `assertion` is set.
    * `assertion` contains a JWT that must be decoded.
  * `POST` JSON object with the following content: _`{"pubkey":"{\"algorithm\":\"DS\",\"y\":\"6dd39e08cbecbab...\",\"p\":\"ff600483db6abfc5b...\",\"q\":\"e21e04f911d1ed799...\",\"g\":\"c52a4a0ff3b7e61...\"}","duration":3600,"email":"ssoanonym2@gmail.com"}:`_ 
  * `POST` JSON object with the following content: _`{"assertion":"eyJhbGciOiJSUzI1NiJ9.eyJwdWJsaWMta2V5I....eyJleHAiOjE0NDA0OTI3Nj....F69xoO8wAv2LOW...","ephemeral":true,"csrf":"siVxypVsfcdJZAZCMxhwHQ: ="}`_
