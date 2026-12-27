---
name: "mote"
genre: "coding-agent"
url: "https://github.com/slavingia/mote"
repo: "slavingia/mote"
license: "MIT"
stars: 246
language: "Python"
created: "2026-11-23"
updated: "2026-12-24"
forks: 19
open_issues: 0
commits_30d: 64
commit_cadence: "daily"
commits_90d: 100
size_kb: 2861
archived: false
flags: ["unverified"]
risk_notes: "READMEは「No permissions」と説明し、すべてのコマンドを実行するとしている。実行環境の制限はmote外で設定する必要がある。投稿の「標準ライブラリだけ」「Python 3.10以上」「初期導入」の説明はREADMEと一致する。費用・時間・トークン比較はREADME記載の作者ベンチマークであり、独立検証値ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sumika45379/status/2131526953295655190"]
fetched_at: "2026-12-27T14:33:48.643793+00:00"
---

# mote

## 出来ること

- モデルが回答またはツール呼び出しを行い、回答が完了するまでツール結果を戻して処理を続けるエージェント。bashでシェルコマンド、readでファイルや画像の読み取り、editでファイル編集、mcpでコネクターを呼び出す。記憶とスキルはホーム内のMarkdownファイルとして保持し、`mote recall`と`grep`で必要なスキルを検索して読む。`mote --json`はJSON Lines、`mote serve`はOpenAI Chat Completions API形式を提供するとREADMEに記載。

## 目的・背景

- READMEによると、毎回の固定プロンプト部分を新しいホームで約1,000トークンに抑え、スキル一覧をプロンプトに列挙せず検索して読む設計。作者はHermesとの比較として、同じ質問のトークン数、6件の依頼での費用・所要時間を掲載している。これらの数値はREADMEにある作者報告で、独立した測定結果ではない。

## 依存関係

- READMEはPython標準ライブラリのみで、追加インストールはないと説明。動作にはモデルが必要。例としてAnthropic APIと`ANTHROPIC_API_KEY`を示し、Vertexや他サーバーの設定先も案内している。

## 実行条件

- Python 3.10以上。初回実行時に`~/.mote`を作成し、所有者の名前と組織を尋ねる。`MOTE_OWNER`でも設定でき、`config.json`に所有者がなければ起動しない。READMEは全コマンドが実行されるとし、許可制御をアプリや実行マシン側に委ねている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のClaude API利用例：`uv tool install git+https://github.com/slavingia/mote`で導入し、`ANTHROPIC_API_KEY`を設定して`mote "what is in this folder?"`を実行する。対話モードは引数なしの`mote`。

## 変更履歴

- 2026-12-27: 初回登録
