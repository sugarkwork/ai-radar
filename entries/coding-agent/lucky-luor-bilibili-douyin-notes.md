---
name: "bilibili-douyin-notes"
genre: "coding-agent"
url: "https://github.com/lucky-Luor/bilibili-douyin-notes"
repo: "lucky-Luor/bilibili-douyin-notes"
license: "MIT"
stars: 238
language: "Python"
created: "2026-10-01"
updated: "2026-11-11"
forks: 199
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 2921
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: APIメタデータはMITを示す一方、READMEは個人学習用途に限定し、再配布・商用利用を避けるよう記載しています。ライセンス本文との整合は確定できません。 READMEには「仅限个人学习使用」「请勿用于传播或商用」とあります。一方、READMEはMITバッジを掲示し、APIメタデータもMITです。ライセンス本文との整合は確認できないため、利用条件は確定できません。README記載の2026-11盲評数値は作者の報告で、独立検証ではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124994149250138117"]
fetched_at: "2026-12-27T17:54:47.738006+00:00"
---

# bilibili-douyin-notes

## 出来ること

- B站、抖音、YouTube、小红书の動画をMarkdownの授業ノートに整理するAgent Skillです。READMEでは字幕を優先し、字幕がない場合はfaster-whisperでローカル音声認識を行うと説明しています。ノートには小節、重要語句、知識マップ、概念カード、自測問題、動画内の時刻索引を含める構成です。重点画面の抽出機能も記載されています。

## 目的・背景

- 動画教材の内容をノートに整理し、時刻索引から該当箇所へ戻れるようにする構成がREADMEに示されています。README記載のノート品質や盲評の数値は作者の報告で、独立検証結果ではありません。

## 依存関係

- READMEによると、字幕のない動画の音声認識にはfaster-whisper、音声デコードや動画フレーム抽出にはPyAV（av）を使用します。抖音用にgmssl、YouTube用にyt-dlpとyoutube-transcript-api、画面抽出時の画質確認用にnumpyとpillowが挙げられています。各依存は利用するプラットフォームや機能に応じて必要です。

## 実行条件

- READMEのバッジにはPython 3.10+とあります。Agent Skills規格に対応するエージェントのskillsディレクトリへ配置して使います。B站字幕の一部取得では任意のログイン設定が案内され、YouTubeでは字幕・音声取得用の依存が挙げられています。

対応言語: READMEは、英文の授業を中国語で整理する設定・挙動を説明しています。他の入力言語や出力言語の対応範囲は明記されていません。（出典: https://github.com/lucky-Luor/bilibili-douyin-notes）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、リポジトリをエージェントのskillsディレクトリへcloneし、`pip install -r requirements.txt`を実行します。続けて`python scripts/doctor.py`で環境を確認し、エージェントに動画リンクとノート作成を依頼します。

## 変更履歴

- 2026-12-27: 初回登録
