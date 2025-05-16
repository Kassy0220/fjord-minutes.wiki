開発環境では、memberまたはadminとしてログインすることが可能ですが、ログインの方法が異なります。

## memberとしてログイン

開発環境では[Developer Strategy](https://www.rubydoc.info/github/intridea/omniauth/OmniAuth/Strategies/Developer)を使ったログインが可能になります。

以下の手順でログインを行います。

1. トップページの`Railsエンジニアコースでログイン(開発環境用)`または`フロントエンドエンジニアコースでログイン(開発環境用)`をクリック。

![A4391A4E-718A-44E8-9AB9-47C5E660899C_4_5005_c](https://github.com/user-attachments/assets/ff521795-cac4-4d4e-99b2-5ae2938d115e)

2. ユーザー情報入力フォームに各項目を入力し、`Sign In`をクリック。

![2CACEBF7-133B-4DD9-8572-C7F073AEEFDB](https://github.com/user-attachments/assets/965a5600-fc71-4db6-afb3-f9f71d3c4d6c)

シードデータとして追加されているmemberであれば、emailを入力するだけでログインが可能です。

以下はRailsエンジニアコース所属のmember。

| ユーザーのemail                | ユーザーの説明                                                     | 
| ------------------------------ | ------------------------------------------------------------------ | 
| day_attendee@example.com       | ミーティング昼の部に出席しているメンバー                           | 
| night_attendee@example.com     | ミーティングに夜の部に出席しているメンバー                         | 
| absentee@example.com           | ミーティングを欠席しているメンバー                                 | 
| unexcused_absentee@example.com | ミーティングを無断欠席しているメンバー                             | 
| hibernated_member@example.com  | チーム開発を離脱しているメンバー                                   | 
| rookie_member@example.com      | チーム開発に参加してからまだミーティングが開催されていないメンバー | 

以下はフロントエンドエンジニアコース所属のメンバー。

| ユーザーのemail                | ユーザーの説明                                                     | 
| ------------------------------ | ------------------------------------------------------------------ | 
| front_end_member@example.com       | ミーティング昼の部に出席しているメンバー                           | 


## adminとしてログイン
上記の開発用ログインボタンを使ったログインでログインを行うと、必ずmemberとしてログインするようになっています*1。

そのため、adminとしてログインするにはGitHub認証でログインする必要があります。

1. GitHub OAth アプリを作成する

[Rails: Deviseを徹底理解する（2）応用編（翻訳）｜TechRacho by BPS株式会社](https://techracho.bpsinc.jp/hachi8833/2023_09_04/133454#create)を参考にOAthアプリを作成してください。
- Homepage URL : `http://localhost:3000/`
- Authorization callback URL : `http://localhost:3000/auth/github/callback`

アプリを作成後、secretsも作成する必要があります。

2. OAthアプリのIDとsecretsを環境変数に登録する

`.env`ファイルを作成し、1で作成したOAthアプリのIDとsecretsを以下のように記述してください。

```
AUTH_APP_ID=OAth_ID
AUTH_APP_SECRET=OAth_sectrets
```

3. 管理者としてログインしたいユーザーのメールアドレスを環境変数に登録する

ログインしたいユーザーのGitHubアカウントのメールアドレスを、以下のように`.env`ファイルに記述してください。
(`MACHIDA_EMAIL`または`KASSY_EMAIL`でも構いません)

ここで管理者用のメールアドレスを登録しておかないと、memberとしてログインしてしまうため注意してください。

```
AUTH_APP_ID=OAth_ID
AUTH_APP_SECRET=OAth_sectrets
KOMAGATA_EMAIL=github_account_email
```

4. アプリを起動し、`Railsエンジニアコースで登録`または`フロントエンドエンジニアコースで登録`のボタンをクリック

どちらのコースのボタンをクリックしても、管理者としてログイン可能です。

![8836E7B0-337D-4C30-AF50-CA42E605610B_4_5005_c](https://github.com/user-attachments/assets/baf9b28a-9512-4bce-a64f-7eba827419c9)


*1: ルーティング内でDeviseのスコープを指定しないとエラーになるため、`devise_scope :member do...end`でスコープをmemberに指定している

