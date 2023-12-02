
npx create-next-app@latest .
no TypeScrypt

npm run dev
npm run build
npm run start

rclone rcd --rc-no-auth

curl -X POST 'http://localhost:5572/config/listremotes'

curl -X POST 'http://localhost:5572/operations/list?fs=01:&remote='



