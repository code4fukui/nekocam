# nekocam
English README is here: [README.md](README.md)

nekocamは、WebSocketsを使ってウェブカメラの映像を共有するシンプルなアプリケーションです。

## 機能
- Denoランタイム上で動作する
- ウェブカメラの映像をWebSocketsで共有できる
- 複数のグループ作成により、個別の映像共有が可能
- クライアントは簡単な実装で映像を視聴できる

## 必要環境
- Deno

## 使い方

### サーバの起動
```sh
deno run -A server.js
```

### クライアントの利用
1. ウェブカメラの映像共有ページを開く: http://127.0.0.1:8000/cam.html#abc
2. 映像視聴ページを開く: http://127.0.0.1:8000/#abc

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
