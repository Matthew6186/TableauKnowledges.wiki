# Q.

- ![エラー画像]("https://github.com/Matthew6186/TableauKnowledges/wiki/imgaes/20220130_001.gif")

- .tdsxファイルをTableauPublicで開こうとすると、エラーメッセージが表示されて読み込めない
- 3.HandsOn-IntermediateIで必要な「サンプル - スーパーストア - メーカー情報.tdsx」が読み込めず、Ordが進められない

https://twitter.com/yhds19/status/1241556043244552193

# A.

- tdsxファイルの実態はzipなので、以下の操作でデータを取り出すことが可能
  1. ファイルの拡張子を「.tdsx」から「.zip」に変更する
  2. zip解凍ソフトで解凍する→たぶん成功する
  3. 解凍されてできたフォルダの中から、必要なデータ（xls形式など）を探し出し取り出す

https://twitter.com/ishiaki_tab/status/1241739182768152576