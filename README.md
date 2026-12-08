# 放射線治療における医用画像の利活用（受講者用）

大学院前期課程（放射線学専攻）「放射線治療物理学特論演習」の受講者用ページです。
**日程**：1日目（講義）2026年12月1日（火）、2日目（演習）12月8日（火）、いずれも 18:00〜20:50（Zoom）。

2日目の演習は Google Colaboratory（ブラウザだけで使えます）で行い、**プログラミングの経験は必要ありません**。

**Google アカウントが必要です**（Colab の利用と、ノートの保存に使います）。お持ちでない方は、1日目の最後の時間にその場で作成できます。

## 1日目のはじめに

1. Google アカウントでログインした Chrome・Edge・Firefox・Safari のいずれかを用意します。
2. [ワークシート](worksheet/ワークシート.xlsx)をダウンロードし（ページ右上の「↓」ボタン）、最初のシートに氏名を書きます。1日目の講義から使います。
3. [配布資料](docs/handout/配布資料.pdf)をダウンロードし、両日とも手元（画面）に置きます。

## 1日目の最後に（15分ほど）

1. 下の表の「00 Colab の使い方」を押します（Colab で開きます）。
2. メニューの「ファイル」→「ドライブにコピーを保存」を押します。
3. 最初の灰色のセル（準備セル）の ▶ を押し、「準備ができました」と表示されれば完了です。

うまくいかないときは、画面に出た赤い文字の最後の1行を Zoom のチャットに貼ってください。

## ノートブック

演習1〜4のノートは、**2日目の当日に**同じ手順（表のノート名を押す → ドライブにコピーを保存）で開きます。

| ノート | 内容 | 時間 |
| --- | --- | --- |
| [00 Colab の使い方](https://colab.research.google.com/github/tkmd94/tmu-rtphysics-seminar-2026-imaging/blob/main/notebooks/00_Colab%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9.ipynb) | セルの実行、スライダー、やり直し方 | 1日目の最後にその場で |
| [01 DICOM の中身と座標](https://colab.research.google.com/github/tkmd94/tmu-rtphysics-seminar-2026-imaging/blob/main/notebooks/01_DICOM%E3%81%AE%E4%B8%AD%E8%BA%AB%E3%81%A8%E5%BA%A7%E6%A8%99.ipynb) | タグ、CT 値への変換、画素位置から患者座標（mm）、WL/WW、匿名化 | 40分 |
| [02 体積と3断面](https://colab.research.google.com/github/tkmd94/tmu-rtphysics-seminar-2026-imaging/blob/main/notebooks/02_%E4%BD%93%E7%A9%8D%E3%81%A83%E6%96%AD%E9%9D%A2.ipynb) | スライスの並べ替え、スライス間隔、mm 単位の3断面表示 | 25分 |
| [03 DICOM RT と DVH](https://colab.research.google.com/github/tkmd94/tmu-rtphysics-seminar-2026-imaging/blob/main/notebooks/03_DICOM_RT%E3%81%A8DVH.ipynb) | RT Structure Set・RT Dose の中身、線量の重ね表示、DVH と D95% など | 35分 |
| [04 位置合わせと精度評価](https://colab.research.google.com/github/tkmd94/tmu-rtphysics-seminar-2026-imaging/blob/main/notebooks/04_%E4%BD%8D%E7%BD%AE%E5%90%88%E3%82%8F%E3%81%9B%E3%81%A8%E7%B2%BE%E5%BA%A6%E8%A9%95%E4%BE%A1.ipynb) | 手動と自動の剛体位置合わせ、MI と MSE、初期位置・多重解像度・ノイズと TRE、DIR（発展） | 40分 |

## 演習4の担当（A〜F）

演習4では、条件を6つに分けて、一人が1つずつ試します。自分の担当は、2日目の最初に名簿順で伝えます（Zoom のチャットに表を貼ります）。ワークシートの「はじめに」の「演習4の担当」欄に書いてください。

| 担当 | 変える条件 | 試す値 | 回数 |
| --- | --- | --- | --- |
| A | 類似度（MI と MSE） | 初期ずれ 0 mm・15 mm のそれぞれで両方 | 4回 |
| B | 初期ずれ | 0・15・30 mm | 3回 |
| C | 初期回転 | 0°・10°・25° | 3回 |
| D | 多重解像度（あり・なし） | 初期ずれ 0 mm・15 mm のそれぞれで両方 | 4回 |
| E | ノイズ | 0・150・300 | 3回 |
| F | サンプリング割合 | 0.01・0.05・0.2・0.5 | 4回 |

担当の条件以外は、ノートのはじめの値のままにします。

## 課題の提出

課題の提出期限は **2026年12月15日（火）23:59** です。次の Google フォームから提出してください。**学籍番号**を入力し、記入した**ワークシート**（Excel ファイル）を添付します。

- [課題提出用フォーム](https://docs.google.com/forms/d/e/1FAIpQLSddYrLCzGd7J-li_I78avddkkFva2GNyi2ryAsMZF9n9yT5AA/viewform?usp=header)

## 配布資料と予備資料

- [配布資料（A4・3ページ）](docs/handout/配布資料.pdf)：CT 値と WL/WW、座標の式、DICOM タグ早見表、DVH の指標、位置合わせの部品、評価指標、用語集、文献一覧。
- [1日目の講義スライド（PDF）](docs/slides/1日目スライド.pdf)：講義で映したスライドです。
- [予備資料（backup/）](backup/)：演習1〜4を実行済みの状態で保存した HTML と PDF です。Colab が使えないときは、これを見ながら問いに答えてください。

## 使うデータ

演習で使う画像（CT・MR・RT Structure Set・RT Dose）は、計算で作った頭頸部ファントムで、実在の患者のデータではありません。各自の Colab の中で作られます。
