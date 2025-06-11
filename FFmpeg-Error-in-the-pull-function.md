エアチェック時に以下のようなエラーが出た。
```
[tls @ 0x616716a88840] Error in the pull function.
[tls @ 0x616716a88840] IO error: Connection timed out
```
与えているコマンドはこんな感じ。
```bash
ffmpeg -y -i <URL> -c copy 0611.m4a
```
必ず発生するわけではない。まれに、というところ。検索をしてみたところではCPU負荷が高まると出やすいとのこと。サーバーの負荷は数パーセント程度なので高いとは言えない。

FFmpegの[チケット7768](https://trac.ffmpeg.org/ticket/7768)が同じ問題を提起している。このチケットは長い間オープンだったが、以下のようなオプションが対策として提案されている。

```sh
ffmpeg -reconnect 1 -reconnect_at_eof 1 -reconnect_on_network_error 1
```