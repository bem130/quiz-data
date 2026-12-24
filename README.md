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

一覧ファイル名は`entry-v3.json`である。`entry.json`も同じ42種類を参照する互換用の入口として維持する。

## 収録内容と出題範囲

[全42ファイルの一覧を読み込む](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json)。全655問。下のリンクは同じ一覧から対象の出題範囲を選択する。

### 化学の定性四択（17ファイル・224問）

試薬の役割を比較する16問から始め、金属の分離、有機抽出、気体の発生、酸化還元へ進める。数値計算をせずに、反応条件、生成物、現象、反応式を選ぶ。解答後に、各粒子が果たす役割と他の候補を除く根拠を確認できる。

| ファイル | 内容 | 問題数 | 演習 |
|---|---|---:|---|
| [chemistry-practice-roles-v3.json](./chemistry-practice-roles-v3.json) | 化学　試薬の役割を見分ける | 16 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-roles-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_roles%5C%22%5D%22%5D) |
| [chemistry-practice-analysis-v3.json](./chemistry-practice-analysis-v3.json) | 化学　金属の分離と定性分析 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-analysis-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_analysis%5C%22%5D%22%5D) |
| [chemistry-practice-extraction-v3.json](./chemistry-practice-extraction-v3.json) | 化学　弱酸遊離と有機層からの抽出 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-extraction-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_extraction%5C%22%5D%22%5D) |
| [chemistry-practice-gases-v3.json](./chemistry-practice-gases-v3.json) | 化学　気体の発生・洗浄・乾燥・捕集 | 16 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-gases-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_gases%5C%22%5D%22%5D) |
| [chemistry-practice-redox-v3.json](./chemistry-practice-redox-v3.json) | 化学　酸化剤と還元剤の選択 | 16 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-redox-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_redox%5C%22%5D%22%5D) |
| [chemistry-practice-identify-v3.json](./chemistry-practice-identify-v3.json) | 化学　有機構造の推定と立体異性 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-identify-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_identify%5C%22%5D%22%5D) |
| [chemistry-practice-acids-v3.json](./chemistry-practice-acids-v3.json) | 化学　酸と塩基の反応・気体の遊離 | 16 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-acids-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_acids%5C%22%5D%22%5D) |
| [chemistry-practice-complex-v3.json](./chemistry-practice-complex-v3.json) | 化学　沈澱の再溶解と錯イオン | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-complex-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_complex%5C%22%5D%22%5D) |
| [chemistry-practice-halogen-v3.json](./chemistry-practice-halogen-v3.json) | 化学　ハロゲンとヨウ素滴定 | 16 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-halogen-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_halogen%5C%22%5D%22%5D) |
| [chemistry-practice-solution-v3.json](./chemistry-practice-solution-v3.json) | 化学　気液平衡・溶液・コロイド | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-solution-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_solution%5C%22%5D%22%5D) |
| [chemistry-practice-equilibrium-v3.json](./chemistry-practice-equilibrium-v3.json) | 化学　平衡の移動と滴定操作 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-equilibrium-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_equilibrium%5C%22%5D%22%5D) |
| [chemistry-practice-cells-v3.json](./chemistry-practice-cells-v3.json) | 化学　電池と電気分解の反応 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-cells-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_cells%5C%22%5D%22%5D) |
| [chemistry-practice-organic-v3.json](./chemistry-practice-organic-v3.json) | 化学　官能基と有機反応の条件 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-organic-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_organic%5C%22%5D%22%5D) |
| [chemistry-practice-metals-v3.json](./chemistry-practice-metals-v3.json) | 化学　金属と化合物の性質 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-metals-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_metals%5C%22%5D%22%5D) |
| [chemistry-practice-energy-v3.json](./chemistry-practice-energy-v3.json) | 化学　反応熱・速度・物質の構造 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-energy-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_energy%5C%22%5D%22%5D) |
| [chemistry-practice-industry-v3.json](./chemistry-practice-industry-v3.json) | 化学　製錬と無機工業の工程 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_industry%5C%22%5D%22%5D) |
| [chemistry-practice-polymer-v3.json](./chemistry-practice-polymer-v3.json) | 化学　高分子・油脂・タンパク質 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-practice-polymer-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22chem_polymer%5C%22%5D%22%5D) |

### 分野別演習（18ファイル・164問）

[地理100問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_country%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_product%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_country%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_product%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-trade-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22trade%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-population-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22population%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-cities-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22cities%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-tourism-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22tourism%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-energy-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22energy%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-climate-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22climate%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-regions-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22regions%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-terrain-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22terrain%5C%22%5D%22%5D)　[地理の追加4分野40問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-tourism-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22tourism%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-energy-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22energy%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-climate-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22climate%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-population-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22population%5C%22%5D%22%5D)　[化学16問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-combustion-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22combustion%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-equilibrium-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22equilibrium%5C%22%5D%22%5D)　[物理8問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fphysics-fundamentals-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22fundamentals%5C%22%5D%22%5D)　[英語8問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fenglish-vocabulary-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22vocabulary%5C%22%5D%22%5D)　[数学6問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fmathematics-summation-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22summation%5C%22%5D%22%5D)

