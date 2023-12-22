
```
https://next-rclone.com/api/auth/[...nextauth]

https://next-rclone.com/api/login

https://next-rclone.com/api/rclone/[...url_segment]

https://next-rclone.com/login

https://next-rclone.com/[[...url_segment]] # {fs}/{remote}
  traverse
    https://next-rclone.com | https://next-rclone.com/fs | https://next-rclone.com/fs/A/B/C.bin 

https://next-rclone.com/download/[[...url_segment]] # {fs}/{remote}
  download
    https://next-rclone.com/download/fs/A/B/C.bin?token=A4jv-.....dfjQcz
      if path, zip download

  upload
    https://next-rclone.com/upload/fs/A/B/C.bin
      multiple upload?

  webdav
    https://next-rclone.com/dav/fs/A/B/C.bin

  share (view, download only? upload?)
    https://next-rclone.com/share/fs/A/B/C.bin
    https://next-rclone.com/share?token=kdjfklsajdf....jksdafjAvhj # encrypt path, exp., password? email?

```
