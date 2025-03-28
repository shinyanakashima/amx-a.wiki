Dockerコンテナにより、[法務省地図XMLアダプトプロジェクト](https://github.com/amx-project/a)のRakefileを実行する。

- XMLファイルをGeoJSON形式に変換
  - ※GeoJSONでファイルを入手すればこのステップは不要
- tippecanoeにより、GeoJSONをベクトルタイルに変換
- tile-joinにより、#{pref}-fude.mbtilesと#{pref}-daihyo.mbtilesという2つのタイルセットを統合（#{pref}.mbtiles）
- `pmtiles convert a.mbtiles a.pmtiles`により、mbtilesからpmtilesに変換

### Rakefileのtask
Rakefileには5つのタスクが定義されている。
- mbtiles
- pmtiles
- style
- host
- rebuild

#### mbtiles
データをストリームとして出力し、その後 tippecanoe に渡してdaihyo, fudeタイルを生成。
その際にstream.rbを呼び出し、さらに`to_geojson.rb`を呼び出す。
👉ここで`mojxml2geojson`が必要。
https://github.com/amx-project/a/blob/main/stream.rb

#### pmtiles
.mbtiles を .pmtiles に変換。rubyスクリプト呼び出しは無し。

#### style
charites を使用して style.yml から style.json をビルド。rubyスクリプト呼び出しは無し。

#### host
budo を使ってローカルサーバーをホストする。rubyスクリプト呼び出しは無し。

#### rebuild
echo コマンドで files を表示。rubyスクリプト呼び出しは無し。