| ファイル | 内容 | 問題数 | 演習 |
|---|---|---:|---|
| [geography-agriculture-v3.json](./geography-agriculture-v3.json) | 地理　農業・畜産　産地と国内の生産構成 | 12 | [A](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_country%5C%22%5D%22%5D)・[B](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_product%5C%22%5D%22%5D) |
| [geography-industry-v3.json](./geography-industry-v3.json) | 地理　鉱工業　採掘・加工・海外生産 | 12 | [A](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_country%5C%22%5D%22%5D)・[B](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_product%5C%22%5D%22%5D) |
| [geography-trade-v3.json](./geography-trade-v3.json) | 地理　貿易・交通　相手国と輸送経路 | 10 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-trade-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22trade%5C%22%5D%22%5D) |
| [geography-population-v3.json](./geography-population-v3.json) | 地理　人口転換と人口移動 | 10 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-population-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22population%5C%22%5D%22%5D) |
| [geography-cities-v3.json](./geography-cities-v3.json) | 地理　都市化率・都市圏・土地利用 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-cities-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22cities%5C%22%5D%22%5D) |
| [geography-tourism-v3.json](./geography-tourism-v3.json) | 地理　観光　訪問者数・宿泊・消費 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-tourism-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22tourism%5C%22%5D%22%5D) |
| [geography-energy-v3.json](./geography-energy-v3.json) | 地理　エネルギー　電源構成・資源輸送 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-energy-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22energy%5C%22%5D%22%5D) |
| [geography-climate-v3.json](./geography-climate-v3.json) | 地理　気候・植生　季節性と農業用水 | 10 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-climate-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22climate%5C%22%5D%22%5D) |
| [geography-regions-v3.json](./geography-regions-v3.json) | 地理　地誌　歴史・民族・国際関係 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-regions-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22regions%5C%22%5D%22%5D) |
| [geography-terrain-v3.json](./geography-terrain-v3.json) | 地理　地形・地域調査　防災と土地利用 | 10 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-terrain-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22terrain%5C%22%5D%22%5D) |
| [chemistry-combustion-v3.json](./chemistry-combustion-v3.json) | 化学　完全燃焼と元素分析 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-combustion-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22combustion%5C%22%5D%22%5D) |
| [chemistry-equilibrium-v3.json](./chemistry-equilibrium-v3.json) | 化学　分圧・気液平衡・弱酸と緩衝液 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-equilibrium-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22equilibrium%5C%22%5D%22%5D) |
| [chemistry-acid-gases-v3.json](./chemistry-acid-gases-v3.json) | 化学　気体発生と酸塩基反応 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-acid-gases-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22acid_gases%5C%22%5D%22%5D) |
| [chemistry-redox-steps-v3.json](./chemistry-redox-steps-v3.json) | 化学　酸化還元の見分け方と半反応式 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-redox-steps-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22redox_steps%5C%22%5D%22%5D) |
| [chemistry-metal-reactions-v3.json](./chemistry-metal-reactions-v3.json) | 化学　金属の分離・電池・電気分解 | 10 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-metal-reactions-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22metal_reactions%5C%22%5D%22%5D) |
| [physics-fundamentals-v3.json](./physics-fundamentals-v3.json) | 物理　条件から選ぶ基本法則 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fphysics-fundamentals-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22fundamentals%5C%22%5D%22%5D) |
| [english-vocabulary-v3.json](./english-vocabulary-v3.json) | 英語　文脈・品詞・感情の読み分け | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fenglish-vocabulary-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22vocabulary%5C%22%5D%22%5D) |
| [mathematics-summation-v3.json](./mathematics-summation-v3.json) | 数学　総和の導出と境界処理 | 6 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fmathematics-summation-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22summation%5C%22%5D%22%5D) |

### 地理の学習範囲

地理は10分野100問。全問四択で、解答後に判別の根拠と参考資料を表示する。例えば、鉄鉱石と液化天然ガスの輸入統計では、共通する供給国のほかにどの国が上位に入るかを比較する。

- 農業・鉱工業のAとBには異なる設問を収録した。両方を含む地理一括リンクを上に掲載している。
- 人口、都市、観光、エネルギー、貿易では総量・比率・集計範囲を比較する。仮想値や模式図にはその旨を記した。
- 地誌では植民地支配と文化、民族と宗教、国境、国際組織を扱う。気候と地形では雨温図や断面図から水利用・土地利用を考える。

従来の8ファイルのURLと出題パターンIDを維持し、行IDは更新した。以前に保存した範囲には新設した地誌と地形の2分野は含まれない。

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

`standalone-choice-v3.json`は通常の択一問題のサンプルとして残している。一覧には上記42種類を登録している。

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
