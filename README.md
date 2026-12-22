# quiz-data

[bem130/quiz](https://github.com/bem130/quiz)用の問題JSONを収録する。

## 読み込み方法

アプリの「ユーザー・表示・問題一覧」→「問題一覧のURL」へ次のURLを入力し、「問題一覧を読み込む」を押す。

```text
https://bem130.github.io/quiz-data/entry-v3.json
```

GitHub Actionsが`main`へのpushでGitHub Pagesへ自動公開する。Raw URLからも読み込める。

```text
https://raw.githubusercontent.com/bem130/quiz-data/main/entry-v3.json
```

一覧ファイル名は`entry-v3.json`である。`entry.json`も同じ16種類を参照する互換用の入口として維持する。

## 収録内容と出題範囲

[全16ファイルの一覧を読み込む](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json)。全367問。下のリンクは同じ一覧から対象の出題範囲を選択する。

### 分野別演習（9ファイル・100問）

[地理62問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_country%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_product%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_country%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_product%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-trade-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22trade%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-cities-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22cities%5C%22%5D%22%5D)　[化学16問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-combustion-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22combustion%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-equilibrium-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22equilibrium%5C%22%5D%22%5D)　[物理8問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fphysics-fundamentals-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22fundamentals%5C%22%5D%22%5D)　[英語8問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fenglish-vocabulary-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22vocabulary%5C%22%5D%22%5D)　[数学6問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fmathematics-summation-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22summation%5C%22%5D%22%5D)

| ファイル | 内容 | 問題数 | 演習 |
|---|---|---:|---|
| [geography-agriculture-v3.json](./geography-agriculture-v3.json) | 地理　農業・畜産の世界第1位 | 24 | [品目から国](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_country%5C%22%5D%22%5D) / [国から品目](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_product%5C%22%5D%22%5D) |
| [geography-industry-v3.json](./geography-industry-v3.json) | 地理　鉱業・工業の世界第1位 | 20 | [品目から国](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_country%5C%22%5D%22%5D) / [国から品目](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_product%5C%22%5D%22%5D) |
| [geography-trade-v3.json](./geography-trade-v3.json) | 地理　各国の輸出品・国内の作物・統計の読み方 | 10 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-trade-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22trade%5C%22%5D%22%5D) |
| [geography-cities-v3.json](./geography-cities-v3.json) | 地理　首位都市と都市構造 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-cities-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22cities%5C%22%5D%22%5D) |
| [chemistry-combustion-v3.json](./chemistry-combustion-v3.json) | 化学　完全燃焼と元素分析 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-combustion-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22combustion%5C%22%5D%22%5D) |
| [chemistry-equilibrium-v3.json](./chemistry-equilibrium-v3.json) | 化学　分圧・気液平衡・弱酸と緩衝液 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-equilibrium-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22equilibrium%5C%22%5D%22%5D) |
| [physics-fundamentals-v3.json](./physics-fundamentals-v3.json) | 物理　条件から選ぶ基本法則 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fphysics-fundamentals-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22fundamentals%5C%22%5D%22%5D) |
| [english-vocabulary-v3.json](./english-vocabulary-v3.json) | 英語　文脈・品詞・感情の読み分け | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fenglish-vocabulary-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22vocabulary%5C%22%5D%22%5D) |
| [mathematics-summation-v3.json](./mathematics-summation-v3.json) | 数学　総和の導出と境界処理 | 6 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fmathematics-summation-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22summation%5C%22%5D%22%5D) |

農業と鉱工業では一つの統計を双方向に出題する。国から品目を選ぶときは、示された4候補のうち該当する1品目を選ぶ。解答後に上位3か国の比較図を示す。棒の長さは図ごとに最大値を基準とする。

農業は総務省統計局『世界の統計2026』の2023年値、鉱工業はUSGS、worldsteel、OICAの各資料に掲載された年次の値を使う。貿易額は世界銀行WITSの2023年の対世界輸出額をHS 6桁で比較する。統計の年次・単位と参照先は各題庫に記載した。架空の統計を使う設問はその旨を明記した。

化学の目標・打切時間は解答時間の目安であり、自動停止の設定には影響しない。解説の図は各JSON内のSVGで、代替テキストを付けた。

### 化学の論点別演習・糖類・アミノ酸（7ファイル・267問）

| ファイル | 内容 | 問題数 |
|---|---|---:|
| `chemistry-2017-2026-v3.json` | 2017–2026年の出題論点に基づく独自演習 | 137 |
| `amino-protein-detection-v3.json` | amino acid・proteinの検出反応 | 24 |
| `sugar-detection-v3.json` | 糖類の検出反応・加水分解・電子収支 | 24 |
| `sugar-names-v3.json` | 糖10種の構造と名称・双方向 | 20 |
| `amino-acid-names-v3.json` | 標準amino acid 20種の構造と名称・双方向 | 40 |
| `sugar-occurrence-v3.json` | 糖の含有・構成成分・生成源 | 10 |
| `sugar-hydrolysis-v3.json` | 二糖の基質・酵素・生成物 | 12 |

上表の7ファイルは計267問。構造式SVG、反応式、解説、出典は各JSONに収録する。名称問題の解説には語源、存在例、直接関連する反応・酵素も収録する。

糖の環構造・anomer・glycosidic結合にはHaworth投影式、鎖状構造・立体配置の比較にはFischer投影式を用いる。反応位置や結合位置の説明に必要な炭素番号を図に付記する。

Haworth図は下側を手前とする視点に揃え、奥側の環結合を細線、左右の手前へ向かう辺をwedge、最前の辺を太線で描く。図示の基準は[IUPAC ST-1.9](https://iupac.qmul.ac.uk/drawing/stereo.html#ST19)および[2-Carb-5.4・5.5](https://iupac.qmul.ac.uk/2carb/05.html)である。

名称問題では各糖・amino acidをtableの1行として、名前と構造を一対一に対応づける。`choice_from_entities`で他の行から選択肢を生成し、構造から名称、名称から構造の両方向を出題する。

含有問題は、蜂蜜のGlucose／Fructoseなどを`listkey`の正答集合として表す。二糖の酵素問題は1反応をtableの1行とし、酵素から基質、基質から酵素を出題する。生成物を問うpatternは各行の`productChoices`から4択を生成する。各穴埋めは`display: "inline"`を用い、pattern直下に解答欄を1個持つ。

`standalone-choice-v3.json`は通常の択一問題のサンプルとして残している。一覧には上記16種類を登録している。

## 更新

問題JSONを更新してpushした後、アプリの「更新」で再取得する。
一覧に追加する場合は、`entry-v3.json`と`entry.json`の`files`へ一覧ファイルからの相対パスを登録する。

```json
{
  "version": 3,
  "label": "問題集の名前",
  "files": ["./example-v3.json"]
}
```

各問題ファイルはアプリのv3スキーマを使用する。通常の択一問題では`display: "none"`、問題固有の選択肢では`choice_from_field`を使用する。
