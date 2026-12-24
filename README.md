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

一覧ファイル名は`entry-v3.json`である。`entry.json`も同じ40種類を参照する互換用の入口として維持する。

## 収録内容と出題範囲

[全40ファイルの一覧を読み込む](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json)。全657問。下のリンクは同じ一覧から対象の出題範囲を選択する。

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

### 分野別演習（16ファイル・166問）

[地理102問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_country%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_product%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_country%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_product%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-trade-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22trade%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-cities-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22cities%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-tourism-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22tourism%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-energy-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22energy%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-climate-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22climate%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-population-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22population%5C%22%5D%22%5D)　[地理の追加4分野40問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-tourism-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22tourism%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-energy-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22energy%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-climate-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22climate%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-population-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22population%5C%22%5D%22%5D)　[化学16問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-combustion-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22combustion%5C%22%5D%22%2C%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-equilibrium-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22equilibrium%5C%22%5D%22%5D)　[物理8問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fphysics-fundamentals-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22fundamentals%5C%22%5D%22%5D)　[英語8問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fenglish-vocabulary-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22vocabulary%5C%22%5D%22%5D)　[数学6問](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fmathematics-summation-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22summation%5C%22%5D%22%5D)

| ファイル | 内容 | 問題数 | 演習 |
|---|---|---:|---|
| [geography-agriculture-v3.json](./geography-agriculture-v3.json) | 地理　農業・畜産の世界首位と栽培条件 | 24 | [品目から国](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_country%5C%22%5D%22%5D) / [国から品目](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-agriculture-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ag_product%5C%22%5D%22%5D) |
| [geography-industry-v3.json](./geography-industry-v3.json) | 地理　鉱工業の世界首位と立地・生産工程 | 20 | [品目から国](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_country%5C%22%5D%22%5D) / [国から品目](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-industry-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22ind_product%5C%22%5D%22%5D) |
| [geography-trade-v3.json](./geography-trade-v3.json) | 地理　貿易・国内生産と統計の比較 | 10 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-trade-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22trade%5C%22%5D%22%5D) |
| [geography-cities-v3.json](./geography-cities-v3.json) | 地理　都市体系・首位性と都市内部の変化 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-cities-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22cities%5C%22%5D%22%5D) |
| [geography-tourism-v3.json](./geography-tourism-v3.json) | 地理　観光の流動・季節性・地域への影響 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-tourism-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22tourism%5C%22%5D%22%5D) |
| [geography-energy-v3.json](./geography-energy-v3.json) | 地理　エネルギー資源・電源構成・輸送 | 12 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-energy-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22energy%5C%22%5D%22%5D) |
| [geography-climate-v3.json](./geography-climate-v3.json) | 地理　雨温図・季節風と農業用水 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-climate-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22climate%5C%22%5D%22%5D) |
| [geography-population-v3.json](./geography-population-v3.json) | 地理　人口転換・年齢構成・人口移動 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fgeography-population-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22population%5C%22%5D%22%5D) |
| [chemistry-combustion-v3.json](./chemistry-combustion-v3.json) | 化学　完全燃焼と元素分析 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-combustion-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22combustion%5C%22%5D%22%5D) |
| [chemistry-equilibrium-v3.json](./chemistry-equilibrium-v3.json) | 化学　分圧・気液平衡・弱酸と緩衝液 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-equilibrium-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22equilibrium%5C%22%5D%22%5D) |
| [chemistry-acid-gases-v3.json](./chemistry-acid-gases-v3.json) | 化学　気体発生と酸塩基反応 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-acid-gases-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22acid_gases%5C%22%5D%22%5D) |
| [chemistry-redox-steps-v3.json](./chemistry-redox-steps-v3.json) | 化学　酸化還元の見分け方と半反応式 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-redox-steps-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22redox_steps%5C%22%5D%22%5D) |
| [chemistry-metal-reactions-v3.json](./chemistry-metal-reactions-v3.json) | 化学　金属の分離・電池・電気分解 | 10 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fchemistry-metal-reactions-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22metal_reactions%5C%22%5D%22%5D) |
| [physics-fundamentals-v3.json](./physics-fundamentals-v3.json) | 物理　条件から選ぶ基本法則 | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fphysics-fundamentals-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22fundamentals%5C%22%5D%22%5D) |
| [english-vocabulary-v3.json](./english-vocabulary-v3.json) | 英語　文脈・品詞・感情の読み分け | 8 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fenglish-vocabulary-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22vocabulary%5C%22%5D%22%5D) |
| [mathematics-summation-v3.json](./mathematics-summation-v3.json) | 数学　総和の導出と境界処理 | 6 | [開く](https://bem130.github.io/quiz/?entry=https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fentry-v3.json&scope=%5B%22%5B%5C%22pattern%5C%22%2C%5C%22%5B%5C%5C%5C%22remote%5C%5C%5C%22%2C%5C%5C%5C%22https%3A%2F%2Fbem130.github.io%2Fquiz-data%2Fmathematics-summation-v3.json%5C%5C%5C%22%5D%5C%22%2C%5C%22summation%5C%22%5D%22%5D) |

### 地理の学習範囲

地理は8ファイル・102問。農業と鉱工業には、産地や統計の特徴から国を選ぶ問題と、上位国の組合せや生産工程から品目・指標を選ぶ問題がある。国名と品目の対応に加え、異なる統計で共通する特徴と、候補を区別できる条件を解説する。

- 貿易と観光では、国内順位と世界順位、輸出量と輸出比率、訪問者数と消費額を比較する。
- エネルギーでは、発電量と電源構成、産出国と輸入国、供給元と輸送経路を区別する。
- 気候では、5地点の月別平年値を雨温図で読み、半球と季節の対応や農業用水を考える。
- 都市と人口では、首位都市の人口と国内での突出度、年齢構成、自然増減と社会増減を読み分ける。

数値は各問に記した年次と資料の公表時点に基づく。農業は総務省統計局『世界の統計2026』表4-3の2023年値、鉱工業はUSGS、worldsteel、OICAの各資料を使う。貿易品は世界銀行WITSの2023年の対世界輸出額をHS 6桁で比較する。観光・エネルギー・気候・人口の主な資料は観光庁、Eurostat、資源エネルギー庁、気象庁、総務省統計局、国連、世界銀行。仮想の資料や模式図は実際の統計と区別している。図表は設問に合わせて作成したSVGで、代替テキストを付けた。棒グラフと雨温図の軸の範囲は図ごとに異なる。

従来の地理4ファイルのURLと出題パターンのIDは維持している。更新前に共有された出題範囲には新しい4ファイルは含まれない。全8分野を出題するには上の「地理102問」を選ぶ。

気体発生・酸化還元・金属の3セットは、紙とペンを使わずに反応式、生成物、観察結果を判断する四択演習である。係数の導出は解答後に示す。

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

`standalone-choice-v3.json`は通常の択一問題のサンプルとして残している。一覧には上記40種類を登録している。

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
