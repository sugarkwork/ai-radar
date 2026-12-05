---
name: "HexAnima"
genre: "image-gen"
url: "https://github.com/ayanoby/hexanima"
repo: "ayanoby/hexanima"
license: "unknown"
stars: 37
language: "C++"
created: "2026-11-05"
updated: "2026-11-18"
forks: 6
open_issues: 8
commits_30d: 69
commit_cadence: "daily"
commits_90d: 69
size_kb: 8034
archived: false
flags: ["unverified"]
risk_notes: "READMEでは無料・非商用と説明されています。Qwen-Image、FLUX.3、LTX-2.5などはそれぞれ個別のライセンス条件が記載されており、利用前に各モデルの条件確認が必要です。動作時間や品質の記載はREADME作者の報告で、独立した実機検証ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120007311804490182"]
fetched_at: "2026-11-27T01:13:55.605435+00:00"
---

# HexAnima

> 出典の確認日時: 2026-11-27 01:13 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- スマートフォン上でAnima系モデルなどを使った画像生成、Qwen-ImageやMage-Flowによる写真編集、MOSS-ImageやQwen-Imageでの画像生成、LTX-2.5による短い動画生成に対応するとREADMEに記載されています。モデルのダウンロード・再開・SHA-256検証、LoRA利用、生成履歴、画像の保存・共有などの機能も説明されています。完全オフラインでの利用はモデル取得後とされています。

## 目的・背景

- HexAnimaは、Snapdragon 8 Gen 1 / 8+ Gen 1 搭載端末のHexagon NPUを使って、端末上で画像・動画生成モデルを実行するアプリとしてREADMEに説明されています。処理の一部はCPU上で実行されるモデルもあります。

## 依存関係

- README記載の対象端末はSnapdragon 8 Gen 1 / 8+ Gen 1 搭載スマートフォンです。利用するモデルによって追加の重みファイルが必要で、MOSS-Imageは約14 GB、Qwen-Image 2.1 Turboは約14 GB、Mage-Flow-Edit-Turboは約8.7 GB、LTX-2.5 Videoは約31 GBとされています。モデルごとにライセンス条件も異なります。

## 実行条件

- モデルの重みを取得後はオフラインで動作し、READMEはデータが端末外に送られないと説明しています。処理時間や対応サイズはモデル、画像サイズ、端末に依存します。Animaの例では512×768画像が2Bモデルで約7秒、2.9Bモデルで約12秒（4ステップ、Xiaomi 12T Pro）とされていますが、これはREADME作者の報告です。

対応言語: アプリUIの対応言語として英語、ロシア語、中国語、日本語、韓国語、スペイン語、ポルトガル語、ドイツ語、フランス語、インドネシア語、トルコ語、ベトナム語、ヒンディー語の13言語。生成プロンプトの入力言語やモデル別の対応言語はREADMEの該当記載では確認できない。（出典: https://github.com/ayanoby/hexanima）
日本語対応: 日本語はアプリUIの対応言語に含まれる。画像生成プロンプトや写真編集指示を日本語で利用できるかはREADMEから確認できない。（出典: https://github.com/ayanoby/hexanima）

## 最短手順

- READMEの説明に従い、対応端末にアプリと利用するモデルを用意し、モデル管理画面からモデルを取得します。Generate画面でモデル、プロンプト、画像サイズ、ステップ数などを選んで生成します。写真編集は対応モデルを選び、写真を指定して変更内容を入力します。

## 変更履歴

- 2026-12-05: 初回登録
