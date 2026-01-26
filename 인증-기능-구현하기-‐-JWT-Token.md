# JWT(Json Web Token)
- 당사자간에 정보를 JSON 개체로 안전하게 전송하기 위한 컴팩트하고 독립적인 방식을 정의하는 개방형 표준(RFC 7519).<br>
- 이 정보는 디지털 서명이 되어있으므로 확인하고 신회 가능함.<br>
- 즉, 정보를 안전하게 전할 때 혹은 유저의 권한 같은 것을 체크하기 위해 사용하는데 유용한 모듈.<br>
- 로그인 시, 고유 유저를 위한 토큰 생성에 사용됨.<br>

### JWT 의 구조
<img width="471" height="120" alt="image" src="https://github.com/user-attachments/assets/93bc9f89-77ac-4a95-8a2e-b341598412fe" /><br>
- Header : 토큰에 대한 메타 데이터 포함함 (타입, 해싱 알고리즘, SHA256, RSA 등...)<br>
- Payload : 유저정보, 만료정보, 주제 등...<br>
- Verify Signature : 토큰이 보낸 사람에 의해 서명되었으며, 어떤 식으로든 변경되지 않았는지 확인하는데 사용되는 서명.<br>
This is <span style="color: red;">red text</span> and <span style="color: blue;">blue text</span>.

<span style="background-color: lightgrey;">This text has a background color</span>.


