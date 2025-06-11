Welcome to the nhk-radio-recorder wiki!

## URL Memo
- [falconblog 【2024年6月URL変更対応版】NHKらじるらじる聴き逃し番組の一覧表プログラム(python)](https://falconblog.org/nhk-radiru-bangumi-renewal/)
- [らじるらじる聴き逃し新着JSON](https://www.nhk.or.jp/radio-api/app/v1/web/ondemand/corners/new_arrivals)
- [まいにち中国語聴き逃しJSON](https://www.nhk.or.jp/radio-api/app/v1/web/ondemand/corners/new_arrivals)

## FFMPEGメモ
ffmpegでらじるらじるの聴き逃しを録音するには、`-http_seekable 0`を引数の冒頭に付ける。これがないとエラー終了する。
```sh
ffmpeg -http_seekable 0 -i https://vod-stream.nhk.jp/radioondemand/r/983PKQPYN7/s/stream_983PKQPYN7_846fe49a854633335c18d1203c27d8a9/index.m3u8 -c copy 0611.m4a
```
ライブストリーミングの録音には不要。