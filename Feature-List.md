<!-- 

단일 사용자 (admin으로 고정)
  v2에서 다중 사용자 도입
  rclone이나 restic의 작업이 session과는 무관하게 job 형태로 동작해야 하기 때문에 session용 jwt를 그냥 REST api의 access token으로 사용하기에는 무리라고 판단
  최초 로그인 시 암호 저장 및 api 키를 생성 후 저장 (data/config.json)
  인증된 사용자는 자연스럽게 이 api 키를 사용할 수 있도록 로그인 시 session에 저장하여 활용
  global api key의 경우 처음 생성되는 경우에 보여주기는 해야 함.
    client component에서 호출될 경우, session의 accessToken으로 확인
    server component에서 호출되면 global api key로 확인

Cloudflare의 경우
  global api key: 생성 및 나중에도 확인 가능 (보기를 할 경우 암호 다시 물음) legacy
  api token: 여러 권한 별로 생성, 처음 만들어질 때만 보이고, 나중에는 view summary, edit(권한), roll(revoke인듯), delete
    생성시, token name, account/zone/user
    limit: 1,500 per 5min per user -> HTTP 429 response
    ex) 2Q8K2CJvZD5O1ZrQu1n_QSdCJiC_gVuntdeOktjb
    ex) cryEplx-33B5zScKbvyqIxf80Jbr4JIcr4ioSfdZ
        1234567890123456789012345678901234567890
    30바이트 바이너리 -> base64url 40문자로 변환한듯 (퍼미션이나 TTL등은 따로 보관해서 매칭하는 듯)

REST API
  rclone
    외부에서 사용할 경우 api token
    client component에서 사용할 경우 session access token
    server component는 direct api로 backend에 접근 (물론 session access token으로도 가능)


-->

<!-- https://remaster.com/img/blog/next-auth/flow.png -->
![image](https://github.com/textrix/next-rclone/assets/76541291/5b741e38-2ba6-49c7-b88d-3adcdaf777c3)

https://blog.tiga.tech/posts/rclone-grafana/

restic

webdav

share /share/token -> mapping?

promise pool


