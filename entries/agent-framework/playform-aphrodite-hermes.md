---
name: "Aphrodite-Hermes"
genre: "agent-framework"
url: "https://github.com/PlayForm/Aphrodite-Hermes"
flags: ["unverified"]
risk_notes: "圧縮率・速度・実際のトークン削減量は独立検証されていない。APIキーが必須で、キーなしの圧縮専用モードはない。 GitHub APIでライセンスを確認できていません。"
repo: "PlayForm/Aphrodite-Hermes"
stars: 21
forks: 3
open_issues: 0
size_kb: 4943
language: "Python"
created: "2026-06-17"
updated: "2026-12-11"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 52
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122902662765060205"]
fetched_at: "2026-12-23T13:13:00.501029+00:00"
---

# Aphrodite-Hermes

## 出来ること

- ツール出力をLLMに渡す前に、保存内容を参照できるCCRマーカーと構造化プレビューに置き換える。必要時に全文を取得できる。自動展開、段階的取得、コンテキストの中間ターンの退避を設定できる。

## 目的・背景

- 著者は、不要なツール出力がコンテキストを占有することを抑える目的で設計したと説明している。このリポジトリはPythonローダーで、圧縮処理は親リポジトリから配布されるRustライブラリが担当する。

## 依存関係

- Hermes Agent、配布済みのプロキシ実行ファイルと共有ライブラリ、上流LLMプロバイダーのAPIキーが必要。READMEではRustツールチェーンは不要とされる。バイナリは明示的なセットアップ時に取得し、同梱のSHA-256一覧で照合する。

## 実行条件

- READMEのバッジはHermes 0.16.0以上を示す。WindowsネイティブではPowerShell用の取得スクリプトを使用する。プロキシは独自のAPI認証情報を必要とする。コンテキストエンジンの既定閾値は30%。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。Unix系ではリポジトリをcloneし、`~/.hermes/plugins/aphrodite` にリンクを作成する。`bash download.sh` でバイナリを取得し、`hermes plugins enable aphrodite` で有効化する。`APHRODITE_API_KEY` を設定してHermesを起動する。必要に応じて `APHRODITE_API_URL` と `APHRODITE_MODEL` を設定する。Windowsでは取得に `pwsh ./download.ps1` を使用する。

## 変更履歴

- 2026-12-23: 初回登録
