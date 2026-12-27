---
name: "pi-vcc"
genre: "coding-agent"
url: "https://github.com/sting8k/pi-vcc"
repo: "sting8k/pi-vcc"
license: "MIT"
stars: 652
language: "TypeScript"
created: "2026-04-02"
updated: "2026-12-24"
forks: 74
open_issues: 6
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 100
size_kb: 21173
archived: false
flags: ["unverified"]
risk_notes: "圧縮率・処理時間の数値はREADME記載の作者測定（1,884セッション）で、独立検証は未確認。圧縮後に保持される事実の評価方法はREADMEから確認できる範囲に限られる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124759935502221528"]
fetched_at: "2026-12-27T10:06:30.746497+00:00"
---

# pi-vcc

## 出来ること

- Piの会話履歴をモデル呼び出しなしで抽出・整形して圧縮し、`/compact`や自動圧縮を引き継ぐ設定、`/pi-vcc`による手動圧縮、`vcc_recall`による圧縮前の履歴検索を提供するとREADMEは説明している。README記載の作者測定では、1,884セッションで圧縮率の中央値97.6%、レイテンシ中央値1 ms。

## 目的・背景

- Pi標準のモデル要約に代えて、抽出と整形による決定的な会話圧縮を行う拡張として説明されている。過去の会話内容を要約後も検索できるようにする。

## 依存関係

- Piの拡張として利用する。READMEではPiの設定ディレクトリ（`~/.pi/agent`、または`PI_CODING_AGENT_DIR`）に設定ファイルを置くと説明している。追加依存関係の記載は確認できない。

## 実行条件

- READMEに記載された導入方法は`pi install npm:@sting8k/pi-vcc`、GitHub URLからのインストール、または`pi -e`での一時実行。Piが動作する環境が必要。OSや対応Piバージョンの明記は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@sting8k/pi-vcc`で導入する。 2. Piのコンテキストが埋まると自動で動作する。手動では`/pi-vcc`を実行し、直近N件のユーザーターンを残す場合は`/pi-vcc keep:N`を使う。設定はPiのエージェントディレクトリにある`pi-vcc-config.json`で変更できる。

## 変更履歴

- 2026-12-27: 初回登録
