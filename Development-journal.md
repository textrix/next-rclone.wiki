
npx create-next-app@latest .
no TypeScrypt

npm run dev
npm run build
npm run start

rclone rcd --rc-no-auth

```
curl -X POST 'http://localhost:5572/config/listremotes'
{
        "remotes": [
                "01",
                "x20",
                "b",
                "s20"
        ]
}
```

```
curl -X POST 'http://localhost:5572/operations/list?fs=01:&remote='
{
        "list": [
                {
                        "Path": ".loc.01",
                        "Name": ".loc.01",
                        "Size": 0,
                        "MimeType": "application/octet-stream",
                        "ModTime": "2023-02-24T08:57:17Z",
                        "IsDir": false,
                        "ID": "b!M0yA1wj3fEuUsv6Gf2xVayc-lecHRxVAosL5pG-RBPc7ltC9OoR2RrExXKIn8JRe#015ASECGIR2WRA3RTAJ5BKJHM5W4AVA66M"
                },
                {
                        "Path": "__hyper__",
                        "Name": "__hyper__",
                        "Size": -1,
                        "MimeType": "inode/directory",
                        "ModTime": "2023-11-28T00:40:40Z",
                        "IsDir": true,
                        "ID": "b!M0yA1wj3fEuUsv6Gf2xVayc-lecHRxVAosL5pG-RBPc7ltC9OoR2RrExXKIn8JRe#015ASECGNXTYIZBEFUJBHLUTSAPVNALAEH"
                },
                {
                        "Path": "zero.pdf",
                        "Name": "zero.pdf",
                        "Size": 790932,
                        "MimeType": "application/pdf",
                        "ModTime": "2023-07-11T00:57:49Z",
                        "IsDir": false,
                        "ID": "b!M0yA1wj3fEuUsv6Gf2xVayc-lecHRxVAosL5pG-RBPc7ltC9OoR2RrExXKIn8JRe#015ASECGLL4K6WEY6Y6RG2TUBXDV3Y5QWN"
                },
        ]
}
```

