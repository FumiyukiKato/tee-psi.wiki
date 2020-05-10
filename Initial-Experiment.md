## Datasize Limitation?
Available SGX memory size is 96MB.

Geohash data is an eight-digit hexadecimal number. (= 9B including `\n`)

96MB = 9B * 10e+7 = Geohash * 10000000 (10 million)

### experiment
##### Data Generator
```
$ python script/geohash_data_generator.py --num X --mode order
```
##### result

Relative values are important because they include a lot of communication time (proportional to the data).
More including some useless logs and data encryption.

|server data size|client data size|PSI time[ms]|Total time [ms]|
|---|---|---|---|
|100|100|0|2100|
|5000|100|1|2056|
|10000|100|1|2000|
|10000|1000|5|4448|
|100|5000|8|14000|
|5000|5000|15|14000|



PSI execution time is 0~20ms, very fast in this magnitude.

今のところSGXにデータをアップロードするところがボトルネックになっている． 一度に確保できるメモリの大きさに限界がありそうで，Rustのベクタのメモリの確保が行われるタイミングで比較的大きなメモリ確保が起こると落ちる．なんか工夫したらもっと使えるような気はする

一度に確保しないようにデータを分解して持つみたいにすればいける？
具体的にどの程度のメモリ確保で落ちるのかを書いてある文献歯ある？ 見た感じ大体280000バイトくらいで落ちる．別の要因の可能性もめちゃ高いので要調査．

色々な実行時エラーが起こってフルに使い切ることができていないけど，50MBくらいのデータなら可能？
50MB ÷ 1データ32bytes = 50000000/32 = 150万行くらいがマックスかなという感じどのくらい時間がかかるかはちょっと確認してみない分からないけど，アルゴリズム的には`O(N_s*logN_l)`なのでそんなに遅くはならないはずと思っている


5/10 追記
ロードデータの限界を突破した

|server data size|client data size|PSI time[ms]|Total time [ms]|
|---|---|---|---|
|1000000|1000|11|2500|

読み通り，サーバ側のデータ量が多くてもほとんど影響なしだった