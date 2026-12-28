# BioPaperViz

論文の DOI、PMID、PDF から、実験手順や研究結果の模式図を作るためのスキルです。呼び出し名は `$biopaperviz` です。

[English](README.md) · [スキル本体](skills/biopaperviz/SKILL.md)

## 作図例｜マウス脳血管からアストロサイト終足を分離し、プロテオームを解析する

![マウス脳血管の単離、血管周囲アストロサイト終足の精製、3画分の比較プロテオーム解析](examples/pv-aef.png)

原著のSTAR Methodsと図1〜4をもとに、BioPaperVizと画像生成AIで新たに作成した模式図です。**a** は終足が付着した血管（B0）の単離、**b** はメッシュ上に残る血管（B1）と通過液に含まれる終足の分離、**c** は質量分析で個別に比較した3画分を示します。スペクトルは説明用です。

### 原著論文

**[Heterogeneity of perivascular astrocyte endfeet depending on vascular regions in the mouse brain](https://doi.org/10.1016/j.isci.2023.108010)**

Takeshi Kameyama, Muneaki Miyata, Hajime Shiotani, Jun Adachi, Soichiro Kakuta, Yasuo Uchiyama, Kiyohito Mizutani & Yoshimi Takai. *iScience* **26**(10), 108010 (2023).

[DOI 10.1016/j.isci.2023.108010](https://doi.org/10.1016/j.isci.2023.108010) · [PubMed 37829206](https://pubmed.ncbi.nlm.nih.gov/37829206/) · [PMC10565786](https://pmc.ncbi.nlm.nih.gov/articles/PMC10565786/)

### 作図を試すためのプロンプト

```text
$biopaperviz
10.1016/j.isci.2023.108010
MethodsをNature Reviews風に描いて。
```

作図例に近づけるには、次の指示を追加してください。

> 血管の単離、終足の精製、プロテオーム解析を3段の模式図にしてください。メッシュ上に残るものと通過するものを区別し、質量分析に用いた3試料を明記してください。ラベルは英語で、フォントはHelveticaを使ってください。

## 導入方法

1. [ZIPをダウンロード](https://github.com/kameluke/BioPaperViz/archive/refs/heads/main.zip)して展開します。
2. 内容を確認し、`skills/biopaperviz` フォルダを丸ごと、Codexのプロジェクト内の `.agents/skills/biopaperviz` に配置します。複数のプロジェクトで使う場合は `~/.agents/skills/biopaperviz` に配置します。
3. 新しいチャットでスキルを呼び出します。スキル登録が使えない場合は、`SKILL.md` を会話に添付し、その手順に従うよう依頼できます。

## 使い方

`$biopaperviz` に続けて論文の識別子または添付資料、想定読者、図の種類、伝えたい内容、ラベルの言語、出力形式を指定してください。

## 出力と確認

- 生物や機器の絵には画像生成を使い、文字、矢印、罫線はベクターで重ねます。標準出力はSVG、PDF、600 dpiのPNGです。絵の細部は元画像の解像度に依存します。
- 利用環境の画像生成、ファイル出力、フォントによって仕上がりは変わります。Helveticaは同梱していません。スキル自体に外部APIキーは不要です。
- 本文を取得できない場合はPDFを添付してください。使用前に原著と照合し、試薬名、単位、矢印の向きなどを確認してください。

## 謝辞

[PaperVizAgent（PaperBanana）](https://github.com/google-research/papervizagent) の構成設計と画像評価の考え方を参考に、生命科学向けの手順を独自に作成しました。公式コードやデータセットは含みません。Google Researchや学術誌との提携関係はありません。

## BioPaperVizの開発を応援する

BioPaperVizが研究発表や論文の図づくりに役立ったら、コーヒー1杯分のご支援をいただけるとうれしいです。

[![Ko-fi](assets/ko-fi.svg)](https://ko-fi.com/R5R01LNAG4)  [![Buy Me a Coffee](assets/buy-me-a-coffee.svg)](https://www.buymeacoffee.com/takeshikamel)
