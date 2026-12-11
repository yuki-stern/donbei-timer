# どん兵衛タイマー

どん兵衛の種類をボタンや画像カードで選んで、待ち時間が終わったら音声メッセージで声をかける Muse 用カスタムスキルです。

## できること

- 「どん兵衛食べる」と言うと、種類をボタン形式で選べます
- `picker.html` では、パッケージ風の選択カードを押して種類を選べます
- 種類ごとに待ち時間を自動で切り替えます
- 時間になると、短い音声メッセージを送ります。音声が使えない環境では文字で知らせます

## 種類別待ち時間

| 種類 | 待ち時間 |
| --- | ---: |
| きつねうどん | 5分 |
| カレーうどん | 5分 |
| 肉うどん | 5分 |
| 鬼かき揚げうどん | 5分 |
| 天ぷらそば | 3分 |
| 鴨だしそば | 3分 |
| 最強きつねうどん | 8分 |
| 最強かき揚げそば | 5分 |
| 最強鴨だしそば | 5分 |
| クラシックきつねうどん | 5分 |
| クラシック天ぷらそば | 5分 |

待ち時間は目安です。リニューアルや限定品では変わる場合があるため、必ず手元のパッケージ表示を優先してください。

## 使い方

1. このフォルダを `~/workspace/custom-skills/donbei_timer/` に置きます
2. Muse に「どん兵衛食べるわ」と伝えます
3. ボタン、または `picker.html` の画像カードで種類を選びます
4. お湯を入れたら開始し、待ち時間後に音声メッセージが届きます

## 画像について

初期同梱の `assets/*.svg` は、公式パッケージを模写しないオリジナルの選択カードです。

自分で撮影したパッケージ写真を使いたい場合は、`assets/` に画像を置き、`variants.json` の `image` をそのファイル名へ変更してください。公式パッケージ画像、ロゴ、キャラクター画像は、権利者の許諾がない限り同梱や再配布をしないでください。

## 必要なもの

- Muse（カスタムスキルが使える環境）
- スケジュール実行（cron）と追跡項目が使えること
- 音声メッセージには spoken_audio スキル。無くても文字通知で動きます

## ファイル

- `SKILL.md` — スキル本体の手順
- `skill.yaml` — スキルの名前・説明などのメタデータ
- `variants.json` — 種類、待ち時間、カード画像の一覧
- `picker.html` — 画像カードで選べるピッカー
- `assets/` — オリジナル選択カード画像
- `README.md` — この説明

## どん兵衛各種リンク #PR

楽天市場で探すリンクです（アフィリエイトリンクを含みます）。

- [きつねうどん（5分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E3%2581%258D%25E3%2581%25A4%25E3%2581%25AD%25E3%2581%2586%25E3%2581%25A9%25E3%2582%2593%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [天ぷらそば（3分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E5%25A4%25A9%25E3%2581%25B7%25E3%2582%2589%25E3%2581%259D%25E3%2581%25B0%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [カレーうどん（5分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E3%2582%25AB%25E3%2583%25AC%25E3%2583%25BC%25E3%2581%2586%25E3%2581%25A9%25E3%2582%2593%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [肉うどん（5分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E8%2582%2589%25E3%2581%2586%25E3%2581%25A9%25E3%2582%2593%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [鬼かき揚げうどん（5分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E9%25AC%25BC%25E3%2581%258B%25E3%2581%258D%25E6%258F%259A%25E3%2581%2592%25E3%2581%2586%25E3%2581%25A9%25E3%2582%2593%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [鴨だしそば（3分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E9%25B4%25A8%25E3%2581%25A0%25E3%2581%2597%25E3%2581%259D%25E3%2581%25B0%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [最強きつねうどん（8分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E6%259C%2580%25E5%25BC%25B7%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E3%2581%258D%25E3%2581%25A4%25E3%2581%25AD%25E3%2581%2586%25E3%2581%25A9%25E3%2582%2593%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [最強かき揚げそば（5分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E6%259C%2580%25E5%25BC%25B7%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E3%2581%258B%25E3%2581%258D%25E6%258F%259A%25E3%2581%2592%25E3%2581%259D%25E3%2581%25B0%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [最強鴨だしそば（5分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E6%259C%2580%25E5%25BC%25B7%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E9%25B4%25A8%25E3%2581%25A0%25E3%2581%2597%25E3%2581%259D%25E3%2581%25B0%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [クラシックきつねうどん（5分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E3%2582%25AF%25E3%2583%25A9%25E3%2582%25B7%25E3%2583%2583%25E3%2582%25AF%2520%25E3%2581%258D%25E3%2581%25A4%25E3%2581%25AD%25E3%2581%2586%25E3%2581%25A9%25E3%2582%2593%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)
- [クラシック天ぷらそば（5分）](https://hb.afl.rakuten.co.jp/hgc/57c77fba.35f372eb.57c77fbb.d7a83bae/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2F%25E3%2581%25A9%25E3%2582%2593%25E5%2585%25B5%25E8%25A1%259B%2520%25E3%2582%25AF%25E3%2583%25A9%25E3%2582%25B7%25E3%2583%2583%25E3%2582%25AF%2520%25E5%25A4%25A9%25E3%2581%25B7%25E3%2582%2589%25E3%2581%259D%25E3%2581%25B0%2F&link_type=text&ut=eyJwYWdlIjoidXJsIiwidHlwZSI6InRleHQiLCJjb2wiOjF9)

## 注意

- 本スキルは非公式の個人制作物です。日清食品および「どん兵衛」ブランドとは関係ありません
- 個人名や個人情報は含みません。呼びかけに名前を入れたい場合は、利用者自身の設定で追加してください
- ライセンスは公開時に作者が決めてください
