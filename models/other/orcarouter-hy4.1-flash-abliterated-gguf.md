---
name: "Hy4.1-flash-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/orcarouter/Hy4.1-flash-abliterated-GGUF"
model: "orcarouter/Hy4.1-flash-abliterated-GGUF"
license: "other"
downloads: 1045
likes: 10
created: "2026-12-24"
updated: "2026-12-24"
flags: ["malicious", "unverified"]
risk_notes: "配布元が安全性調整を大幅に弱めたモデルであり、元モデルが拒否する有害・違法な依頼にも応じる場合があると明記している。 配布元は、このモデルの安全性調整が大幅に弱められ、有害な依頼にも応じる場合があると説明している。用途は正当な研究に限定するとしている。Mix-128G/Mix-256GのGGUFファイル自体は拒否率・ベンチマークを再評価していない。Hugging Face上のファイルと内容の閲覧には、アカウント情報共有条件への同意が必要。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/OrcaCyberHQ/status/2136031695430435142"]
fetched_at: "2026-12-25T17:31:48Z"
---

# Hy4.1-flash-abliterated-GGUF

## 出来ること

- Hy4.1-flashをabliterationしたGGUFモデルをローカルで実行できる。配布者はMix-128GとMix-256Gの2構成を掲載し、llama.cppのOpenAI互換サーバー経由でチャット補完APIを使う例を示している。配布者の説明では、安全性調整が大幅に弱められている。

## 目的・背景

- 配布者は、拒否機構・挙動の解釈性、安全性研究、レッドチーム、堅牢性評価向けの研究用モデルとして公開している。説明されているabliterationはBF16重みに対する低ランク編集で、その後に混合精度量子化を行う手法。

## 収録ファイル

- Mix-256GはGGUF 7分割、合計238.2 GB。Mix-128Gは4分割、合計137.9 GB。両構成にチャットテンプレートを含む。配布者によれば、収録物はテキスト専用で、vision towerとDFly drafterは変換されていない。LICENSEとしてベースモデル由来のTencent Hy Licenseが記載されている。

## 実行条件

- 配布者はllama.cpp b13681で作成・テストしたと記載し、Hy4.1-flash対応の新しいビルドが必要な場合があるとしている。Mix-128Gは128 GB級、Mix-256Gは256 GB級のマシン向けとして案内され、Engramテーブルを除く常駐量の目安はそれぞれ約88 GiB、約178 GiB。CUDAでの例はH200複数枚を使用。ファイルの取得にはHugging Faceの条件への同意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページ記載のllama.cpp手順では、リポジトリを取得してb13681へ切り替え、ビルド後に使う構成のGGUF分割ファイルを取得する。最初の分割ファイルを指定して`llama-server`を起動し、例ではコンテキスト長32768、`--jinja`、ポート8080を指定する。残りの分割はllama.cppが検出する。サーバーは`/v1/chat/completions`でOpenAI形式のリクエストを受け付けると配布者は説明している。

## 変更履歴

- 2026-12-25: 初回登録
