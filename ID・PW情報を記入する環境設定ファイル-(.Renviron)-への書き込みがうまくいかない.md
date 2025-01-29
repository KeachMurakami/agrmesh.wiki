### 質問@Slack (2024-11-07)

Rstudioにおいて、以下のREADMEを読みながら、agrmeshのインストールを実施しています。
このパッケージを利用するにあたり、パスワードの更新方法について教えていただきたいことがあります。
READMEの途中、「初回読み込み時に環境設定ファイル (.Renviron) が開かれます。」とありましたが、
この動作が生じなかったので過去に一度インストールしていたかも知れません。
そのままプロセスを進めていたところ、以下のようなエラーが表示されました。

```
...
:インフォメーション: WELCOME to R-AMGSDS interface (ver.0.0.1.5)
:インフォメーション: 農研機構は、（中略）...
☐ Modify /Users/XXX/.Renviron.
☐ Restart R for changes to take effect.
:x_黒太字: Incorrect USERID and/or PASSWORD/
  Use correct `amgsds_id` and `amgsds_pw`.
☐ Modify /Users/XXX/.Renviron.
☐ Restart R for changes to take effect.
Warning message:
Failed to open 'https://:@amd.rd.naro.go.jp/opendap/AMD/': The requested URL returned error: 401
```

おそらくアカウントを更新した際、パスワードも変わったことから認証されていない状態だと思われます。
このパスワードを再度更新する方法はありますでしょうか？
Rstudio、またはRの設定画面（option等）も探していますが、該当箇所を見つけることができませんでした。
なお、Warning messageに表示されているURLは、別途コピペすることでアクセスでき、その際に最新のIDとパスワードを入力したところ、無事に認証されています。ただ、その後も、`library(agrmesh)`を入力後、同じエラーが表示されています。


### 回答

とくにR関連の環境設定をいじっていなければ、認証エラー時に`/Users/XXX/.Renviron` が自動的に開かれているかと思います。該当ファイルの `amgsds_id`と`amgsds_pw` にご自身のID/PWをご記入ください。添付画像のような感じです。
もし自動で開かれない場合は、
`usethis::edit_r_environ()`で開けるかと思います。
