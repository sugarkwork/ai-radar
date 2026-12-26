---
name: "RePixel"
genre: "image-gen"
url: "https://github.com/juansebsol/re-pixel"
repo: "juansebsol/re-pixel"
license: "Apache-2.0"
stars: 1880
language: "Rust"
created: "2026-11-24"
updated: "2026-12-26"
forks: 131
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14894
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は内蔵モデルを6種類と主張するが、公式READMEは合計10種類（拡大7種類、修復3種類）と記載。 投稿文は内蔵モデルを6種類としていますが、公式READMEは10種類と記載しています。READMEではFine detailが元画像にないディテールを生成すると説明されています。README記載の速度・品質例は作者側の報告で、独立した実測ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2132338121014726993"]
fetched_at: "2026-12-26T19:26:33.456856+00:00"
---

# RePixel

## 出来ること

- 公式READMEによると、写真・Web画像・イラスト・文字画像向けの拡大モデル7種類と、修復モデル3種類を利用できます。顔修復、JPEG圧縮ノイズの修復、ノイズ除去、シャープ化、ほこり・傷の除去、白黒写真のカラー化、バッチ処理に対応すると説明されています。拡大率の指定や幅・高さの指定、PNG/JPEG出力、CLIも記載されています。

## 目的・背景

- 画像の拡大・修復を自分のコンピューター上で行うアプリとしてREADMEに紹介されています。モデルは同梱されず、アプリ内から各モデルの配布元より取得する方式です。Fine detailは生成的に新しいディテールを描き足すモデルで、READMEは元画像には存在しなかった細部が加わると説明しています。

## 依存関係

- READMEにはソフトウェア依存関係の一覧はありません。利用する各画像モデルは別途ダウンロードされ、それぞれ個別のライセンスがあると記載されています。

## 実行条件

- README記載の要件では、通常の拡大モデルはmacOSでApple silicon、Windowsでは多くのモデルでGPUが必要です（GeneralとArtはGPUなしで実行可能）。Fine detail、ほこり・傷の除去、カラー化はmacOSでApple siliconと16 GB RAM、Windowsで4 GB VRAMのGPUと16 GB RAMが必要とされています。Linux版はプレビューで、通常の拡大モデルが利用可能、生成系の一部モデルは未対応と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubのReleasesから利用環境向けの配布ファイルを取得します。2. READMEのOS別手順に従ってアプリを起動します。3. アプリ内で必要なモデルを配布元からダウンロードします。4. 画像を開き、モデルと拡大率または出力サイズを選んで処理し、PNGまたはJPEGで書き出します。CLI版はREADMEで`repixel-cli`として案内されています。

## 変更履歴

- 2026-12-26: 初回登録
