# 競馬馬券ゲーム

実在した過去のJRAレース（2005〜2020年）の出馬表を見て、単勝・複勝を買って所持金を増やすゲームです。
所持金10,000円（ゲーム内マネー）からスタートし、ランダムに選ばれた10レースで勝負します。

## 構成

- `index.html` — ゲーム本体
- `data/index.json` — データパックの一覧
- `data/pack-01.json` 〜 `data/pack-32.json` — レースデータ（各100レース、年が混ざっています）

ゲームは開いた時にランダムなパックを1つ読み込み、その中から10レースを出題します。
データを増やす時はパックファイルを追加して `data/index.json` に追記してください。

## データ出典

Kaggle "JRA Horse Racing Dataset" (takamotoki), CC BY 4.0
https://www.kaggle.com/datasets/takamotoki/jra-horse-racing-dataset
（元データは netkeiba.com から取得されたものです）

着順・払戻は実データそのままです。複勝の払戻見込み表示は単勝オッズから算出した目安で、
精算は実際の複勝払戻で行います。
