Welcome to the prepost-gui wiki!

* TCP_NODELAY set
* Connected to login.microsoftonline.com (20.190.165.7) port 443 (#0)
* ALPN, offering h2
* ALPN, offering http/1.1
* successfully set certificate verify locations:
*   CAfile: C:/Program Files/Git/mingw64/ssl/certs/ca-bundle.crt
  CApath: none
} [5 bytes data]
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
} [512 bytes data]
* TLSv1.3 (IN), TLS handshake, Server hello (2):
{ [89 bytes data]
* TLSv1.2 (IN), TLS handshake, Certificate (11):
{ [3137 bytes data]
* TLSv1.2 (IN), TLS handshake, Server key exchange (12):
{ [300 bytes data]
* TLSv1.2 (IN), TLS handshake, Server finished (14):
{ [4 bytes data]
* TLSv1.2 (OUT), TLS handshake, Client key exchange (16):
} [37 bytes data]
* TLSv1.2 (OUT), TLS change cipher, Change cipher spec (1):
} [1 bytes data]
* TLSv1.2 (OUT), TLS handshake, Finished (20):
} [16 bytes data]
* TLSv1.2 (IN), TLS handshake, Finished (20):
{ [16 bytes data]
* SSL connection using TLSv1.2 / ECDHE-RSA-AES256-GCM-SHA384
* ALPN, server did not agree to a protocol
* Server certificate:
*  subject: C=US; ST=Washington; L=Redmond; O=Microsoft Corporation; CN=stamp2.login.microsoftonline.com
*  start date: Oct 13 00:00:00 2020 GMT
*  expire date: Oct 12 23:59:59 2021 GMT
*  subjectAltName: host "login.microsoftonline.com" matched cert's "login.microsoftonline.com"
*  issuer: C=US; O=DigiCert Inc; CN=DigiCert SHA2 Secure Server CA
*  SSL certificate verify ok.
} [5 bytes data]
> POST /501a1b83-3905-40f1-b043-453be32c2e76/oauth2/token HTTP/1.1
> Host: login.microsoftonline.com
> User-Agent: curl/7.65.3
> Accept: */*
> Content-Length: 1375
> Content-Type: application/x-www-form-urlencoded
> Expect: 100-continue
>
{ [5 bytes data]
* Mark bundle as not supporting multiuse
< HTTP/1.1 100 Continue
} [5 bytes data]
* We are completely uploaded and fine
{ [5 bytes data]
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< Cache-Control: no-store, no-cache
< Pragma: no-cache
< Content-Type: application/json; charset=utf-8
< Expires: -1
< Strict-Transport-Security: max-age=31536000; includeSubDomains
< X-Content-Type-Options: nosniff
< P3P: CP="DSP CUR OTPi IND OTRi ONL FIN"
< x-ms-request-id: b32e9968-4f98-4663-a616-0960a36c6600
< x-ms-ests-server: 2.1.11444.12 - SIN2 ProdSlices
< Set-Cookie: fpc=AmA8-G08qopLqsnVWnKf2-jlOibEAQAAALmyrdcOAAAA; expires=Sat, 06-Mar-2021 09:17:46 GMT; path=/; secure; HttpOnly; SameSite=None
< Set-Cookie: x-ms-gateway-slice=prod; path=/; secure; samesite=none; httponly
< Set-Cookie: stsservicecookie=ests; path=/; secure; samesite=none; httponly
< Date: Thu, 04 Feb 2021 09:17:46 GMT
< Content-Length: 3739
<
{ [3739 bytes data]
100  5114  100  3739  100  1375   8615   3168 --:--:-- --:--:-- --:--:-- 11783{"token_type":"Bearer","scope":"ChannelMessage.Read.All Group.Read.All Group.ReadWrite.All Mail.Send offline_access User.Read","expires_in":"3599","ext_expires_in":"3599","expires_on":"1612433866","not_before":"1612429966","resource":"https://graph.microsoft.com","access_token":"eyJ0eXAiOiJKV1QiLCJub25jZSI6IjJ1bDIzdjhZeEJsUmlwUzMwb09iUi1yNEdCeHZxRVJjUGc5cXlWQUVpbkkiLCJhbGciOiJSUzI1NiIsIng1dCI6Im5PbzNaRHJPRFhFSzFqS1doWHNsSFJfS1hFZyIsImtpZCI6Im5PbzNaRHJPRFhFSzFqS1doWHNsSFJfS1hFZyJ9.eyJhdWQiOiJodHRwczovL2dyYXBoLm1pY3Jvc29mdC5jb20iLCJpc3MiOiJodHRwczovL3N0cy53aW5kb3dzLm5ldC81MDFhMWI4My0zOTA1LTQwZjEtYjA0My00NTNiZTMyYzJlNzYvIiwiaWF0IjoxNjEyNDI5OTY2LCJuYmYiOjE2MTI0Mjk5NjYsImV4cCI6MTYxMjQzMzg2NiwiYWNjdCI6MCwiYWNyIjoiMSIsImFjcnMiOlsidXJuOnVzZXI6cmVnaXN0ZXJzZWN1cml0eWluZm8iLCJ1cm46bWljcm9zb2Z0OnJlcTEiLCJ1cm46bWljcm9zb2Z0OnJlcTIiLCJ1cm46bWljcm9zb2Z0OnJlcTMiLCJjMSIsImMyIiwiYzMiLCJjNCIsImM1IiwiYzYiLCJjNyIsImM4IiwiYzkiLCJjMTAiLCJjMTEiLCJjMTIiLCJjMTMiLCJjMTQiLCJjMTUiLCJjMTYiLCJjMTciLCJjMTgiLCJjMTkiLCJjMjAiLCJjMjEiLCJjMjIiLCJjMjMiLCJjMjQiLCJjMjUiXSwiYWlvIjoiRTJaZ1lCQ3NMaExOdEp1ZHZucVQvK3FtOTltUG5PdkVkRE4yVGM3TVB6S3ozVG4wMkMwQSIsImFtciI6WyJwd2QiXSwiYXBwX2Rpc3BsYXluYW1lIjoiZ2V0X1RlYW1zTWVzc2FnZV9hcHAiLCJhcHBpZCI6ImVhNWM5MDY0LWM3NzktNDY2ZC04MzZkLTk2MGMyZDgwYTUwOSIsImFwcGlkYWNyIjoiMSIsImZhbWlseV9uYW1lIjoi6Yec5rGfIiwiZ2l2ZW5fbmFtZSI6IuiQjOe-jiIsImlkdHlwIjoidXNlciIsImlwYWRkciI6IjE1OC4yMTAuNDcuMzAiLCJuYW1lIjoi6Yec5rGfIOiQjOe-jiIsIm9pZCI6IjkwYzE1MDIxLWI3NjEtNGY4Ny1iOGEwLTdmYjM5Y2ViZDM0MSIsIm9ucHJlbV9zaWQiOiJTLTEtNS0yMS0yMjU4OTk1NzQwLTI5NDIzODc0MzYtNzMzMTI2MDczLTEyNTI4IiwicGxhdGYiOiIzIiwicHVpZCI6IjEwMDMyMDAwQjhCRUMyRjYiLCJyaCI6IjAuQUFBQWd4c2FVQVU1OFVDd1EwVTc0eXd1ZG1TUVhPcDV4MjFHZzIyV0RDMkFwUWxLQU1nLiIsInNjcCI6IkNoYW5uZWxNZXNzYWdlLlJlYWQuQWxsIEdyb3VwLlJlYWQuQWxsIEdyb3VwLlJlYWRXcml0ZS5BbGwgTWFpbC5TZW5kIG9mZmxpbmVfYWNjZXNzIFVzZXIuUmVhZCIsInNpZ25pbl9zdGF0ZSI6WyJrbXNpIl0sInN1YiI6Ikczdnk4NHNMMEdsMVJYMEdhRWRJaWZ1Ri0tbjlKQ3NPLVVKeFVJVjdjN28iLCJ0ZW5hbnRfcmVnaW9uX3Njb3BlIjoiQVMiLCJ0aWQiOiI1MDFhMWI4My0zOTA1LTQwZjEtYjA0My00NTNiZTMyYzJlNzYiLCJ1bmlxdWVfbmFtZSI6ImthbWFlLm1lZ3VtaUBuaWVzLmdvLmpwIiwidXBuIjoia2FtYWUubWVndW1pQG5pZXMuZ28uanAiLCJ1dGkiOiJhSmt1czVoUFkwYW1GZ2xnbzJ4bUFBIiwidmVyIjoiMS4wIiwid2lkcyI6WyJiNzlmYmY0ZC0zZWY5LTQ2ODktODE0My03NmIxOTRlODU1MDkiXSwieG1zX3RjZHQiOjE0Mjg2NDY1OTJ9.klMrKBQvSM2CS-46ocxFSD_s2a-__4DFFzrYVlxUAzvcgtYgG9xG_sPGqNdN2KnCIsH27xVTIp15pAmg2hTkHh457xHAGmmCNYCNUCcR063-jWqLPjzteDLDJt8IiCoCbE7b2eYpxRDGVZLsJxqnCeDKNTaarWFWWZV9GGCwGvfQzDGODMrjzxuup6-lm3_e-a1bbmDh4vO6SFCfBe4ruwycaovAKEf_oGIcnrfHM2tetbCKmtvIVYZHgWWB935DwUgBDtVsfkBnJON1YRtV_Ie9I2z_ETPBTk-MWV1r1ZcGTpm571Nw9XmrTgBhGLforeYUQU7UiwoO3kFU0jDlQw","refresh_token":"0.AAAAgxsaUAU58UCwQ0U74ywudmSQXOp5x21Gg22WDC2ApQlKAMg.AgABAAAAAAD--DLA3VO7QrddgJg7WevrAQDs_wQA9P-ho8sLEJoD6WfmYeszNq7moSkyDnyRqGK5p1mwS8ukcVgx6Bk8AGxDCaMIqhhcScW6eZ-PdOd1QWBIRRHA_fPR6-1i9FV7RGhPmnYY_4dM9fk_bzVOphJJmvhdcq0DVj5Vl7UjOmZrB7jK_Wubx5J3YgdCpMsrf5q2ccl3OCRSjqnkRMP2eeA_PBdmLD9NUCouca7X2BeQoTgHRbZFhPZPIDrKSLo30x_cz9R3SVsq0tD1PwAcg5FKnG_XexlkOZ28R8Cgh92UhiGi8V7V9E8_jdcAHPfynAC1R-10Ljgi4M7Hz-ACvl9qXcmxlvxV5W-Wr2JW56p-MLM-MuHcK7quLSd2UOAE-7yznt1Ic7WSLx6vJyRZssSWEaQTh5mxGKWMhT33q2zi8vwzoU-64Q8rHdeFWgCQGFH6a6hwT-GR527myo-tKGd9KNxrYpFRHGtMJI_y-IGarJ4WYIlQ16FPAL-A7Pq2oParvmGhociclRaz0qe3o1isOVM5ONQfbPghVrxl0euMx6UyZzN6rwO0RjZrwEcho4YJRpUpfKH9gAk0d49AMybj6vZto2JoMI99NtPZiuggc-cIq3Ry8z-fPOVU9RpcRgiIQOshDVo7jT_Qm5QtUj6I-Be0Ul1Gx5KV41wQNJX0gE0Y6jQCd1GUTZpc5yQ0E1aBit3heYZm5dWVeXZADhWro5UDJpeb7Zc1fXMH6s0JR0t-JS0bVbvovzjGa8_Si88FPQj_RVuWjpSoEh-psb5mJwrIVXX35fj_FNVal6DoexC3n-MRcK8EKAB6jHplYe43DLjBPR-fEvYjkN3qUfvdCG6rjXYHFH8Ki5GkjKQbosOKlJcnSOq-npsE2fB3S6uBFCPM6X4wj9sC1YP6P49sXJceX2b2e525As97fkXMjWviyxNai-t3YaiMztCz7tXdB-RtKgk6IwxuSWVL6ukZlqqAXgr5E6RVBfsIoIhq_Ml3Lq3u4pgXETt3T_Nlj0Xr"}
* Connection #0 to host login.microsoftonline.com left intact
