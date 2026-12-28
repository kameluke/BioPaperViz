# BioPaperViz

論文の DOI、PMID、PDF から、実験手順や研究結果の模式図を作るためのスキルです。呼び出し名は `$paper-viz` です。

[English](README.md) · [スキル本体](skills/paper-viz/SKILL.md)

## 導入方法

1. [ZIPをダウンロード](https://github.com/kameluke/BioPaperViz/archive/refs/heads/main.zip)して展開します。
2. 内容を確認し、`skills/paper-viz` フォルダを丸ごと、Codexのプロジェクト内の `.agents/skills/paper-viz` に配置します。複数のプロジェクトで使う場合は `~/.agents/skills/paper-viz` に配置します。
3. 新しいチャットでスキルを呼び出します。スキル登録が使えない場合は、`SKILL.md` を会話に添付し、その手順に従うよう依頼できます。

## 使い方

`$paper-viz` に続けて論文の識別子または添付資料、想定読者、図の種類、伝えたい内容、ラベルの言語、出力形式を指定してください。

## 出力と確認

- 生物や機器の絵には画像生成を使い、文字、矢印、罫線はベクターで重ねます。標準出力はSVG、PDF、600 dpiのPNGです。絵の細部は元画像の解像度に依存します。
- 利用環境の画像生成、ファイル出力、フォントによって仕上がりは変わります。Helveticaは同梱していません。スキル自体に外部APIキーは不要です。
- 本文を取得できない場合はPDFを添付してください。使用前に原著と照合し、試薬名、単位、矢印の向きなどを確認してください。

## 謝辞

[PaperVizAgent（PaperBanana）](https://github.com/google-research/papervizagent) の構成設計と画像評価の考え方を参考に、生命科学向けの手順を独自に作成しました。公式コードやデータセットは含みません。Google Researchや学術誌との提携関係はありません。
