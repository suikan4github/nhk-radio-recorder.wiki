ffmpegでらじるらじるの聴き逃しを録音する場合は、`-http_seekable 0`を引数の冒頭に付ける。これがないとエラー終了する。
```sh
ffmpeg -http_seekable 0 -i https://vod-stream.nhk.jp/radioondemand/r/983PKQPYN7/s/stream_983PKQPYN7_846fe49a854633335c18d1203c27d8a9/index.m3u8 -c copy 0611.m4a
```
ライブストリーミングの録音には不要。