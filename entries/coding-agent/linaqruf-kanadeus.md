---
name: "Kanadeus"
genre: "coding-agent"
url: "https://github.com/Linaqruf/kanadeus"
repo: "Linaqruf/kanadeus"
license: "Apache-2.0"
stars: 42
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-26"
forks: 6
open_issues: 5
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 6935
archived: false
flags: ["unverified"]
risk_notes: "ベータ版はIki（.iki）形式での書き出しに限られ、Cubism／VTube Studio形式には書き出せない。README記載の生成・リグ作成機能は独立検証されていない。エージェントや画像サービスへのファイル送信、料金、プライバシー設定は利用するサービスに依存する。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/linaqruf_/status/2136855686369959945"]
fetched_at: "2026-12-27T08:44:53.634210+00:00"
---

# Kanadeus

## 出来ること

- 1枚のイラストを起点に、画像を認識してファイル編集やコマンド実行ができるコーディングエージェントへ依頼し、編集可能なレイヤー画像とIkiリグを作成する制作・レビュー環境。動きの確認、フレーム上への修正メモ、再修正依頼、リグの表情・動作確認、プロジェクト書き出しに対応するとREADMEに記載。配布ベータはIki（.iki）を書き出し、Cubism／VTube Studioモデルの書き出しには非対応。

## 目的・背景

- 作者は、自身のKurisu制作ワークフローを、キャラクターを1枚の画像から描き直してリグ設定する工程まで自動化するオープンソースのスタジオとしてまとめたと説明している。Cubism EditorではなくIkiを選んだ理由として、コンピューター操作スキルを必要としない自動化を挙げている。これは作者の説明であり、独立した動作検証ではない。

## 依存関係

- 自分のキャラクターを使う場合、画像を認識し、ファイル編集とコマンド実行ができるコーディングエージェントが必要。READMEは初回インストールでインターネット接続が必要になる場合があるとしている。利用するエージェントや画像サービスによってファイルが提供元へ送信されること、料金とプライバシー設定を確認するよう案内している。

## 実行条件

- WindowsベータはZIPを展開し、書き込み可能なフォルダーからStudio.htmlをChromeまたはEdgeで開く。Kanadeのレッスンはアカウントやエージェントなしでオフライン実行できる。自分の画像を使う手順ではNode.jsダウンロードページから24.x LTSを選んでnpmとともにインストールする。PCライブラリ用ランチャーでは端末を開いたままにし、ポート4317が使用中なら起動前にKANADEUS_PORTを空きポートへ設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 24.x LTSをnpmとともにインストールし、画像を扱えてファイル編集・コマンド実行が可能なコーディングエージェントを用意する。2. Studio.htmlでイラストを選び、動きと維持したい特徴を記述して「Prepare brief」から「Download kit and brief」を実行する。3. 展開したフォルダー内のbrief.txtがある場所をエージェントで開き、Kanadeusの「Copy agent request」をエージェントのチャットへ貼り付ける。4. エージェントの出力である.layers.jsonと.ikiを「Import take」で読み込み、動きを確認する。修正したいフレームでメモを固定して「Keep note」を選び、「Return with notes」で再修正を依頼する。手順はREADMEの記載に基づき、実用性の独立検証はしていない。

## 変更履歴

- 2026-12-27: 初回登録
