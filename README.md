# 透析患者 災害時連絡PWA

災害時に、透析患者が病院・家族・災害用伝言ダイヤル171・web171へすぐアクセスするためのスマホ向けPWAです。

## 特徴

- HTML/CSS/JavaScriptだけで動作
- スマホ縦画面向け
- 入力情報はlocalStorageで端末内保存
- 外部サーバーへ個人情報を送信しません
- オフラインでも保存済み情報を表示
- GitHub Pagesなどの静的ホスティングで公開可能

## GitHub Pagesで使うファイル

- `index.html`
- `manifest.json`
- `service-worker.js`
- `icon.svg`

`dev-server.cjs` はローカル確認用です。
