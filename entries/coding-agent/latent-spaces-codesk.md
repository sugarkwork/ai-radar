---
name: "Codesk"
genre: "coding-agent"
url: "https://github.com/latent-spaces/codesk"
repo: "latent-spaces/codesk"
license: "MIT"
stars: 17
language: "JavaScript"
created: "2026-11-09"
updated: "2026-11-20"
forks: 2
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 5956
archived: false
flags: ["unverified"]
risk_notes: "READMEではmacOSでテスト済み、WindowsとLinuxはエンドツーエンド未検証とされている。ウィンドウはローカルコードとしてコマンド実行を含むマシンへのフルアクセスを持つため、信頼できるものだけを導入するようREADMEが案内している。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2120777363201909214"]
fetched_at: "2026-12-05T22:23:51.882203+00:00"
---

# Codesk

## 出来ること

- READMEによると、CodeskはClaude Code、Codexなどのコーディングエージェントをブラウザー上で使うローカルインターフェース。Agent Client Protocol（ACP）対応エージェントを追加でき、チャットの複数タブ、ウィンドウやスキンのカスタマイズ、ローカルコマンドを実行するウィンドウを利用できる。これらはREADMEの説明であり、独立した機能検証はしていない。

## 目的・背景

- エージェントとのチャットの横にプレビュー、ダッシュボード、ギャラリー、コントロールパネルなどを配置し、プロジェクトごとにレイアウトや外観を調整できるローカル作業環境として紹介されている。

## 依存関係

- READMEに記載された導入要件はNode 22.18以上と、利用するエージェント。Claude CodeとCodexは選択肢として用意され、その他のACP対応エージェントも追加できる。

## 実行条件

- READMEの説明ではサーバーは127.0.0.1で待ち受け、既定ポートは4830。ポートは`codesk start --port N`で変更できる。macOSはテスト済み、WindowsとLinuxは動作する想定だがエンドツーエンド未検証。ローカルウィンドウはコマンド実行を含むマシンへのフルアクセスを持つとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
```sh
git clone https://github.com/latent-spaces/codesk ~/codesk
node ~/codesk/install.mjs
cd path/to/project
codesk
```
ブラウザーが開いたら接続するエージェントを選ぶ。手順の実行確認はしていない。

## 変更履歴

- 2026-12-05: 初回登録
