---
name: "《China》短片制作工程与工作流"
genre: "video-gen"
url: "https://github.com/zahT3/china"
repo: "zahT3/china"
license: "MIT"
stars: 694
language: "Python"
created: "2026-12-04"
updated: "2026-12-05"
forks: 89
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 3596
archived: false
flags: ["unverified"]
risk_notes: "README記載の再現にはPython 3.11、requirements.txt記載パッケージ、ffmpeg、Blender 5.1.2、各生成サービスのAPIキー等が必要。原生成素材は収録されず、再生成結果は原版と異なる。映像費用は推算値。作品、コード、その他ファイルでライセンスが異なるため利用対象ごとに確認が必要。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/matinzha/status/2137832142075760695"]
fetched_at: "2027-01-01T09:47:55.119044+00:00"
---

# 《China》短片制作工程与工作流

## 出来ること

- 短編映像《China》の制作コード、プロンプト、作業記録、チュートリアルを収録。READMEによると36ショットのうち、14本はSeedance生成動画、11本は静止画、10本はコードアニメーション、1本はBlenderレンダー。`lock.py`で各画像の弧を測定し、レンダラーで弧の頂点が画面高50.5%になるよう構図を揃える手法も説明されています。

## 目的・背景

- 作者がClaude Codeを指揮して制作した24秒の短編と、その制作過程を共有するリポジトリです。実制作の工程記録に加え、coding agentを使った短編制作の10段階ワークフローを掲載しています。各工程の具体的な手順はリポジトリ内の「教程.md」等を参照してください。

## 依存関係

- README記載の再現要件はPython 3.11、requirements.txt記載のパッケージ、ffmpeg、Blender 5.1.2、火山方舟（Seedream、Seedance）とOpenRouter（Lyria）のAPIキー、GPT Imageを呼び出す画像生成コマンドです。字幕にはmacOSのTimesフォントを使用。

## 実行条件

- READMEはClaude CodeまたはCodexでリポジトリを開き、「按 AGENTS.md 复刻」と指示する方法を案内しています。エージェントが支出前に見積もり、人による確認が必要な箇所で停止する設計だと作者は説明しています。原版の生成素材は含まれず、再生成した映像・音楽は原版と異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude CodeまたはCodexでリポジトリを開く。
2. AGENTS.mdに従って再現を依頼する。
3. 必要なPythonパッケージ、ffmpeg、Blender 5.1.2とサービスのAPIキー等を用意する。
4. エージェントの見積もりと、人の確認を求める停止箇所に従って進める。

具体的な制作手順はリポジトリ内の「教程.md」を参照。

## 変更履歴

- 2027-01-01: 初回登録
