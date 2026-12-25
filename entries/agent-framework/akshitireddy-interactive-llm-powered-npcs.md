---
name: "Interactive LLM Powered NPCs"
genre: "agent-framework"
url: "https://github.com/AkshitIreddy/Interactive-LLM-Powered-NPCs"
repo: "AkshitIreddy/Interactive-LLM-Powered-NPCs"
license: "MIT"
stars: 747
language: "Rust"
created: "2023-06-27"
updated: "2026-10-16"
forks: 74
open_issues: 11
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 25
size_kb: 119480
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: X投稿抜粋は2.0をネイティブランタイムとTauri UIの書き換えとして説明する一方、添付READMEの導入手順はPython環境、requirements.txt、SadTalkerのwebui.batを使う構成を示している。対象版の違いは確定できない。 X投稿の抜粋が述べる2.0のネイティブランタイム、Tauri UI、SQLite記憶、20件のプロフィールについて、添付READMEでは確認できません。READMEにはPython 3.10.6、依存パッケージ、SadTalkerの導入手順が記載されており、投稿の説明と実行条件が食い違う可能性があります。対象版の差異は確定できません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133215587761611243"]
fetched_at: "2026-12-25T19:43:00.499558+00:00"
---

# Interactive LLM Powered NPCs

## 出来ること

- 添付READMEによると、マイク音声をテキスト化し、キャラクター認識やキャラクター・世界情報を使ってLLM応答を生成し、応答を音声と顔アニメーションに変換してゲーム画面へ統合する構成です。READMEは、ゲーム本体のソース変更や複雑なmod手順なしで動作すると説明していますが、独立した動作確認はありません。

## 目的・背景

- 既存ゲームのNPCと会話できる体験を追加し、キャラクターの性格・知識・話し方やゲーム世界の情報を応答に反映することを目的としてREADMEで説明しています。

## 依存関係

- README記載の導入手順ではPython 3.10.6、Git、wget、Microsoft Build Tools／Visual Studio、FFmpegを準備し、requirements.txtの依存関係とSadTalkerのモデルを導入します。

## 実行条件

- READMEにはWindows向けの手順があり、Python仮想環境の作成、依存パッケージのインストール、Git BashからSadTalkerのモデルを取得しwebui.batを起動する流れが記載されています。Cohere Trial APIキーをapikeys.jsonに設定する手順もあります。投稿抜粋が述べる2.0の実行条件は添付READMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の順序は、リポジトリをcloneし、Python 3.10.6の仮想環境を作成して有効化、requirements.txtをインストール、Git Bashからsadtalker内でbash scripts/download_models.shを実行、webui.batを起動、Cohere Trial APIキーをapikeys.jsonへ設定、というものです。

## 変更履歴

- 2026-12-25: 初回登録
