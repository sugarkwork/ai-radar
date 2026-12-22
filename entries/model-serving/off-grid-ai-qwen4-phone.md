---
name: "qwen4-phone"
genre: "model-serving"
url: "https://github.com/off-grid-ai/qwen4-phone"
repo: "off-grid-ai/qwen4-phone"
stars: 83
forks: 13
open_issues: 10
size_kb: 12976
language: "C"
created: "2026-12-13"
updated: "2026-12-15"
archived: false
license: "unknown"
commits_30d: 56
commits_90d: 56
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135173036416606418"]
fetched_at: "2026-12-22T01:21:38.532294+00:00"
---

# qwen4-phone

## 出来ること

- READMEによると、Android端末のCPUでQwen4-35B-A3Bを実行し、チャット画面とOpenAI互換API（`/v1`）を提供する。写真入力、ツール呼び出し、長いコンテキスト、思考出力にも対応すると説明されている。OnePlus Nordでの速度やベンチマーク値はREADMEに掲載された作者側の報告であり、ここでは独立に測定していない。

## 目的・背景

- 古いAndroid端末をローカル推論サーバーとして使い、クラウドを介さずモデルを利用するプロジェクト。READMEでは、専門家モデルの2-bit量子化、RAMへの一部常駐、推測的デコードを速度面の仕組みとして説明している。

## 依存関係

- README記載の利用条件は、root化したAndroid端末、セットアップ作業を実行できるシェル対応コーディングエージェント、端末と利用側PCのTailscale。ブートローダーのアンロックで端末が初期化されると記載されている。モデルファイルは約24 GBとされる。

## 実行条件

- READMEは2019年頃以降、RAM 10 GB以上、空き容量約30 GBのAndroid端末を目安として挙げ、OnePlus Nordの掲載値には12 GB RAMと記載している。root権限が必要。端末固有の適合性はセットアップ時に確認する手順が説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、リポジトリをコーディングエージェントで開き、「This is my phone. Get Qwen4 running on it.」と依頼する。エージェントが端末のチップ・RAM・空き容量を確認し、機種に応じたroot化案内、モデル取得とファイル検査、端末向け設定、チャットサーバー起動、Tailscale接続確認、8件のプロンプトによる確認を行う。root化とブートローダー解除を伴うため、READMEは解除時に端末が消去されると明記している。

## 変更履歴

- 2026-12-22: 初回登録
