---
title: "Netbirdを使って外出先Androidを自宅PC上のPaseoに繋げる話"
emoji: "🐦‍⬛"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Netbird", "claudecode", "paseo", "リモート開発", "AI Agent"]
published: false
---
# はじめに
皆さんはもうAI Agentを使ってバリバリ開発していることだと思います。
かくいう私も最近はclaude codeにタスクを投げっぱなしで開発を行っていて、最近外出先から自宅PCをWoLで起動、Android(Termux)からSSH接続してclaude codeにアクセスするためにNetbirdでVPNを組んだ次第です。（勉強のため後日記事にする予定）
そんな折、Twitterでこのようなポストを見かけ、導入してみたところ、既存のエージェントとのやり取りが見やすく整理され、またターミナルを開かずともエージェントとやり取りできるようになり、開発への取り掛かりやすさが向上しました。

https://x.com/supermomonga/status/2069310134543962144?ref_src=twsrc%5Etfw%7Ctwcamp%5Etweetembed%7Ctwterm%5E2069310134543962144%7Ctwgr%5Eca06fd691d6a87e5d82ef0664b5ade574ff00c60%7Ctwcon%5Es1_&ref_url=https%3A%2F%2Fembed.zenn.studio%2Ftweetzenn-embedded__74851a1dd6e93

![](/images/howto_connect_paseowithnetbird/paseo_app.png)

そのため、これを外出先でも使えるようにしようと思い、既存のNetbird VPNを利用して自宅PCのPaseoにAndroidのPaseoからアクセスするためにセットアップした手順を備忘録的に書きます。

# やったこと
実にシンプルです。
`C:\Users\<User>\.paseo` にある `config.json` に、Listenするアドレスを追記しただけです。
インストール後のconfigファイルは以下のようになっていると思います。
```json
{
  "version": 1,
  "daemon": {
    "listen": "127.0.0.1:6767",
    "mcp": {
      "injectIntoAgents": true
    },
    "cors": {
      "allowedOrigins": [
        "https://app.paseo.sh"
      ]
    },
    "relay": {
      "enabled": false
    }
  },
  "app": {
    "baseUrl": "https://app.paseo.sh"
  }
}
```
このうち `daemon.listen` の項目について、Netbirdで自宅PCに割り当てられているプライベートIPアドレスを追記してください。(見づらいですが、ホストにしたいピアの画像中赤下線にあるアドレスを用いてください)
![](/images/howto_connect_paseowithnetbird/netbird_show_ip.png)

```json
{
  "version": 1,
  "daemon": {
    "listen": "127.0.0.1:6767, 100.x.x.x:6767",
    "mcp": {
      "injectIntoAgents": true
    },
    "cors": {
      "allowedOrigins": [
        "https://app.paseo.sh"
      ]
    },
    "relay": {
      "enabled": false
    }
  },
  "app": {
    "baseUrl": "https://app.paseo.sh"
  }
}
```

あとは、AndroidにインストールしたPaseoからホストを追加を選び、追加したIPアドレスとポートを入力、任意のパスワードを設定して「接続」ボタンを押すことで、AndroidクライアントからPCクライアントへのアクセスが通ります。
![](/images/howto_connect_paseowithnetbird/paseo_add_host.jpg)
![](/images/howto_connect_paseowithnetbird/paseo_input_host.jpg)

# トラブルシューティング

## `Connection timed out...` と出る
以下の点を確認してみてください。

1. **Configファイルの保存とPaseoの再起動**
   `config.json` にNetBirdのIPアドレスを追記・保存したあと、**Paseo本体（またはデーモン）を再起動**しないと設定が反映されません。
2. **Windowsファイアウォールの設定**
   PC側のWindows Defender ファイアウォールで、`6767` 番ポートへの受信通信やPaseoの通信がブロックされているとタイムアウトします。
3. **IPアドレス・SSL設定の入力ミス**
   Android側の入力欄で、ホストにはIPアドレスのみ（`http://` やポート番号なし）を入力し、SSL/TLS設定はオフにしてください。

## Androidクライアント接続後、PCクライアント上で常に「再接続中」の表示が出る
`config.json` の `listen` から誤って `127.0.0.1:6767` を削除していないか確認してください。
Paseoのデスクトップアプリ（UI）は、起動時に裏側で動いている自分のデーモンへ `127.0.0.1:6767`（localhost）経由で接続しようとします。ここをNetBirdのIP（`100.x.x.x:6767`）のみに書き換えてしまうと、ローカル側の窓口が閉じてPC本体のアプリだけがデーモンを見失い、再接続をループしてしまいます。
`127.0.0.1:6767, 100.x.x.x:6767` のように両方記述して保存し、Paseoを再起動すると解消します。

# おわりに
この記事が誰かのお役に立てば幸いです。
間違い、疑問点等あればお気軽にコメントへお願いします。
