ffmpegでらじるらじるの聴き逃しを録音する場合は、`-http_seekable 0`を引数の冒頭に付ける。これがないとエラー終了する。
```sh
ffmpeg -http_seekable 0 -i https://vod-stream.nhk.jp/radioondemand/r/983PKQPYN7/s/stream_983PKQPYN7_846fe49a854633335c18d1203c27d8a9/index.m3u8 -c copy 0611.m4a
```
URLとファイルの書き換えが面倒なら以下のコードを実行
```sh
ffmpeg -http_seekable 0 -i ${M3U8_URL} -c copy ${M4A_FILE}
```
URLは例えば以下かから。
- [まいにち中国語聴き逃し](https://www.nhk.or.jp/radio-api/app/v1/web/ondemand/series?site_id=983PKQPYN7&corner_site_id=01)
- [カルチャーラジオ 漢詩を読む](https://www.nhk.or.jp/radio-api/app/v1/web/ondemand/series?site_id=YVW32ZL75Z&corner_site_id=01)

他の番組については上記2番組のURLのsite_idを[らじるらじる聴き逃し新着JSON](https://www.nhk.or.jp/radio-api/app/v1/web/ondemand/corners/new_arrivals)のsite_idで置き換え。