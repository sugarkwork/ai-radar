---
name: "ESPA"
genre: "model-serving"
url: "https://github.com/DAGroup-PKU/ESPA"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はiPhoneでの実行速度を提示するが、READMEは公開チェックアウト単独ではiPhoneアプリをビルドできないと明記。実行自体の否定ではない。 READMEによるとiPhone版のソースは不完全で、このチェックアウト単独ではビルドできない。投稿のiPhone・RTX 5070 Tiの速度は取得済みREADMEでは確認できない。非公開リリースの取得にはリポジトリへのアクセス権が必要。"
repo: "DAGroup-PKU/ESPA"
stars: 34
forks: 3
open_issues: 0
size_kb: 3939
language: "Swift"
created: "2026-12-10"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 17
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134118274023776264"]
fetched_at: "2026-12-22T14:45:07.591197+00:00"
---

# ESPA

## 出来ること

- 作者の説明では、ESPAはメール下書き、会議の予定作成、WeChatメッセージ送信を支援する。LUMIがSSDからモデルの重みをストリーミングしてローカル推論を行う。

## 目的・背景

- 機密情報を端末上に保持しながら大規模モデルを利用するための個人アシスタント。作者はノートPCでDeepSeek V4 Pro 1.6Tを動かせると説明している。独立した性能検証は未実施。

## 依存関係

- 配布形態により異なる。MacのDMGはPythonとLUMIを同梱。Windows x64・Linux x86-64版は初回起動時に依存関係を取得する。RTX Spark版は初回に約2.4 GiBの依存関係を取得する。モデルの重みは別途必要。

## 実行条件

- MacはApple siliconとmacOS 26.2以降。Windows x64・Linux x86-64はNVIDIA SM120 GPUとCUDA 13対応ドライバ。RTX SparkはWindows 11 ARM64とCUDA 13.4対応NVIDIAドライバ。iPhoneのチェックアウトには必要なローカルパッケージ4件とビルドスクリプトが欠けている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MacではDMGとSHA256SUMSを同じフォルダに保存し、`shasum -a 256 -c SHA256SUMS`で照合する。OKならDMGを開き、ESPA.commandで終わるランチャーを起動してローカルモデルを選ぶ。プレビュー版はアドホック署名でAppleの公証はない。Linuxでは配布ファイルを取得し、`bash OpenESPA-0.4.10-r2-linux-x64.run`を実行する。Windows x64ではインストーラーを起動し、Open ESPAを選択したままセットアップを完了する。

## 変更履歴

- 2026-12-22: 初回登録
