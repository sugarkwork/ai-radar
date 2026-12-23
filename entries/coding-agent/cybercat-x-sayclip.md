---
name: "SayClip"
genre: "coding-agent"
url: "https://github.com/CyberCat-X/SayClip"
repo: "CyberCat-X/SayClip"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはローカルテストをApple Silicon搭載macOSで行ったと記載し、他のプラットフォームや実アカウントでの確認は別途必要としている。Google Antigravityのアカウントを使ったエンドツーエンド実行も未検証。記載された機能・効果はREADMEの説明に基づき、こちらで実機確認した結果ではない。 GitHub APIでライセンスを確認できていません。"
stars: 36
forks: 4
open_issues: 0
size_kb: 36
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
archived: false
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135388598329618827"]
fetched_at: "2026-12-23T01:28:16.240538+00:00"
---

# SayClip

## 出来ること

- READMEによると、英語のインタビュー動画などから指定区間を切り出し、Whisperでローカル文字起こしを行い、中国語と英語の字幕付きMP4および編集可能なSRTを作成する。既定の翻訳手順では現在のコーディングエージェントのセッションを使い、別途翻訳APIキーを設定しない。動画出力は既定720p、任意で1080p。これらはREADMEの説明であり、独立した実測ではない。

## 目的・背景

- READMEは、英語インタビューを中国語・英語字幕付きのクリップにする用途を案内している。文字起こしをローカルで行い、字幕翻訳を現在のエージェントセッションに依頼する構成として説明されている。

## 依存関係

- README記載の導入手順では、Python 3.11または3.12を使用し、`requirements.txt`の依存関係をプライベート仮想環境にインストールする。YouTube利用時はDeno 2.3以降またはNode.js 22以降が必要で、必要に応じて仮想環境内にnodejs-wheelを導入する。初回の文字起こしではWhisperモデルをダウンロードしてキャッシュする。中国語フォントが見つからない場合、インストーラーはチェックサム検証済みのNoto Sans CJK SCを取得するとREADMEにある。

## 実行条件

- READMEではCodex、Claude Code、Google Antigravity（Gemini）のローカルクライアントを対象としている。インストール後、クライアントに応じてSkillを呼び出し、動画URLまたはローカルファイルと区間を指定する。Google AntigravityではGoogleアカウントでクライアントにサインインしGeminiを選択する手順が記載されている。ChatGPTまたはClaudeの利用プランには各プランの使用制限が適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順に従い、リポジトリを新しい作業ディレクトリへcloneし、実行前に`install.py`、`requirements.txt`、`SKILL.md`を読む。チェックアウト内から、Codexは`python3 install.py codex`、Claude Codeは`python3 install.py claude`、Google Antigravityは`python3 install.py gemini`を実行する。Windowsでは`python3`の代わりに`py -3`を使う。導入後、インストーラーがレンダラー、JavaScriptランタイム、Pythonパスを確認したことを見て、インストール先で指定されたPythonインタープリターから`-B -m unittest discover -s tests -v`を実行するようREADMEは案内している。動画処理ではSkillの`SKILL.md`を読み、動画URLまたはローカルパスと区間を指定する。手動実行では`clip.py`に`--clip`、入力、開始・終了時刻、`--out`を渡し、字幕を確認・記入した後、`--render`でレンダリングする。

## 変更履歴

- 2026-12-23: 初回登録
