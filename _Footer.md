# Phase１．Login

<img width="586" height="526" alt="image" src="https://github.com/user-attachments/assets/2beb4836-3e9b-41a7-b379-67a2141a6a80" />

### 第１にログインから作ってみました。
どんな環境でもログインのセキュリティー大事なことであり
現場で触る場合になったら不備がないようにしたいからです。

## ログインの方法
### 今回採用する方法
ー SpringBootに内蔵されてるSpring Securityを使用する(最初はJavaで直接するものだと思ってたけど変更)

### ほかの環境での方法
* セッション型(express-session + passport.js)　：　サーバーがCookieで管理
* JWT型(jsonwebtoken + passport-jwt)　：　SPAやモバイル向けに多い
* OAuth2(passport-google-oauth2, passport-github)　：　SNSログイン対応

## Spring　Securityとは？

